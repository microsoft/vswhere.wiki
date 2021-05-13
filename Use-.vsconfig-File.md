You can get a list of components from a repository's _.vsconfig_ file to pass to _vswhere_. You can use this approach to check if a machine has all required components without opening Visual Studio and choose to install them if needed.

## PowerShell

In Microsoft-supported versions of PowerShell you can use `ConvertFrom-Json` to parse the _.vsconfig_ file and pass components to _vshwere_:

```powershell
$vsconfig = get-content .vsconfig | convertfrom-json
vswhere -latest -requires $vsconfig.components
```

If no search results are returned, you can invoke _%ProgramFiles(x86)%\Microsoft Visual Studio\Installer\vs_installer.exe_ using `install` or `modify` commands with `--config .vsconfig`.