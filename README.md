# Braben Building Principles Skill

<p align="center">
  <img src="https://img.shields.io/badge/Claude-Skill-blueviolet" alt="Claude Skill">
  <img src="https://img.shields.io/badge/Game%20Dev-Optimization-green" alt="Game Dev">
  <img src="https://img.shields.io/badge/Procedural-Generation-orange" alt="Procedural Generation">
  <img src="https://img.shields.io/badge/Version-1.0.0-blue" alt="Version">
</p>

A Claude Code skill that enhances game development plans using **Sir David Braben's design philosophy**—the legendary approach that fit an entire galaxy into six bytes on a BBC Micro in 1984.

## Part of the BEYOND TRIBONACCI project
[BEYOND-TRIBONACCI](https://github.com/MushroomFleet/BEYOND-TRIBONACCI)
[Zerobytes-Skill](https://github.com/MushroomFleet/Zerobytes-Skill)
[Braben-Building-Principles-Skill](https://github.com/MushroomFleet/Braben-Building-Principles-Skill)

## 🌌 What Is This?

This skill analyzes game design documents, codebases, and technical specifications against ten core dimensions derived from David Braben's 40-year career creating Elite, Frontier: Elite II, Elite Dangerous, Planet Coaster, and Planet Zoo.

**Core Philosophy:** *"We don't need to store this. We can just generate it."*

When you submit a game plan and trigger this skill, Claude will assess your design against Braben's principles and generate a comprehensive `README_DB.md` containing scored analysis, identified gaps, and a complete enhanced plan.

## 🎯 Ten Assessment Dimensions

| Tier | Dimension | Key Question |
|------|-----------|--------------|
| **Foundational** | Seed Principle | Can vast content derive from minimal initial data? |
| | Determinism Principle | Do identical inputs always produce identical outputs? |
| | Hierarchical Generation | Do parent objects constrain child object properties? |
| **Optimization** | Bit-Packing Optimization | Does each byte serve multiple purposes? |
| | Constraints-as-Catalysts | Are limitations converted into design features? |
| | Foundation-First Design | Is core gameplay solid before adding furniture? |
| **Gameplay** | Emergence Principle | Do simple rules create complex behaviors? |
| | Freedom-First Design | Does player agency supersede linear narrative? |
| | Simulation Authenticity | Do underlying physics create believable results? |
| **Technical** | Coordinate-Based Identity | Do spatial coordinates serve as unique identifiers? |

## 📦 Installation

1. Download `braben-building-principles.skill`
2. Install in Claude Code via your preferred method
3. The skill will be available for use immediately

## 🚀 How to Use

### Trigger Phrase

Include **"using Braben Building Principles"** in your prompt when submitting:

- Game Design Documents (GDDs)
- Technical specifications
- Procedural generation systems
- Optimization proposals
- Full codebases
- Concept documents

### Example Prompts

```
Please review this GDD using Braben Building Principles and suggest improvements.
```

```
Analyze my procedural terrain system using Braben Building Principles.
```

```
I've attached my open world game codebase. Assess it using Braben Building Principles 
and provide a complete enhanced plan.
```

### Output

The skill generates **README_DB.md** containing:

1. **Executive Summary** - Overall alignment score and key findings
2. **Dimension Scores** - 1-5 rating for each of the 10 dimensions
3. **Tier Analysis** - Grouped analysis with tier averages
4. **Critical Gaps** - Detailed breakdown of any dimension scoring below 3
5. **Enhancement Recommendations** - Prioritized, actionable improvements
6. **Enhanced Plan** - Complete rewrite incorporating all principles
7. **Implementation Notes** - Technical guidance and validation criteria

## 📂 Skill Contents

```
braben-building-principles/
├── SKILL.md                          # Main skill definition
├── assets/
│   └── README_DB_template.md         # Output template
└── references/
    ├── design-philosophy.md          # Core Braben methodology
    ├── procedural-generation-principles.md  # Seeds, Tribonacci, bit-packing
    ├── optimization-principles.md    # Memory efficiency techniques
    ├── open-world-design-principles.md     # Emergence, freedom, simulation
    ├── assessment-protocol.md        # Scoring methodology
    ├── output-template.md            # README_DB format guide
    └── braben-research-report.md     # Full research report
```

## 🔬 The Research Behind It

This skill is built on comprehensive research into Braben's techniques, including:

- **The Six-Byte Galaxy**: How Elite generated 2,048 star systems from just `s0=0x5A4A, s1=0x0248, s2=0xB753`
- **Tribonacci Sequences**: The mathematical foundation for deterministic universe generation
- **Stellar Forge**: Elite Dangerous's physics-based procedural engine generating 400 billion systems
- **Flow Field Pathfinding**: Planet Coaster's technique for simulating 10,000 guests efficiently
- **Constraint-Driven Design**: How the BBC Micro's 32KB RAM limit became a creative catalyst

## 🎮 Ideal For

- **Open world game development**
- **Procedural content generation systems**
- **Memory-constrained platforms**
- **Indie developers seeking AAA-scale content**
- **Technical optimization passes**
- **Architecture planning for large-scale games**

## ⚡ Quick Reference

**The Braben Test:** If content requires explicit storage, find the seed. If systems require scripting, find the emergence. If constraints limit design, convert them to features.

| Principle | Implementation Marker |
|-----------|----------------------|
| Seed | Master seed → entire universe |
| Determinism | Same coordinates = same content, always |
| Hierarchy | Galaxy → Sector → System → Planet → Surface |
| Bit-Packing | Multiple properties per byte |
| Constraints | Limitations become distinctive features |
| Foundation | Core gameplay proven before content |
| Emergence | Simple AI rules → complex scenarios |
| Freedom | All narrative content optional |
| Simulation | Physics-derived properties |
| Coordinates | Position = unique identity |

## 🔗 Related Skills

- [FromSoftware Building Principles](https://github.com/MushroomFleet/FromSoft-Building-Principles-Skill) - Difficulty and combat design
- [Kojima Building Principles](https://github.com/MushroomFleet/Kojima-Building-Principles-Skill) - Narrative and mythological design
- [Toriyama Building Principles](https://github.com/MushroomFleet/Toriyama-Building-Principles-Skill) - Character and visual design

## 📚 Citation

### Academic Citation

If you use this skill in your research or project, please cite:

```bibtex
@software{braben_building_principles_skill,
  title = {Braben Building Principles Skill: Game development planning enhancement using Sir David Braben's procedural generation and optimization philosophy},
  author = {Drift Johnson},
  year = {2025},
  url = {https://github.com/MushroomFleet/Braben-Building-Principles-Skill},
  version = {1.0.0}
}
```

### Donate

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
