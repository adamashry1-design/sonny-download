# Sonny for Windows

Downloads for Sonny, the desktop companion. This repository holds the installer
and the licence notices only. The application's source is not published here.

## Download

**[Sonny-Setup.exe](https://github.com/adamashry1-design/sonny-download/releases/latest/download/Sonny-Setup.exe)**
- 533,954,522 bytes (509 MiB), version 0.1.49
- sha256 `b52f4a104d159df95514d015d78ca2d6189e0479b149442cd24c1be0ce07c0ea`

Check the file after downloading, in PowerShell:

```
Get-FileHash .\Sonny-Setup.exe -Algorithm SHA256
```

## Installing

Run the Setup. Windows will warn that the app is from an unknown publisher,
because the build is not code-signed; choose More info, then Run anyway.

Sonny is a Windows desktop app. It asks for a microphone on first run, and the
first-run tour explains the rest.

## Licence

Sonny is distributed under the Apache License 2.0; see [LICENSE](LICENSE) for the
full text. Third-party components and their notices are listed in
[THIRD-PARTY.md](THIRD-PARTY.md), including the MIT-licensed ExodeUI runtime used
by the Aurora body.
