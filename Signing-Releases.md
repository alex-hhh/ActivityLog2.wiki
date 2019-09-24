## Overview

The installer produced by the Azure build is signed using [GnuPG](https://gnupg.org/) and this document describes how to verify the signature.

## The signing key

The current signing key id is `782A75A205B86B4F`

The fingerprint `DEA9 95FB A02A 2C80 C86A  83C6 782A 75A2 05B8 6B4F`

```
$ gpg --list-sigs 782A75A205B86B4F
pub   rsa2048/782A75A205B86B4F 2019-09-24 [SC] [expires: 2020-09-18]
      Key fingerprint = DEA9 95FB A02A 2C80 C86A  83C6 782A 75A2 05B8 6B4F
uid                 [ultimate] Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
sig 3        782A75A205B86B4F 2019-09-24  Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
sig          66056984B7C6DE3F 2019-09-24  Alex Harsányi <AlexHarsanyi@gmail.com>
sig          92B23370A2BC6807 2019-09-24  Alex Harsányi (ActivityLog2 Signing) <AlexHarsanyi@gmail.com>
```

You can retrieve the key from a keyserver using the command below, or import the key, see the end of this document for the ascii version of the key.

```
gpg --recv-keys 782A75A205B86B4F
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