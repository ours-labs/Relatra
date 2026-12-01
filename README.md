# Relatra

[日本語](README.ja.md)

Relatra is a change-impact tool for Python projects in local Git repositories. It is designed to help developers inspect relationships, preserve explicitly recorded intent, and identify files that may need review after a change.

## Availability

This repository currently contains introductory documentation only. It does not provide an installable package, application source, or a release. Installation commands will accompany a verified distribution; do not assume a package with a similar name is this project.

## Scope

The initial target is Windows and Python projects in explicitly selected local Git repositories. Static relationships can identify review candidates; they do not establish semantic correctness or guarantee complete impact detection. Unsupported or ambiguous relationships must remain distinguishable from confirmed observations. Automatic document interpretation and background updates are not provided here.

See [installation and usage availability](docs/GETTING_STARTED.md).

## License and attribution

Copyright (c) 2026 Kazuki (kazuki1729). See [MIT License](LICENSE).

Maintained by [kazuki1729](https://github.com/kazuki1729) / [OursLab](https://github.com/ours-labs).

Optional credit: `Relatra — kazuki1729 / OursLab — https://github.com/ours-labs/Relatra`

Credit in a product or documentation is appreciated but optional and adds no conditions to the MIT License.
