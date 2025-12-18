 Log-Based Intrusion Detection System

A log-based intrusion detection system that analyzes Linux authentication logs to detect suspicious activities such as SSH brute-force attempts, credential spraying patterns, and privilege escalation signals.

This project is designed to operate offline using log files, supporting secure development without impacting anonymity or operational security.

 Features
- SSH brute-force detection (rule-based)
- Credential spraying indicators (rule-based)
- Privilege escalation signals (sudo)
- Structured log parsing into events
- CLI-based summary output

 Tech Stack
- Python
- Regular expressions (regex)
- Log parsing
- Rule-based detection

 Disclaimer
This repository uses synthetic log files that closely mimic real-world Linux authentication logs for safe, offline development.
