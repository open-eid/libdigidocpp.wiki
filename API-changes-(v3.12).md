The following section provides overview of changes in the API of Libdigidocpp library, version 3.12.

* Container class was made abstract - possibility to extend additional implementations: BDoc, DDoc, RDoc (service), for example:

```c++
// Register implementation
    static void addContainerImplementation();

// Backend Open/Create selects implementation by filename (Last BDoc)
    static Container* create(const std::string &path);
    static Container* open(const std::string &path);
```

* Signature profile selection moved to Signer class - cleaner API, remove dublicate symbols

* Merged Conf/XmlConf versioned classes - cleaner code

* Removed deprecated function
```c++
void digidoc::initializeEx(const string &appInfo, initCallBack callBack) 
```
was merged with: 
```c++
void digidoc::initialize(const string &appInfo, initCallBack callBack)
```
* Fixed typo: RefereneceDigestWeak -> ReferenceDigestWeak,

* Removed unused enum Validate

* Refactored code (to follow C++ convention)
```c++
// Previous API
void sign(const std::string &method, const std::vector<unsigned char> &digest,
std::vector<unsigned char> &signature) override; 
```
```c++
// New API
std::vector<unsigned char> sign(const std::string &method, const std::vector<unsigned char> &digest) const override;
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

For integrator to take correct time:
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
-          virtual X509Cert TSACertificate() const;
-          virtual std::string TSATime() const;
+          virtual X509Cert ArchiveTimeStampCertificate() const;
+          virtual std::string ArchiveTimeStampTime() const;
```

***

```c++
-          virtual X509Cert TSCertificate() const;
-          virtual std::string TSTime() const;
+          virtual X509Cert TimeStampCertificate() const;
+          virtual std::string TimeStampTime() const;
```

* Remove BDOC 1.0 residue
    BDocPrivate(): mimetype(BDoc::ASIC_MIMETYPE) {}


* Made PKCS12Signer class public

* Made CNGSigner class public, renamed to WinSigner