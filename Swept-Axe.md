## Intro
![image](https://github.com/user-attachments/assets/c7d9f702-7512-40b6-9de4-4c9b94ebd1d5)

The Swept Axe is a heavy weight crowd control weapon which excels at killing many mobs at once, and has some additional unique niches.

![image](https://github.com/user-attachments/assets/0e448a8e-71b2-4575-b037-d0afc99f2f13)
![image](https://github.com/user-attachments/assets/34136f98-29f1-4baa-97c4-73e3ecbc6a40)

It has some unique crafting steps, requiring you to first craft its head out of iron, and then attach it to a handle in the smithing table.
## Mechanics
The swept axe is very slow, and does not do much damage on hit. But when fully charged it has a unique sweeping attack which deals full damage to all targets in its huge (3x3) range. This damage does not include critical hits, and each mob has damage enchantments applied seperately. The sweep will also avoid hitting tamed pets of the user.

When the swept axe is broken, it will drop a new head item with all enchantments preserved. This head can be used once again at a smithing table. This is why the head is so expensive as far as weapons go, you can keep reusing it forever. This behavior can be disabled in the server config, though the recipes will not change.

Despite being an axe, the swept axe does not work as a tool. I may change this later.

When hitting 3 or more mobs with a sweeping attack, there will be a screenshake effect applied. This is reduced by distortion effects in the settings and can be outright disabled in the client config.

## Enchantments
### Vanilla Enchantments
The swept axe can receive all damage enchantments from vanilla (Sharpness, Smite, etc), Looting, Unbreaking, and Mending in addition to its unique enchantments.
### Butchery
This is a damage enchantment which increases damage dealt to pig-like entites (for datapack makers, this is #clash:porky_entities). Damage is increased by 15% for each level, which is different from normal damage enchantments, usually giving a flat damage bonus. For most purposes you can assume the axe does +1 damage for each level though.

In addition, each level adds a 50% chance to drop a porkchop when killing affected entities. These extra pork chops are identified with a small particle effect.

This is an uncommon enchantment with 4 levels, and is incompatible with other damage enchantments.
### Rampage
This enchantment increases attack speed for a short duration after killing an enemy. This buff stacks and resets its duration each time you get a kill. The effect duration starts at 30 ticks (1.5 seconds) and is increased by 20 ticks for each level of the enchantment. Attack speed gets faster with each stack of the effect.

This is a rare enchantment with 3 levels.
### Retaliation
Retaliation makes the user do more damage after being attacks. If you are holding the axe, taking damage grants you one stack of Retaliation for 20 seconds. This effect deals +2 damage per level and all stacks are consumed once an attack is landed.

This is a common enchantment with 4 levels.

# Developer Thoughts
The Swept Axe was conceived a very long time ago (early 2021), so I don't fully recall what inspired it. When I finally got around to making it, I went for an aggressive, barbarian sort of feeling. I wanted the axe to feel brutal. I think it mostly worked, though I find it somewhat uninteresting.

For the longest time, it wasn't able to get sharpness, out of fear that the sweep attack would trivialize most combat scenarios if it did any more damage. To be honest, I think it feels underwhelming to use even with them due to the swing speed. But increasing it would pose some balance issues. Maybe the whole thing needs retuning and some sort of new enchantment I can't think of right now, maybe it's only a few tweaks away from being fine.

Of the Clash weapons, I think this one is easily the weakest contender. Not that it's terrible, I think Butchery granting extra pork drops is particularly novel, and the weapon does lend itself to Nether endeavors decently well. I like the screenshake and swing animation effects too. But the weapon feels... lacking. I hate to make comparisons like this, especially as the developer, but I feel like the Greatblade does everything the swept axe wanted to do, but better. 