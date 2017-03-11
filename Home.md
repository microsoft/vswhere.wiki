_vswhere.exe_ is a single-file, native executable you can download or redistribute with your build and deployment environments to locate Visual Studio or other products installed with the new installer for Visual Studio 2017.

By default it will find all complete and launchable (i.e. may have errors but otherwise usable) instances of Visual Studio and return all basic properties in plain text. There are several options to using this program to dictate which products to search, what workloads or components are required, what versions you want, and even the output format. Run the following command to see usage.

```batch
vswhere -?
```

The program can emit localized text to the console using Unicode, but redirecting to a file or piping to another program may require special handling. See our tips on [[encoding|Encoding]] for more detail.

## Installing

You can download _vswhere.exe_ from our [releases](https://github.com/Microsoft/vswhere/releases) page and redistribute it, or you can install it using a number of [[other options|Installing]].

## Examples

If you wanted to find MSBuild - now installed under the Visual Studio 2017 and newer installation root - you could script a command like the following to find the latest version installed.

```batch
@echo off

for /f "usebackq tokens=*" %%i in (`vswhere -latest -version "[15.0,16.0)" -requires Microsoft.Component.MSBuild -property installationPath`) do (
  set InstallDir=%%i
)

if exist "%InstallDir%\MSBuild\15.0\Bin\MSBuild.exe" (
  "%InstallDir%\MSBuild\15.0\Bin\MSBuild.exe" %*
)
```

**New** with version 1.0.50 you can also include Visual Studio 2010 and newer to get the `installationPath`. You will not be able to get as much information as for Visual Studio 2017 and newer.

You could, for example, find and launch _devenv.exe_ for VS2010 or newer even if you don't have Visual Studio 2017 or newer installed.

```powershell
$path = vswhere -legacy -latest -property installationPath
if (test-path "$path\Common7\IDE\devenv.exe") {
  & "$path\Common7\IDE\devenv.exe" $args
}
```

You can find more [[examples|Examples]] in our wiki.

## Related

We have a number of related projects designed for certain use-cases and that also serve as an example of how to use both the native and managed query APIs.

* [Samples](https://github.com/Microsoft/vs-setup-samples)
  Samples in various programming languages that demonstrates how developers can use the new Visual Studio setup query API.
* [VSIXBootstrapper](https://github.com/Microsoft/vsixbootstrapper)
  An installer that can be chained with other packages to locate the latest VSIXInstaller.exe to use for installing VSIX extensions
* [VSSetup.PowerShell](https://github.com/Microsoft/vssetup.powershell)
  PowerShell module to interact with Visual Studio Setup