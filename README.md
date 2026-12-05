<div align="center">

# ZERO SILENCE

### *Nothing is truly silent.*

**Multi-sensor through-wall sensing:** seeing people and moving objects behind walls by fusing Wi-Fi, radar, vibration and sound into one live 3D tactical map.

`Status: R&D — simulation complete, hardware integration in progress`

</div>

---

![Wi-Fi only vs multi-sensor fusion](media/floorplan-tracks.png)
<sub>Left: Wi-Fi sensing alone, scattered guesses. Right: the fused system, tight tracks on the true paths of a person (blue) and a walking robot dog (orange). Simulated office, 6 m × 5 m.</sub>

---

## What it is

Zero Silence is a privately developed sensing system that answers one question: **who is moving in the room, and behind the wall, and where?** It does this without cameras, without anyone wearing a device, and without recording images or speech.

No single sensor can do this on its own, so it combines four kinds of signals, each strong where the others are weak:

| Signal | Sees through walls | Precision | Role in the system |
|---|---|---|---|
| **Wi-Fi channel sensing** (ESP32 mesh) | Yes: drywall, wood, partially brick | Coarse | Wide coverage, through-wall motion, still-person breathing |
| **24 GHz mmWave radar** | No | High | Precise in-room positions of multiple people |
| **Structure-borne vibration** (floor array) | Yes, through the building itself | Medium | Footsteps behind walls; telling 2 legs from 4 |
| **Acoustic features** (mic array) | Yes (events) | Direction | Events like doors and footsteps. **Features only: no audio is ever stored** |

A probabilistic fusion engine merges everything into persistent tracks:
- **confirmed** targets, drawn as solid glowing figures
- **through-wall contacts**, drawn as soft glows with uncertainty ellipses
- **events**, drawn as ripples where a footstep or door was heard

---

## Demo

| Live fusion: person + robot dog | Through-wall tracking |
|---|---|
| ![Fusion demo](media/fusion-office-dog.png) | ![Through-wall](media/through-wall-tracking.png) |
| Grey figures = ground truth. Red glow = what the system detects. Blue cone = radar field of view. | Six boards in one room tracking a person walking in the next room, behind drywall. |

> Screenshots come from the internal engineering build (codename *Anti-Field*). The simulator models wall materials using ITU-R P.2040 building-material data, multipath radio propagation, human and quadruped gait, and real-world noise sources such as Wi-Fi interference, microwave ovens, fans and pets. There's a one-click *ideal scenario* for comparison.

🎥 **Demo video: coming soon**

---

## Results (simulation)

Large-scale simulation study: 20 independent runs per configuration, 90 s each, realistic noise.

| Capability | Wi-Fi only | Full fusion |
|---|---|---|
| Typical in-room position error | ~1.1 m | **~0.1 m** ¹ |
| False "ghost" targets | frequent | **−98%** |
| Detecting motion behind drywall | ~73% | **~90%** |
| Person vs robot dog classification | n/a | **~90%** |
| Detection behind concrete | 0% | **~40%** (via floor vibration) |

¹ Depends on real radar accuracy. To be confirmed on hardware.

![In-room results](media/results-in-room.png)
![Through-wall results](media/results-through-wall.png)

**Honest limits:** dense concrete still blocks radio, and tracking several people at once with stable identities is an active work item. Hardware validation is next.

---

## Architecture (high level)

```mermaid
flowchart LR
    subgraph Sensors
        W[Wi-Fi mesh<br/>ESP32 boards]
        R[mmWave radar]
        V[Vibration array]
        A[Acoustic features]
    end
    W --> F[Fusion engine]
    R --> F
    V --> F
    A --> F
    L[(Sensor library<br/>sourced specs)] --> F
    F --> T[Tracks + confidence tiers]
    T --> M[3D tactical map]
    T --> D[(Recordings &<br/>results database)]
    D --> S[Analysis, export,<br/>reports]
```

- **Same pipeline for simulation and real hardware:** every experiment is recorded, replayable and comparable.
- **Engineering-grade tooling:** a sensor library where every parameter has a cited source, batch experiments, data export and automated reports. *(In development.)*

---

## Roadmap

| Phase | Status |
|---|---|
| Physics simulator: radio propagation, materials, human/robot motion | ✅ Done |
| Multi-sensor fusion simulator: radar, vibration, acoustic + tracker | ✅ Done |
| Engineering studio: sensor library, recordings, results database, reports | 🔨 In progress |
| Native 3D + time-series viewer | ⏳ Coming soon |
| Desktop engineering application | ⏳ Coming soon |
| Real hardware: ESP32 mesh + radar + vibration array | ⏳ Coming soon (parts ordered) |
| Neural-network models trained on fused data | ⏳ Coming soon |
| AR "X-ray" view on a phone | ⏳ Coming soon |

---

## What's in this repository

This is a **showcase**. It documents what Zero Silence does and how well it performs.

**The source code, firmware, algorithms, models, calibration methods and tuning stay private.**

If you're interested in the work, collaboration or a demo, open an issue or reach out via my GitHub profile.

---

## Responsible use

Zero Silence is built for research and education, and for spaces where every occupant has given consent.
- It records **no images and no speech**: acoustic sensing extracts only non-reversible features (event type, direction, level).
- Radio transmissions stay within license-free (ISM) band power limits.
- No jamming, ever.

---

<div align="center">

**© 2026 Sam (sjafar33). All rights reserved.**
No license is granted to copy, modify or distribute any part of this repository. See [NOTICE](NOTICE).

</div>
