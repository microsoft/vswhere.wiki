_vswhere_ will print localized text in Unicode to a console, but like our native compilers when printing text redirected to a file will use the console code page. Even if Windows is localized, the OEM code page of the console might still be 437, which is equivalent to Windows code page 1252 consisting, primarily, of Western European characters.

You can work around this by changing the console code page and output encoding, depending on your console environment.

## Windows command interpreter

With _cmd_, you can simply run `chcp <code page>` to change the default code page used to convert Unicode text when redirecting to a file. See [MSDN](https://msdn.microsoft.com/en-us/library/windows/desktop/dd317756.aspx). `chcp` accepts ANSI code pages as well as OEM code pages.

```
C:\> vswhere -property description -latest
Бесплатная полнофункциональная интегрированная среда разработки для учащихся, разработчиков решений с открытым кодом и индивидуальных разработчиков
C:\> chcp
Active code page: 437
C:\> chcp 1251
Active code page: 1251
C:\> vswhere -property description -latest > %TEMP%\description.txt
```

Without changing the code page - unless your fallback system code page was already set to 1251 (OEM code page 866) - _%TEMP%\description.txt_ would contain garbled text.

## Windows PowerShell

With PowerShell the process is much the same, except that you also need to set the `[Console]::OutputEncoding` to either Unicode or the same ANSI code page.

```
PS C:\> vswhere -property description -latest
Бесплатная полнофункциональная интегрированная среда разработки для учащихся, разработчиков решений с открытым кодом и индивидуальных разработчиков
PS C:\> chcp
Active code page: 437
PS C:\> [Console]::OutputEncoding.WindowsCodePage
1252
PS C:\> chcp 1251
Active code page: 1251
PS C:\> [Console]::OutputEncoding = [Text.Encoding]::GetEncoding(1251)
PS C:\> vswhere -property description -latest > $env:TEMP\description.txt
PS C:\> $description = vswhere -property description -latest
```

As with _cmd_, _%TEMP%\description.txt_ will now contain properly localized text as well as the `$description` variable.