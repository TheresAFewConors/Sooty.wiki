### What is Sooty?

Sooty is an open-source tool developed to aid the work of SOC Analysts by automating parts of their workflow, and enriching information where possible. 

Sooty is written in Python3.

## Installation

- Requires [Python 3.x](https://www.python.org/)
- Install all dependencies from the requirements.txt file. `pip install -r requirements.txt`
- Update any API Keys you wish to use in the `example_config.yaml` file and rename to `config.yaml`
- Supported API keys are as follows:
   - [VirusTotal API Key](https://developers.virustotal.com/reference)
   - [URLScan.io API Key](https://urlscan.io/about-api/)
   - [AbuseIPDB API Key](https://www.abuseipdb.com/api)
   - [HaveIBeenPwned API Key](https://haveibeenpwned.com/API/Key)