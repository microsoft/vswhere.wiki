_vswhere.exe_ has been designed to be a flexible option to finding Visual Studio and other products like our standalone Build Tools. It can emit information in a variety of output formats to support a wide range of build and deployment tooling, such as batch scripts, make files, and PowerShell scripts - though in the latter case, I recommend you check out [VSSetup.PowerShell](https://github.com/Microsoft/vssetup.powershell) for a more PowerShell-friendly option with even more capability than _vswhere_.

The following are merely useful examples for a variety of targeted scenarios. Contributions via pull requests for other common scenarios are welcome.

* [[Find MSBuild]]
* [[Find VC]]
* [[Find VSIXInstaller]]
* [[Find VSTest]]
* [[Start Developer Command Prompt]]

For each of these examples, all versions of Visual Studio or other installed products instance are searched. You can always pass `-version [15.0,16.0)` to limit your searches to a particular version. In this example, only 15.x versions will be searched. The version range syntax is the same as that used by both [VSIX](https://msdn.microsoft.com/en-us/library/ee943167.aspx) and [NuGet](https://docs.microsoft.com/en-us/nuget/create-packages/dependency-versions#version-ranges).

For a list of what is supported to pass to `-requires`, browse the [workload and component IDs](https://aka.ms/vs/workloads) on MSDN.