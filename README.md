## Project overview
This is an automated cybersecurity tool written in python designed to streamline threat response. The bot acts as an intelligent security layer by performing two critical operations:
* **Log Analysis:** Automatically parses raw system logs to detect unauthorized activities and potential breaches.
* ****Active Defense**:**Checks extracted IP addresses against real-time threat intelligence feeds and automatically blocks malicious actors to secure the system.

##**core Technologies Used**
* **Language:**Python 3.x
* **Standard Libraries:**
* 'json'- For parsing API Payloads and reading local configuration data.
* 're' - For high-speed pattern matching inside raw logs.
* **Third-party Libraries:**
* 'requests' -For handling synchronous HTTP API queries to threat intelligence feeds.

  ##**Installation & Setup**
  1.Clone the Repository:
  ```bash
  git clone https://github.com
  cd Threat-intelligence-bot
```
  2.Install Dependencies:
  ```bash
  pip install -r requirements.txt
```
 ** Usage**
 To run the threat intelligence pipeline ,execute the main entry script:
```bash
 python main.py
```
 How it runs:
 1.The script reads traffic events from your targeted log source(eg.,sample_logs.txt).
 2.The log parser extracts unique IP addresses.
 3.The IP checker queries external threat intelligence feeds for each IP.
 4.Any IP exceeding the risk threshold is instantly routed to the automated firewall/blocking module.
