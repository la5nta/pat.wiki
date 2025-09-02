# HF Propagation Prediction

Pat includes support for HF propagation prediction using VOACAP (Voice of America Coverage Analysis Program), which automatically analyzes propagation conditions to help you identify the most reliable stations for making connections.

This feature was added in v0.19.0.

## Overview

VOACAP (Voice of America Coverage Analysis Program) is automatically detected and used if installed in a standard location on your system - no additional configuration required.

When VOACAP is available, Pat will:

- Display Link Quality Indicator (LQI) values from 0-100 for each RMS station (higher values indicate better conditions)
  - Takes into account factors like signal-to-noise ratio, path reliability and propagation mode
  - Helps you identify which stations are most likely to provide reliable connections
- Sort RMS stations by connection quality based on current propagation conditions

## Installation

Different operating systems require different VOACAP implementations:

### Installing VOACAP

#### Debian-based Systems (Debian Trixie, Ubuntu, etc.)

For Debian Trixie (released August 9, 2025) and derivatives based on it, install from the repositories:

```bash
sudo apt install voacapl
```

Note: This method will only work on recently updated systems running Debian Trixie or newer derivatives.

#### Other Linux Distributions

For other Linux distributions, follow the installation instructions in the VOACAPL GitHub repository:
https://github.com/jawatson/voacapl?tab=readme-ov-file#installation

#### macOS

Install VOACAPL using Homebrew:

```bash
brew install la5nta/tap/voacapl
```

#### Windows

1. Download and install the original VOACAP implementation (ITSHFBC):
   - Download link: https://www.greg-hand.com/versions/itshfbc_180417a.exe
   - Installation instructions: https://www.greg-hand.com/hfwin32.html
   - The default installation path is `c:\itshfbc`

### Setting Up Data Files

After installing VOACAPL on Unix-based systems (macOS, Linux), run the setup script:

```bash
makeitshfbc
```

This will create the necessary data files in the `~/itshfbc` directory.

## Configuring Pat

After installing VOACAP, Pat will automatically detect and use it for propagation predictions. No additional configuration is required in most cases.

If you wish to explicitly enable, disable, or configure the prediction engine:

1. Run the configuration tool:
   ```bash
   pat configure
   ```

2. Add or modify the `prediction` section:

   To explicitly disable prediction:
   ```json
   "prediction": {
     "engine": "disabled"
   }
   ```

   To explicitly enable VOACAP (not usually needed as autodetection is the default):
   ```json
   "prediction": {
     "engine": "voacap"
   }
   ```

## Advanced Configuration

If you installed VOACAP in a non-standard location or need more control over the prediction engine:

```json
"prediction": {
  "engine": "voacap",
  "voacap": {
    "executable": "/path/to/voacapl",
    "data_dir": "/path/to/itshfbc"
  }
}
```

For standard installations:
- Windows: Leave fields blank to use default paths (`c:\itshfbc\bin_win\voacapw.exe` for executable and `c:\itshfbc` for data_dir)
- Unix platforms: Leave fields blank to use default paths (`voacapl` for executable and `~/itshfbc` for data_dir)



## Troubleshooting

- **"Failed to find executable"**: Ensure the VOACAP executable is in your PATH or specify the full path in your Pat configuration
- **"Failed to find datadir"**: Make sure you've run `makeitshfbc` and the itshfbc directory exists
- **Empty or zero predictions**: Check that your station's Maidenhead grid square is correctly set in Pat's configuration
- **No prediction values shown with automatic detection**: If using automatic detection and no prediction values appear, check that VOACAP is properly installed and accessible

## Additional Resources

- [VOACAP Online](https://www.voacap.com/) - Web-based VOACAP interface
- [HZ1JW Software](https://www.qsl.net/hz1jw/voacapl/index.html) - VOACAPL documentation
- [pythonprop](https://packages.debian.org/trixie/pythonprop) - Graphical interface for VOACAP
