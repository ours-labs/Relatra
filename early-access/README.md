# Relatra — Windows early-access information

[日本語](README.ja.md) · [Relatra overview](../README.md)

Relatra 1.2.1rc1 is for Windows 11 x64, for personal or commercial use at no charge. The EA-1.0 Terms take effect when Kazuki (kazuki1729), the individual who operates and provides Relatra under the OURS Labs brand, first starts offering this bundle to external users. Reading these documents does not install Relatra or signify agreement to its terms.

## Read before obtaining the package

[EA-1.0 Terms](reference/TERMS.md) · [Important information](reference/IMPORTANT.md) · [Data handling](reference/DATA_HANDLING.md) · [Third-party notices](reference/THIRD_PARTY.md) · [MIT License](reference/LICENSE)

## Obtain and verify the package

1. Open the [official v1.2.1rc1 pre-release](https://github.com/ours-labs/Relatra/releases/tag/v1.2.1rc1). The package is available only when this Release is publicly visible and its Assets section contains `Relatra-Windows-x64.zip`. If either is missing, do not use a mirror or a copy from an unverified source. GitHub's automatic source archives are not installers.
2. In PowerShell, run `Get-FileHash -Algorithm SHA256 -LiteralPath .\Relatra-Windows-x64.zip` from the download directory. Compare the result with the ZIP SHA-256 in the Release notes.
3. Extract the verified ZIP. In the extracted directory, run `Get-FileHash -Algorithm SHA256 -LiteralPath .\Relatra-Setup.exe` and compare it with the separate Setup SHA-256 in the Release notes.

Use Setup only where unsigned installers are permitted. Hashes check file identity, not publisher identity. Stop if a signature is required, the source is uncertain, a hash differs, or Windows warns or blocks execution. Do not bypass warnings or change protections. See the [package guide](reference/README.md) for installation, manual app updates and removal.

See [security guidance](../SECURITY.md) for ordinary bugs and suspected vulnerabilities.
