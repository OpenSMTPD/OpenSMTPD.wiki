A document to remind myself how to sign releases as it doesn't happen enough for this info to stick:

```
Signing with ~/SIGNIFY/ directory containing the keypair:

% sha256 opensmtpd-7.3.0p0.tar.gz > opensmtpd-7.3.0p0.sum
$ signify -S -e -s ~/SIGNIFY/opensmtpd.sec -m opensmtpd-7.3.0p0.sum -x opensmtpd-7.3.0p0.sum.sig

Verifying:

% signify -C -e -p ~/SIGNIFY/opensmtpd.pub -x opensmtpd-7.3.0p0.sum.sig
Signaature Verified
opensmtpd-7.3.0p0.tar.gz: OK
```
