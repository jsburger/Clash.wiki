## Intro
The Greatblade is a unique weapon featuring two distinct attacks, a left click which inflicts a stun, and a devastating charge attack with high damage.

![image](https://github.com/user-attachments/assets/3ee7d25a-be6a-4285-bfe8-dacf89d9e585)

![image](https://github.com/user-attachments/assets/2cd080b8-7c33-4e18-8c54-899d294aedbe)

This is a temporary recipe for sure. I want to have wither skeletons spawn holding them in Nether fortresses.

## Mechanics
The greatblade is very slow, and deals low damage, but upon a normal attack the target is inflicted with Staggered for 25 ticks (1.25 seconds). Staggered forces a creature to walk backwards for the duration.

When charged, you can unleash a large swing which deals 10 damage by default. This swing is a short lived projectile with a large (3x3x3) hitbox. The swing can hit any amount of entities, and should ignore tamed pets of the owner. The swing cannot be held forever, and will activate automatically. The player takes a small step forward when swinging.

## Enchantments
### Vanilla Enchantments
The greatblade can receive Mending, Looting, and Unbreaking in addition to its unique enchantments.
### Sailing
Sailing makes the player rapidly slide forward while charging the heavy swing of the greatblade. The sliding speed can be adjusted by holding forward or backwards.

This is an uncommon enchantment with 1 level.
### Crushing
Crushing makes the normal attack of the greatblade inflict Staggered for 50% longer per level. The staggered target will also move back slower for each level.

This is a common enchantment with 2 levels, and is incompatible with Thrum.
### Executioner
Executioner adds 5 damage to the charge attack of the greatblade, and reduces the size of the slash to 1x1x3.

This is a very rare enchantment with 1 level.
### Thrum
When landing a normal attack, the greatblade will start glowing blue and Thrum will be active. Your next charge attack will deal 2 addtional damage per level of Thrum. To clarify, this does not stack with itself, it only takes one hit to get the maximum damage bonus.

This is a common enchantment with 4 levels, and is incompatible with Crushing.
### Whirling
Whirling increases the lifetime of the charge attack's projectile, increasing its range by 20% per level.

This is a common enchantment with 2 levels.

# Developer Thoughts
The Greatblade was inspired by a [drawing on twitter](https://twitter.com/LucianoRomanJr/status/1489751797950337024?s=20&t=1mZcjC6pIrNxwBwFirYt2A). I remember seeing this and not thinking much of it, but it crept up on me a few days later and I designed the whole weapon at once. The implementation in the mod now is borderline unchanged from that [original concept](https://media.discordapp.net/attachments/811735071107055636/941155037516791868/unknown.png?ex=67bc7eae&is=67bb2d2e&hm=9edfaf6756c74d0cced5070d6afd189edfa391840a2f49f704a867b31504afe8&=&format=webp&quality=lossless&width=501&height=541). I'm quite pleased with it.

As a design, I wanted the greatblade to feel... cumbersome? It is a sword designed for something larger than the player. It is slow and heavy and doesn't get any faster. I think this is more or less achieved, and silly enchantments like Sailing really give it something to talk about. I'm fond of the combo innate to its stun and charge attack, and tried to design the enchantments around that. That's why Crushing and Thrum are exclusive, you have to pick if you want consistency or raw damage. Though I do feel the charge attack is a bit too quick and the hilt attack is a bit too slow.

Over all, I think this is my favorite Clash weapon. I think it sells its fantasy effectively and is an interesting addition to the game, all while maintaining the general level of subtlety that I wanted Clash to have.