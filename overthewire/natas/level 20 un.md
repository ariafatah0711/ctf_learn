# soal
Username: natas20
URL:      http://natas20.natas.labs.overthewire.org

# solve
- login with cred http://natas20:p5mCvP7GS2K6Bmt3gqhM2Fc1A5T8MVyw@natas20.natas.labs.overthewire.org
- karena di soal kali ini terdapat swebuah web ganti nama dan kalo di lihat di source code terdapat sebuah pengecekan cookie yang dimana myses_SID
- karena di source juga terdapat parameter debug kita bisa coba buka http://natas20.natas.labs.overthewire.org/index.php?debug
-

- kita coba curl
  ```bash
  curl -i -b "PHPSESSID=SID_DEFAULT" http://natas20:p5mCvP7GS2K6Bmt3gqhM2Fc1A5T8MVyw@natas20.natas.labs.overthewire.org
  ```
  outputnya ttp tidak berhasil
- kita coba kirim dengan data
  ```bash
  curl -i -b "PHPSESSID=SID_DEFAULT" http://natas20:p5mCvP7GS2K6Bmt3gqhM2Fc1A5T8MVyw@natas20.natas.labs.overthewire.org \
  -d "name=Aria"
  ```

# flag
