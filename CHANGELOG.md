# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.3] - 2025-10-20

### Changed
- Add `structured_output=False` to MCP tools for better output handling

## [0.1.2] - 2025-10-20

### Changed
- Moved platform dependency requirements to top of README for better visibility
- Removed setup.py (post-install hooks don't work with wheel installs)
- Simplified package structure to pure pyproject.toml

## [0.1.1] - 2025-10-20

### Added
- Comprehensive README with installation guides for all platforms
- Support for multiple installation methods (pip, uv, from source)
- Claude Desktop configuration examples
- Troubleshooting section in README
- Platform-specific requirements table

### Changed
- Improved documentation with better structure
- Added virtual environment recommendations
- Enhanced usage examples and interactions

### Fixed
- Installation instructions now show correct PyPI command
- Added missing macOS platform documentation

## [0.1.0] - 2025-10-16

### Added
- Initial release
- Basic clipboard read/write functionality via MCP
- Cross-platform support (Linux, macOS, Windows, WSL)
- Two MCP tools: `read_clipboard` and `write_clipboard`
- MIT license
