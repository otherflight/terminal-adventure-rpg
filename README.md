# Terminal Adventure RPG

A complex text-based RPG written in pure Python (standard library only).
Explore areas, fight turn-based battles, buy gear, loot drops, level up, and defeat the Dark Lord.

## Features

- Turn-based combat: Attack / Fireball skill / Items / Flee
- Leveling system with EXP, HP, MP, ATK, DEF growth
- Equipment: weapons and armors (buy, equip, sell)
- Inventory: Potion, Ether, Elixir, Antidote
- Four areas: Village, Forest, Cave, Dark Castle
- Boss fight: Dark Lord
- Random events: chests, traps, poison fog, loot
- Poison status effect
- Save / load via JSON file (`adventure_save.json`)

## How to run

You need Python installed.

```bash
python adventure.py
```

## In-game commands (explore screen)

| Command | Action |
|---------|--------|
| `shop`  | Open village shop (Village only) |
| `m`     | Map / travel to another area |
| `f`     | Fight a random monster |
| `r`     | Rest at inn (15g, full HP/MP, cure poison) |
| `i`     | Show status & inventory |
| `save`  | Save game |
| `q`     | Save and quit |

## Battle commands

- `Attack` — normal strike
- `Skill` — Fireball, costs 8 MP
- `Item` — use a potion / ether / elixir / antidote
- `Flee` — run away (not allowed vs boss)

## Goal

Travel from the Village → Forest → Cave → Dark Castle and defeat the **Dark Lord** to win.

## Files

- `adventure.py` — the game
- `adventure_save.json` — auto-created when you save
