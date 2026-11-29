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

## Environment, props and cave pieces (`env/`)
All CC0 1.0 by Quaternius via Poly Pizza; textures downscaled to 512px max. Native units vary, so scale each in code to the target size. Doors on houses face +Z.

| File | Source | Size | Tris | Native W x H x D | Clips |
|---|---|---|---|---|---|
| `env/bat.glb` | [Bat by Quaternius](https://poly.pizza/m/hNO9XvjlKa) | 171 KB | 1046 | 3.36 x 4.64 x 2.80 | Bat_Attack, Bat_Attack2, Bat_Death, Bat_Flying, Bat_Hit |
| `env/bush_berries.glb` | [Bush with Berries by Quaternius](https://poly.pizza/m/TSbIxkDtxF) | 44 KB | 795 | 1.34 x 1.13 x 1.33 | - |
| `env/bush_leafy.glb` | [Bush by Quaternius](https://poly.pizza/m/ooG6CkLyE8) | 118 KB | 360 | 2.07 x 1.19 x 2.07 | - |
| `env/cart_broken.glb` | [Broken Cart by Quaternius](https://poly.pizza/m/NBDHe8J7f9) | 56 KB | 1432 | 4.10 x 3.40 x 3.86 | - |
| `env/cart_market.glb` | [Cart by Quaternius](https://poly.pizza/m/l7bDe7ak6j) | 105 KB | 2659 | 0.46 x 0.80 x 0.93 | - |
| `env/cave_crystal.glb` | [Crystal by Quaternius](https://poly.pizza/m/nBlnK8G6xw) | 14 KB | 264 | 0.76 x 0.82 x 0.78 | - |
| `env/cave_crystal_big.glb` | [Big Crystal by Quaternius](https://poly.pizza/m/pf5lzmgr2J) | 29 KB | 590 | 1.48 x 1.65 x 1.48 | - |
| `env/cave_crystals_pink.glb` | [Mineral by Quaternius](https://poly.pizza/m/STixpWYaTd) | 73 KB | 896 | 0.59 x 0.45 x 0.56 | - |
| `env/cave_mushrooms.glb` | [Mushroom by Quaternius](https://poly.pizza/m/aOW08oSrd4) | 503 KB | 880 | 0.56 x 0.46 x 0.78 | - |
| `env/cave_stalagmite.glb` | [Mountain by Quaternius](https://poly.pizza/m/XY4ej3Zg3I) | 45 KB | 628 | 1.08 x 1.91 x 1.10 | - |
| `env/chest_animated.glb` | [Chest by Quaternius](https://poly.pizza/m/eEcIqgJzJ1) | 381 KB | 7942 | 2.14 x 1.57 x 3.51 | Chest_Close, Chest_Open |
| `env/chest_iron.glb` | [Chest Closed by Quaternius](https://poly.pizza/m/AngpV0HxD8) | 101 KB | 1636 | 1.39 x 0.88 x 0.89 | - |
| `env/chest_wood.glb` | [Wood Chest by Quaternius](https://poly.pizza/m/YyAS0OHd4i) | 127 KB | 2914 | 1.84 x 1.91 x 1.99 | - |
| `env/chest_wood_open.glb` | [Chest Open by Quaternius](https://poly.pizza/m/8kjEXzHC0S) | 127 KB | 2914 | 1.84 x 2.80 x 2.51 | - |
| `env/grass_tall.glb` | [Tall Grass by Quaternius](https://poly.pizza/m/JSIYtscPmP) | 61 KB | 326 | 0.90 x 1.87 x 0.99 | - |
| `env/grass_tuft.glb` | [Grass by Quaternius](https://poly.pizza/m/UGTOzcO3P2) | 151 KB | 574 | 1.84 x 0.51 x 0.50 | - |
| `env/grass_wispy.glb` | [Grass Wispy by Quaternius](https://poly.pizza/m/Msr9zx66VU) | 70 KB | 494 | 1.32 x 1.07 x 1.21 | - |
| `env/house_hut.glb` | [House by Quaternius](https://poly.pizza/m/L7h0SjZX2K) | 56 KB | 1028 | 0.87 x 0.76 x 1.17 | - |
| `env/house_stone.glb` | [Fantasy House by Quaternius](https://poly.pizza/m/he3p42mUTH) | 154 KB | 3024 | 1.94 x 1.07 x 2.12 | - |
| `env/house_tile.glb` | [House by Quaternius](https://poly.pizza/m/RSwoYSLblu) | 152 KB | 3504 | 1.11 x 0.95 x 1.17 | - |
| `env/house_timber_1.glb` | [House by Quaternius](https://poly.pizza/m/nihGGju7DW) | 74 KB | 1548 | 0.89 x 0.95 x 0.81 | - |
| `env/house_timber_2.glb` | [House by Quaternius](https://poly.pizza/m/oJJIRwv6Bo) | 104 KB | 2336 | 0.89 x 0.77 x 0.86 | - |
| `env/pine_1.glb` | [Pine by Quaternius](https://poly.pizza/m/igSu0cPoBz) | 882 KB | 1646 | 6.42 x 8.72 x 6.22 | - |
| `env/pine_2.glb` | [Pine by Quaternius](https://poly.pizza/m/Zt62gceKXZ) | 953 KB | 3648 | 5.73 x 7.38 x 5.22 | - |
| `env/rock_1.glb` | [Rock by Quaternius](https://poly.pizza/m/RtLRqYjfMs) | 23 KB | 632 | 0.62 x 0.57 x 0.70 | - |
| `env/rock_2.glb` | [Rock by Quaternius](https://poly.pizza/m/6cytS1cPiL) | 28 KB | 709 | 0.76 x 0.71 x 0.75 | - |
| `env/rock_3.glb` | [Rock Medium by Quaternius](https://poly.pizza/m/s1OJ3bBzqc) | 506 KB | 342 | 3.23 x 2.26 x 2.99 | - |
| `env/rock_4.glb` | [Rock Large by Quaternius](https://poly.pizza/m/54jZKTAt5p) | 15 KB | 222 | 7.67 x 3.29 x 7.33 | - |
| `env/tent.glb` | [Tent by Quaternius](https://poly.pizza/m/5Q7qIrfDxA) | 43 KB | 784 | 14.58 x 10.32 x 24.87 | - |
| `env/tree_leafy_1.glb` | [Tree by Quaternius](https://poly.pizza/m/9nvGuZlbpE) | 97 KB | 1810 | 3.73 x 5.57 x 2.26 | - |
| `env/tree_leafy_2.glb` | [Tree by Quaternius](https://poly.pizza/m/2paAm1ja4w) | 154 KB | 2888 | 1.89 x 2.48 x 2.77 | - |
| `env/tree_leafy_3.glb` | [Tree by Quaternius](https://poly.pizza/m/i4QMw4L64D) | 45 KB | 2412 | 4.27 x 5.59 x 2.64 | - |
| `env/tree_leafy_4.glb` | [Tree by Quaternius](https://poly.pizza/m/aVOxaHRPWe) | 1128 KB | 5648 | 4.46 x 7.64 x 4.28 | - |
