_vswhere.exe_ has been designed to be a flexible option to finding Visual Studio and other products like our standalone Build Tools. It can emit information in a variety of output formats to support a wide range of build and deployment tooling, such as batch scripts, make files, and PowerShell scripts - though in the latter case, I recommend you check out [VSSetup.PowerShell](https://github.com/Microsoft/vssetup.powershell) for a more PowerShell-friendly option with even more capability than _vswhere_.

The following are merely useful examples for a variety of targeted scenarios. Contributions via pull requests for other common scenarios are welcome.

* [[Find MSBuild]]
* [[Find VC]]
* [[Find VSIXInstaller]]
* [[Find VSTest]]
* [[Start Developer Command Prompt]]
* [[Use .vsconfig File]]

For each of these examples, all versions of Visual Studio or other installed products instance are searched. You can always pass `-version [15.0,16.0)` to limit your searches to a particular version. In this example, only 15.x versions will be searched. The version range syntax is the same as that used by both [VSIX](https://docs.microsoft.com/visualstudio/extensibility/vsix-extension-schema-2-0-reference?view=vs-2019#dependencies-element) and [NuGet](https://docs.microsoft.com/nuget/create-packages/dependency-versions#version-ranges), and described below:

* A version range is a comma-separated list of minimum and maximum version numbers, e.g. `[1.0, 2.0)`.
* A version is 2 to 4 period-separated numbers, i.e. Windows version number, e.g. `1.2`, `1.2.3`, or `1.2.3.4`.
* `[` means the minimum version is inclusive of the specified version.
* `]` means the maximum version is inclusive of the specified version.
* `(` means the minimum version is exclusive of the specified version.
* `)` means the maximum version is exclusive of the specified version.
* A single version number, e.g. `1.2`, means that version or newer. It's equivalent to `[1.2, )`.
* If the minimum version is not specified, it's equivalent to `0.0`.
* If the maximum version is not specified, it's equivalent to `65535.65535.65535.65535`.

For a list of what is supported to pass to `-requires`, browse the [workload and component IDs](https://aka.ms/vs/workloads) on MSDN.

## Escape versions in batch scripts

The version range may cause issues in batch scripts when used in `for` loops and needs to be escaped. Following are two approaches:

* When hardcoding a version, you can use `^` to escape `,`, `(`, and `)`:

  ```batch
  @echo off
  set toolpath="%ProgramFiles(x86)%\Microsoft Visual Studio\Installer\vswhere.exe"
  for /f "usebackq tokens=*" %%i in (`%toolpath% -version [15^,17^) -property installationPath`) do (
    echo %%i
  )
  ```

* If the version is defined as a variable, you can use delayed expansion:

  ```batch
  @echo off
  setlocal enabledelayedexpansion
  set toolpath="%ProgramFiles(x86)%\Microsoft Visual Studio\Installer\vswhere.exe"
  set version=[15,17)
  for /f "usebackq tokens=*" %%i in (`%toolpath% -version !version! -property installationPath`) do (
    echo %%i
  )
  ```