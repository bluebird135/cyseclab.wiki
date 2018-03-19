# Attacks
The attacks that are checked against are described in this section. The vulerabilities to certain attacks are detected by examining the information of a SSL/TLS handshake or probing the server with specifically designed payloads.

## ROBOT
The Return Of Bleichenbacher's Oracle Threat, or ROBOT for short, is a vulnerability that allows performing RSA decryption and signing operations with the private key of a TLS server. 

In 1998, Daniel Bleichenbacher discovered that the error messages given by SSL servers for errors in the PKCS #1 v1.5 padding allowed an adaptive-chosen ciphertext attack this attack fully breaks the confidentiality of TLS when used with RSA encryption. With some slight modifications the vulnerability can still be used today against many HTTPS hosts in todays internet. For more information visit https://robotattack.org/.

## Heartbleed
Heartbleed is a security bug in the OpenSSL cryptography library. Since it is commonly used for the implementation in Transport Layer Security (TLS), the bug can affect many webservers. It was introduced in the software in 2012 and publicly disclosed and patched in April of 2014 and consists of an buffer over-read in the implementation of the TLS heartbeat extension due to improper input validation. For more information visit http://heartbleed.com/.

## BEAST
The BEAST (Browser Exploit Against SSL/TLS) vulnerability exploits a flaw in TLS 1.0. It uses a weakness in cipher block chaining (CBC) that enables a man-in-the-middle attack to obtain and decrypt authentication tokens.

## CRIME
CRIME (Compression Ratio Info-leak Made Easy) is a vulnerability in compressed HTTPS. It is a security exploit against secret web cookies over connections using the HTTPS and SPDY protocols that also use data compression. When used to recover the content of secret authentication cookies, it allows an attacker to perform session hijacking on an authenticated web session, allowing the launching of further attacks.

## POODLE
The POODLE attack (which stands for Padding Oracle On Downgraded Legacy Encryption) is a man-in-the-middle exploit which takes advantage of Internet and security software clients' fallback to SSL 3.0. If attackers successfully exploit this vulnerability, on average, they only need to make 256 SSL 3.0 requests to reveal one byte of encrypted messages. For more information visit https://www.us-cert.gov/ncas/alerts/TA14-290A.

## DROWN
The DROWN (Decrypting RSA with Obsolete and Weakened eNcryption) attack is a cross-protocol bug that attacks servers supporting modern TLS procotols by using their support for deprecated and insecure protocols like SSLv2. If the protocols share the same public key credentials, as is the normal case, an attacker can attack the SSLv2 connection and decrypt captured handshakes of TLS connections. For more information visit https://drownattack.com/.

## LUCKY13
The Lucky Thirteen attack exploits a vulnerability in the TLS versions 1.1 and 1.2. It's a timing attack that is applicable due to a flaw in the TLS specification. The vulnerability allows a Man-in-the-Middle attacker to recover plaintext from a TLS connection that uses CBC-mode encryption.

## Detecting deprecated or weak ciphers
In order to secure data that is being transferred, TLS/SSL makes use of one or more cipher suites. A cipher suite is a combination of authentication, encryption and message authentication code (MAC) algorithms, all of which are used during the negotiation of security settings for a TLS/SSL connection and the secure transfer of data. For more information visit https://www.acunetix.com/blog/articles/tls-ssl-cipher-hardening/.