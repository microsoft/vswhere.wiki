_vswhere.exe_ has been designed to be a flexible option to finding Visual Studio and other products like our standalone Build Tools. It can emit information in a variety of output formats to support a wide range of build and deployment tooling, such as batch scripts, make files, and PowerShell scripts - though in the latter case, I recommend you check out [VSSetup.PowerShell](https://github.com/Microsoft/vssetup.powershell) for a more PowerShell-friendly option with even more capability than _vswhere_.

The following are merely useful examples for a variety of targeted scenarios. Contributions via pull requests for other common scenarios are welcome.

## Find MSBuild

MSBuild is an optional component for Visual Studio and also installed with Build Tools. By default, _vswhere_ will look for Community, Professional, and Enterprise editions of Visual Studio but you can optionally pass a list of products to search.

### Batch
```batch
@echo off

set pre=Microsoft.VisualStudio.Product.
set ids=%pre%Community %pre%Professional %pre%Enterprise %pre%BuildTools
for /f "usebackq tokens=1* delims=: " %%i in (`vswhere -latest -products %ids% -requires Microsoft.Component.MSBuild`) do (
  if /i "%%i"=="installationPath" set InstallDir=%%j
)

if exist "%InstallDir%\MSBuild\15.0\Bin\MSBuild.exe" (
  "%InstallDir%\MSBuild\15.0\Bin\MSBuild.exe" %*
)
```

Starting with version 1.0.32, you can simplify this command in scripts to return only the property - like `installationPath` - you need.

```batch
@echo off

set pre=Microsoft.VisualStudio.Product.
set ids=%pre%Community %pre%Professional %pre%Enterprise %pre%BuildTools
for /f "usebackq" %%i in (`vswhere -latest -products %ids% -requires Microsoft.Component.MSBuild -property installationPath`) do (
  set InstallDir=%%j
)
```

### PowerShell
```powershell
$ids = 'Community', 'Professional', 'Enterprise', 'BuildTools' | foreach { 'Microsoft.VisualStudio.Product.' + $_ }
$instance = vswhere -latest -products $ids -requires 'Microsoft.Component.MSBuild' -format json `
          | convertfrom-json `
          | select-object -first 1

$path = join-path $instance.installationPath 'MSBuild\15.0\Bin\MSBuild.exe'
if (test-path $path) {
  & $path $args
}
```

Starting with version 1.0.32, you can simplify this command to return just the property - like `installationPath` - you require.

```powershell
$ids = 'Community', 'Professional', 'Enterprise', 'BuildTools' | foreach { 'Microsoft.VisualStudio.Product.' + $_ }
$path = vswhere -latest -products $ids -requires 'Microsoft.Component.MSBuild' -property installationPath
```

In each of these examples, you can pass `-version "[15.0,16.0)"` to limit the instances to just 15.0; otherwise, with future versions of VS you may want to test for different major and minor numbers under the "MSBuild" directory.