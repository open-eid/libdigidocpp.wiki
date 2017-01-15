    version: 3.12.3.{build}
    branches:
      except:
      - coverity_scan
    image:
    - Visual Studio 2015
    - Visual Studio 2013
    environment:
      BUILD_NUMBER: $(APPVEYOR_BUILD_NUMBER)
      APPVEYOR_CACHE_ENTRY_ZIP_ARGS: -t7z -m0=lzma -mx=9
      RUN_TESTS: ALL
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
    
        If ( Test-Path "C:\build") {
          echo "Using build cache"
        } elseif ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
          & .\prepare_win_build_environment.ps1 -xerces -xalan -xmlsec -xsd -zlib -vstarget 14
        } else {
          & .\prepare_win_build_environment.ps1 -xerces -xalan -xmlsec -xsd -zlib
        }
    
        if ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
          UninstallOpenSSL "OpenSSL 1.0.2h Light (32-bit)"
          UninstallOpenSSL "OpenSSL 1.0.2h Light (64-bit)"
          UninstallOpenSSL "OpenSSL 1.0.2j Light (32-bit)"
          UninstallOpenSSL "OpenSSL 1.0.2j Light (64-bit)"
          & .\prepare_win_build_environment.ps1 -openssl -vstarget 14
        }
    cache: C:\build -> prepare_win_build_environment.ps1
    build_script:
    - ps: >-
        if ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
          $env:VER_SUFFIX=".VS140"
          & .\build.ps1 -msiversion $env:APPVEYOR_BUILD_VERSION `
            -doxygen C:/ProgramData/chocolatey/bin/doxygen.exe `
            -swig C:/ProgramData/chocolatey/bin/swig.exe `
            -boost C:/Libraries/boost_1_60_0 `
            -msbuild "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" `
            -vcdir "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC"
        } else {
          $env:VER_SUFFIX=".VS120"
          & .\build.ps1 -msiversion $env:APPVEYOR_BUILD_VERSION `
            -doxygen C:/ProgramData/chocolatey/bin/doxygen.exe `
            -swig C:/ProgramData/chocolatey/bin/swig.exe `
            -boost C:/Libraries/boost_1_60_0
        }
    test_script:
    - ps: >-
        # https://github.com/datastax/cpp-driver/blob/master/appveyor.yml
    
        # Publish/Upload the results to AppVeyor (Tests tab in UI)
    
        function UploadTest($testresult) {
          # Read and parse the Boost XML results
          $content = [xml](Get-Content -Path $testresult)
          $boost_testsuite = $content.TestLog.TestSuite
    
          $failure_occurred = $FALSE
          ForEach ($testsuite In $boost_testsuite.TestSuite) {
            ForEach ($testcase In $testsuite.TestCase) {
              # Generate the name and filename for the test case
              $testname = "$($testsuite.name):$($testcase.name)"
              $filename = Split-Path $testsuite.file -leaf
              # Parse each test case (determine duration, failure, and messages)
              $outcome = "Passed"
              $duration = 0
              $stdout = $NULL
              $error_message = $NULL
              ForEach ($element In $testcase.ChildNodes) {
                # Get the name of the element and the common attributes they share
                $name = $element.Name
                $file = $element.file
                $line = $element.line
                $text = $element.InnerText
                $output_message = "[$($name)] - $text`n == [File] - $file`n == [Line] - $line`n"
    
                # Determine the type of element the child node is
                If ($name -eq "TestingTime") {
                  # Convert from microseconds to milliseconds
                  $duration = $text / 1000
                } ElseIf ($name -eq "Error" -Or $name -eq "FatalError" -Or $name -eq "Exception") {
                  # Update the error message and indicate that a failure occurred
                  $error_message = $error_message + $output_message
                  $outcome = "Failed"
                  $failure_occurred = $TRUE
                } ElseIf ($name -eq "Info" -Or $name -eq "Message") {
                  $stdout = $stdout + $output_message
                }
              }
    
              # Add the test using the AppVeyor API
              Add-AppVeyorTest "$($testname)" -Framework "Boost" -FileName "$($filename)" -Outcome "$($outcome)" -Duration "$($duration)" -ErrorMessage "$($error_message)" -StdOut "$($stdout)"
            }
          }
    
          # Determine if any failures occurred in order to fail the build
          if ($failure_occurred -eq $TRUE){
            Write-Output "Failing build due to test failures"
            $host.SetShouldExit(1)
          }
        }
    
    
        UploadTest ".\x86Debug\test\libdigidocpp.xml"
    
        UploadTest ".\x86RelWithDebInfo\test\libdigidocpp.xml"
    
        UploadTest ".\x64Debug\test\libdigidocpp.xml"
    
        UploadTest ".\x64RelWithDebInfo\test\libdigidocpp.xml"
    artifacts:
    - path: '*.msi'
      name: MSI