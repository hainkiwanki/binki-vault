---
tags: []
color: "#f4dc7a"
---

:::tip
Problem: 
Only award XP the first time an item is disassembled.
Don't let players repeatedly assemble/disassemble the same item.
Don't award XP for repairing the same item over and over.
Solution:
First time craft	125% XP
X crafts	100% XP
First disassemble	115% XP
X disassembles	33% XP
Disassemble material return	50%
Repairs	1-2% XP
:::

# EXP curve

EXP needed to complete each level, from level 1 to 100. The Grandmaster level is a flat 75,000. Levels 1 to 99 add up to **1,973,913** EXP, and **2,048,913** EXP including level 100.

## Stages

| Stage | BaseExp | Levels | Stage multiplier | Total EXP in stage | Info |
|---|---:|---|---:|---:|---|
| Beginner | 100 | 1 - 10 | 1 | 5,500 | Learning basics |
| Apprentice | 130 | 11 - 25 | 1.01 | 38,057 | Becoming competent |
| Journeyman | 180 | 26 - 50 | 1.01 | 195,809 | Years of practice |
| Expert | 250 | 51 - 80 | 1.02 | 679,260 | Becoming the best |
| Master | 510 | 81 - 99 | 1.02 | 1,055,287 | Polish your skill |
| Grandmaster | 75,000 | 100 | - | 75,000 | Number 1 |

## Formula

For a level `L` inside a stage that starts at level `StartLvl`:

```
EXP(L) = round( BaseExp * L * StageMultiplier ^ (L - StartLvl) )
```

- `BaseExp * L` is a straight line, so the first level of every stage costs exactly `BaseExp * StartLvl`.
- `StageMultiplier ^ (L - StartLvl)` compounds by 1% or 2% per level inside the stage and resets to 1 when the next stage starts.
- Beginner has a multiplier of 1, so it is plain `100 * L`.
- Grandmaster (level 100) is a fixed 75,000.
- This formula reproduces all 100 values in the original table exactly.

Worked examples:

| Level | Calculation | EXP |
|---:|---|---:|
| 12 | 130 * 12 * 1.01^1 = 1,575.6 | 1,576 |
| 25 | 130 * 25 * 1.01^14 = 3,735.8 | 3,736 |
| 52 | 250 * 52 * 1.02^1 = 13,260 | 13,260 |
| 99 | 510 * 99 * 1.02^18 = 72,112 | 72,112 |

## Graphs

### EXP per level

The curve is a sawtooth: each new stage jumps up, then climbs slowly. Level 100 is a 75,000 spike.

```mermaid
xychart-beta
    title "EXP needed per level"
    x-axis "Level" 1 --> 100
    y-axis "EXP" 0 --> 80000
    line [100, 200, 300, 400, 500, 600, 700, 800, 900, 1000, 1430, 1576, 1724, 1875, 2029, 2186, 2346, 2509, 2675, 2844, 3016, 3191, 3369, 3551, 3736, 4680, 4909, 5141, 5378, 5619, 5865, 6114, 6368, 6627, 6890, 7158, 7430, 7707, 7989, 8276, 8568, 8865, 9167, 9473, 9786, 10103, 10426, 10754, 11088, 11428, 12750, 13260, 13785, 14326, 14883, 15457, 16048, 16656, 17282, 17926, 18590, 19272, 19975, 20698, 21442, 22207, 22994, 23804, 24637, 25494, 26376, 27282, 28214, 29173, 30158, 31172, 32213, 33284, 34385, 35517, 41310, 42656, 44040, 45462, 46923, 48425, 49968, 51553, 53182, 54855, 56574, 58339, 60153, 62016, 63929, 65894, 67912, 69984, 72112, 75000]
```

### Cumulative EXP

```mermaid
xychart-beta
    title "Cumulative EXP"
    x-axis "Level" 1 --> 100
    y-axis "EXP" 0 --> 2100000
    line [100, 300, 600, 1000, 1500, 2100, 2800, 3600, 4500, 5500, 6930, 8506, 10230, 12105, 14134, 16320, 18666, 21175, 23850, 26694, 29710, 32901, 36270, 39821, 43557, 48237, 53146, 58287, 63665, 69284, 75149, 81263, 87631, 94258, 101148, 108306, 115736, 123443, 131432, 139708, 148276, 157141, 166308, 175781, 185567, 195670, 206096, 216850, 227938, 239366, 252116, 265376, 279161, 293487, 308370, 323827, 339875, 356531, 373813, 391739, 410329, 429601, 449576, 470274, 491716, 513923, 536917, 560721, 585358, 610852, 637228, 664510, 692724, 721897, 752055, 783227, 815440, 848724, 883109, 918626, 959936, 1002592, 1046632, 1092094, 1139017, 1187442, 1237410, 1288963, 1342145, 1397000, 1453574, 1511913, 1572066, 1634082, 1698011, 1763905, 1831817, 1901801, 1973913, 2048913]
```

### Stage jumps

| From | To | Before | After | Change |
|---|---|---:|---:|---:|
| 10 | 11 | 1,000 | 1,430 | +43% |
| 25 | 26 | 3,736 | 4,680 | +25% |
| 50 | 51 | 11,428 | 12,750 | +12% |
| 80 | 81 | 35,517 | 41,310 | +16% |
| 99 | 100 | 72,112 | 75,000 | +4% |

## Full table

`EXP` is the cost of that level. `Total` is the sum of every level up to and including it.

| Level | Stage | EXP | Total |
|---:|---|---:|---:|
| 1 | Beginner | 100 | 100 |
| 2 | Beginner | 200 | 300 |
| 3 | Beginner | 300 | 600 |
| 4 | Beginner | 400 | 1,000 |
| 5 | Beginner | 500 | 1,500 |
| 6 | Beginner | 600 | 2,100 |
| 7 | Beginner | 700 | 2,800 |
| 8 | Beginner | 800 | 3,600 |
| 9 | Beginner | 900 | 4,500 |
| 10 | Beginner | 1,000 | 5,500 |
| 11 | Apprentice | 1,430 | 6,930 |
| 12 | Apprentice | 1,576 | 8,506 |
| 13 | Apprentice | 1,724 | 10,230 |
| 14 | Apprentice | 1,875 | 12,105 |
| 15 | Apprentice | 2,029 | 14,134 |
| 16 | Apprentice | 2,186 | 16,320 |
| 17 | Apprentice | 2,346 | 18,666 |
| 18 | Apprentice | 2,509 | 21,175 |
| 19 | Apprentice | 2,675 | 23,850 |
| 20 | Apprentice | 2,844 | 26,694 |
| 21 | Apprentice | 3,016 | 29,710 |
| 22 | Apprentice | 3,191 | 32,901 |
| 23 | Apprentice | 3,369 | 36,270 |
| 24 | Apprentice | 3,551 | 39,821 |
| 25 | Apprentice | 3,736 | 43,557 |
| 26 | Journeyman | 4,680 | 48,237 |
| 27 | Journeyman | 4,909 | 53,146 |
| 28 | Journeyman | 5,141 | 58,287 |
| 29 | Journeyman | 5,378 | 63,665 |
| 30 | Journeyman | 5,619 | 69,284 |
| 31 | Journeyman | 5,865 | 75,149 |
| 32 | Journeyman | 6,114 | 81,263 |
| 33 | Journeyman | 6,368 | 87,631 |
| 34 | Journeyman | 6,627 | 94,258 |
| 35 | Journeyman | 6,890 | 101,148 |
| 36 | Journeyman | 7,158 | 108,306 |
| 37 | Journeyman | 7,430 | 115,736 |
| 38 | Journeyman | 7,707 | 123,443 |
| 39 | Journeyman | 7,989 | 131,432 |
| 40 | Journeyman | 8,276 | 139,708 |
| 41 | Journeyman | 8,568 | 148,276 |
| 42 | Journeyman | 8,865 | 157,141 |
| 43 | Journeyman | 9,167 | 166,308 |
| 44 | Journeyman | 9,473 | 175,781 |
| 45 | Journeyman | 9,786 | 185,567 |
| 46 | Journeyman | 10,103 | 195,670 |
| 47 | Journeyman | 10,426 | 206,096 |
| 48 | Journeyman | 10,754 | 216,850 |
| 49 | Journeyman | 11,088 | 227,938 |
| 50 | Journeyman | 11,428 | 239,366 |
| 51 | Expert | 12,750 | 252,116 |
| 52 | Expert | 13,260 | 265,376 |
| 53 | Expert | 13,785 | 279,161 |
| 54 | Expert | 14,326 | 293,487 |
| 55 | Expert | 14,883 | 308,370 |
| 56 | Expert | 15,457 | 323,827 |
| 57 | Expert | 16,048 | 339,875 |
| 58 | Expert | 16,656 | 356,531 |
| 59 | Expert | 17,282 | 373,813 |
| 60 | Expert | 17,926 | 391,739 |
| 61 | Expert | 18,590 | 410,329 |
| 62 | Expert | 19,272 | 429,601 |
| 63 | Expert | 19,975 | 449,576 |
| 64 | Expert | 20,698 | 470,274 |
| 65 | Expert | 21,442 | 491,716 |
| 66 | Expert | 22,207 | 513,923 |
| 67 | Expert | 22,994 | 536,917 |
| 68 | Expert | 23,804 | 560,721 |
| 69 | Expert | 24,637 | 585,358 |
| 70 | Expert | 25,494 | 610,852 |
| 71 | Expert | 26,376 | 637,228 |
| 72 | Expert | 27,282 | 664,510 |
| 73 | Expert | 28,214 | 692,724 |
| 74 | Expert | 29,173 | 721,897 |
| 75 | Expert | 30,158 | 752,055 |
| 76 | Expert | 31,172 | 783,227 |
| 77 | Expert | 32,213 | 815,440 |
| 78 | Expert | 33,284 | 848,724 |
| 79 | Expert | 34,385 | 883,109 |
| 80 | Expert | 35,517 | 918,626 |
| 81 | Master | 41,310 | 959,936 |
| 82 | Master | 42,656 | 1,002,592 |
| 83 | Master | 44,040 | 1,046,632 |
| 84 | Master | 45,462 | 1,092,094 |
| 85 | Master | 46,923 | 1,139,017 |
| 86 | Master | 48,425 | 1,187,442 |
| 87 | Master | 49,968 | 1,237,410 |
| 88 | Master | 51,553 | 1,288,963 |
| 89 | Master | 53,182 | 1,342,145 |
| 90 | Master | 54,855 | 1,397,000 |
| 91 | Master | 56,574 | 1,453,574 |
| 92 | Master | 58,339 | 1,511,913 |
| 93 | Master | 60,153 | 1,572,066 |
| 94 | Master | 62,016 | 1,634,082 |
| 95 | Master | 63,929 | 1,698,011 |
| 96 | Master | 65,894 | 1,763,905 |
| 97 | Master | 67,912 | 1,831,817 |
| 98 | Master | 69,984 | 1,901,801 |
| 99 | Master | 72,112 | 1,973,913 |
| 100 | Grandmaster | 75,000 | 2,048,913 |

