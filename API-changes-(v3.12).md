
In the following list, overview of changes in the API of Libdigidocpp library's version 3.12 is provided:

* Container class made abstract - possibility to extend additional implementations BDoc, DDoc, RDoc (service). For example:

  ```c++
  // Register implementation
    static void addContainerImplementation();

  // Backend Open/Create selects implementation by filename (Last BDoc)
    static Container* create(const std::string &path);
    static Container* open(const std::string &path);
  ```

* Signature profile selection moved to Signer class - cleaner API, remove duplicate symbols

* Merged Conf/XmlConf versioned classes - cleaner code

* Removed deprecated function

  Function:
  ```c++
  void digidoc::initializeEx(const string &appInfo, initCallBack callBack) 
  ```
  was merged with: 
  ```c++
  void digidoc::initialize(const string &appInfo, initCallBack callBack)
  ```
* Fixed typo: RefereneceDigestWeak -> ReferenceDigestWeak

* Removed unused variable enum Validate

* Refactored code (to follow C++ convention)
  ```c++
  // Previous API
  void sign(const std::string &method, const std::vector<unsigned char> &digest,
  std::vector<unsigned char> &signature) override; 
  ```
  ```c++
  // New API
  std::vector<unsigned char> sign(const std::string &method, const std::vector<unsigned char> &digest) const   override;
  ```

* Renamed symbols

  ```c++
  -    void addRawSignature(std::istream &sigdata) override;
  +    void addAdESSignature(std::istream &sigdata) override;
  ```

  ***

  ```c++
  -    std::string signingTime() const override;
  +    std::string claimedSigningTime() const override;
  ```

  ***

  Made it clearer for the integrator to use correct signatrue creation time value:
  ```c++
    std::string trustedSigningTime() const override;
  ```

  ***

  ```c++
  -    std::vector<unsigned char> nonce() const override;
  +    std::vector<unsigned char> OCSPNonce() const override;
  ```

  ***

  ```c++
  -    std::string producedAt() const override;
  +    std::string OCSPProducedAt() const override;
  ```

  ***

  ```c++
  -  virtual X509Cert TSACertificate() const;
  -  virtual std::string TSATime() const;
  +  virtual X509Cert ArchiveTimeStampCertificate() const;
  +  virtual std::string ArchiveTimeStampTime() const;
  ```

  ***

  ```c++
  -  virtual X509Cert TSCertificate() const;
  -  virtual std::string TSTime() const;
  +  virtual X509Cert TimeStampCertificate() const;
  +  virtual std::string TimeStampTime() const;
  ```

* Removed BDOC 1.0 residue code
  ```c++
  BDocPrivate(): mimetype(BDoc::ASIC_MIMETYPE) {}
  ```

* Made existing classes/methods public:
  * PKCS12Signer class
  * CNGSigner class, renamed to WinSigner
  * Method extendSignatureProfile():
  ```c++
  virtual void extendSignatureProfile(const std::string &profile);
  ```

* Added support for signing in web browser (two-step signing), for example:

  - In Container class, prepare signature XML structure:
  ```c++
  virtual Signature* prepareSignature(Signer *signer) = 0;
  ```
  - In Signature class, get the hash to be signed in browser:
  ```c++
  virtual std::vector<unsigned char> dataToSign() const = 0; 
  ```
  - Sign the hash in browser
  - Add RSA signature value to the signature XML structure:
  ```c++
  virtual void setSignatureValue(const std::vector<unsigned char> &signatureValue) = 0;
  ```                  
