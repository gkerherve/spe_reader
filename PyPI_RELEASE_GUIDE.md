# PyPI Release Guide for spe-xps-reader

This guide explains how to publish the SPE_Reader package to PyPI.

## Prerequisites

1. **Create PyPI Account**
   - Register at https://pypi.org/account/register/
   - Verify your email address
   - Enable 2FA (recommended)

2. **Create Test PyPI Account** (for testing first)
   - Register at https://test.pypi.org/account/register/

3. **Install Build Tools**
```bash
pip install --upgrade pip
pip install --upgrade build twine
```

## Package Structure

Your package should have this structure:

```
spe-xps-reader/
├── SPE_Reader.py              # Main module
├── pyproject.toml             # Modern Python packaging config
├── setup.py                   # Legacy setup (for compatibility)
├── README_SPE_Reader.md       # Main documentation
├── QUICKSTART.md              # Quick start guide
├── CHANGELOG.md               # Version history
├── LICENSE                    # GPL-3.0 license
├── MANIFEST.in                # Additional files to include
├── requirements.txt           # Dependencies
├── .gitignore                 # Git ignore file
├── test_spe_reader.py         # Unit tests
└── example_spe_reader.py      # Usage examples
```

## Pre-Release Checklist

- [ ] All unit tests pass (`python test_spe_reader.py`)
- [ ] Version number updated in `pyproject.toml` and `setup.py`
- [ ] CHANGELOG.md updated with changes
- [ ] README_SPE_Reader.md is complete and accurate
- [ ] LICENSE file is present
- [ ] All .2f formatting verified for numerical data
- [ ] Code follows PEP 8 style guidelines
- [ ] Documentation strings are complete

## Testing the Package Locally

1. **Build the package**
```bash
python -m build
```

This creates:
- `dist/spe_xps_reader-1.0.0.tar.gz` (source distribution)
- `dist/spe_xps_reader-1.0.0-py3-none-any.whl` (wheel)

2. **Install locally and test**
```bash
pip install dist/spe_xps_reader-1.0.0-py3-none-any.whl

# Test the installation
python -c "from SPE_Reader import extract_all_regions; print('Import successful!')"

# Test command-line tool
spe-reader --help
```

3. **Uninstall after testing**
```bash
pip uninstall spe-xps-reader
```

## Publishing to Test PyPI (Recommended First Step)

1. **Upload to Test PyPI**
```bash
python -m twine upload --repository testpypi dist/*
```

You'll be prompted for your Test PyPI username and password.

2. **Test installation from Test PyPI**
```bash
pip install --index-url https://test.pypi.org/simple/ --no-deps spe-xps-reader

# Install dependencies separately
pip install numpy>=1.16.0
```

3. **Test the installed package**
```bash
python -c "from SPE_Reader import extract_all_regions"
```

4. **Uninstall test version**
```bash
pip uninstall spe-xps-reader
```

## Publishing to PyPI (Production)

1. **Clean previous builds**
```bash
rm -rf build/ dist/ *.egg-info
```

2. **Build fresh distribution**
```bash
python -m build
```

3. **Check the package**
```bash
twine check dist/*
```

Fix any errors or warnings before proceeding.

4. **Upload to PyPI**
```bash
python -m twine upload dist/*
```

You'll be prompted for your PyPI username and password.

## After Publishing

1. **Verify on PyPI**
   - Visit https://pypi.org/project/spe-xps-reader/
   - Check that all information displays correctly
   - Verify README renders properly

2. **Test installation from PyPI**
```bash
pip install spe-xps-reader

# Test it works
python -c "from SPE_Reader import extract_all_regions; print('Success!')"
spe-reader --help
```

3. **Create GitHub Release** (if using GitHub)
   - Tag the release: `git tag v1.0.0`
   - Push tag: `git push origin v1.0.0`
   - Create release on GitHub with changelog

## Using API Tokens (Recommended)

Instead of passwords, use API tokens:

1. **Create API Token on PyPI**
   - Go to https://pypi.org/manage/account/token/
   - Create a new token with appropriate scope
   - Save the token securely

2. **Configure .pypirc**
Create `~/.pypirc`:
```ini
[distutils]
index-servers =
    pypi
    testpypi

[pypi]
username = __token__
password = pypi-YourActualTokenHere

[testpypi]
username = __token__
password = pypi-YourTestTokenHere
```

3. **Upload using token**
```bash
python -m twine upload dist/*
```

## Version Updates

When releasing updates:

1. Update version in `pyproject.toml`
2. Update version in `setup.py`
3. Update CHANGELOG.md with changes
4. Commit changes: `git commit -am "Release v1.0.1"`
5. Tag release: `git tag v1.0.1`
6. Push: `git push && git push --tags`
7. Build and upload as above

## Troubleshooting

### "File already exists" error
- You've already uploaded this version
- Increment version number and rebuild

### Import errors after installation
- Check MANIFEST.in includes all necessary files
- Verify module structure in pyproject.toml

### README not rendering
- Check README_SPE_Reader.md is valid Markdown
- Test locally with a Markdown viewer
- Verify filename in pyproject.toml

### Missing dependencies
- Check requirements.txt matches pyproject.toml
- Ensure numpy version constraint is correct

## Package Name

**Important**: The package name on PyPI is `spe-xps-reader`, but the Python module you import is `SPE_Reader`.

```bash
pip install spe-xps-reader  # Install from PyPI
```

```python
from SPE_Reader import extract_all_regions  # Import in Python
```

## Maintenance

- Respond to GitHub issues
- Update documentation as needed
- Release bug fixes promptly
- Keep dependencies up to date
- Monitor download statistics on PyPI

## Resources

- PyPI: https://pypi.org/
- Test PyPI: https://test.pypi.org/
- Python Packaging Guide: https://packaging.python.org/
- Twine docs: https://twine.readthedocs.io/
- PEP 517/518: Modern Python packaging standards

## Security Notes

- **Never commit API tokens to git**
- Use `.gitignore` to exclude sensitive files
- Enable 2FA on PyPI account
- Use project-scoped tokens when possible
- Rotate tokens periodically
