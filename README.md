![ANVESH Banner](./ANVESH%20Threat%20Intelligence%20Banner.png)

# ANVESH
### Threat Intelligence & IOC Investigation Workbench

A lightweight cybersecurity tool that brings multiple threat intelligence services together to investigate IP addresses, domains, URLs and file hashes in one place.

---

## About ANVESH

ANVESH is a personal cybersecurity project focused on making IOC investigation easier.

When investigating an IP address, domain or file hash, security analysts often need to visit multiple websites to collect information.

I started building ANVESH to bring these services together in one dashboard and make IOC investigation easier.

## Dashboard Preview

### 1. IOC Investigation

Enter an IP address, domain, URL or file hash and select compatible threat intelligence providers.

![ANVESH Dashboard](./Dashboard.png)

### 2. Investigation Results

View investigation details and findings returned by the selected threat intelligence providers.

![Investigation Results](./result.png)

*Example: EICAR antivirus test-file hash investigation.*

### 3. Threat Intelligence Providers

Manage individual API keys, provider settings and connection tests.

![Threat Intelligence Providers](./Intel.png)

---

## Supported Threat Intelligence Services

ANVESH is being developed with integrations for the following services:

| No. | Provider | Purpose |
|---|---|---|
| 1 | VirusTotal | IP, domain, URL and file analysis |
| 2 | AbuseIPDB | IP reputation and abuse reports |
| 3 | URLhaus | Malicious URL intelligence |
| 4 | AlienVault OTX | Open threat intelligence |
| 5 | urlscan.io | Website and URL analysis |
| 6 | Shodan | Internet-connected device information |
| 7 | GreyNoise | Internet scanner intelligence |
| 8 | PhishTank | Phishing URL intelligence |
| 9 | Google Safe Browsing | Unsafe URL detection |
| 10 | ThreatFox | Malware-related IOC intelligence |

Provider availability depends on API configuration, supported IOC types and service access.

## How ANVESH Works

1. Enter an IOC such as an IP address, domain, URL or file hash.
2. ANVESH validates the input and identifies its type.
3. Compatible threat intelligence providers are selected.
4. Requests are sent to the selected providers.
5. Provider responses are collected and organized.
6. Findings are displayed in the investigation dashboard.
7. Investigation records are saved for future reference.

## Project Architecture

ANVESH follows a modular architecture.

| Component | Description |
|---|---|
| Frontend | Dashboard for IOC input and investigation results |
| Backend | Handles API requests and investigation tasks |
| Provider Integrations | Connects with external threat intelligence services |
| Database | Stores investigation history and application settings |
| Analysis Engine | Processes provider findings and assesses available evidence |

## Technology Stack

- Python
- FastAPI
- SQLite
- SQLAlchemy
- HTTPX
- HTML
- CSS
- JavaScript
- Docker
- Pytest

## Current Development Status

ANVESH is currently under active development.

My current focus is on:

- Improving threat intelligence integrations.
- API key management.
- IOC validation and provider compatibility.
- Organizing provider responses.
- Improving investigation result accuracy.
- Reducing false positives.
- Improving the overall assessment of threat intelligence findings.

## Future Plans

- Improve the central threat assessment engine.
- Add more threat intelligence sources.
- Improve evidence comparison and correlation.
- Improve investigation reports.
- Add more automated tests.
- Improve the dashboard and user experience.

## Disclaimer

ANVESH is a personal cybersecurity project developed for learning, research and authorized security investigations.

Threat intelligence results may contain false positives, outdated information or incomplete data. Always review the available evidence before making security decisions.

## Author

Developed as a personal cybersecurity project.

**ANVESH — One place for IOC investigation and threat intelligence.**

---

**Project Status: Under Development**
