
# MOBA GUI Game

A turn-based mobile RPG battle game built with Pygame Zero, designed for tablet play in portrait mode.

## Features

- **Hero Combat System**: Attack, skill casting, and healing mechanics
- **Enemy AI**: Intelligent decision-making based on health and mana
- **Touch Controls**: Three action buttons optimized for tablet screens
- **Real-time UI**: Dynamic health/mana bars and battle messages
- **Visual Feedback**: Color-coded elements for heroes, actions, and game states

## Requirements

Pydroid 3 (Android) with pgzero installed:
```
Settings → Pip → Install pgzero
```

## Game Mechanics

| Action | Effect |
|--------|--------|
| **普攻** (Attack) | 12 base damage with ±1 variance |
| **技能** (Skill) | 35 base damage (costs 15 mana) |
| **回血** (Heal) | Restore 10-20 HP (costs 8 mana) |

## Controls

- Tap **Green Button** (Normal Attack)
- Tap **Yellow Button** (Skill)
- Tap **Blue Button** (Heal)

## Game Layout

- **Player**: Bottom hero (blue), 120 HP / 60 mana
- **Enemy**: Top hero (red), 90 HP / 90 mana
- **Screen**: 400×600px (tablet portrait)

## Running the Game

```bash
python moba_gui.py
```
