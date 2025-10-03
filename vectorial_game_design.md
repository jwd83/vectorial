# Vectorial - Abstract Space Shooter Game Design Document
*Ready-to-Prototype Edition with Complete SVG Assets*

## Game Overview
**Vectorial** is a 2D space shoot-'em-up that combines the fast-paced action of classic games like Galaga and R-Type with modern roguelike progression. Everything is rendered using primitive SVG shapes (circles, rectangles, triangles, lines) to create an abstract but visually striking aesthetic reminiscent of Cuphead's expressive style.

## Core Gameplay Loop
1. **Fast-paced shooting** - Constant action with responsive controls
2. **Enemy wave dodging** - Geometric formations with predictable but challenging patterns
3. **Transformative power-ups** - Upgrades that fundamentally change gameplay mechanics
4. **Roguelike progression** - Randomized runs with permanent meta-upgrades

## 🚀 Quick Start Prototyping Guide

### Immediate Implementation Steps:
1. **Copy the SVG ship designs** directly into your game engine
2. **Use the provided CSS animations** for movement and effects
3. **Implement the core power-up mechanics** with the detailed specs below
4. **Scale up** with the progression system framework

### Game Engine Compatibility:
- **HTML5/JavaScript**: Direct SVG integration
- **Unity**: Convert SVG to sprites or use Vector Graphics package
- **Godot**: Import as SVG resources
- **Game Maker Studio**: Convert to sprites
- **Construct 3**: Direct SVG support

## Visual Design Examples (SVG Prototypes)

### Player Ships

#### The Prism Fighter
```svg
<svg width="60" height="60" viewBox="0 0 60 60">
  <!-- Main body -->
  <polygon points="30,10 45,45 15,45" fill="#00ffff" stroke="#ffffff" stroke-width="2"/>
  <!-- Wing details -->
  <polygon points="15,45 10,50 20,50" fill="#0099cc"/>
  <polygon points="45,45 50,50 40,50" fill="#0099cc"/>
  <!-- Engine -->
  <circle cx="25" cy="47" r="3" fill="#ff6600">
    <animate attributeName="opacity" values="1;0.3;1" dur="0.5s" repeatCount="indefinite"/>
  </circle>
  <circle cx="35" cy="47" r="3" fill="#ff6600">
    <animate attributeName="opacity" values="0.3;1;0.3" dur="0.5s" repeatCount="indefinite"/>
  </circle>
  <!-- Expression eyes -->
  <line x1="25" y1="25" x2="27" y2="27" stroke="#ffffff" stroke-width="2"/>
  <line x1="33" y1="27" x2="35" y2="25" stroke="#ffffff" stroke-width="2"/>
</svg>
```

#### The Circuit Cruiser
```svg
<svg width="60" height="60" viewBox="0 0 60 60">
  <!-- Main hull -->
  <rect x="20" y="15" width="20" height="30" fill="#00ff00" stroke="#ffffff" stroke-width="2"/>
  <!-- Side modules -->
  <rect x="15" y="25" width="8" height="10" fill="#009900"/>
  <rect x="37" y="25" width="8" height="10" fill="#009900"/>
  <!-- Thrusters -->
  <rect x="23" y="45" width="4" height="8" fill="#ff6600">
    <animate attributeName="height" values="8;12;8" dur="0.3s" repeatCount="indefinite"/>
  </rect>
  <rect x="33" y="45" width="4" height="8" fill="#ff6600">
    <animate attributeName="height" values="12;8;12" dur="0.3s" repeatCount="indefinite"/>
  </rect>
  <!-- Shield generators -->
  <circle cx="18" cy="20" r="4" fill="none" stroke="#00ff00" stroke-width="1">
    <animate attributeName="opacity" values="0.5;1;0.5" dur="1s" repeatCount="indefinite"/>
  </circle>
  <circle cx="42" cy="20" r="4" fill="none" stroke="#00ff00" stroke-width="1">
    <animate attributeName="opacity" values="1;0.5;1" dur="1s" repeatCount="indefinite"/>
  </circle>
  <!-- Expression ports -->
  <rect x="26" y="25" width="3" height="3" fill="#ffffff">
    <animate attributeName="opacity" values="1;0;1" dur="2s" repeatCount="indefinite"/>
  </rect>
  <rect x="31" y="25" width="3" height="3" fill="#ffffff">
    <animate attributeName="opacity" values="0;1;0" dur="2s" repeatCount="indefinite"/>
  </rect>
</svg>
```

#### The Orbital
```svg
<svg width="60" height="60" viewBox="0 0 60 60">
  <!-- Core -->
  <circle cx="30" cy="30" r="12" fill="#ff00ff" stroke="#ffffff" stroke-width="2"/>
  <!-- Orbiting elements -->
  <circle cx="30" cy="15" r="4" fill="#cc00cc">
    <animateTransform attributeName="transform" attributeType="XML" 
      type="rotate" from="0 30 30" to="360 30 30" dur="2s" repeatCount="indefinite"/>
  </circle>
  <circle cx="45" cy="30" r="4" fill="#cc00cc">
    <animateTransform attributeName="transform" attributeType="XML" 
      type="rotate" from="120 30 30" to="480 30 30" dur="2s" repeatCount="indefinite"/>
  </circle>
  <circle cx="30" cy="45" r="4" fill="#cc00cc">
    <animateTransform attributeName="transform" attributeType="XML" 
      type="rotate" from="240 30 30" to="600 30 30" dur="2s" repeatCount="indefinite"/>
  </circle>
  <!-- Weapon lines -->
  <line x1="30" y1="30" x2="30" y2="10" stroke="#ffffff" stroke-width="2">
    <animateTransform attributeName="transform" attributeType="XML" 
      type="rotate" from="0 30 30" to="360 30 30" dur="3s" repeatCount="indefinite"/>
  </line>
  <!-- Core expression -->
  <circle cx="30" cy="30" r="8" fill="none" stroke="#ffffff" stroke-width="1" opacity="0.7">
    <animate attributeName="r" values="8;6;8" dur="1s" repeatCount="indefinite"/>
  </circle>
</svg>
```

### Enemy Designs

#### Triangular Drone
```svg
<svg width="40" height="40" viewBox="0 0 40 40">
  <polygon points="20,5 35,35 5,35" fill="#ff4444" stroke="#ff0000" stroke-width="1">
    <animateTransform attributeName="transform" attributeType="XML" 
      type="rotate" from="0 20 20" to="360 20 20" dur="4s" repeatCount="indefinite"/>
  </polygon>
  <!-- Targeting system -->
  <circle cx="20" cy="25" r="3" fill="#ffffff" opacity="0.8"/>
</svg>
```

#### Square Turret
```svg
<svg width="40" height="40" viewBox="0 0 40 40">
  <rect x="10" y="10" width="20" height="20" fill="#4444ff" stroke="#0000ff" stroke-width="2"/>
  <!-- Corner flash points -->
  <circle cx="10" cy="10" r="2" fill="#ffffff">
    <animate attributeName="opacity" values="0;1;0" dur="0.5s" repeatCount="indefinite"/>
  </circle>
  <circle cx="30" cy="10" r="2" fill="#ffffff">
    <animate attributeName="opacity" values="0;1;0" dur="0.5s" begin="0.1s" repeatCount="indefinite"/>
  </circle>
  <circle cx="30" cy="30" r="2" fill="#ffffff">
    <animate attributeName="opacity" values="0;1;0" dur="0.5s" begin="0.2s" repeatCount="indefinite"/>
  </circle>
  <circle cx="10" cy="30" r="2" fill="#ffffff">
    <animate attributeName="opacity" values="0;1;0" dur="0.5s" begin="0.3s" repeatCount="indefinite"/>
  </circle>
</svg>
```

#### Circle Seeker
```svg
<svg width="40" height="40" viewBox="0 0 40 40">
  <circle cx="20" cy="20" r="10" fill="#44ff44" stroke="#00ff00" stroke-width="2"/>
  <!-- Trailing circles -->
  <circle cx="20" cy="32" r="4" fill="#44ff44" opacity="0.7"/>
  <circle cx="20" cy="40" r="2" fill="#44ff44" opacity="0.4"/>
  <!-- Targeting eye -->
  <circle cx="20" cy="15" r="3" fill="#ffffff"/>
  <circle cx="20" cy="15" r="1" fill="#000000"/>
</svg>
```

### Power-Up Icons

#### Beam Splitter
```svg
<svg width="30" height="30" viewBox="0 0 30 30">
  <rect x="2" y="2" width="26" height="26" fill="none" stroke="#ffff00" stroke-width="2"/>
  <!-- Central line that splits -->
  <line x1="5" y1="15" x2="15" y2="15" stroke="#ffff00" stroke-width="3"/>
  <line x1="15" y1="15" x2="25" y2="10" stroke="#ffff00" stroke-width="2"/>
  <line x1="15" y1="15" x2="25" y2="20" stroke="#ffff00" stroke-width="2"/>
</svg>
```

#### Orbital Cannons
```svg
<svg width="30" height="30" viewBox="0 0 30 30">
  <rect x="2" y="2" width="26" height="26" fill="none" stroke="#ff00ff" stroke-width="2"/>
  <circle cx="15" cy="15" r="6" fill="none" stroke="#ff00ff" stroke-width="2"/>
  <circle cx="15" cy="8" r="2" fill="#ff00ff"/>
  <circle cx="22" cy="15" r="2" fill="#ff00ff"/>
  <circle cx="15" cy="22" r="2" fill="#ff00ff"/>
</svg>
```

## 🎮 Complete Gameplay Mechanics

### Core Movement System
```javascript
// Basic ship movement with geometric constraints
class Ship {
  constructor(x, y, shipType) {
    this.x = x;
    this.y = y;
    this.type = shipType; // 'triangle', 'rectangle', 'circle'
    this.speed = 5;
    this.rotation = 0;
    this.powerUps = [];
  }
  
  move(direction) {
    // Geometric movement patterns based on ship type
    switch(this.type) {
      case 'triangle':
        // Sharp, angular movements
        this.x += Math.cos(direction) * this.speed;
        this.y += Math.sin(direction) * this.speed;
        break;
      case 'rectangle':
        // Grid-locked movement
        this.x += Math.round(Math.cos(direction)) * this.speed;
        this.y += Math.round(Math.sin(direction)) * this.speed;
        break;
      case 'circle':
        // Smooth, curved movement
        this.x += Math.cos(direction) * this.speed * 0.8;
        this.y += Math.sin(direction) * this.speed * 0.8;
        break;
    }
  }
}
```

### Weapon System Implementation

#### 1. Beam Splitter
```svg
<!-- Beam Splitter Effect Animation -->
<svg class="weapon-effect" width="200" height="100">
  <line x1="10" y1="50" x2="60" y2="50" stroke="#ffff00" stroke-width="4">
    <animate attributeName="x2" values="60;100" dur="0.3s" fill="freeze"/>
  </line>
  <line x1="60" y1="50" x2="100" y2="30" stroke="#ffff00" stroke-width="3">
    <animate attributeName="opacity" values="0;1" dur="0.2s" begin="0.1s" fill="freeze"/>
  </line>
  <line x1="60" y1="50" x2="100" y2="70" stroke="#ffff00" stroke-width="3">
    <animate attributeName="opacity" values="0;1" dur="0.2s" begin="0.1s" fill="freeze"/>
  </line>
</svg>
```

```javascript
// Beam Splitter Logic
class BeamSplitter {
  fire(x, y, direction) {
    const shots = [
      new Shot(x, y, direction, 'primary'),
      new Shot(x, y, direction + 0.3, 'secondary'), 
      new Shot(x, y, direction - 0.3, 'secondary')
    ];
    return shots;
  }
}
```

#### 2. Orbital Cannons
```svg
<!-- Orbital Cannon Animation -->
<svg class="orbital-system" width="120" height="120">
  <circle cx="60" cy="60" r="40" fill="none" stroke="#ff00ff" stroke-width="1" opacity="0.3"/>
  
  <!-- Rotating Cannons -->
  <g transform-origin="60 60">
    <animateTransform attributeName="transform" type="rotate" 
      values="0 60 60;120 60 60;240 60 60;360 60 60" dur="3s" repeatCount="indefinite"/>
    
    <circle cx="60" cy="20" r="6" fill="#ff00ff"/>
    <circle cx="60" cy="100" r="6" fill="#ff00ff"/>
    <circle cx="20" cy="60" r="6" fill="#ff00ff"/>
  </g>
</svg>
```

```javascript
// Orbital Cannon System
class OrbitalCannons {
  constructor(parent) {
    this.parent = parent;
    this.cannons = [
      { angle: 0, distance: 40 },
      { angle: 2.09, distance: 40 }, // 120 degrees
      { angle: 4.18, distance: 40 }  // 240 degrees
    ];
    this.rotationSpeed = 0.05;
  }
  
  update() {
    this.cannons.forEach(cannon => {
      cannon.angle += this.rotationSpeed;
      cannon.x = this.parent.x + Math.cos(cannon.angle) * cannon.distance;
      cannon.y = this.parent.y + Math.sin(cannon.angle) * cannon.distance;
    });
  }
  
  fire() {
    return this.cannons.map(cannon => 
      new Shot(cannon.x, cannon.y, cannon.angle + Math.PI/2)
    );
  }
}
```

#### 3. Vector Dash
```svg
<!-- Dash Trail Effect -->
<svg class="dash-trail" width="200" height="50">
  <defs>
    <linearGradient id="trailGradient" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#00ffff;stop-opacity:0"/>
      <stop offset="50%" style="stop-color:#00ffff;stop-opacity:0.8"/>
      <stop offset="100%" style="stop-color:#00ffff;stop-opacity:0"/>
    </linearGradient>
  </defs>
  
  <rect x="0" y="20" width="200" height="10" fill="url(#trailGradient)">
    <animate attributeName="width" values="0;200;0" dur="0.5s"/>
    <animate attributeName="opacity" values="1;0" dur="0.5s"/>
  </rect>
  
  <!-- Geometric particles -->
  <polygon points="50,15 60,25 50,35 40,25" fill="#00ffff" opacity="0.6">
    <animateTransform attributeName="transform" type="translate" 
      values="0,0; 100,0; 150,0" dur="0.4s"/>
    <animate attributeName="opacity" values="0.6;0" dur="0.4s"/>
  </polygon>
</svg>
```

### Enemy Behavior Patterns

#### Formation Flying
```javascript
class EnemyFormation {
  constructor(type) {
    this.enemies = [];
    this.formationType = type; // 'triangle', 'line', 'circle', 'spiral'
    this.centerX = 400;
    this.centerY = 100;
  }
  
  createTriangleFormation(count = 6) {
    const positions = [
      {x: 0, y: -40},    // Tip
      {x: -20, y: 0}, {x: 20, y: 0},     // Middle
      {x: -40, y: 40}, {x: -13, y: 40}, {x: 13, y: 40}, {x: 40, y: 40} // Base
    ];
    
    positions.slice(0, count).forEach((pos, i) => {
      this.enemies.push(new Enemy(
        this.centerX + pos.x,
        this.centerY + pos.y,
        'triangle-drone'
      ));
    });
  }
  
  update() {
    // Move entire formation
    this.centerY += 2;
    
    // Update individual enemy positions relative to center
    this.enemies.forEach((enemy, i) => {
      const angle = (Date.now() * 0.001 + i * 0.5) % (Math.PI * 2);
      enemy.x = this.centerX + Math.cos(angle) * 20;
      enemy.y = this.centerY + i * 30;
    });
  }
}
```

### Power-Up Synergy System
```javascript
class PowerUpSynergy {
  static combinations = {
    'beam-splitter + ricochet-matrix': {
      name: 'Geometric Storm',
      effect: 'Shots split AND bounce, filling screen with projectiles',
      visualModifier: { color: '#ffff00', intensity: 2.0 }
    },
    'orbital-cannons + gravity-well': {
      name: 'Attraction Artillery',
      effect: 'Orbital shots curve toward enemies',
      visualModifier: { trail: true, curve: true }
    },
    'vector-dash + time-dilation': {
      name: 'Quantum Step',
      effect: 'Dash through slowed time with precision',
      visualModifier: { ghostTrail: true, timeRipple: true }
    }
  };
  
  static checkSynergy(powerUps) {
    const sortedNames = powerUps.map(p => p.name).sort().join(' + ');
    return this.combinations[sortedNames] || null;
  }
}
```

## Roguelike Progression

### Meta-Progression Currency
- **Geometric Energy** - Basic currency from destroyed enemies
- **Pattern Fragments** - Rare drops for combination unlocks
- **Crystallized Time** - Premium currency for major upgrades
- **Harmonic Resonance** - Built through successful synergies

### Permanent Upgrades
- Ship hull improvements
- Starting power-up selections
- Enhanced synergy effects
- New ship types unlock
- Advanced enemy pattern recognition

### Run Modifiers
- **Minimalist Mode** - Fewer shapes, enhanced base stats
- **Prismatic Shift** - Color-cycling visual overload
- **Inverse Gravity** - Reversed movement patterns
- **Double Time** - Increased speed, longer power-up duration
- **Geometric Storm** - Constant background shape movement

## Technical Implementation Notes

### SVG Animation Features
- CSS transforms for rotation and scaling
- Opacity animations for pulsing/flashing effects
- Path animations for complex movement patterns
- Color transitions for power-up states

### Synergy System
Power-ups combine mathematically:
- Visual elements blend (colors, shapes, animations)
- Mechanical effects stack or transform
- New behaviors emerge from combinations
- Rare synergies unlock special abilities

## Audio Design Philosophy
- Procedural sound generation based on geometric properties
- Each shape type has unique audio signature
- Power-up combinations create harmonic intervals
- Enemy destruction contributes to dynamic soundtrack

## Recommended Development Approach
1. Start with basic ship movement and simple enemies
2. Implement core power-up system with 3-5 effects
3. Add SVG animation and visual polish
4. Develop roguelike progression framework
5. Balance and expand power-up synergies
6. Add advanced enemy types and boss encounters

## Success Metrics
- **Replayability** - Players discover new synergies across multiple runs
- **Visual Impact** - Abstract geometry creates memorable moments
- **Progression Satisfaction** - Meta-upgrades feel meaningful
- **Mechanical Depth** - Power-up combinations enable varied strategies

---

*This design document provides a comprehensive foundation for Vectorial, balancing artistic vision with practical gameplay systems. The SVG-based approach ensures both visual uniqueness and technical feasibility.*