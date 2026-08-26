# Pattern Vault
## Description
> Author: kkarinzzz

Nah, tebak aja kuncinya wkwk

Format : KTCG{...}

## Attachment
### File
- `vault` (ELF 64-bit, statically linked, no section header)

## Solution

Cek binary dulu:

```
$ file vault
vault: ELF 64-bit LSB pie executable, x86-64, statically linked, no section header
```

Statically linked + no section header = ciri khas **UPX packed** (ada string `$Info: This file is packed with the UPX executable packer`). Unpack dulu:

```bash
upx -d vault -o vault_unpacked
```

Setelah di-unpack, disassembly `main` menunjukkan alur program:

1. Anti-debug via `ptrace(0,0,0,0)` → kalau return `-1` print "nice try."
2. Baca key pakai `fgets`, strip `\n`/`\r`.
3. Hitung **FNV-1a 32-bit hash** dari key (fungsi di `0x13b0`: init `0x811c9dc5`, prime `0x1000193`) → simpan sebagai `hash1`.
4. Ambil 4 byte `hash1` (little-endian) ke buffer terpisah, lalu hash **lagi** dengan FNV-1a.
5. Hash kedua dibandingkan dengan konstanta `0x2afb8b89`. Kalau cocok → decrypt & print flag.

Fungsi decrypt flag (40 byte blob di `.rodata` offset `0x2040`):

```
key32 = hash1
c     = 0x13
for i in range(40):
    flag[i] = blob[i] ^ c ^ ((key32 >> ((i % 4) * 8)) & 0xff)
    c       = (c - 0x61) & 0xff        # konstanta turun 0x61 tiap iterasi
```

**Kunci solusinya**: kita gak perlu cari preimage key dari hash pertama — cukup tahu nilai `hash1`-nya, karena flag didecrypt pakai `hash1` langsung sebagai XOR key. Syaratnya cuma satu:

```
fnv1a(le32(hash1)) == 0x2afb8b89
```

Brute force 2^32 kemungkinan `hash1` — **pakai C** (pure Python kelamaan banget wkwk), cuma 3.5 detik:

```c
#include <stdio.h>
#include <stdint.h>
int main(){
    uint32_t target=0x2afb8b89u;
    for(uint64_t x=0;x<0x100000000ull;x++){
        uint32_t h=0x811c9dc5u;
        uint32_t v=(uint32_t)x;
        for(int i=0;i<4;i++){ h=(h^(v&0xff))*0x1000193u; v>>=8; }
        if(h==target){ printf("%08x\n",(uint32_t)x); return 0; }
    }
    return 1;
}
```

Hasilnya: **hash1 = `0x50268eb4`**

Decrypt flag:

```python
data=open('vault_unpacked','rb').read()
blob=data[0x2040:0x2068]
key=0x50268eb4
c=0x13
out=[]
for i in range(40):
    out.append(blob[i]^c^((key>>((i&3)*8))&0xff))
    c=(c-0x61)&0xff
print(bytes(out))
```

Verifikasi ke server asli: cari string printable yang FNV-1a-nya == `0x50268eb4` (brute force 4 char lagi-lagi pakai C) → ketemunya malah **`KTCG`** (lucu, kebalikan prefix flag wkwk). Kirim ke binary:

```
$ echo 'KTCG' | ./vault
Enter the key: KTCG{r3v3rs1ng_1s_ju5t_p4tt3rn_m4tch1ng}
```

## Flag

```
KTCG{r3v3rs1ng_1s_ju5t_p4tt3rn_m4tch1ng}
```
