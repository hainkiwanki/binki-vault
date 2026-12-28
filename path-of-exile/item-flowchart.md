---
tags: []
color: "#f4dc7a"
---

# Item Flowchart

**My sword goal:** at least 450 physical DPS and +4 melee skill levels.

## 1. Quick decision flowchart

```mermaid
flowchart TD
    A[Identify item / check base] --> B{Unique?}
    B -->|Yes| C[Collection check and price check]
    B -->|No| D{Good base and item level?}
    D -->|No| E{Exceptional useful mods or valuable base?}
    E -->|No| F[Salvage or discard]
    E -->|Yes| G[Price check]
    D -->|Yes| H{Rarity?}
    H -->|Normal| I[Transmute if desired crafting base]
    H -->|Magic or rare| J{Strong useful modifiers?}
    J -->|No| K[Reforge or salvage]
    J -->|Yes| L{Useful open affix slots?}
    L -->|No| G
    L -->|Yes| M[Price check if potentially valuable]
    M --> N{Worth the next crafting cost?}
    N -->|Yes| O[Augment, Regal, Essence or Exalt]
    N -->|No| G
    O --> J
```

## 2. Two-handed swords – strict base filter

| Base | Base physical DPS |
|---|---:|
| Greatsword | 135.5 |
| Holy Longsword | 131.3 |
| Balanced Longsword | 129.7 |

- **ilvl 82+:** preferred; unlocks T1 increased physical damage.
- **ilvl 81:** keep magic items with good mods; unlocks +5 melee skills.
- **ilvl 80 or lower:** only keep exceptional rolls or valuable items.

### Target modifiers

| Modifier | T1 | T2 | T3 |
|---|---:|---:|---:|
| Increased physical damage | 170–179% | 155–169% | 135–154% |
| Hybrid physical damage + accuracy | 75–79% | 65–74% | 55–64% |
| Added physical damage | 34–51 to 58–86 | 27–41 to 46–69 | 21–32 to 36–54 |
| Melee skill levels | +5 | +4 | +3 |
| Attack speed | 26–28% | 23–25% | 20–22% |
| Critical hit chance | 57–66% | 47–56% | 37–46% |

### Sword decisions

| Situation | Action |
|---|---|
| Normal, priority base, ilvl 82+ | Transmute |
| Magic, one strong physical prefix or +4/+5 melee levels | Augment if possible; consider a suitable Greater Essence instead of a random Regal |
| Magic, T1–T2 attack speed and open prefix | Augment |
| Magic, two synergistic offensive mods | Price check; Regal or Essence only if worthwhile |
| Magic, no relevant T1–T3 offensive mods | Reforge |
| Rare, multiple strong offensive mods and useful open slots | Price check; consider targeted crafting |
| Rare, bad roll and no realistic cheap improvement | Reforge or salvage |
| Finished or corrupted item | Compare actual DPS, skills and market price |

Physical DPS = (minimum physical damage + maximum physical damage) / 2 × attacks per second.

Do not count elemental damage toward physical DPS. Compare finished weapons at equivalent quality and socket upgrades.

## 3. Other gear – what to watch for

| Gear | Desirable combinations |
|---|---|
| Body armour | High base defences, flat and % defence, hybrid defence, life, resistances |
| Helmet | Defence, life, resistances, crit or relevant skill bonuses |
| Boots | Movement speed, life, resistances, deflection or ES where relevant |
| Gloves | Relevant skill levels, attack speed, damage, life leech, resistances |
| Rings | Life, resistances, relevant damage, rarity, mana or attributes |
| Amulets | Relevant skill levels, spirit, life, attributes, damage |
| Belts | Life, resistances, useful armour/flask mods, preferably 2 charm slots |
| Jewels | Two or more modifiers that benefit the same build; roll quality matters |
| Charms | Useful trigger, charge generation, reduced charge use or good recovery |
| Caster weapons | Relevant spell levels, compatible damage, cast speed, mana where relevant |
| Other attack weapons | High relevant DPS, attack speed, crit and relevant skill bonuses |

A high tier alone does not make an item valuable. Check synergy and actual market comparisons before spending expensive currency.

## 4. Reforging checklist

- Three uncorrupted items of the same base type and rarity.
- Keep magic and rare items in separate groups.
- Result uses the lowest item level among the three inputs.
- For T1 physical sword crafting, only combine ilvl 82+ swords.
- Reforging rerolls modifiers; it does not combine the best existing mods.
- Salvage unwanted socketed or quality gear if that is more useful; otherwise discard low-value items rather than hoarding them.

**Strict mode:** keep at most two unfinished reforge candidates per base, rarity and item-level bracket. Reforge when the third drops.

## References

- [Two-hand sword modifiers](https://poe2db.tw/us/Two_Hand_Swords)
- [Weapon crafting and tier thresholds](https://conquestcapped.com/guides/path-of-exile-2/weapon-crafting/)
- [Reforging mechanics](https://www.gamesteed.org/guide/path-of-exile-2-forgemasters-bench-guide)

The decision thresholds are practical farming heuristics, not guaranteed profit calculations.
