Welcome to the BLSIC wiki!
The Ticket Office & Lottery Odds

This page delves into the core philosophy of BLSIC: treating solo mining not as a steady income stream, but as a high-tech, persistent entry into a global lottery. We bridge the gap between abstract hashpower and tangible "winning" potential using UK-centric comparisons.
________________________________________
🎟️ The Lottery Concept
Solo mining is statistically similar to buying a lottery ticket. Every share your swarm submits with a high difficulty is essentially a "ticket" that the network checks against the current block requirement.
BLSIC doesn't just show you numbers; it visualizes the magnitude of your effort. By comparing your Time to Block (TTB) against the UK National Lottery, we provide a relatable scale for the "Long Shot."
________________________________________
📊 The Math of "The Dream"
While the dashboard keeps it simple, the background logic (Section 10.0) performs the following calculation every 10 seconds:
1.	Network Difficulty: We pull the current Bitcoin network difficulty ($D$).
2.	Swarm Hashrate: We aggregate the live hashrate ($R$) of all discovered Bitaxe and NerdQaxe nodes.
3.	Time to Block: We calculate the average time (in seconds) to find a block using the formula:
$$TTB = \frac{D \times 2^{32}}{R}$$
4.	The Comparison: We then convert that TTB into a probability percentage over a 7-day window (the standard UK Lotto draw cycle).
________________________________________
🎰 Luck vs. Probability
In the Ticket Office section of the UI, you will see two primary metrics:
•	The Odds: These are the cold, hard mathematical probabilities based on the current network difficulty.
•	The "Luck" Factor: This is the ratio of shares found vs. shares expected.
o	> 100% Luck: You are finding high-diff shares faster than mathematically predicted (HUNTING).
o	< 100% Luck: The network is being stubborn (DETERMINED).
________________________________________
🏆 The Share Ladder (Section 7.0)
The Share Table is your swarm's trophy cabinet. It tracks:
•	Current Share (Cyan): The difficulty of the very last share submitted by any node in your swarm.
•	All-Time Best (Magenta): The single highest difficulty share your swarm has ever found since the "Brain" (swarm_config.json) was created.
Developer Note: When your ATB (All-Time Best) share difficulty exceeds $4.29 \times 10^9$ (4.29G), you have officially "beaten the odds" of a lower-tier lottery prize.
________________________________________
🇬🇧 Why the UK National Lottery?
We chose the UK National Lottery (6/59) as our benchmark because its odds (approx. 1 in 45 million for the jackpot) provide a perfect psychological anchor.
•	If your swarm hashrate (e.g., 10.9 TH/s) brings your "Chance of Block" within a similar range as a Saturday night draw, the UI highlights this as a "High-Value Hunter" state.

