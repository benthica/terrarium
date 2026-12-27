<p align="center">
  <img src="assets/brand/banner.jpg" width="100%" alt="Terrarium banner">
</p>

<h1 align="center">Terrarium (<code>v0.1.0</code>)</h1>

<p align="center">
  <strong>Living Ecosystem &amp; Micro-Economy Arena where conservation of energy is enforced at compile time by <a href="https://github.com/benthica/isurus">Isurus</a> (<code>v3.5.0</code>).</strong>
</p>

## Pure Isurus Architecture

<p align="center">
  <img src="assets/terrarium_architecture.svg" width="100%" alt="Terrarium — Living Ecosystem &amp; Conservation Arena">
</p>

| Module | Role &amp; Compiler Guarantee |
| :--- | :--- |
| [`src/physics.isr`](src/physics.isr) | Pure `uses []` — `linear struct EnergyPacket` (`E219_USE_AFTER_MOVE`) forbids creating or duplicating energy; `clamp_energy` provable via `isurus prove --emit-smt2` |
| [`src/creatures.isr`](src/creatures.isr) | Pure `uses []` — `trait CreatureBrain` with bounded generics (`step_brain[B: CreatureBrain]`), pure capturing closure survival gates, and `uncertain[str]` borderline trade gating |
| [`src/arena_svg.isr`](src/arena_svg.isr) | Pure `uses []` — HTML5 + inline SVG species energy bar chart, tick history table, and BLAKE2b world-state hash |
| [`src/main.isr`](src/main.isr) | 10-tick multi-species simulation asserting strict energy conservation (`9000 E`) and `rc_live() == 0` |

## Quick Start

```sh
isurus check src/main.isr
isurus test src/physics.isr
isurus test src/creatures.isr
isurus run --manifest isurus.toml src/main.isr
isurus prove --emit-smt2 src/physics.isr
```
