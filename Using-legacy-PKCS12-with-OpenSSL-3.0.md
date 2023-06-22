[OpenSSL 3.0](https://www.openssl.org/docs/man3.0/man7/OSSL_PROVIDER-legacy.html)

The OpenSSL legacy provider supplies OpenSSL implementations of algorithms that have been deemed legacy. Such algorithms have commonly fallen out of use, have been deemed insecure by the cryptography community, or something similar.

### Convert
```
openssl pkcs12 -in signout.p12 -out signout.pem -legacy
openssl pkcs12 -export -in signout.pem -inkey signout.pem -out signout-new.p12
```
### Verify
```
openssl pkcs12 -in signout-new.p12 -info 
openssl pkcs12 -in signout.p12 -info -legacy
```