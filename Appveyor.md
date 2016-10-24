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
        choco install swig doxygen.portable -y > $null
    
        function GetUninstallString($productName) {
            $x64items = @(Get-ChildItem "HKLM:SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall")
            ($x64items + @(Get-ChildItem "HKLM:SOFTWARE\wow6432node\Microsoft\Windows\CurrentVersion\Uninstall") `
                | ForEach-object { Get-ItemProperty Microsoft.PowerShell.Core\Registry::$_ } `
                | Where-Object { $_.DisplayName -and $_.DisplayName.Contains($productName) } `
                | Select UninstallString).UninstallString
        }
    
        function UninstallOpenSSL($productName) {
            $uninstaller = GetUninstallString $productName
            if($uninstaller) {
                Write-Host "Uninstalling $productName..." -NoNewline
                "$uninstaller /silent" | out-file "$env:temp\uninstall.cmd" -Encoding ASCII
                & "$env:temp\uninstall.cmd"
                del "$env:temp\uninstall.cmd"
                Write-Host "OK"
            }
        }
    
        if ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
          UninstallOpenSSL "OpenSSL 1.0.2h Light (32-bit)"
          UninstallOpenSSL "OpenSSL 1.0.2h Light (64-bit)"
          & .\prepare_win_build_environment.ps1 -openssl -vstarget 14
        }
    
        If ( Test-Path "C:\build") {
          echo "Using build cache"
        } elseif ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
          & .\prepare_win_build_environment.ps1 -xerces -xalan -xmlsec -xsd -zlib -vstarget 14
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
            -doxygen C:/ProgramData/chocolatey/bin/doxygen.exe `
            -swig C:/ProgramData/chocolatey/bin/swig.exe
        }
    artifacts:
    - path: '*.msi'
      name: MSI