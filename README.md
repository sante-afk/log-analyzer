
# Log Analyzer - Security log analysis tool for Kali Linux

A simple but powerful bash script for analyzing system logs and detecting signs of compromise on Kali Linux.

## Features

| Module | What it checks | Purpose |
|--------|----------------|---------|
| Failed Auth | Failed login attempts | Detect brute force and password guessing |
| New Sessions | User login sessions | Identify suspicious connections |
| Suspicious Processes | Running processes | Find reverse shells and backdoors |

## Quick Start

```bash
# Clone repository
git clone https://github.com/sante-afk/log-analyzer.git
cd log-analyzer

# Make executable
chmod +x analyzer.sh

# Run
./analyzer.sh
