# SPE_Reader Quick Start Guide

## Installation

### Option 1: Direct Copy
Copy `SPE_Reader.py` to your project directory and you're ready to go!

### Option 2: Install as Package
```bash
pip install numpy
python setup.py install
```

### Option 3: Development Installation
```bash
pip install -e .
```

## 5-Minute Tutorial

### 1. Extract All Data (Simplest Method)

```python
from SPE_Reader import extract_all_regions

# Extract everything in one call
result = extract_all_regions('your_file.spe')

# Access the data
for region in result['regions_data']:
    print(f"{region['name']}: {region['num_points']} points")
    
    # Binding energies (eV)
    be = region['be_values']
    
    # Transmission-corrected intensities
    intensity = region['corrected_intensities']
```

### 2. Export to CSV

```python
import csv
from SPE_Reader import extract_all_regions

result = extract_all_regions('your_file.spe')

for region in result['regions_data']:
    with open(f"{region['name']}.csv", 'w', newline='') as f:
        writer = csv.writer(f)
        writer.writerow(['BE (eV)', 'Intensity'])
        
        for be, intensity in zip(region['be_values'], 
                                  region['corrected_intensities']):
            writer.writerow([f"{be:.2f}", f"{intensity:.2f}"])
```

### 3. Quick Plot

```python
import matplotlib.pyplot as plt
from SPE_Reader import extract_all_regions

result = extract_all_regions('your_file.spe')

for region in result['regions_data']:
    plt.figure()
    plt.plot(region['be_values'], region['corrected_intensities'])
    plt.xlabel('Binding Energy (eV)')
    plt.ylabel('Intensity')
    plt.title(region['name'])
    plt.gca().invert_xaxis()  # Convention: high to low BE
    plt.show()
```

### 4. Access Metadata

```python
from SPE_Reader import extract_all_regions

result = extract_all_regions('your_file.spe')

print(f"Instrument: {result['instrument_model']}")
print(f"Source: {result['metadata']['Source Label']}")
print(f"Source Energy: {result['metadata']['Source Energy']} eV")
print(f"Pass Energy: {result['metadata']['Pass Energy']} eV")
print(f"Work Function: {result['metadata']['Work Function']} eV")
```

## Command Line Usage

```bash
# Quick inspection
python SPE_Reader.py your_file.spe

# Run examples
python example_spe_reader.py your_file.spe
```

## Common Use Cases

### Use Case 1: Batch Processing Multiple Files

```python
import glob
from SPE_Reader import extract_all_regions

for spe_file in glob.glob('*.spe'):
    print(f"Processing {spe_file}...")
    result = extract_all_regions(spe_file)
    
    # Process each region
    for region in result['regions_data']:
        # Your analysis here
        pass
```

### Use Case 2: Extract Specific Region

```python
from SPE_Reader import extract_all_regions

result = extract_all_regions('your_file.spe')

# Find C1s region
c1s_data = next((r for r in result['regions_data'] 
                 if r['name'] == 'C1s'), None)

if c1s_data:
    be = c1s_data['be_values']
    intensity = c1s_data['corrected_intensities']
```

### Use Case 3: Compare Raw vs Corrected

```python
from SPE_Reader import extract_all_regions

result = extract_all_regions('your_file.spe')

for region in result['regions_data']:
    print(f"\n{region['name']}:")
    print(f"  Max raw: {max(region['raw_intensities']):.0f}")
    print(f"  Max corrected: {max(region['corrected_intensities']):.0f}")
    
    # Correction factor
    factor = (max(region['corrected_intensities']) / 
              max(region['raw_intensities']))
    print(f"  Correction: {factor:.2f}x")
```

## Troubleshooting

### Error: "Cannot find header section"
- File may be corrupted or not a valid SPE file
- Check file has SOFH...EOFH markers

### Error: "Could not detect data format"
- Unknown or unsupported instrument format
- File may be corrupted
- Try opening in PHI software first to verify

### No regions found
- File has no active spectral regions defined
- Check file was exported correctly from instrument

### Low intensity values
- This is normal for raw data
- Use `corrected_intensities` which applies transmission correction

## Performance Tips

1. For batch processing, reuse parsed data:
```python
from SPE_Reader import parse_spe_file, detect_data_format

parsed = parse_spe_file('file.spe')  # Parse once
format_info = detect_data_format(parsed['binary_data'], parsed['regions'])
# Then process regions individually
```

2. For large files, process regions one at a time instead of using `extract_all_regions()`

## Getting Help

- Check `README_SPE_Reader.md` for full documentation
- Run `python example_spe_reader.py your_file.spe` for examples
- Check source code comments in `SPE_Reader.py`

## What's Next?

- See `example_spe_reader.py` for more advanced usage
- Check the full API documentation in `README_SPE_Reader.md`
- Integrate with your analysis pipeline
