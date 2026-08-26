# Low Tide

## Description

> Author: kkarinzzz

Sebuah foto diambil di suatu lokasi. Temukan tempat pengambilan foto tersebut, lalu cari **Plus Code dari monumen terdekat**.

```text
Format : KTCG{AVCD+7AS}
```

## Attachment

Challenge memberikan sebuah foto pantai:

```text
Low Tide.jpg
```

Dari gambar terlihat beberapa ciri utama:

* Pantai yang cukup landai.
* Kondisi air sedang **surut / low tide**.
* Banyak perahu nelayan berada di dekat garis pantai.
* Di sisi kanan terlihat daratan dan aktivitas pesisir yang cukup ramai.
* Karakter pantainya terlihat seperti kawasan pesisir utara Jawa.

## Solution

Pertama, lakukan observasi terhadap foto yang diberikan.

Bagian yang paling membantu adalah keberadaan banyak **perahu nelayan**, kondisi pantai yang sangat landai ketika surut, dan bentuk garis pantainya.

Setelah melakukan pencarian dan mencocokkan kondisi lingkungan pada foto dengan beberapa lokasi pesisir, lokasi tersebut mengarah ke:

```text
Pantai Gerdu Laut
Karangsari, Tuban, Jawa Timur
```

Pantai Gerdu Laut berada di kawasan pesisir Tuban dan memang digunakan sebagai salah satu area aktivitas serta tempat bersandar perahu nelayan.

Selanjutnya, karena challenge meminta:

```text
Plus Code dari monumen terdekat
```

maka pencarian dilanjutkan dengan melihat monumen yang berada paling dekat dari lokasi pantai tersebut.

Monumen yang ditemukan adalah:

```text
Monumen Adpada Pancasila Tuban
```

Lokasinya berada tidak jauh dari Pantai Gerdu Laut.

Koordinat monumen kurang lebih:

```text
-6.8818, 112.0470
```

Kemudian lokasi tersebut dicek pada Google Maps untuk mendapatkan **Plus Code**.

Plus Code yang diperoleh:

```text
429W+7QF
```

Karena format flag yang diminta adalah:

```text
KTCG{AVCD+7AS}
```

maka Plus Code tersebut langsung dimasukkan ke dalam format flag.

## Flag

```text
KTCG{429W+7QF}
```
