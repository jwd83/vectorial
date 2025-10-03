# Vectorial 🚀

**Abstract Space Shooter with Primitive Geometry**

A modern take on classic space shoot-'em-ups like Galaga and R-Type, featuring:
- **Pure geometric design** using only SVG primitives (circles, rectangles, triangles, lines)
- **Transformative power-ups** that fundamentally change gameplay
- **Expressive animations** that give personality to simple shapes
- **Roguelike progression** with meaningful synergies

## 🎮 Play Now

**[Click here to play the prototype!](vectorial_playable_prototype.html)** 

Simply download and open `vectorial_playable_prototype.html` in your browser.

### Controls
- **WASD / Arrow Keys**: Move your ship
- **SPACE**: Shoot (hold for continuous fire)
- **ESC**: Pause game

## ✨ Features

### Current Implementation
- ✅ **Triangle Fighter** - Angular ship with pulsing engines
- ✅ **Three Enemy Types** - Triangle drones, square turrets, circle seekers
- ✅ **Beam Splitter** - Triple-shot power-up
- ✅ **Orbital Cannons** - Rotating satellite weapons
- ✅ **Particle Effects** - Geometric explosion animations
- ✅ **Collision System** - Precise hit detection
- ✅ **Score Tracking** - Points for enemy destruction

### Planned Features
- 🔄 **Additional Ship Types** - Circuit Cruiser (rectangle), The Orbital (circle)
- 🔄 **More Power-ups** - Vector Dash, Gravity Well, Time Dilation
- 🔄 **Synergy System** - Power-up combinations create new abilities
- 🔄 **Roguelike Progression** - Meta-upgrades between runs
- 🔄 **Boss Battles** - Complex multi-stage geometric bosses
- 🔄 **Formation Patterns** - Advanced enemy movement algorithms

## 🎨 Design Philosophy

**Vectorial** proves that compelling visuals don't require complex art assets. Using only primitive SVG shapes:
- **High contrast neon colors** provide excellent readability
- **Geometric animations** create fluid, expressive movement
- **Scalable vector graphics** work perfectly at any resolution
- **Minimal file sizes** enable instant loading and prototyping

## 📁 Project Structure

```
vectorial/
├── README.md                          # This file
├── vectorial_game_design.md          # Complete design document
├── vectorial_prototype.html          # Visual showcase (static)
├── vectorial_playable_prototype.html # Playable game prototype
└── assets/                           # (Future: SVG components)
```

## 🛠️ Development

### Tech Stack
- **HTML5 Canvas** for rendering
- **Pure JavaScript** for game logic
- **SVG** for all visual assets
- **CSS animations** for effects

### Getting Started
1. Clone this repository
2. Open `vectorial_playable_prototype.html` in your browser
3. Start modifying the code - no build process required!

### Adding New Power-ups
```javascript
// Example: Adding a new power-up
case 'gravity-well':
    this.hasGravityWell = true;
    this.powerUpNames.push('Gravity Well');
    break;
```

### Creating New Enemy Types
```javascript
// Example: Adding a hexagon enemy
case 'hexagon':
    this.drawHexagonEnemy(enemy.x, enemy.y, '#ff44ff');
    break;
```

## 🎯 Core Mechanics

### Power-up System
Power-ups transform gameplay rather than just boosting stats:
- **Beam Splitter** - Shots branch into multiple beams
- **Orbital Cannons** - Satellite weapons provide constant firepower
- **Vector Dash** - Teleport through geometric space
- **Phase Artillery** - Shots pass through obstacles

### Synergy Combinations
- **Beam Splitter + Ricochet Matrix** = Screen-filling laser light show
- **Orbital Cannons + Gravity Well** = Shots curve toward enemies
- **Vector Dash + Time Dilation** = Precise movement in slow motion

## 🎵 Audio Vision

Future audio implementation will use:
- **Procedural sound generation** based on geometric properties
- **Each shape type** has its unique audio signature
- **Power-up combinations** create harmonic intervals
- **Dynamic soundtrack** responds to player actions

## 🤝 Contributing

This project is perfect for:
- **Game developers** learning HTML5 Canvas
- **Students** studying geometric algorithms
- **Designers** exploring minimalist aesthetics
- **Anyone** who loves classic arcade games

Feel free to:
- Add new power-ups
- Create enemy formations
- Implement visual effects
- Enhance the progression system

## 📄 License

MIT License - Feel free to use this code in your own projects!

---

**Built with ❤️ for the love of geometric perfection and classic arcade action.**

*Vectorial - Where primitive shapes become extraordinary experiences.*