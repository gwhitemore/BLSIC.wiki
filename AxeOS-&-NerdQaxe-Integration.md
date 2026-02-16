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

Wiki Page: [Economic Ledger & ROI]
The Ledger (Section 11.0) is BLSIC’s financial engine. It moves beyond simple hashrate monitoring to provide a professional-grade Profit & Loss (P&L) statement for your swarm. By grounding the "Lottery" in real-world UK costs, it helps you manage your mining operation as a disciplined investment.
________________________________________
💷 The GBP (£) Standard
BLSIC is hardcoded to prioritize the British Pound. All incoming data from crypto price APIs and all user-entered costs are processed through a GBP lens to ensure accuracy for UK-based operators.
________________________________________
🔌 Tracking the "Daily Burn" (OpEx)
Operational Expenditure (OpEx) is the ongoing cost of keeping your miners running. BLSIC calculates this with surgical precision:
1.	User-Defined Rate: On your first run, you enter your electricity cost per kWh (e.g., 0.24 or 0.28).
2.	Live Power Draw: The script pulls the actual wattage (W) from each Bitaxe and NerdQaxe API.
3.	The Calculation: 
$$Daily Cost = \left( \frac{\text{Total Watts}}{1000} \right) \times 24 \text{ hours} \times \text{Electric Rate}$$
4.	The Ledger View: This is displayed as your "Daily Burn"—the literal cost of your "Lottery Tickets" for that 24-hour period.
________________________________________
🏗️ Capital Expenditure (CapEx)
To understand your true Return on Investment (ROI), you must account for the cost of the hardware itself.
•	Initial Setup: During "The Hunt," when a new miner is discovered, the script prompts you to enter its purchase price in GBP.
•	The "Break-Even" Goal: The Ledger tracks your cumulative mining rewards (if any) against this total hardware cost, providing a "Days to ROI" estimate.
________________________________________
📈 Live Market Integration
The Ledger doesn't guess your revenue. It connects to external APIs (Blockchain.info / CoinGecko) to pull:
•	Live BTC/GBP Price: Used to value your potential block reward.
•	Network Difficulty: Used to calculate the current "Value per TH/s" in the global market.
________________________________________
🛡️ Financial Safety & Amperage
The Ledger also acts as a safety monitor. By pulling the Voltage (V) and Current (A) from the hardware APIs, the grid displays the power health of each unit. If a Bitaxe is drawing abnormal amperage relative to its hashrate, the Ledger logic identifies it as an efficiency leak, allowing you to tune your hardware for a better "Burn to Hash" ratio.
________________________________________
📊 Understanding the Ledger UI
•	GROSS: The total value of the Bitcoin your swarm could have mined based on statistical averages.
•	BURN: Your total electricity cost for the current session.
•	NET: Your current session "Profit/Loss" (Gross minus Burn).
Developer Note: In solo mining, your "Net" will often be negative (The Burn). This represents the cost of your "Lottery Tickets." The Ledger is there to help you track exactly how much you are spending to "Chase the Dream."
