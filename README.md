# Recon Automation Tool

Automated reconnaissance tool for subdomain enumeration and live host detection using Bash scripting.

## Features

- ✅ Subdomain enumeration with **subfinder**
- ✅ Deduplication with **anew** 
- ✅ Live host detection with **httpx**
- ✅ Comprehensive logging with timestamps
- ✅ Error handling and reporting
- ✅ Color-coded terminal output

## Prerequisites

- Kali Linux or similar penetration testing distribution
- Required tools: subfinder, httpx, anew

## Installation

1. Install required tools:
```bash
# Install subfinder
sudo apt install subfinder

# Download httpx binary
wget https://github.com/projectdiscovery/httpx/releases/download/v1.3.7/httpx_1.3.7_linux_amd64.zip
unzip httpx_1.3.7_linux_amd64.zip
sudo mv httpx /usr/local/bin/

# Download anew binary
wget https://github.com/tomnomnom/anew/releases/download/v0.1.1/anew-linux-amd64-0.1.1.tgz
tar -xzf anew-linux-amd64-0.1.1.tgz
sudo mv anew /usr/local/bin/
