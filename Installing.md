There are a number of options currently available to download or install _vswhere.exe_.

* You can download and redistribute it from our [releases](https://github.com/Microsoft/vswhere/releases) page.
* You can download it as a [NuGet package][nuget].
* You can [install][choco] it using [Chocolatey][].

## NuGet

Build systems or code projects that want to redistribute _vswhere.exe_ might find the [NuGet package][nuget] a good option. NuGet will download and extract it based either on your `-OutputDirectory` parameter value or into a solution's _packages_ directory. For ease of use, installing the package into one or more projects in a solution will automatically include _vswhere.props_ which defines a `VSWhereDir` MSBuild property you can use in your project however you like.

## Chocolatey

The very same [NuGet package][nuget] can be installed with [Chocolatey][]. If you have [Chocolatey][] installed, you can install the package for all users - which will automatically add the package to your `PATH` - like so.

```batch
choco install vswhere
```

You can also use the `PackageManagement` module for PowerShell that is installed by default with WMF 5.0, or available as a separate [install](http://go.microsoft.com/fwlink/?LinkID=746217).

From an elevated command prompt:

```powershell
# Only necessary once if you have not yet installed the Chocolatey package provider.
install-packageprovider Chocolatey -force

install-package vswhere -provider Chocolatey -force
```

> **Warning:** there is a [bug](https://github.com/chocolatey/chocolatey-oneget/issues/11) in the Chocolatey provider that installs the stub _vswhere.bat_ into the wrong directory that is not in the `PATH`. You can add `$env:SystemDrive\Chocolatey\bin` to your `PATH` or use the `choco` CLI until it is fixed and the Chocolatey provider updated.

You can upgrade the package using `choco upgrade vswhere`, or run `install-package` again in PowerShell to install the latest version.

[nuget]: https://www.nuget.org/packages/vswhere
[choco]: https://chocolatey.org/packages/vswhere
[Chocolatey]: https://chocolatey.org