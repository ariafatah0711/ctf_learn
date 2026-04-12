# Welcome
UkVETElNSVR7dzNsYzBtM190MF9yM2RsMW0xdH0=

## flag
REDLIMIT{w3lc0m3_t0_r3dl1m1t}

# BabyLinux1
Only Learning Basic Linux

nc 51.79.201.156 9000

## solution
```bash
nc 51.79.201.156 9000
```

## flag

---

# BabyLinux2
Only Learning Basic Linux

BLACKLIST = ["ls"]

nc 51.79.201.156 9001

## solution
```bash

```

## flag

---

# BabyLinux3
Only Learning Basic Linux

BLACKLIST = ["ls", "cat"]

nc 51.79.201.156 9002

## solution
```bash

```

## flag

---

# BabyLinux4
Only Learning Basic Linux

BLACKLIST = ["ls", "cat", "head", "less", "more"]

nc 51.79.201.156 9003

## solution
- https://itsfoss.gitlab.io/post/different-ways-to-list-directory-contents-without-using-ls-command-in-linux/
- https://jarv.org/posts/cat-without-cat/
- https://hacktricks.wiki/en/linux-hardening/bypass-bash-restrictions/index.html#bypass-forbidden-spaces

```bash
nc 51.79.201.156 9003

echo *
# app.py flag.txt

tac flag.txt | tac
# REDLIMIT{8e033a48800dad438b79760b94682551bbcaeaed4fae25e4710fb295efb54bf2}
```

## flag
REDLIMIT{8e033a48800dad438b79760b94682551bbcaeaed4fae25e4710fb295efb54bf2}
