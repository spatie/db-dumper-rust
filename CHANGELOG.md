# Changelog

## 1.0.3 - 2026-12-01

- Prepare IPv6 database URL hosts in each native client's required format, including MongoDB's combined address and port.
- Retain prepared-command credential ownership without redundant configuration cloning.
- Include the full guide doctest suite in the published package.

## 1.0.2 - 2026-11-30

- Update dependencies to their latest stable versions.

## 1.0.1 - 2026-11-24

- Organize the guides around database tools, process configuration and safe output.

## 1.0.0 - 2026-11-24

- Keep SQLite user tables such as `sqlitex_data` in table listings and dumps with exclusions.
- Port the standalone spatie/db-dumper package to Rust. See PARITY.md for the supported API and deliberate differences.
