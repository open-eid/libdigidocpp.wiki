    version: 3.12.2.{build}
    pull_requests:
      do_not_increment_build_number: true
    branches:
      except:
      - coverity_scan
    image:
    - Visual Studio 2015
    - Visual Studio 2013
    environment:
      BUILD_NUMBER: $(APPVEYOR_BUILD_NUMBER)
    install:
    - cmd: >-
        git submodule -q update --init --recursive
        choco install swig -y > $null
        choco install doxygen.portable -y > $null
    build_script:
    - ps: >-
        mkdir build
        if ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
          $env:VER_SUFFIX=".VS140"
          & .\prepare_win_build_environment.ps1 -xerces -xalan -xmlsec -xsd -zlib -msbuild "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" -VSINSTALLDIR "C:\Program Files (x86)\Microsoft Visual Studio 14.0"
          cd build
          & ..\build.ps1 -msiversion $env:APPVEYOR_BUILD_VERSION -msbuild "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" -vcdir "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC"
        } else {
          $env:VER_SUFFIX=".VS120"
          & .\prepare_win_build_environment.ps1 -xerces -xalan -xmlsec -xsd -zlib
          cd build
          & ..\build.ps1 -msiversion $env:APPVEYOR_BUILD_VERSION
        }
    artifacts:
    - path: build\*.msi
      name: MSI