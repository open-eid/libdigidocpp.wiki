```
version: 3.13.8.{build}
branches:
  except:
  - coverity_scan
image:
- Visual Studio 2015
- Visual Studio 2013
environment:
  BUILD_NUMBER: $(APPVEYOR_BUILD_NUMBER)
  APPVEYOR_CACHE_ENTRY_ZIP_ARGS: -t7z
  RUN_TESTS: ALL
  TEST_FORMAT: JUNIT
install:
- ps: >-
    git submodule -q update --init --recursive

    if ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
      $vstarget="14"
    } else {
      $vstarget="12"
    }

    choco install swig doxygen.install -y > $null

    Remove-Item -Recurse -Force C:\OpenSSL-Win32

    Remove-Item -Recurse -Force C:\OpenSSL-Win64

    If ( Test-Path "C:\OpenSSL-Win32.build") {
      Copy-Item c:\OpenSSL-Win32.build c:\OpenSSL-Win32 -recurse
      Copy-Item c:\OpenSSL-Win64.build c:\OpenSSL-Win64 -recurse
    } else {
      & .\prepare_win_build_environment.ps1 -openssl -vstarget $vstarget
      Copy-Item c:\OpenSSL-Win32 c:\OpenSSL-Win32.build -recurse
      Copy-Item c:\OpenSSL-Win64 c:\OpenSSL-Win64.build -recurse
    }

    If (!(Test-Path "C:\build\zlib\x64\include\zlib.h")) {
      & .\prepare_win_build_environment.ps1 -zlib -vstarget $vstarget
    }

    If (!(Test-Path "C:\build\xerces\x64\lib\xerces-c_3.lib")) {
      & .\prepare_win_build_environment.ps1 -xerces -vstarget $vstarget
    }

    If (!(Test-Path "C:\build\xalan\c\Build\Win32\VC10\Release\Xalan-C_1.lib")) {
      & .\prepare_win_build_environment.ps1 -xalan -vstarget $vstarget
    }

    If (!(Test-Path "C:\build\xmlsec\Build\X64\VC12\Release\xsec_1.lib")) {
      & .\prepare_win_build_environment.ps1 -xmlsec -vstarget $vstarget
    }

    If (!(Test-Path "C:\build\xsd\bin\xsd.exe")) {
      & .\prepare_win_build_environment.ps1 -xsd -vstarget $vstarget
    }
cache:
- C:\OpenSSL-Win32.build -> prepare_win_build_environment.ps1
- C:\OpenSSL-Win64.build -> prepare_win_build_environment.ps1
- C:\build\zlib -> prepare_win_build_environment.ps1
- C:\build\xerces -> prepare_win_build_environment.ps1
- C:\build\xalan -> prepare_win_build_environment.ps1
- C:\build\xmlsec -> prepare_win_build_environment.ps1
- C:\build\xsd -> prepare_win_build_environment.ps1
build_script:
- ps: >-
    if ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
      $env:VER_SUFFIX=".VS140"
      $env:VisualStudioVersion="14.0"
      & .\build.ps1 -msiversion $env:APPVEYOR_BUILD_VERSION `
        -swig C:/ProgramData/chocolatey/bin/swig.exe `
        -doxygen "C:/Program files/doxygen/bin/doxygen.exe" `
        -boost C:/Libraries/boost_1_67_0
    } else {
      $env:VER_SUFFIX=".VS120"
      $env:VisualStudioVersion="12.0"
      & .\build.ps1 -msiversion $env:APPVEYOR_BUILD_VERSION `
        -swig C:/ProgramData/chocolatey/bin/swig.exe `
        -doxygen "C:/Program files/doxygen/bin/doxygen.exe" `
        -boost C:/Libraries/boost_1_63_0
    }
test_script:
- ps: >-
    $wc = New-Object 'System.Net.WebClient'

    $wc.UploadFile("https://ci.appveyor.com/api/testresults/junit/$($env:APPVEYOR_JOB_ID)", (Resolve-Path .\x86Debug\test\libdigidocpp.xml))

    $wc.UploadFile("https://ci.appveyor.com/api/testresults/junit/$($env:APPVEYOR_JOB_ID)", (Resolve-Path .\x86RelWithDebInfo\test\libdigidocpp.xml))

    $wc.UploadFile("https://ci.appveyor.com/api/testresults/junit/$($env:APPVEYOR_JOB_ID)", (Resolve-Path .\x64Debug\test\libdigidocpp.xml))

    $wc.UploadFile("https://ci.appveyor.com/api/testresults/junit/$($env:APPVEYOR_JOB_ID)", (Resolve-Path .\x64RelWithDebInfo\test\libdigidocpp.xml))
artifacts:
- path: '*.msi'
  name: MSI
```