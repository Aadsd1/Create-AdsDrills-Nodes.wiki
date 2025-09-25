# Mining Logic Explained
Mining occurs whenever the drill's 'Mining Power' overcomes a node's 'Mining Resistance'. This is called a 'Mining Cycle'.
- For rotary heads, this is the drill's final speed (RPM) divided by a config value (`rotarySpeedDivisor`: 16). Laser Heads have a fixed power (`laserMiningAmount`: 20).  

Step 1: Calculate Base Mining Power
- The node's Hardness acts as a divisor. Effective Mining Power is `Base Mining Power / Hardness`. A node with 2.0 Hardness will halve your mining power.

Step 2: Calculate Effective Mining Power
- Each tick (1/20s), 'Effective Mining Power' is added to 'Mining Progress'. Every node has a fixed 'Mining Resistance' of 1000.

Step 3: Accumulate Mining Progress

Step 4: Cycle Completion & Rewards
- When 'Mining Progress' exceeds 'Mining Resistance' (1000), one Mining Cycle is completed. The node's 'Yield' is consumed by 1, and an ore item is dropped. Any leftover progress carries over to the next cycle.
