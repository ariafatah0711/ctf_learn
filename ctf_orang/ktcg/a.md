----------------------------------
sudo apt install guestmount
sudo apt install guestfs-tools

# Bikin mount point
mkdir /tmp/vhd_mount

guestmount -a /tmp/chall.vhd -m /dev/sda1 --ro /tmp/vhd_mount
ls -la /tmp/vhd_mount

cd /tmp/vhd_mount/$RECYCLE.BIN
python3 -c "
import zipfile,re
z=zipfile.ZipFile('\$RGJV9RC.docx')
x=z.read('word/document.xml').decode()
print(re.sub(r'<[^>]+>','',x))"

CONFIDENTIALInternal IT Division DocumentDocument ID : IT-SEC-2026-014Author      : AdminCreated     : 2026-07-10Classification : Internal Use OnlyProject Summary---------------This document contains notes regarding the internal server migrationscheduled for Q3 2026. Access is restricted to authorized personnel.Completed Tasks---------------- Verified backup integrity.- Migrated development environment.- Updated network documentation.- Reviewed user access permissions.Pending Tasks-------------- Final approval from IT Manager.- Verify disaster recovery procedure.- Archive previous configuration files.Notes-----The previous version of this document has been removed from theDocuments folder after being copied to the backup location.For Digital Forensics Training OnlyKTCG{ReCyClE_B1n_R3c0vErY_SuCc3sS}

----------------------------------
wget 'https://raw.githubusercontent.com/KTCG-Community/Challenges-KTCG-CTF/main/Challenges%20KTCG%20CTF/Forensics/Paper%20Trail.zip' -O 'Paper Trail'

file Paper\ Trail
Paper Trail: Zip archive data, made by v2.0 UNIX, extract using at least v2.0, last modified Jul 20 2026 09:56:48, uncompressed size 22967, method=deflate

mv Paper\ Trail Paper.zip
unzip Paper.zip
Archive:  Paper.zip
  inflating: PROPOSAL PENGAJUAN DANA KONSUMSI.docm
  inflating: Docs123.7z

olevba "PROPOSAL PENGAJUAN DANA KONSUMSI.docm"
olevba --deobf "PROPOSAL PENGAJUAN DANA KONSUMSI.docm"

+----------+--------------------+---------------------------------------------+
|Type      |Keyword             |Description                                  |
+----------+--------------------+---------------------------------------------+
|AutoExec  |AutoOpen            |Runs when the Word document is opened        |
|Suspicious|ChrW                |May attempt to obfuscate specific strings    |
|          |                    |(use option --deobf to deobfuscate)          |
|Suspicious|VBA obfuscated      |VBA string expressions were detected, may be |
|          |Strings             |used to obfuscate strings (option --decode to|
|          |                    |see all)                                     |
|VBA string|aHR0cHM6Ly9naXRodWIu|ChrW(97) & ChrW(72) & ChrW(82) & ChrW(48) &  |
|          |                    |ChrW(99) & ChrW(72) & ChrW(77) & ChrW(54) &  |
|          |                    |ChrW(76) & ChrW(121) & ChrW(57) & ChrW(110) &|
|          |                    |ChrW(97) & ChrW(88) & ChrW(82) & ChrW(111) & |
|          |                    |ChrW(100) & ChrW(87) & ChrW(73) & ChrW(117)  |
|VBA string|Y29tL2FrdW1pbGlrbXUx|ChrW(89) & ChrW(50) & ChrW(57) & ChrW(116) & |
|          |                    |ChrW(76) & ChrW(50) & ChrW(70) & ChrW(114) & |
|          |                    |ChrW(100) & ChrW(87) & ChrW(49) & ChrW(112) &|
|          |                    |ChrW(98) & ChrW(71) & ChrW(108) & ChrW(114) &|
|          |                    |ChrW(98) & ChrW(88) & ChrW(85) & ChrW(120)   |
|VBA string|OS9Jc2lueWEtbXktZG9r|ChrW(79) & ChrW(83) & ChrW(57) & ChrW(74) &  |
|          |                    |ChrW(99) & ChrW(50) & ChrW(108) & ChrW(117) &|
|          |                    |ChrW(101) & ChrW(87) & ChrW(69) & ChrW(116) &|
|          |                    |ChrW(98) & ChrW(88) & ChrW(107) & ChrW(116) &|
|          |                    |ChrW(90) & ChrW(71) & ChrW(57) & ChrW(114)   |
|VBA string|dW1lbg==            |ChrW(100) & ChrW(87) & ChrW(49) & ChrW(108) &|
|          |                    |ChrW(98) & ChrW(103) & ChrW(61) & ChrW(61)   |
+----------+--------------------+---------------------------------------------+

aHR0cHM6Ly9naXRodWIuY29tL2FrdW1pbGlrbXUxOS9Jc2lueWEtbXktZG9rdW1lbg==
https://github.com/akumilikmu19/Isinya-my-dokumen

https://github.com/akumilikmu19/Isinya-my-dokumen/blob/main/Documents/Dari%20CIIO/Dok%20Rahasia%20bgt/SW5paXNpbnlhbXlzYW5kaQ%3D%3D.txt
Iniisinyamysandi

KTCG{W4HHH_M4k4s1h_Y4hhhh_m44p_ng3r3p0t1n_1ni_y4_H4D14hh_ny44}
Alur lengkapnya bre:
1. KTCG{Katanya1niF4kegess} = decoy (katanya fake ges 😂)
2. File sandi tadi ada gambar PNG base64 ter-embed → gambar kucing bawa sandal, ada tulisan sandi : 4Fv9!Lp2_Qx8#ZkR → itu password Docs123.7z
3. Extract 7z → dapet Anu.docx + Notulen_Rapat_Internal.docx
4. Di Anu.docx ada teks: "NYA INI TAPI GAK KELIATAN Y, CB KM UBAH DULU KE ITEM: KTCG{...}" → flag-nya ditulis warna putih di background putih (invisible text), makanya di XML tetep kebaca

7z x Docs123.7z
