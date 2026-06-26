# osint-recon-toolkit

🕵️ **Modular Python OSINT reconnaissance toolkit** — domain recon, IP geolocation, email lookup, and username search modules.

## Features

- **Domain Recon** — Subdomain enumeration, DNS lookups, WHOIS queries
- **IP Geolocation** — Map IP addresses to geographic locations and ISP data
- **Email Lookup** — Email validation, breach checks, associated accounts
- **Username Search** — Cross-platform username availability and profile discovery

## Installation

Install via pip:

```bash
pip install osint-recon-toolkit
```

Or install from source:

```bash
git clone https://github.com/lanzlog/osint-recon-toolkit.git
cd osint-recon-toolkit
pip install -r requirements.txt
```

## Quick Start

```python
from osint_recon_toolkit import ReconToolkit

# Initialize the toolkit
toolkit = ReconToolkit()

# Domain recon
toolkit.domain_recon("example.com")

# IP geolocation
toolkit.ip_geolocate("8.8.8.8")

# Email lookup
toolkit.email_lookup("user@example.com")

# Username search
toolkit.username_search("johndoe")
```

## CLI Usage

```bash
# Domain reconnaissance
osint-recon --domain example.com

# IP geolocation
osint-recon --ip 8.8.8.8

# Email lookup
osint-recon --email user@example.com

# Username search
osint-recon --username johndoe

# Combined scan
osint-recon --all --target example.com
```

## Requirements

- Python 3.8+
- `requests`
- `dnspython`
- `whois`
- `colorama`
- `tabulate`

See `requirements.txt` for full dependency list.

## License

MIT
