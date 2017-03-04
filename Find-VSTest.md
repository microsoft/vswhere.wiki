VSTest is a great test harness when your solution uses multiple test frameworks that support VSTest discovery and execution, or when you want to have consistent code coverage and test results (when supported by test frameworks like xUnit and NUnit).

Starting with version 1.0.40, you can easily find the root path of the latest instance of VS that contains the tools. Note that we generally recommend using package IDs with "Workload" or "Component" in the name, but in this case both "Microsoft.VisualStudio.Workload.ManagedDesktop" and "Microsoft.VisualStudio.Workload.Web" install the requires test tools and _vswhere_ does not support _OR_ selection.

## Batch

You can find the root of VS similar to [[finding MSBuild|Find MSBuild]].

```batch
@echo off

for /f "usebackq" %%i in (`vswhere -latest -products * -requires Microsoft.VisualStudio.PackageGroup.TestTools.Core -property installationPath`) do (
  set InstallDir=%%i
)

if exist "%InstallDir%\Common7\IDE\CommonExtensions\Microsoft\TestWindow\vstest.console.exe" (
  call "%InstallDir%\Common7\IDE\CommonExtensions\Microsoft\TestWindow\vstest.console.exe" %*
)
```