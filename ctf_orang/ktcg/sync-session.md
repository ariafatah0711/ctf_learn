# Sync Session
## Description
> Author: kkarinzzz

Tim IT menemukan aktivitas sinkronisasi file yang tidak biasa pada sebuah workstation. Traffic jaringan terlihat seperti aktivitas biasa dan bercampur dengan berbagai koneksi lain, sehingga transfer file tersebut sulit dikenali.

Di dalam capture terdapat beberapa aktivitas transfer file. Tidak semuanya berkaitan dengan data yang dicari.

Telusuri traffic, identifikasi file yang relevan, rekonstruksi file tersebut, lalu cari tahu apa yang sebenarnya tersimpan di dalamnya.

Format : `KTCG{...}`

## Attachment
### Url
```bash
# sync.pcap
```

## Solution

Diberikan sebuah pcap (198 paket) yang sengaja dicampur traffic "normal" (HTTP GET favicon/app.js, ICMP ping, DNS) sebagai noise. Setelah ditelusuri, ada **beberapa sesi transfer file** di dalamnya:

**1. Sesi FTP guest (port 2121)** — login `USER guest` / `PASS guest@example.com`, lalu `RETR Q3_client_summary.zip`. Transfer datanya lewat **mode PORT aktif**: server connect back ke `10.13.37.23:40044` (`PORT 10,13,37,23,156,108`). Stream-nya adalah ZIP berisi `flag.txt`.

**2. Sesi FTP backupsvc (port 21)** — login `USER backupsvc` / `PASS n3tc4t_upl0ad!`, lalu `STOR backup.zip`. Transfer datanya lewat **mode PASV** ke port `51777` (`227 Entering Passive Mode (10,13,37,5,202,65)`). Stream-nya adalah ZIP berisi `layer2.bin`.

Kedua stream direkonstruksi dengan follow TCP raw:

```bash
tshark -r sync.pcap -q -z follow,tcp,raw,10.13.37.23:53360,10.13.37.5:51777 > backup.hex   # STOR backup.zip (PASV)
tshark -r sync.pcap -q -z follow,tcp,raw,10.13.37.5:41044,10.13.37.23:40044  > q3.hex      # RETR Q3_client_summary.zip (PORT)
```

lalu hex-nya di-decode:

```bash
tail -n +7 backup.hex | tr -d '\n\t ' | xxd -r -p > backup.zip
tail -n +7 q3.hex    | tr -d '\n\t ' | xxd -r -p > q3.zip
```

**Decoy:** `q3.zip` bisa dibuka pakai password dari sesi FTP guest (`guest@example.com`) dan isinya:

```
KTCG{n1c3_try_but_th1s_1s_n0t_1t}
```

Ini bukan flag — challenge menyebut "tidak semuanya berkaitan dengan data yang dicari".

File yang relevan adalah `backup.zip` → `layer2.bin`. Password `n3tc4t_upl0ad!` dari sesi FTP **tidak** membuka zip ini. Kuncinya ada di **DNS TXT query** yang mencurigakan ke domain `9f3a1c.keysync.cloudbackup-service.net`:

```
seq=1;chunk=JYZXIQZUORPVEZLM
seq=2;chunk=GR4V6OLGGM======
```

Gabungkan kedua chunk base32 sesuai urutan `seq`, decode:

```python
import base64
base64.b32decode('JYZXIQZUORPVEZLM' + 'GR4V6OLGGM======')
# b'N3tC4t_Rel4y_9f3'
```

Password tersebut membuka `backup.zip` dan mengeluarkan `layer2.bin` (39 byte, data mentah). Isinya XOR single-byte — brute force key 0–255 sampai muncul string `KTCG`, ketemu di key `0x1c`:

```python
d = open('layer2.bin','rb').read()
print(bytes(b ^ 28 for b in d))
# KTCG{d0ubl3_l4y3r_x0r_ftp_3xf1l_g0tch4}
```

## Flag

```
KTCG{d0ubl3_l4y3r_x0r_ftp_3xf1l_g0tch4}
```
