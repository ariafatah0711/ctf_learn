# Masih Guest Bang
## Description
> Author: kkarinzzz

![img](https://media.tenor.com/xk1BhQ0ZmY0AAAAC/welcome-guest.gif)

**Masih Guest Bang** adalah layanan sesi guest sederhana. Server memberikan token berisi `role=guest` yang ditandatangani dengan `md5(SECRET || pesan)`. Hanya token dengan `role=admin` yang bisa mendapatkan flag. Sayangnya, MD5 adalah hash Merkle–Damgård — artinya kita bisa memanipulasi pesan tanpa perlu tahu secret-nya sama sekali.

## Attachment
### Url
```bash
nc 141.11.190.114 40021
```

## Solution

Saat connect ke layanan, kita diberi token:

```
pesan  : role=guest&uid=6801        (hex: 726f6c653d6775657374267569643d36383031)
mac    : 11351cdfcc3b1eee39beadb8a29a9abc   (mac = md5(SECRET || pesan))
```

Ini pola klasik **MAC secret-prefix**, dan karena MD5 memproses pesan blok demi blok (Merkle–Damgård), state internal hash bisa dilanjutkan dari MAC lama. Artinya kita bisa menghitung:

```
md5(SECRET || pesan || glue_padding || "&role=admin")
```

tanpa tahu SECRET, asal kita tahu **panjang** SECRET (untuk bikin glue padding yang pas).

Langkah-langkah:
1. Rekonstruksi state internal MD5 dari MAC lama (`11351cdf...`) → unpack jadi 4 register `(A,B,C,D)` little-endian.
2. Hitung glue padding untuk panjang pesan asli + `keylen`.
3. Append `&role=admin`, lalu jalankan fungsi kompresi MD5 lanjutan untuk dapat MAC baru.
4. Brute force `keylen` dari 0–128, kirim tiap kandidat ke server.

Kena di **keylen = 13**, server merespons:

```
selamat datang, admin.
KTCG{md5_l3ngth_ext3nsion_pwn3d}
```

Script solver lengkapnya:

```python
import struct, socket, math

def md5_pad(msglen):
    ml = msglen * 8
    pad = b'\x80'
    while (msglen + len(pad)) % 64 != 56:
        pad += b'\x00'
    return pad + struct.pack('<Q', ml)

K = [int(abs(math.sin(i+1))*2**32) & 0xffffffff for i in range(64)]
S = [7,12,17,22]*4 + [5,9,14,20]*4 + [4,11,16,23]*4 + [6,10,15,21]*4

def md5_decompress(state, block):
    a,b,c,d = state
    M = struct.unpack('<16I', block)
    for i in range(64):
        if i < 16: f = (b & c) | (~b & d); g = i
        elif i < 32: f = (d & b) | (~d & c); g = (5*i+1)%16
        elif i < 48: f = b ^ c ^ d; g = (3*i+5)%16
        else: f = c ^ (b | ~d); g = (7*i)%16
        f = (f + a + K[i] + M[g]) & 0xffffffff
        a,d,c,b = d,c,b,(b + ((f << S[i]) | (f >> (32-S[i])))) & 0xffffffff
    return [(x+y)&0xffffffff for x,y in zip(state,(a,b,c,d))]

def md5_from_state(state, data):
    st = list(state)
    for off in range(0, len(data), 64):
        st = md5_decompress(st, data[off:off+64])
    return b''.join(struct.pack('<I', x) for x in st)

orig_msg = bytes.fromhex('726f6c653d6775657374267569643d36383031')
mac = '11351cdfcc3b1eee39beadb8a29a9abc'
append = b'&role=admin'
state = struct.unpack('<4I', bytes.fromhex(mac))

for klen in range(129):
    glue = md5_pad(klen + len(orig_msg))
    new_msg = orig_msg + glue + append
    new_mac = md5_from_state(state, append + md5_pad(len(new_msg)))
    try:
        s = socket.create_connection(('141.11.190.114', 40021), timeout=15)
        data = b''
        while b'>' not in data:
            chunk = s.recv(4096)
            if not chunk: break
            data += chunk
        s.sendall(new_msg.hex().encode() + b' ' + new_mac.hex().encode() + b'\n')
        s.settimeout(8)
        resp = b''
        try:
            while True:
                chunk = s.recv(4096)
                if not chunk: break
                resp += chunk
        except socket.timeout:
            pass
        s.close()
        if b'KTCG' in resp:
            print('KEYLEN', klen, resp.decode(errors='replace'))
            break
    except Exception as e:
        pass
```

## Flag

```
KTCG{md5_l3ngth_ext3nsion_pwn3d}
```
