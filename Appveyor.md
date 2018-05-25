```
version: 3.13.6.{build}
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
install:
- ps: >-
    git submodule -q update --init --recursive

    if ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
      $vstarget="14"
    } else {
      $vstarget="12"
    }

    choco install swig doxygen.portable -y > $null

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

    If (!(Test-Path "C:\build\xerces\x64\lib\xerces-c_3.lib")) {
      & .\prepare_win_build_environment.ps1 -xerces -vstarget $vstarget
    }

    If (!(Test-Path "C:\build\xalan\c\Build\Win32\VC10\Release\Xalan-C_1.lib")) {
      & .\prepare_win_build_environment.ps1 -xalan -vstarget $vstarget
    }

    If (!(Test-Path "C:\build\xmlsec\Build\X64\VC12\Release\xsec_1.lib")) {
      & .\prepare_win_build_environment.ps1 -xmlsec -vstarget $vstarget
    }

    If (!(Test-Path "C:\build\zlib\x64\include\zlib.h")) {
      & .\prepare_win_build_environment.ps1 -xsd -zlib -vstarget $vstarget
    }
cache:
- C:\OpenSSL-Win32.build -> prepare_win_build_environment.ps1
- C:\OpenSSL-Win64.build -> prepare_win_build_environment.ps1
- C:\build\zlib -> prepare_win_build_environment.ps1
- C:\build\xsd -> prepare_win_build_environment.ps1
- C:\build\xerces -> prepare_win_build_environment.ps1
- C:\build\xalan -> prepare_win_build_environment.ps1
- C:\build\xmlsec -> prepare_win_build_environment.ps1
build_script:
- ps: >-
    if ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
      $env:VER_SUFFIX=".VS140"
      $env:VisualStudioVersion="14.0"
    } else {
      $env:VER_SUFFIX=".VS120"
      $env:VisualStudioVersion="12.0"
    }

    & .\build.ps1 -msiversion $env:APPVEYOR_BUILD_VERSION `
      -doxygen C:/ProgramData/chocolatey/bin/doxygen.exe `
      -swig C:/ProgramData/chocolatey/bin/swig.exe `
      -boost C:/Libraries/boost_1_63_0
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
```