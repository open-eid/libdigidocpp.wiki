Libdigidocpp is the C++ library offering creating, signing and verification of digitally signed documents, according to XAdES and ASiC standards.

The ID software is automatically configured to use RIA server access certificate and Time-Stamping Service, which is for personal purposes only.
For any commercial use, you should enter into a contract with a service provider SK ID Solutions AS.

# Features

* Creating ASiC-E and BDOC containers
* Validating ASiC-E, BDOC, ASIC-S and DDOC containers

# How to use it

* Take a look at the [examples](http://open-eid.github.io/libdigidocpp/manual.html#usage)
* See the full libdigidocpp API [description](http://open-eid.github.io/libdigidocpp/)
* Download the latest [release](https://github.com/open-eid/libdigidocpp/releases)
* See the library [development guide](https://github.com/open-eid/libdigidocpp/wiki/DeveloperTips). Your contribution and pull requests are more than welcome

# Requirements

* Build requiremenets as descripbed in [README.md](https://github.com/open-eid/libdigidocpp/blob/master/README.md)
* Internet access to external verification services
* EU TSL (European Commission's Trusted Status List) - https://ec.europa.eu/information_society/policy/esignature/trusted-list/tl-mp.xml
* All the EU member states' TL servers referred in the EU TSL. Note that this list may change. (e.g. https://sr.riik.ee/tsl/estonian-tsl.xml, https://sede.minetur.gob.es/Prestadores/TSL/TSL.xml, https://www.viestintavirasto.fi/attachments/TSL-Ficora.xml etc.)
* OCSP (Online Certificate Status Protocol) - for signing (http://ocsp.sk.ee)
* TSA (Time Stamping Authority) - for signing (http://tsa.sk.ee etc.)