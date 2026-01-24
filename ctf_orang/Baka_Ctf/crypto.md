# Legenda Ambatukam
## desc
Seorang pria bernama Mas Amba kepergok warga sedang mengkokang senjata ilegal miliknya.

Kecurigaan warga muncul karena Mas Amba sering berteriak aneh-aneh:
Ambatukam… AmbatuBLOW… AmbatuFISH… ahhhh!

Tak lama kemudian, terdengar suara ledakan yang keras. Warga sekitar, termasuk Mas Rusdi, segera bergegas mendekati sumber suara.
Saat sampai di lokasi, Mas Rusdi terkejut: tubuh Mas Amba sudah tercerai-berai akibat ledakan.
Terlihat sebuah kertas bertuliskan:

```
0538ae11be4f46c3a8e1b0dfc53a781058c403f95141f1ece1b6d36ddc19a5f6
```

Ketika ditanya oleh warga lain, Mas Rusdi menggambarkan kejadian itu dengan ngeri: terdengar suara “cruootttt”, seperti darah muncrat dari tubuh Mas Amba.

Suara "cruootttt" seolah menjadi kunci ataa kematian Mas Amba.

Sungguh, kisah ini tragis—namun kata-kata Mas Amba sebelum ledakan kini menjadi legenda di desa: Ambatukam… Ambatublow… Ambatufish.

## hint
Coba ingat kembali teriakan mas amba sebelum kejadian ledakan

## solution
dari deskirpsi soal sepertinya ini adalah sebuah cipher blowfish

saya mencoba menggunakan beberapa tools online blowfish decrypter ada yang bisa ada yang tidak bisa
- https://encode-decode.com/blowfish-encrypt-online/ (gagal)
- https://encrypt-online.com/tools/blowfish-decryption#google_vignette (berhasil)
  dengan key "cruootttt"
  ![1769234282263](images/crypto/1769234282263.png)

## flag
BakaCTF{Bl0wFish_C1ph3r}

---

# Pesan Rahasia
## desc
Teman saya mengirimkan pesan rahasia melalui terminal, tapi sepertinya pesan tersebut telah disandikan dua kali agar saya tidak bisa membacanya. Bisakah kamu menemukan pesan aslinya?

QmFrYUNURntXM2xjMG0zXzcwX3RoM19jcnlwdG9fdzBybGQhfQ==

## solution
Pesan tersebut terlihat seperti string yang telah di-encode menggunakan Base64.
```bash
echo "QmFrYUNURntXM2xjMG0zXzcwX3RoM19jcnlwdG9fdzBybGQhfQ==" | base64 -d
```

## flag
BakaCTF{W3lc0m3_70_th3_crypto_w0rld!}

---

# Kelinci Pertama
## desc
Makna lagu JKT48 First Rabbit adalah tentang keberanian menjadi pionir, meninggalkan zona nyaman, dan berjuang keras demi meraih impian, meskipun harus menghadapi rintangan, rasa sakit, atau kegagalan, dengan semangat untuk menjadi "kelinci pertama" yang melompat lebih dulu keluar dari kegelapan atau zona aman untuk mencari tahu apa yang ada di luar. Lagu ini menekankan pentingnya menghadapi tantangan, belajar dari luka, dan tidak menyerah untuk berkembang, serta menghargai hidup dan diri sendiri.

dan yup,JKT48 adalah kunci penyemangat hidup

U2FsdGVkX1/SVkqsWLs8LZZoqvuLNH5V+d0PUOM19i/6Nb3Nrw==

## solution
```bash
cd /tmp
echo "U2FsdGVkX1/SVkqsWLs8LZZoqvuLNH5V+d0PUOM19i/6Nb3Nrw==" > file.txt
openssl enc -aes-256-cbc -d -a -in file.txt
openssl enc -aes-128-cbc -d -a -in file.txt
openssl enc -aes-256-cbc -d -a -pbkdf2 -in file.txt
```
