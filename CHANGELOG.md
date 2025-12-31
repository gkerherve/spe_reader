# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2024-12-31

### Added
- Initial release of SPE_Reader library
- Support for PHI VersaProbe III format (float32, 4 bytes)
- Support for PHI X-tool format (float64, 8 bytes)
- Support for PHI Quantum 2000 format (float64 at end of binary section)
- Automatic binary format detection
- Transmission function correction using instrument calibration coefficients
- Conversion from kinetic energy to binding energy
- Extraction of experimental metadata (pass energy, work function, source energy, etc.)
- Multi-region file support
- Command-line interface for quick file inspection
- Comprehensive unit tests
- Example scripts demonstrating various usage patterns
- Full documentation with API reference and quick start guide

### Features
- `parse_spe_file()` - Parse header and extract metadata
- `detect_data_format()` - Auto-detect binary data format
- `read_region_data()` - Read intensity values for regions
- `calculate_transmission_corrected_data()` - Apply transmission corrections
- `extract_all_regions()` - One-step complete data extraction

### Documentation
- README with full API documentation
- QUICKSTART guide with common use cases
- Example scripts (example_spe_reader.py)
- Inline code documentation

### Testing
- 14 unit tests covering all major functions
- Tests for format detection, data reading, calculations, and edge cases
- Integration tests for complete workflows
- All tests pass successfully

[1.0.0]: https://github.com/gkerherve/spe-xps-reader/releases/tag/v1.0.0
