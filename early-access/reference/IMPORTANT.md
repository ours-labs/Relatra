# Relatra Windows early access — Important information

Document version: EA-1.0.

Relatra 1.2.1rc1 targets Windows 11 x64. Setup is unsigned. Use it only where unsigned Setup is permitted. Confirm the official source independently and compare the published SHA-256 for both the ZIP and Setup; hashes check file identity, not the publisher. If the source cannot be verified, a hash differs, a signature is required, or Windows warns or blocks execution, stop. Do not bypass warnings or change protection settings.

Start with a disposable copy of sample Python files. Back up important inputs before trying Relatra. Static analysis identifies review candidates; it can miss dynamic relationships. An empty result does not establish that a change is safe or complete.

Read the Terms before obtaining the package. Setup asks for explicit agreement for a new installation or an application update; it must not proceed if you decline or cancel. Unattended installation and update are unavailable. Uninstallation does not require agreement. To update the application, obtain the newer package through the official source, verify its hashes, and run Setup yourself. `relatra update` only updates the analysis map.

Switching to a previous application version with `/rollback` is unavailable in this early-access bundle. This is separate from Setup recovering the previous state after an interrupted or failed installation or update.
