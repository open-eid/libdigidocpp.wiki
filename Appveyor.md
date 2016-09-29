    version: 3.12.2.{build}
    branches:
      except:
      - coverity_scan
    image:
    - Visual Studio 2015
    - Visual Studio 2013
    environment:
      BUILD_NUMBER: $(APPVEYOR_BUILD_NUMBER)
      APPVEYOR_CACHE_ENTRY_ZIP_ARGS: -t7z -m0=lzma -mx=9
    install:
    - ps: >-
        git submodule -q update --init --recursive
        choco install swig -y > $null
        choco install doxygen.portable -y > $null
        If ( Test-Path "C:\build") {
          echo "Using build cache"
        } elseif ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
          & .\prepare_win_build_environment.ps1 -xerces -xalan -xmlsec -xsd -zlib `
            -msbuild "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" `
            -VSINSTALLDIR "C:\Program Files (x86)\Microsoft Visual Studio 14.0"
        } else {
          & .\prepare_win_build_environment.ps1 -xerces -xalan -xmlsec -xsd -zlib
        }
    cache: C:\build -> prepare_win_build_environment.ps1
    build_script:
    - ps: >-
        if ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
          $env:VER_SUFFIX=".VS140"
          & .\build.ps1 -msiversion $env:APPVEYOR_BUILD_VERSION `
            -doxygen C:/ProgramData/chocolatey/bin/doxygen.exe `
            -swig C:/ProgramData/chocolatey/bin/swig.exe `
            -msbuild "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" `
            -vcdir "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC"
        } else {
          $env:VER_SUFFIX=".VS120"
          & .\build.ps1 -msiversion $env:APPVEYOR_BUILD_VERSION `
            -doxygen C:/ProgramData/chocolatey/bin/doxygen.exe
        }
    artifacts:
    - path: '*.msi'
      name: MSI