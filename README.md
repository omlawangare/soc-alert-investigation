# 🔐 Brute Force Attack Detection using Splunk

## 📌 Project Overview
This project demonstrates detection of brute-force login attempts using Splunk SIEM by analyzing Linux authentication logs.

## 🛠️ Tools Used
- Splunk
- Linux Logs (auth.log)
- Regex (SPL)

## 🔍 Detection Logic
- Monitor failed login attempts
- Extract source IP using regex
- Identify IPs with multiple failed attempts

## 💻 SPL Query
index=main failed
| rex "from (?<ip>\d+\.\d+\.\d+\.\d+)"
| stats count by ip
| where count > 5

## 🚨 Outcome
- Detected suspicious IP addresses
- Identified brute-force attack behavior

## 🧠 MITRE ATT&CK Mapping
- T1110 – Brute Force
