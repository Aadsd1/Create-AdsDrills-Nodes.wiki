
# Natural Ore Nodes

**Natural Ore Nodes** are indestructible ore deposits found deep underground. They can only be harvested by the AdsDrill system.

<img width="379" height="127" alt="image" src="https://github.com/user-attachments/assets/30196bf5-21c9-4987-a0b3-57846ba45762" />

Exploration: As these nodes do not generate exposed to air, a 'Node Locator' is required to find them.

<img width="400" height="300" alt="2025-10-01_15 22 30" src="https://github.com/user-attachments/assets/7672c50d-f03f-4a5b-bf3a-a4a5d11bed1b" />

<img width="400" height="300" alt="2025-10-01_15 27 45" src="https://github.com/user-attachments/assets/62d20d33-1d2d-4fc5-bcd0-246740c5991d" />

Composition: A node's ore content is influenced by the biome and dimension it spawns in. These rules can be configured in `dimension_profiles`

<img width="500" height="400" alt="스크린샷 2025-10-01 152247" src="https://github.com/user-attachments/assets/7e183fde-431e-4fa9-a786-3ab728d1c815" />  
  

<img width="500" height="400" alt="스크린샷 2025-10-01 152300" src="https://github.com/user-attachments/assets/5c2b7b0e-faf8-4a49-a243-2efa3b62b5f8" />
(SHIFT pressed)

Information: Wearing **Engineer's Goggles** and looking at a node will display its detailed statistics, including yield, hardness, richness, regeneration, and fluid content.

<img width="425" height="348" alt="image" src="https://github.com/user-attachments/assets/f300a4dd-9852-4445-8218-1c96276273c2" />

<img width="425" height="348" alt="image" src="https://github.com/user-attachments/assets/be1ef3b0-71cb-40cc-b0ce-a8d42e96d325" />

<img width="425" height="348" alt="2025-07-28_23 59 14" src="https://github.com/user-attachments/assets/da762f43-b9d1-4072-bc82-1210fe18308a" />  
    

Utilization: You can either mine resources directly or use a 'Laser Drill Head' in Decomposition mode to break the node down into 'Unfinished Node Data' for crafting artificial nodes.

<img width="550" height="460" alt="image" src="https://github.com/user-attachments/assets/030d2c42-1333-441a-a85c-2738db80e75b" />

Removal: The 'Ore Node Neutralizer' can be used to permanently destroy a natural ore node. This item will not work on artificial nodes.

# Understanding Node Stats

Quirks can modify these base stats. The goggle tooltip will show the final 'effective' values in the modifier section.  
When sneaking, the goggle tooltip shows the base `(H, R, G)` values for quick reference, without these formulas applied.

The formulas are as follows:  

- Hardness (H): Acts as a divisor for mining power. Higher hardness means slower mining.
- Effective Hardness = `Base H * Quirk Multipliers`

- Richness (R): Increases the chance of getting extra drops per mining cycle and significantly boosts regeneration speed.

- Regeneration (G): The base rate at which the node's Yield replenishes per second (Yield/s).
- Effective G (Yield/s) = `(Base G * 20 * Quirk Bonuses) * (0.8 + (Richness * 0.8))`

# Mining Logic

Mining occurs whenever the drill's 'Mining Power' overcomes a node's 'Mining Resistance'. This is called a 'Mining Cycle'.
- For rotary heads, this is the drill's final speed (RPM) divided by a config value (`rotarySpeedDivisor`: 16). Laser Heads have a fixed power (`laserMiningAmount`: 20).  

Step 1: Calculate Base Mining Power
- The node's Hardness acts as a divisor. Effective Mining Power is `Base Mining Power / Hardness`. A node with 2.0 Hardness will halve your mining power.

Step 2: Calculate Effective Mining Power
- Each tick (1/20s), 'Effective Mining Power' is added to 'Mining Progress'. Every node has a fixed 'Mining Resistance' of 1000.

Step 3: Accumulate Mining Progress

Step 4: Cycle Completion & Rewards
- When 'Mining Progress' exceeds 'Mining Resistance' (1000), one Mining Cycle is completed. The node's 'Yield' is consumed by 1, and an ore item is dropped. Any leftover progress carries over to the next cycle.
