# Installation & Quick Start

## 🚀 Quick Installation

### Method 1: Install from this ZIP

```bash
# Extract the zip file
unzip spe-xps-reader-1.0.0.zip
cd spe_xps_reader

# Install the package
pip install -e .
```

### Method 2: Install from PyPI (after publishing)

```bash
pip install spe-xps-reader
```

## ✅ Verify Installation

```bash
# Test import
python -c "from spe_xps_reader import extract_all_regions; print('✓ Installation successful!')"

# Run tests
python tests/test_reader.py
```

## 📖 Basic Usage

### In Python

```python
from spe_xps_reader import extract_all_regions

# Extract all regions from a SPE file
result = extract_all_regions('your_file.spe')

# Access the data
for region in result['regions_data']:
    print(f"Region: {region['name']}")
    print(f"  BE: {region['be_values']}")
    print(f"  Intensity: {region['corrected_intensities']}")
```

### Command Line

```bash
# View file contents
python -m spe_xps_reader your_file.spe

# Or use the installed command
spe-reader your_file.spe
```

## 📚 Documentation

- **README.md** - Full API documentation
- **QUICKSTART.md** - Quick examples and common use cases
- **PyPI_RELEASE_GUIDE.md** - How to publish to PyPI
- **PACKAGE_STRUCTURE.txt** - Package organization

## 🧪 Run Tests

```bash
# Run all tests
python tests/test_reader.py

# Or with pytest (if installed)
pytest tests/
```

Expected output: `Ran 14 tests in 0.004s - OK`

## 📦 Build for Distribution

```bash
# Install build tools
pip install build twine

# Build the package
python -m build

# This creates:
#   dist/spe_xps_reader-1.0.0.tar.gz
#   dist/spe_xps_reader-1.0.0-py3-none-any.whl
```

## 🌐 Publish to PyPI

See **PyPI_RELEASE_GUIDE.md** for complete instructions.

Quick version:
```bash
# Test on Test PyPI first
twine upload --repository testpypi dist/*

# Then publish to PyPI
twine upload dist/*
```

## ❓ Troubleshooting

**Import Error**: Make sure you installed the package first (`pip install -e .`)

**Test Failures**: Ensure numpy is installed (`pip install numpy`)

**Build Errors**: Make sure you have build tools (`pip install build`)

## 📝 Requirements

- Python >= 3.6
- numpy >= 1.16.0

## 📄 License

GPL-3.0 - See LICENSE file

## 👨‍💻 Author

Gwilherm Kerherve

## 🔗 Links

- GitHub: https://github.com/gkerherve/spe-xps-reader
- Documentation: See README.md
- Issues: https://github.com/gkerherve/spe-xps-reader/issues
