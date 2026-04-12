A **Spectral Bottle** is a non-stackable, utility item that when thrown, makes mobs within 25 blocks glow for 20 seconds. It can also blind and damage mobs directly hit by it or very close to it when it flashes.




| STATS                     |    |  
|---------------------------|----|
| Stack Size                | 1 | 
| * Glowing Duration|  20 seconds  |  
| * Glowing Radius| 25 blocks  |  
| Blindness Duration|  2 seconds|    
| Damage | 3 (**1.5** <img width="12" src="https://github.com/user-attachments/assets/60cb933f-578a-495e-a5c3-2818024051b3" />) |  
|Damage & Blindness Radius|  2.5 blocks  |  
|Item Cooldown|  1 second |  
|Detonation|  15 ticks *(0.75 seconds)*|   
|Ingame lore | *"Releases a powerful light, making mobs nearby glow"*|
|Dispensers|  ✓ Can Dispense|  


\* *Standard stats not including modification by invisibility or sneaking*

<img width="128" height="" alt="image" src="https://github.com/user-attachments/assets/50b44242-0874-43c4-9357-65c9c66050fa" />


# Obtaining

## Craft
Craft with the following recipe:


<img width="512" height="" alt="image" src="https://github.com/user-attachments/assets/72056277-7795-4009-9962-e505a4bd2cf6" />

## Chest Loot

Spectral bottles can also be found somewhat commonly in the following chest/container loot

```abandoned_mineshaft
ancient_city
bastion_treasure
simple_dungeon

forsaken:junk/jewels
structory:library/high
```


# Glowing Duration/Range Calculation

Glowing range and duration is influenced by whether the player inflicted glowing uses invisibility, invisibility and armor pieces, and sneaking.

**Glowing Duration**
- Default: 20 seconds
- Subtracts 8 seconds if sneaking 
- If invisible, overrides to 3 seconds
- If invisible and with 1 or 0 armor pieces, 2 seconds

**Glowing Range**
- Default: 25 blocks
- While invisible: for every empty armor slot, subtract 5 blocks

<img width="1000" height="" alt="image" src="https://github.com/user-attachments/assets/1b36dfee-ef20-4042-9c4d-fbcfbf39bfbb" />

