# Relatra Windows early access — Data handling

Document version: EA-1.0.

Ordinary analysis runs locally. It does not execute the analyzed source or send project data to a service. Review outputs before sharing: results can contain file or project names, paths, hashes, static relationships and any intent you entered. Ordinary snapshots and reports do not store or display source bodies.

If you explicitly run `relatra history --file FILE --record`, the selected Python source is stored locally in `.relatra-content`. `--diff` can show source body changes; `--sequence N --export-copy ABSOLUTE.txt` creates a new unencrypted copy of the selected saved version. Do not use `--record` if you do not want Relatra to keep source bodies.

Review `.relatra`, `.relatra-content`, `.project`, explicit exports and terminal logs before adding them to version control, backups or shared folders. Removing the application does not erase project data or its copies. Do not share confidential files, credentials, exports or unredacted logs.

Setup stores the document version and a fingerprint of the supplied documents in the installation on this device. That record contains no timestamp or personal data, is not sent to a service, and cannot serve as agreement for a later installation or update.

Application updates are manual. Relatra does not send reports on your behalf. For a report you choose to file, use the contact routes in the guide and start with a synthetic example without attachments. Never put suspected vulnerabilities or confidential information in a public issue.
