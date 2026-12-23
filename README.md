<p align="center">
  <img src="assets/terrarium_architecture.svg" width="100%" alt="Terrarium — Living Ecosystem &amp; Conservation Arena">
</p>

<h1 align="center">Terrarium (<code>v0.1.0</code>)</h1>

<p align="center">
  <strong>Living Ecosystem &amp; Micro-Economy Arena where conservation of energy is enforced at compile time by <a href="https://github.com/yantna/yant">Yant</a> (<code>v2.9</code>).</strong>
</p>

## Pure Yant Architecture

| Module | Role &amp; Compiler Guarantee |
| :--- | :--- |
| [`src/physics.yant`](src/physics.yant) | Pure `uses []` — `linear struct EnergyPacket` (`E219_USE_AFTER_MOVE`) forbids creating or duplicating energy; `clamp_energy` provable via `yant prove --emit-smt2` |
| [`src/creatures.yant`](src/creatures.yant) | Pure `uses []` — `trait CreatureBrain` with bounded generics (`step_brain[B: CreatureBrain]`), pure capturing closure survival gates, and `uncertain[str]` borderline trade gating |
| [`src/arena_svg.yant`](src/arena_svg.yant) | Pure `uses []` — HTML5 + inline SVG species energy bar chart, tick history table, and BLAKE2b world-state hash |
| [`src/main.yant`](src/main.yant) | 10-tick multi-species simulation asserting strict energy conservation (`9000 E`) and `rc_live() == 0` |

## Quick Start

```sh
yant check src/main.yant
yant test src/physics.yant
yant test src/creatures.yant
yant run --manifest yant.toml src/main.yant
yant prove --emit-smt2 src/physics.yant
```
