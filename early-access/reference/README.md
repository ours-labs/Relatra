# Relatra — Windows early access

[日本語](README.ja.md)

Relatra shows what to review after changes to supported Python projects. Relatra 1.2.1rc1 is for personal or commercial use at no charge on Windows 11 x64. Before obtaining the package, read the [EA-1.0 Terms](TERMS.md), [Important information](IMPORTANT.md), [Data handling](DATA_HANDLING.md), and [third-party notices](THIRD_PARTY.md).

Developed by [Kazuki (kazuki1729)](https://github.com/kazuki1729), who operates and provides Relatra as an individual under the [OURS Labs](https://github.com/ours-labs) brand. Maintainer: [kazuki1729](https://github.com/kazuki1729).

## Check the package before starting Setup

`Relatra-Setup.exe` is unsigned. Use it only where unsigned Setup is permitted. Independently verify the official provider and the published SHA-256 hashes for both the ZIP and Setup. A hash checks file identity; it does not authenticate the publisher. `SHA256SUMS` inside the ZIP helps check the extracted files but does not establish their source. If a signature is required, a Windows warning appears, the source is uncertain, or either hash differs, stop. Do not bypass warnings or change Windows protections.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Relatra-Windows-x64.zip
Get-FileHash -Algorithm SHA256 -LiteralPath .\Relatra-Setup.exe
```

Run the first command where you saved the ZIP. Extract the verified ZIP and run the second command in the extracted directory.

## Use Relatra

Installing or updating requires explicit agreement in Setup. Declining or cancelling leaves the installation and its settings unchanged. Unattended installation and update are unavailable. You can uninstall without agreeing; read the removal summary and keep your own data backups.

After installation, start in a new folder outside Git with a few disposable Python examples. Run `relatra build` and review the confirmation. Try `relatra map --file example.py` using a file that exists. `relatra update` updates the analysis map, not the application. To update the application, obtain the newer package through the official source, verify it, and manually run Setup. If you chose Windows PowerShell 5.1-first mode, use the absolute path to the installed `bin\relatra-cli.exe` for commands that prompt for input. Analysis does not run your code and does not prove changes are harmless.

Relatra's PowerShell file suggestions omit dot-prefixed names and Windows files and folders marked Hidden or System. A relative prefix such as `.\example.py` still works where file completion is supported. This applies only to Relatra's registered completer; it does not change ordinary shell completion or prevent explicitly naming a path.

## Report a problem


Once the repository is public, use [GitHub Issues](https://github.com/ours-labs/Relatra/issues) for ordinary bugs. These reports are public: start with a synthetic example and omit attachments, private code, credentials, and unredacted logs. If the [private vulnerability report form](https://github.com/ours-labs/Relatra/security/advisories/new) is available, use it for suspected security vulnerabilities. Do not post those details in an Issue.

## License and credit

Copyright (c) 2026 Kazuki (kazuki1729). See the [MIT License](LICENSE) and [third-party notices](THIRD_PARTY.md). If you reuse MIT-licensed parts, this credit is appreciated, optional, and adds no conditions to the MIT License:

```text
Relatra — developed by Kazuki (kazuki1729) — provided under the OURS Labs brand — https://github.com/ours-labs/Relatra
```
