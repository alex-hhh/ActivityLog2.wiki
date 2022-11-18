## Overview

The installer produced by the Azure build is signed using [GnuPG](https://gnupg.org/) and this document describes how to verify the signature.

## The signing key

```
pub   rsa3072/9A0D6618D636FBC4 2022-11-18 [SC] [expires: 2023-05-17]
      Key fingerprint = 0F3C 7393 3D56 6DB0 EBD4  9CC0 9A0D 6618 D636 FBC4
uid                 [ultimate] Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
```

You can retrieve the key from a key server using the command below, or import the key, see the end of this document for the ascii version of the key.

```
gpg --recv-keys 9A0D6618D636FBC4
```

## Verifying Signatures

The installer is accompanied by a signature file with the same name as the installer, except that it has a `.sig` extension. You can use the `gpg --verify` command to verify the signature.

```
$ gpg --verify ActivityLog2Setup-1.8.99.172.sig ActivityLog2Setup-1.8.99.172.exe
gpg: Signature made 24 Sep 2019 20:28:02 WAST
gpg:                using RSA key 782A75A205B86B4F
gpg: Good signature from "Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>" [ultimate]
Primary key fingerprint: DEA9 95FB A02A 2C80 C86A  83C6 782A 75A2 05B8 6B4F
```

## Current Signing Key

This is the public key used to sign the releases.  You can save it to a file named `al2_signing_key.asc` than import it using:

```
gpg --import al2_signing_key.asc
```

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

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
HM2ABxuzs+UH90S3p4E2LuGD9w==
=ZPb3
-----END PGP PUBLIC KEY BLOCK-----
```


## Previous Signing Keys

```
pub   rsa3072/1D678ABECB4DD970 2022-05-28 [SC] [expires: 2022-11-24]
      Key fingerprint = A878 BE71 0236 F9B7 510B  A5F1 1D67 8ABE CB4D D970
uid                 [ultimate] Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
```

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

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
DVMkeeeqA/7IvEn+I/Mutez9ow==
=0ZtL
-----END PGP PUBLIC KEY BLOCK-----
```

```
pub   rsa3072/2A3F793BC206E54B 2021-12-20 [SC] [expires: 2022-06-18]
      Key fingerprint = 2DF4 3C71 A765 556E 663F  75C4 2A3F 793B C206 E54B
uid                 [ultimate] Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
sig 3        2A3F793BC206E54B 2021-12-20  Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
sig          66056984B7C6DE3F 2021-12-20  Alex Harsányi <AlexHarsanyi@gmail.com>
sig          70F685BB7C4F9DB1 2021-12-20  Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
```


```
-----BEGIN PGP PUBLIC KEY BLOCK-----

mQGNBGHACgsBDADTkD7pI5EeRHBYwO09WkyHEjMwQmQBcxT2ytT6B05l3MlbRZ5T
zHQLGPN9ikltnSWeHtNG4RWMRGDqkg+R6QGkB8OttNufK9DCYHkF+ivLGdRQGoBt
2pnWNGzCPXJ036McHFPdz/Btbw8OtWYVvxFBXjhXBjrV1Jyvyt5waa8g+Bku8jBT
Uz7ER523pqywjlxW51rx0mXVMm84ioXN9fKsy8OmRkaOkA9wQeRXUUajM1KuDp04
2NA4jfS7/X9aSThzHX3L2LfoXh+j+Nm98J/QGv/gKQw/709Wy39Dx40Mcj6nQXRx
k3VAXHd1ydVsHm+8eFHxjRWP0bWSty0uBwB2fiXPWldHyHDCUPhn0gh0ppiC8HYB
GrgFe5Aw0BNR/+nxQlGnSJjhS9FAhM+t7Ctup2LDY4RJbI4hZ+uUy5Uz+UcRz701
NUo3mZue3AIrrItSMFv4aicwmVwak6tZ0bZ0HjQhxCg0h/Z0gJF2yRo8JYuHEO7M
HOowW6AudiFdm2cAEQEAAbQ+QWxleCBIYXJzw6FueWkgKEFjdGl2aXR5TG9nMiBT
aWduaW5nKSA8QWxleEhhcnNhbnlpQGdtYWlsLmNvbT6JAdQEEwEIAD4WIQQt9Dxx
p2VVbmY/dcQqP3k7wgblSwUCYcAKCwIbAwUJAO1OAAULCQgHAgYVCgkICwIEFgID
AQIeAQIXgAAKCRAqP3k7wgblSybGC/0f4fowUidRaEeIz3eMN02qNs0iE2B3nRxs
0WLeXlUO2+mRBlUMCMEqJ7TshkIfNAtyvRHeC02gSgEFsYEngSEvOFL4LKFDh+uJ
BdXmuvdSsqR5VCVo3gWp3TgaK5h5b/I6s+ab3aIuIhuQeJLnf3eYE5OL/Beza/Dd
EDpFZIeKzdPf0dn7rmEyoMVUIvikIVkg10MYL1n7FIHS1sLhoPiQfeGLRxOp82Uq
1nsro0uC0aUWIeT1sTsW+UEg6R7gjUlzRX4dhLV/VJQwTIkujPRPtevJ9yh4WTXK
bVNW3V4M5qsnx/7LxmUfNbgLVw7fyI2hkgdVdf+ULvJXc26TSuD4mtApDsDdmRDT
xocr2YG4UXAGaMONXRK+S+zSGehYRvxjMeljFRUKTJLqMpBsaRSWoWjpIt1m9zaR
nI4un5vQXgyLGM/jOmgE1EaGPXqSId76IUAOvederE7vykHSAY92VSd8H1T/RpLh
6ADZjbbF6TSRphtsobvx90LgPiR0YkGJAjMEEAEIAB0WIQRk2tXY0HZzG3TuiTFm
BWmEt8bePwUCYcAKaAAKCRBmBWmEt8beP5QWEACPKkTUxFb65gI36timORyOfRko
kf/cIUN4Kj5AIRFHzs5sMBSourGFZFIliX+cZ0yb/+TcM8B/iLoEaKwhyaYMrp88
nPE/8G1EbGo/vqeA0IBdD3Sai24fcLTyJNcMt8SPTAeJaSGeLvgtGsHq+64I3smG
4S922P5WOknGAEOMR7h8DdFtEXlRbayBRHfUWwgalyszZXYJRQdGYy1wK+zg7Wjo
MrE4yLG/99SaumkmDIdrhNsWcBDN17SureRscD6JPtFGo3gO0cPca2lobBgn48/E
amjjHUHRysBbhXaFB4/q8t9/e9JWtkK/EiT7O+Fez9lWDFyz23ibDFKjIFeBAZ7x
xdAEMULb+OaFCF3MuVSwqQVt1q3sqhONOOlfkono8trhkp2nAjh/juNcc6KrpIQr
JB/LzMkKzqiPbYn0+Nsk6tD1Sp9x5YyLgBYAobWqqThC5VE8YY8+rGyBTUfFaOX0
Mxy2oGFkk4sPxuhGdO743Yx+xZTpenhFIpSD+VYyBSe0ZFtM/frrmwDqFL5/E9ES
Nos3k0FI3ZwSNlZ6HcNMDSwe+Dmgb0Cfe6akUQbCvFMlkKm5kvZSKhIotvyGh795
G74fL3l93bnoi2/gdDSr5qPYvxc7sLprS9fOzXgrqIyPB0bEMIBkR/Uz+vZcVEPi
hCEOGhwknuOKvikjK4kBMwQQAQgAHRYhBMbFgz5Ce45MNWagDnD2hbt8T52xBQJh
wAqdAAoJEHD2hbt8T52xAWUH/ice4e1eBx3I3oB3N3//GMKLQnO5rNyjGpqYHFM5
B36LER4MfdAyv/9WmJy9MRVdP/hS9hVGW+WEZSIpDOZGwYOatkOPQjA7ki7fE9F8
psI+SN0tnheeXMmbyX4tYhhcEeBVWU467c4CF1pojxDfrfCH7x38DhRE+iodZM4Q
wnFHr60dNGE2tdykhXkxO88V4l5Z83Oe9MhbS0TMoCnETGqcRO1udXGMNttheWr/
R7tNMobH+fgFgHjM9lvgMamTlDhpf7tnU3iUImxlx9ULNNXTSkZ0TlXI5Ary7iue
lusqFXI2YNsjj1t1Oj0oo16kex8i0l8MFq2+3BkOj7PhuXg=
=1m/U
-----END PGP PUBLIC KEY BLOCK-----
```


```
pub   rsa2048/70F685BB7C4F9DB1 2021-06-30 [SC] [expires: 2021-12-27]
      Key fingerprint = C6C5 833E 427B 8E4C 3566  A00E 70F6 85BB 7C4F 9DB1
uid                 [ultimate] Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
sig 3        70F685BB7C4F9DB1 2021-06-30  Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
sig          66056984B7C6DE3F 2021-06-30  Alex Harsányi <AlexHarsanyi@gmail.com>
sig          868A3A8B11EB7311 2021-06-30  Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
```

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

mQENBGDdAacBCADIEMmoJKex1RRVZjZgzi5wMnpnD9olSmju8h3V2J3P4xQqksC2
9p/UXOWbjDHaAYHzHzTa5Jk9wxiZHeg/F1kLI7xLXXsxH6qGF3IoG5fQBp0UbV3A
MTmaziIRH8rfHqHR37hBrWPuSiazqzct9GWbTnLNScgywILaFcovl+VXbGK6o4cf
wW2qivyy2BKdv2n0RCHGZxUvCTTNJqlc/UJ/SvHXGiEHGN0PxZeIJtQxfcg8Levx
p21SWmo0pfXnab5X0opsedxHVK03BjTsAgB/y36khcA449mwtOpsjL7qaKHcmCBK
zL4x9TkmslDsNMp4eWKg0YJWU4R6im8Dn+xhABEBAAG0PkFsZXggSGFyc8Ohbnlp
IChBY3Rpdml0eUxvZzIgU2lnbmluZykgPEFsZXhIYXJzYW55aUBnbWFpbC5jb20+
iQFUBBMBCAA+FiEExsWDPkJ7jkw1ZqAOcPaFu3xPnbEFAmDdAacCGwMFCQDtTgAF
CwkIBwIGFQoJCAsCBBYCAwECHgECF4AACgkQcPaFu3xPnbH86Qf+MqkBJjZG9emx
VNv0rE6cA+7dydXVUpBwtqpvEQEy1U08HX+VGOkpacUNGQVeH3+obavk2Inh2sSK
ka0SbZxReb5CBjd3tE0lWRKYnjd4UP3UQ4n8D4ufrFwguZpjN1qyk8Gq2DYwcrUO
MJFbBfK4jnvaxRna0Goe+4587caIFLc+J3LZ3Fzh0b0LU1En+6hC32ArQDJeWh3i
HOU/ztflPESdbZaQW2y6x+9JkeSxaPQ71i4nOC+zesGk9Fxg0j18qUCKe5lcNFkf
5SyzIucroIoKjbp2orxcmAcu4c01C69RMYQ9+7tO/rXN3Csp/oYOdpyZ3yI84y6x
r9kjKF2aK4kCMwQQAQgAHRYhBGTa1djQdnMbdO6JMWYFaYS3xt4/BQJg3QHJAAoJ
EGYFaYS3xt4/wb4P/2FvIeW7/oUHu2L+8OOcmobU6X6zGLKWyrgfsjcFqlKNH+LW
CctXOjsFJmnF99Nt/xbHgyZ2hprYio8NwbAgT7SRiqIciX/d6WfwGFSP93AF2yuK
iLKl5wZhov/nGWhy3Q1fJeBqcrkaKNFEFJvfG/RkUeeMEetd/B3CBCjRdL+I28+K
fvjRK0QtHGOW3qfsy7CImu0Ah4YUI91OEYeaGsuZDsjSw6npzOnQT60cukDlUd1k
zzSj2w6CKQTMdLOm3hKg8iPhQrI+TSPw3MnjexVPBi+q8fbjMcoXa4pJ46XhtcJL
9d1hyUVLKICuWZYq9kMzpnqufPFBImtKI44iIQuVsdc4bQIxb9zyEiF0WvIYnD+L
McDZGnHJ1k7j3XJ6uKZNW+niubcwkV1Vb3qkVrd9WjkmBa7ZUhjyZMp61f9nrnr1
FpO8LaCsKjnDcUT5hGGhRDFu6AFFUpxgowwqsao7Y35wvJDsco6LEEC3upSVEeob
NyjcCVHtJFvZFl0p1C65ri7mwK8xZzjyE7UuHNQE0jazoUrJ8XtrXpxZHiDavxAU
UKIqZxk9Y5CFsThekGw5pyPMxROJ/TgGlCcCSH86drPndwlz4p90xUIj/3Tburcr
6UN6i1QoYUBN6gEEuYmO3/nowcTtHKBgDOZuUKl8J7F1zXXJG69NcHV+i6VGiQEz
BBABCAAdFiEEd5M5ieheUFfbEITnhoo6ixHrcxEFAmDdAe4ACgkQhoo6ixHrcxGX
3Qf/aT5QXUSDwK0jRUnZnCC5WRMv8Z/yMpUj4DT8kflzJkDhCY9UlGWRr04erc1f
011ZV9+/GEUpLVRFKRlgIHljHwlSVsnSTwWqbqu1fjli5d4s+YDqztdNwBFIFpG6
32mlGog3j72GNSJkcgnoq4dFwBlcMx/Z6GcmYtj5qaQjYIOiyoF6xcJUhB9qdVa7
J2iNJLeLoxPY0kmTabhTfQpp2rhzXo9Bv73PPEW7Da4zhvnFvowN+HZ+rZW5HkxZ
C+EYAdRvGTV4slHNQQar0H+GXF2hNZT9eD1q7vCEJrHdENA7PMGkVpHlReLhZyne
o9WVKJ9aZIuKhJ0R4Dg9yuXftQ==
=wPUQ
-----END PGP PUBLIC KEY BLOCK-----
```



```
pub   rsa2048/868A3A8B11EB7311 2020-07-31 [SC] [expires: 2021-07-26]
      Key fingerprint = 7793 3989 E85E 5057 DB10  84E7 868A 3A8B 11EB 7311
uid                 [ultimate] Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
sig 3        868A3A8B11EB7311 2020-07-31  Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
sig          66056984B7C6DE3F 2020-07-31  Alex Harsányi <AlexHarsanyi@gmail.com>
sig          782A75A205B86B4F 2020-07-31  Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
```

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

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
KcrkELsDQcH+W5pkPDB1I8JaMQ==
=4Ge4
-----END PGP PUBLIC KEY BLOCK-----
```


```
pub   rsa2048/782A75A205B86B4F 2019-09-24 [SC] [expires: 2020-09-18]
      Key fingerprint = DEA9 95FB A02A 2C80 C86A  83C6 782A 75A2 05B8 6B4F
uid                 [ultimate] Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
sig 3        782A75A205B86B4F 2019-09-24  Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
sig          66056984B7C6DE3F 2019-09-24  Alex Harsányi <AlexHarsanyi@gmail.com>
sig          92B23370A2BC6807 2019-09-24  Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
```

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

mQENBF2J7TABCAC81xkyEgHdSUNmg23kI70/4IxWvuvnDe+w6575NFfnJxR/O8PZ
1a4EfV5SIWpBeF520grdePAQ6LGYlk8dIoCmjPcl7mt1gIA1xexOCPI9uC3/RCIy
ywqbIEVoKsByyXzusnr68/mWGS4aRxryyipY+qz2BupAWI+I86kfuveJw3SIw8NE
eE1V4LEAOg7g+ad/B599wshfB45hNitVCD95GiL2+/NM8ru2biNUxX1qG04imVCF
Gsr68/JeleP+CN78CaM3rJvVopW+2RoWm0mpl1+bf9QwsHKn+LnzWpgCc30L6JTC
bcYCoKtxeCu9z38VRj1wXTu9ki/IhoXedNfZABEBAAG0PkFsZXggSGFyc8Ohbnlp
IChBY3Rpdml0eUxvZzIgU2lnbmluZykgPEFsZXhIYXJzYW55aUBnbWFpbC5jb20+
iQFUBBMBCAA+FiEE3qmV+6AqLIDIaoPGeCp1ogW4a08FAl2J7TACGwMFCQHanAAF
CwkIBwIGFQoJCAsCBBYCAwECHgECF4AACgkQeCp1ogW4a0/YNgf8D4lOOXW8bG9x
UKTJO4R5SHtHCeEME/akMARbF+YBSBF5lC03F7W/LgOwsdpRyRyu7sBlL33qF9dC
GlazaYf0CGRSlzxLjImI5iq+H6muGBo9vZ/F/de4bgDT0Imp4YAbD/5Ayq0fm/Aw
eS6LlQoh5eOf7bSf3lbpwfAjEQixbU3WapSoo9JBTCIjorgHmNQiX0oh5ngUnJ2s
HvTEGVfOsICRjM+UZZK9/iPUSrOFqgHycm/fsHWUKTzD7O3+yeG/5dbuIwJdQs83
CeGbG9mu41Z9WmnaCa0keat3B3uS4SwxwPjtNFqR1XycpM50sM7xIdxs87NBTd3K
jvTbB2Z47YkCMwQQAQgAHRYhBGTa1djQdnMbdO6JMWYFaYS3xt4/BQJdie5dAAoJ
EGYFaYS3xt4/09oP/08DFOTzXHmxc9OnCIEH75enkUgSsT13DHqD5jOJQLqA1E6m
xkK4RpbnFL2OajIaNoWyw979lMg2naO+q1//9ql7Qg0etl6vN3EgcFJWuIgz86EQ
EhD2ueJnuGsOIUTLOIqPw/NcK1OUPZUr7c9LPbQc+AmaeL9zB1cuVFPHy2nZxgWj
n0Bb4BZEw1yWgm/HcRh4Cotp60/Csi/iwlPAYtPrbUcB0MLVkEmFGNSTdYn0syBS
OJMCp1gu8Kg+Jl5bOciIsaij6hJSatn+QMTtzk/Ya/3zDPYTXFJK3lEMfwP2anYJ
1NDJ8ngGan5ZtcI6T8BDfcxtt9q1Vr21Pg9CsGrHuhxR1hZJmBqhFh7XDcQcfYyY
EVn95yPu2HKwUJ8k32BtwJSfrMFRkD0rtJzWu3eepxZTn9d8LiGl02b9yLgeOY7U
yd9QjaISsj4ROqpXmuO1O9ybxrOyDbnHRK8uFOUbR4DKz+W/dCoz5le/rVsdKi38
VTguYgknu9JZZaIgByj7nWm/sRlFu4na7QCMlwomuOxPTseyhVYFKeVh6t7t6RGm
P4l1WKhnCTtZBXvrCdni7YecO/sgi9Hptm8X3YiD6oiUrL/JtlqvNM/UQ8UVBrNZ
nNMRnhYa3MfnXHJmu/ZdDOSbLjDKywcIeCBQ+yQj+OkP/dvghoq73AjUAsWQiQEz
BBABCAAdFiEELg/u9gwOHJTbSe04krIzcKK8aAcFAl2J8L8ACgkQkrIzcKK8aAc9
bQgAxpyU6xlhamHkGgTcJmXgjKtwIDpYkOo1H8qRdwiyifx5zqyB7i+IumSG0rbA
je/fkEj2OEBm7swRigeGZrw3o9ZvfLWB886y764dHyMenhWg5WRNwx6vzHhMNb9X
Dv+fR4O6CDR7gi1AVXsvHxfPcq4ssj4ZW7gW1Qa/G0a7T38T7idTkdM4EnO1dt9a
EiMvuGTnmGgahEsEDL6aJM5RnMxdzr5AngSVrgUWGqKFe+hAH7nqvtP4t+UJF9p0
uqDYZUIuSeTyGs/KN63sq3GS/liB1CIN5FI3pUil4cpwTqF/RtiiHTqVxxLqgkCi
c4bH0yyfrfRdEIYzvP0mXZhQGg==
=kR+6
-----END PGP PUBLIC KEY BLOCK-----
```