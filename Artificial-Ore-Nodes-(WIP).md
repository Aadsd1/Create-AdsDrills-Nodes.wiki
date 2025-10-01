# Artificial Ore Nodes

Artificial Nodes, crafted in a Node Frame, can possess unique 'Quirks' that grant special effects, altering how they are mined or how they interact with the environment.

# Advanced Node Crafting

The final properties of an Artificial Node are determined by the combination of 'Unfinished Node Data', a 'Stabilizer Core', and 'Catalysts'.  

Ore Composition & Yield:  
- Yield: The final max yield is the sum of all input 'Node Data' yields, multiplied by a factor from the 'Stabilizer Core' (Brass: 0.8x, Steel: 1.0x, Netherite: 1.25x).  
- Composition: The final ore ratios are a weighted average based on the composition and yield of all input 'Node Data'.  

Base Stats (Hardness, Richness, Regeneration):  
- These are determined randomly within a range set by the 'Stabilizer Core' tier and are not affected by the input data. Higher tier cores result in better average stats.  

Fluid Content:  
- The fluid with the highest total capacity among all input 'Node Data' will be chosen as the final fluid.  

Quirks:  
- Catalyst: Greatly increases the probability of a specific, related Quirk appearing.
- Stabilizer Core: Determines the number and tier (Common/Rare/Epic) of Quirks that can be generated.

Summary: Use Data to design your ore blend, a Core to set the overall power level, and Catalysts to target specific Quirks.

# Known Quirks

[Common]
- Aquifer:Reduces node Hardness while the internal fluid level is between %s and %s of its capacity. (Default Level: 60~70%)
- Petrified Heart:This node's Regeneration is boosted based on its Hardness.
- Signal Amplification:Increases mining yield by 10% while receiving a redstone signal.
- Steady Hands:Guarantees at least two item drop per cycle.
- Trace Minerals:Has a small chance to yield Iron Nuggets as a byproduct. (Default Chance: 10%)
- Wild Magic:Sometimes creates random, harmless visual and sound effects. (Default Chance: 10%)

[Rare] 
- Static Charge:Has a chance to double mining output during rain or snow. (Default Chance: 10%)
- Bone Chill:Has a chance to spawn a Skeleton nearby when mined. (Default Chance: 10%)
- Bottled Knowledge:Has a chance to drop a Bottle o' Enchanting alongside ores. (Default Chance: 10%)
- Buried Treasure:Has a %s chance to yield a random item from ancient structures. (Default Chance: 5%)
- Polarity: Negative (-):Increases mining yield if a Positive Polarity node is nearby.
- Polarity: Positive (+):Increases mining yield if a Negative Polarity node is nearby.
- Purifying Resonance:Increases the drop chance of the most dominant ore. (Default Chance: 40%)

[Epic]
- Withering Echo:When the drill core overheats, spawns a Wither Skeleton.
- Volatile Fissures:Causes a small explosion for every 10 yield consumed, damaging nearby entities and briefly becoming Cracked.
- Aura of Vitality:Slightly increases the regeneration rate of nearby ore nodes.
- Chaotic Output:Has a %s chance to yield a random ore from this node's composition, ignoring normal ratios. (Default Chance: 10%)
- Gemstone Facets:Doubles the effectiveness of the Fortune enchantment on this node.
- Overload Discharge:When the drill core overheats, may cause a lightning strike on it.
