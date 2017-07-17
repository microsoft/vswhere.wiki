You can use _vswhere.exe_ to find the Visual C++ compilers and linkers for different architectures. The Visual C++ team as a [good blog post](https://blogs.msdn.microsoft.com/vcblog/2017/03/06/finding-the-visual-c-compiler-tools-in-visual-studio-2017/) on different options, a couple of which are highlighted here.

The following examples use the latest [release](/Microsoft/vswhere/releases). For examples that work with older releases, please view the [history](/Microsoft/vswhere/wiki/Find-MSBuild/_history) of this page.

## Batch

You can set up a VC build environment by calling a batch script as shown below.

```batch
@echo off

for /f "usebackq tokens=*" %%i in (`vswhere -latest -products * -requires Microsoft.VisualStudio.Component.VC.Tools.x86.x64 -property installationPath`) do (
  set InstallDir=%%i
)

if exist "%InstallDir%\Common7\Tools\vsdevcmd.bat" (
  "%InstallDir%\Common7\Tools\vsdevcmd.bat %*
)
```

You could call this batch script - named _vcbuild.cmd_ in this example - like so:

```batch
vcbuild.cmd -arch=x64 -host_arch=x64
```

If you want to call the VC tools directly without changing environment variables, you can read the latest version from a text file used to locate the latest toolset. For MSBuild support you can use a _.props_ file in the same location.

```batch
@echo off
setlocal enabledelayedexpansion

for /f "usebackq tokens=*" %%i in (`vswhere -latest -products * -requires Microsoft.VisualStudio.Component.VC.Tools.x86.x64 -property installationPath`) do (
  set InstallDir=%%i
)

if exist "%InstallDir%\VC\Auxiliary\Build\Microsoft.VCToolsVersion.default.txt" (
  set /p Version=<"%InstallDir%\VC\Auxiliary\Build\Microsoft.VCToolsVersion.default.txt"

  rem Trim
  set Version=!Version: =!
)

if not "%Version%"=="" (
  rem Example hardcodes x64 as the host and target architecture, but you could parse it from arguments
  "%InstallDir%\VC\Tools\MSVC\%Version%\bin\HostX64\x64\cl.exe" %*
)
```