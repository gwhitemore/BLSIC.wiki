This page details how BLSIC communicates with your hardware. Unlike generic monitors, BLSIC is purpose-built to understand the specific JSON structures returned by AxeOS (Bitaxe) and ESP-Miner (NerdQaxe/NerdMiner) firmware.
________________________________________
📡 The Communication Layer
The script utilizes the Polling Engine (Section 4.1) to send asynchronous REST API requests to each miner's IP address. It specifically looks for the http://<IP>/api/system/info and http://<IP>/api/status endpoints.
Key API Logic:
•	Timeout Handling: A strict 2-second timeout is applied to every request. This ensures that one unresponsive miner doesn't "hang" the entire dashboard.
•	Frequency: Every node is polled every 10 seconds, providing a near real-time heartbeat of your swarm's health.
________________________________________
⛏️ Hardware-Specific Handling
1. Bitaxe (AxeOS)
BLSIC is optimized for the latest AxeOS releases. It parses the following data points:
•	Core Voltage & Current: Displayed in the grid to monitor power stability.
•	Frequency (MHz): Tracks the clock speed of the BM1366/BM1370 chips.
•	J/T Efficiency: Calculated by dividing power draw by hashrate, giving you a real-time efficiency rating.
2. NerdQaxe & NerdMiner (ESP-Miner)
For the NerdQaxe ecosystem, the script adapts to the ESP-Miner API structure:
•	Compact Status: Extracts hashrate and valid shares from the simplified JSON response.
•	Temperature Monitoring: Displays internal board temps to prevent thermal throttling in high-density setups.
________________________________________
🪙 The Coin Detector Logic
One of the most advanced features of the BLSIC integration is the Automatic Coin Detector.
•	The Logic: The script examines the stratumURL or stratumPort returned by the miner's API.
•	The Result: * If the port is 3333 (or standard BTC pools), it flags the node as BTC.
o	If the port is 3337 (or specific BCH pools), it flags the node as BCH.
•	Visual Output: This allows the dashboard to provide a split hashrate total, showing exactly how much power is dedicated to each "Lottery".
________________________________________
🛠️ Hardware Requirements for Discovery
For "The Hunt" to successfully identify your hardware, the following must be true:
1.	Network Access: The PC running BLSIC must be on the same subnet as the miners.
2.	API Enabled: The "API" or "Web Dashboard" feature must be active on the miner (enabled by default in AxeOS).
3.	Static IPs: While not required for discovery, DHCP Reservations are highly recommended to ensure the "Brain" keeps your ROI data attached to the correct physical device.
________________________________________
⚠️ Common Integration Errors
•	"Request Denied": Usually means the miner is under heavy load or the API port is blocked by a firewall.
•	"JSON Parse Error": Occurs if the miner is running a non-standard or highly outdated firmware version. BLSIC is tested against AxeOS 2.1+.
________________________________________
