# AI SOC Analyst

A free, local AI-powered SOC triage assistant using Ollama + Python.
No paid API. Logs stay on your machine.

## How it works
1. Ollama runs Qwen2.5:7b locally
2. Python sends a SOC alert to the model
3. AI returns: Attack, Severity, Impact, Investigation steps

## Setup
ollama pull qwen2.5:7b
pip install ollama
python triage.py
## Example 1 - Brute Force
Alert: 50 failed logins + 1 success from unfamiliar IP
AI Output: Brute-force attack, High severity, Possible account compromise

## Example 2 - Phishing
Alert: User clicked phishing link and entered credentials
AI Output: Phishing attack, Moderate severity, Credential theft

## Disclaimer
AI assists. Humans decide. AI output is a hypothesis, not evidence.
