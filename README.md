# file-converter-python

![Views](https://hits.sh/github.com/RasimAghayev/file-converter-python.svg?label=views&color=3776ab)

A Python file conversion utility library.

## Overview

This project provides a Python library and CLI tool for converting files between different formats. It supports document, image, audio, and video format conversions.

## Stack

- Python 3.11+
- pytest for testing
- pip for package management

## Project Structure

```
file-converter-python/
├── file_converter/         # Main package
│   ├── __init__.py
│   ├── converters/         # Format-specific converters
│   └── cli.py              # Command-line interface
├── tests/                  # pytest test suite
├── requirements.txt        # Python dependencies
├── pyproject.toml          # Package configuration (optional)
├── .github/
│   ├── workflows/          # GitHub Actions CI/CD
│   ├── ISSUE_TEMPLATE/     # Issue templates
│   └── dependabot.yml      # Dependabot configuration
├── .gitlab-ci.yml          # GitLab CI configuration
└── README.md               # This file
```

## Getting Started

### Prerequisites

- Python 3.11+
- pip

### Installation

```bash
# Clone the repository
git clone https://github.com/RasimAghayev/file-converter-python.git
cd file-converter-python

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Install in development mode
pip install -e .
```

### Usage

```bash
# Convert a file
file-converter input.pdf output.docx

# List supported formats
file-converter --formats

# Batch convert
file-converter --batch input_dir/ output_dir/ --format pdf
```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=file_converter
```

## Supported Conversions

| From | To |
|------|-----|
| PDF | DOCX, TXT, HTML |
| DOCX | PDF, TXT, HTML |
| Images | JPEG, PNG, WebP, TIFF |
| Audio | MP3, WAV, FLAC, OGG |
| Video | MP4, WebM, AVI |

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Support

See [SUPPORT.md](SUPPORT.md) for support options and resources.

## Security

See [SECURITY.md](SECURITY.md) for our security policy and vulnerability reporting process.