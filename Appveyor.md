    version: 3.12.2.{build}
    pull_requests:
      do_not_increment_build_number: true
    branches:
      except:
      - coverity_scan
    environment:
      BUILD_NUMBER: $(APPVEYOR_BUILD_NUMBER)
    install:
    - cmd: >-
        git submodule -q update --init --recursive
        choco install swig -y > $null
        choco install doxygen.portable -y > $null
    build_script:
    - ps: >-
        & .\prepare_win_build_environment.ps1 -xerces -xalan -xmlsec -xsd -zlib
        mkdir build
        cd build
        & ..\build.ps1 -msiversion $env:APPVEYOR_BUILD_VERSION
    artifacts:
    - path: '*.msi'
      name: MSI
    - path: build\*.msi
      name: MSI`