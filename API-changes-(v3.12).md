# Transition to 3.12 API&ABI
libdigidocpp 3.12 contains changes that break existing code. _soname_ has increased from 0 to 1.
Here is list for integrators to adopt new changes. Doxygen documentation is available at https://open-eid.github.io/libdigidocpp/v3.12/

* Removed deprecated function
  ```c++
  void digidoc::initializeEx(const string &appInfo = "libdigidocpp", initCallBack callBack = nullptr);
  ```
  and was merged with: 
  ```c++
  void digidoc::initialize(const string &appInfo = "libdigidocpp", initCallBack callBack = nullptr);
  ```

* Merged `Conf(V2|V3|V4)` and `XmlConf(V2|V3|V4)` versioned classes
* Removed deprecated with typo enum `Exception::RefereneceDigestWeak`
* Removed unused `enum Signature::Validate` and parameter from `Signature::validate()`
* Made it clearer for the integrator to use correct signature creation time value:
  ```c++
  + std::string Signature::trustedSigningTime() const;
  ```

* Renamed symbols to make more understandable 
  ```c++
  - void Container::addRawSignature(std::istream &sigdata);
  + void Container::addAdESSignature(std::istream &sigdata);

  - std::string Signature::signingTime() const;
  + std::string Signature::claimedSigningTime() const;

  - std::vector<unsigned char> Signature::nonce() const;
  + std::vector<unsigned char> Signature::OCSPNonce() const;

  - std::string Signature::producedAt() const;
  + std::string Signature::OCSPProducedAt() const;

  - X509Cert Signature::TSCertificate() const;
  + X509Cert Signature::TimeStampCertificate() const;

  - std::string Signature::TSTime() const;
  + std::string Signature::TimeStampTime() const;

  - X509Cert Signature::TSACertificate() const;
  + X509Cert Signature::ArchiveTimeStampCertificate() const;

  - std::string Signature::TSATime() const;
  + std::string Signature::ArchiveTimeStampTime() const;

  - void Signer::sign(const std::string &method, const std::vector<unsigned char> &digest, std::vector<unsigned char> &signature); 
  + std::vector<unsigned char> Signer::sign(const std::string &method, const std::vector<unsigned char> &digest) const;
  ```

* Added additional `Signer` class implementations (currently was available only `PKCS11Signer`):
  ```c++
  + PKCS12Signer::PKCS12Signer(const std::string &path, const std::string &pass);
  + WinSigner::WinSigner(const std::string &pin = "", bool selectFirst = false);
  ```

* Added support for signing in web browser (two-step signing), for example:

  - In Container class, prepare signature XML structure:
  ```c++
  + virtual Signature* Container::prepareSignature(Signer *signer);
  ```
  - In Signature class, get the hash to be signed in browser:
  ```c++
  + std::vector<unsigned char> Signature::dataToSign() const;
  ```
  - Sign the hash in browser
  - Add RSA signature value to the signature XML structure:
  ```c++
  + void Signature::setSignatureValue(const std::vector<unsigned char> &signatureValue);
  ```
  * Add revocation info to `Signature` object:
  ```c++
  + void Signature::extendSignatureProfile(const std::string &profile);
  ```

* Container class made abstract - possibility to extend additional implementations.
  Currently internally implemented `BDoc`, `DDoc`, `RDoc` (service). For example:
  ```c++
  // Register implementation
  + template<class T>
  + static void Container::addContainerImplementation();

  // Backend Open/Create selects implementation by filename (Last BDoc)
  + static Container* Container::create(const std::string &path);
  + static Container* Container::open(const std::string &path);

  // Custom container implements static methods.
  // Looks path parameter and if file is not handled return nullptr
  + static Container* Custom::createInternal(const std::string &path);
  + static Container* Custom::openInternal(const std::string &path);
  ```

* Signature profile selection moved to `Signer` class - cleaner API, remove duplicate symbols