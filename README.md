# Dreambound models

Free, self-contained `.glb` models (no external textures, no Draco) for the Dreambound game.
All models are **CC0 1.0 (public domain)**, created by [Quaternius](https://quaternius.com) and
redistributed via [Poly Pizza](https://poly.pizza). Credit is not required but appreciated.
License text: https://creativecommons.org/publicdomain/zero/1.0/

`lysandra.glb` is a modified copy of "Hooded Adventurer" (hood removed, recolored). Modifications are also CC0.

Notes: models face **+Z** (glTF default). Dreambound expects **-Z**, so wrap in `<group rotation={[0, Math.PI, 0]}>`.
Clip names below omit the `CharacterArmature|` / `HumanArmature|` / `AnimalArmature|` prefix that exists in the files; exact names are in `manifest.json`.

| File | Role | Source | Size | Triangles | Animation clips |
|---|---|---|---|---|---|
| `lysandra.glb` | Lysandra (player) | [Hooded Adventurer by Quaternius](https://poly.pizza/m/y9KWOVG21R) | 1295 KB | 6724 | Death, Gun_Shoot, HitRecieve, HitRecieve_2, Idle, Idle_Gun, Idle_Gun_Pointing, Idle_Gun_Shoot, Idle_Neutral, Idle_Sword, Interact, Kick_Left, Kick_Right, Punch_Left, Punch_Right, Roll, Run, Run_Back, Run_Left, Run_Right, Run_Shoot, Sword_Slash, Walk, Wave |
| `npc_woman_villager.glb` | Female villager NPC | [Animated Woman by Quaternius](https://poly.pizza/m/qJ2gsTUBHL) | 1495 KB | 6424 | Death, Gun_Shoot, HitRecieve, HitRecieve_2, Idle, Idle_Gun, Idle_Gun_Pointing, Idle_Gun_Shoot, Idle_Neutral, Idle_Sword, Interact, Kick_Left, Kick_Right, Punch_Left, Punch_Right, Roll, Run, Run_Back, Run_Left, Run_Right, Run_Shoot, Sword_Slash, Walk, Wave |
| `npc_woman_dress.glb` | Female villager NPC (dress) | [Woman in Dress by Quaternius](https://poly.pizza/m/zMyPlQXBzq) | 470 KB | 1786 | Female_Clapping, Female_Death, Female_Idle, Female_Jump, Female_Punch, Female_Run, Female_RunningJump, Female_Sitting, Female_Standing, Female_SwordSlash, Female_Walk |
| `npc_man_villager.glb` | Male villager NPC | [Man by Quaternius](https://poly.pizza/m/HMnuH5geEG) | 482 KB | 1852 | Man_Clapping, Man_Death, Man_Idle, Man_Jump, Man_Punch, Man_Run, Man_RunningJump, Man_Sitting, Man_Standing, Man_SwordSlash, Man_Walk |
| `npc_farmer.glb` | Farmer / merchant NPC | [Farmer by Quaternius](https://poly.pizza/m/7pn3R6hPvE) | 1338 KB | 5476 | Death, Gun_Shoot, HitRecieve, HitRecieve_2, Idle, Idle_Gun, Idle_Gun_Pointing, Idle_Gun_Shoot, Idle_Neutral, Idle_Sword, Interact, Kick_Left, Kick_Right, Punch_Left, Punch_Right, Roll, Run, Run_Back, Run_Left, Run_Right, Run_Shoot, Sword_Slash, Walk, Wave |
| `brigand_soldier.glb` | Brigand / soldier enemy (male) | [Adventurer by Quaternius](https://poly.pizza/m/5EGWBMpuXq) | 1899 KB | 10198 | Death, Gun_Shoot, HitRecieve, HitRecieve_2, Idle, Idle_Gun, Idle_Gun_Pointing, Idle_Gun_Shoot, Idle_Neutral, Idle_Sword, Interact, Kick_Left, Kick_Right, Punch_Left, Punch_Right, Roll, Run, Run_Back, Run_Left, Run_Right, Run_Shoot, Sword_Slash, Walk, Wave |
| `npc_noble_king.glb` | Noble / lord NPC (has crown) | [King by Quaternius](https://poly.pizza/m/I1gTjmuK2m) | 1957 KB | 11100 | Death, Gun_Shoot, HitRecieve, HitRecieve_2, Idle, Idle_Gun, Idle_Gun_Pointing, Idle_Gun_Shoot, Idle_Neutral, Idle_Sword, Interact, Kick_Left, Kick_Right, Punch_Left, Punch_Right, Roll, Run, Run_Back, Run_Left, Run_Right, Run_Shoot, Sword_Slash, Walk, Wave |
| `wolf.glb` | Wolf / Greymane (scale up + recolor for boss) | [Wolf by Quaternius](https://poly.pizza/m/P1gU3Qkr9r) | 964 KB | 1962 | Attack, Death, Eating, Gallop, Gallop_Jump, Idle_HitReact_Left, Idle_HitReact_Right, Jump_ToIdle, Walk, Idle_2_HeadLow, Idle_2, Idle |
| `fox.glb` | Fox (ambient wildlife) | [Fox by Quaternius](https://poly.pizza/m/Bc97C66HKi) | 938 KB | 1848 | Attack, Death, Eating, Gallop, Gallop_Jump, Idle_HitReact_Left, Idle_HitReact_Right, Jump_ToIdle, Walk, Idle_2_HeadLow, Idle_2, Idle |
| `deer.glb` | Deer (ambient wildlife) | [Deer by Quaternius](https://poly.pizza/m/T6Cs7tmMHJ) | 984 KB | 2096 | Attack_Headbutt, Attack_Kick, Death, Eating, Gallop, Gallop_Jump, Idle_HitReact_Left, Idle_HitReact_Right, Jump_toIdle, Walk, Idle_Headlow, Idle_2, Idle |
| `stag.glb` | Stag (ambient wildlife) | [Stag by Quaternius](https://poly.pizza/m/tQdzbZ1Cmw) | 1020 KB | 3667 | Attack_Headbutt, Attack_Kick, Death, Eating, Gallop, Gallop_Jump, Idle_HitReact_Left, Idle_HitReact_Right, Jump_toIdle, Walk, Idle_Headlow, Idle_2, Idle |
| `horse.glb` | Horse / Black Mare mount | [Horse by Quaternius](https://poly.pizza/m/qvTrSG9pZF) | 1082 KB | 2182 | Attack_Headbutt, Attack_Kick, Death, Eating, Gallop_Jump, Gallop, Idle_HitReact_Left, Idle_HitReact_Right, Jump_toIdle, Walk, Idle_Headlow, Idle_2, Idle |
| `rat.glb` | Rat (L4 enemy) | [Rat by Quaternius](https://poly.pizza/m/iltq5bVNaV) | 538 KB | 4004 | Rat_Attack, Rat_Death, Rat_Idle, Rat_Jump, Rat_Run, Rat_Walk |
| `snake.glb` | Snake (L4 enemy) | [Snake by Quaternius](https://poly.pizza/m/x9x0viZs8V) | 212 KB | 1618 | Snake_Attack, Snake_Idle, Snake_Jump, Snake_Walk |
| `spider.glb` | Spider enemy | [Spider by Quaternius](https://poly.pizza/m/yRYJiAJyiM) | 438 KB | 2712 | Spider_Attack, Spider_Death, Spider_Idle, Spider_Jump, Spider_Walk |
