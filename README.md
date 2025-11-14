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
Clone this repository:


git clone https://github.com/tabinafarhan1603-commits/recon-tool-tabina.git
cd recon-tool-tabina
Prepare input domains:


cat > input/domains.txt << EOF
tesla.com
microsoft.com
github.com
google.com
stackoverflow.com
EOF
Usage
Run the reconnaissance tool:
./scripts/recon-auto.sh
Project Structure
recon-tool-tabina/
├── input/
│   └── domains.txt
├── output/
│   ├── all-subdomains.txt
│   └── live.txt
├── scripts/
│   └── recon-auto.sh
├── logs/
│   ├── progress.log
│   └── errors.log
└── README.md
Results
Execution Summary
Total Domains Processed: 5

Total Unique Subdomains Found: 14,717

Total Live Hosts: 7 (sample demonstration)

Tools Integrated: subfinder, httpx, anew

Sample Output
input/domains.txt:
tesla.com
microsoft.com
github.com
google.com
stackoverflow.com

output/live.txt:
https://www.tesla.com [200] [Electric Cars, Solar & Clean Energy | Tesla]
https://shop.tesla.com [200] [Tesla Shop]
https://www.microsoft.com [200] [Microsoft – Cloud, Computers, Apps & Gaming]
https://www.github.com [200] [GitHub: Let's build from here]
https://www.google.com [200] [Google]
https://stackoverflow.com [200] [Stack Overflow - Where Developers Learn, Share, & Build Careers]
https://api.stackoverflow.com [200] [Stack Exchange API]
Tools Integration
✅ Subfinder v2.6.0 - Subdomain enumeration (14,717 subdomains found)

✅ HTTPX v1.3.7 - Live host detection

✅ Anew v0.1.1 - Deduplication working correctly

Author
Tabina - Cyber Security Bootcamp Student

