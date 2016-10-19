Most of the findings are summarized in our ACM CCS'16 paper [Systematic Fuzzing and Testing of TLS Libraries](https://www.nds.rub.de/research/publications/systematic-fuzzing-and-testing-tls-libraries/)

## Padding oracle attacks
* OpenSSL padding oracle in AES-NI CBC MAC check: [CVE-2016-2107](https://www.openssl.org/news/secadv/20160503.txt), see also [Curious Padding oracle in OpenSSL](http://web-in-security.blogspot.de/2016/05/curious-padding-oracle-in-openssl-cve.html) or [Yet Another Padding Oracle in OpenSSL CBC Ciphersuites](https://blog.cloudflare.com/yet-another-padding-oracle-in-openssl-cbc-ciphersuites/)
* Botan 1.11.21 [CVE-2015-7824](https://botan.randombit.net/security.html)
* MatrixSSL 3.8.2 padding oracle / access violation, see [Access Violation on Malicious TLS Record](https://github.com/matrixssl/matrixssl/blob/master/CHANGES.md#access-violation-on-malicious-tls-record)

## Bleichenbacher attacks
* MatrixSSL 3.8.2 Bleichenbacher attack, see [Side Channel Vulnerability on RSA Cipher Suites](https://github.com/matrixssl/matrixssl/blob/master/CHANGES.md#side-channel-vulnerability-on-rsa-cipher-suites)

## Out-of-bound reads / writes
* OpenSSL-1.1.0-pre1, stack overflow vulnerability triggered by sending an overlong DH parameter in the DHClientKeyExchange message (fixed by the OpenSSL team in OpenSSL-1.1.0-pre2, after a parallel report)
* Botan 1.11.28, Out-of-bound read (not exploitable) by sending empty TLS records, see [Botan Version 1.11.29](https://botan.randombit.net/news.html#version-1-11-29-2016-03-20)

## Missing Length Checks
* GnuTLS 3.4.9 (not reported, sorry, my fault, but still fixed in the recent versions)
* OpenSSL 1.0.1, see [ClientHello messages with invalid Extension lengths](https://github.com/openssl/openssl/issues/265)