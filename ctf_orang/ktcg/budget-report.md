# Budget Report
## Description
> Author: kkarinzzz

Divisi Finance KTCG Corp nemu file budget report yang katanya "pending audit". Sekilas cuma laporan biasa... tapi kok ada yang aneh ya?

**Budget Report** adalah soal misc/forensics seputar file `budget_report.xlsx`. Intinya: *not everything in a workbook is on the visible sheet* — sebuah file Excel punya banyak "lapisan" yang tidak terlihat di aplikasi pembuka (spreadsheet, hidden sheet, defined name, cell comment, metadata dokumen).

## Attachment
### Url
```bash
budget_report.xlsx
```

## Solution

File `.xlsx` sebenarnya cuma ZIP berisi kumpulan XML. Jadi langsung aja bedah isinya:

```bash
mkdir budget && cd budget
unzip ../budget_report.xlsx
```

Struktur yang menarik perhatian:

```
├── docProps/custom.xml          <- custom document properties
├── xl/comments/comment1.xml     <- cell comment
├── xl/workbook.xml              <- sheet list + defined names
└── xl/worksheets/sheet2.xml     <- HIDDEN SHEET ("Backup_DoNotDelete")
```

Di tiap lokasi itu ada satu potongan flag, lengkap dengan label decoy + separator (`;`, `$`, `>`, `:`):

**1. Hidden sheet** — di `xl/workbook.xml` ada sheet kedua dengan `state="hidden"` bernama `Backup_DoNotDelete`. Isinya di `xl/worksheets/sheet2.xml`, cell B2:

```
x9f_1 ; KTCG{sh33t_
```

**2. Defined name** — masih di `xl/workbook.xml`:

```xml
<definedName name="secret_ingredient">"chunk_q3 &gt; th3_m4g1c_"</definedName>
```

**3. Cell comment** — di `xl/comments/comment1.xml`, komentar pada cell A2 dari author "Finance Bot":

```
Audit note: figures pending sign-off.
ref-22 $ wh3r3_
```

**4. Custom property** — di `docProps/custom.xml`, properti `ReviewCode`:

```
tokenZ : l1v3s}
```

Label di kiri separator (`x9f_1`, `chunk_q3`, `ref-22`, `tokenZ`) hanyalah decoy. Potongan asli flag-nya:

```
KTCG{sh33t_    th3_m4g1c_    wh3r3_    l1v3s}
```

Disusun jadi kalimat yang masuk akal — *"sheet where the magic lives"*:

```
KTCG{sh33t_ + wh3r3_ + th3_m4g1c_ + l1v3s}
```

## Flag

```
KTCG{sh33t_wh3r3_th3_m4g1c_l1v3s}
```
