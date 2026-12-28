<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# archive

**Read and write tar and zip archives, and read ar headers**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Archives are built and parsed in memory: a vector of entries becomes bytes, and bytes become a vector of entries. What to do with the files on disk stays the program's decision.

## Features

- tar in the POSIX ustar format, with files, directories and symbolic links
- Reading the long names that the GNU and pax formats write
- zip with stored and DEFLATE-compressed entries and UTF-8 names
- Header checksums, sizes and CRC-32 are verified while reading
- An output limit for zip, so a small archive cannot expand without bound

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add archive
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `archive.tar` | `أرشيف.تار` | Reading and writing tar |
| `archive.zip` | `أرشيف.زيب` | Reading and writing zip |
| `archive.ar` | `أرشيف.آر` | Decoding ar member headers, thin archives included |

## Notes

- Encrypted zip files and ZIP64 are reported as unsupported.
- Before writing extracted files, check that each entry's path stays inside the destination directory.

## Dependencies

Installed automatically: [checksum](https://github.com/supax0/checksum), [compression](https://github.com/supax0/compression)

## License

[MIT](../../LICENSE)
