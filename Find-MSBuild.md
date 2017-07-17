## Find MSBuild

MSBuild is an optional component for Visual Studio and also installed with Build Tools. By default, _vswhere_ will look for Community, Professional, and Enterprise editions of Visual Studio but you can optionally pass a list of products to search.

The following examples use the latest [release](/Microsoft/vswhere/releases). For examples that work with older releases, please view the [history](/Microsoft/vswhere/wiki/Find-MSBuild/_history) of this page.

### Batch

Note below that the examples are written as if in a batch script, which requires escaping "%" with another "%" which is why you see "%%i". If you were typing this in the command prompt you would use only one "%" like "%i".

```batch
@echo off

for /f "usebackq tokens=*" %%i in (`vswhere -latest -products * -requires Microsoft.Component.MSBuild -property installationPath`) do (
  set InstallDir=%%i
)

if exist "%InstallDir%\MSBuild\15.0\Bin\MSBuild.exe" (
  "%InstallDir%\MSBuild\15.0\Bin\MSBuild.exe" %*
)
```

### PowerShell

The following examples are equivalent to those above but written for PowerShell.

```powershell
$path = vswhere -latest -products * -requires Microsoft.Component.MSBuild -property installationPath
if ($path) {
  $path = join-path $path 'MSBuild\15.0\Bin\MSBuild.exe'
  if (test-path $path) {
    & $path $args
  }
}
```

The asterisk indicates to search all products. It is not, however, a wildcard for pattern matching.