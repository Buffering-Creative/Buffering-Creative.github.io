# REIN — Precision in Motion

Build fast-paced, responsive action movement without starting from scratch.

REIN gives Unreal Engine developers a configurable movement framework for action RPGs, platformers, action games and movement-focused prototypes. Create characters that accelerate, sprint, dodge, dash, jump and recover momentum with a consistent gameplay feel. Start in Blueprint, then explore the native C++ runtime when your project needs deeper control.

🎮 **PLAYABLE SHOWCASE** — Included in the plugin. Try movement presets, player backend switching and multi-character execution in the same scene.
📖 **DOCUMENTATION** — [User guides and integration overview](https://buffering-creative.github.io/documentation/)
🌐 **PRODUCT WEBSITE** — [Explore REIN and its technology](https://buffering-creative.github.io/rein/)
✉️ **SUPPORT** — bufferingcreative@protonmail.com

## What can I build with REIN?

- Responsive third-person action movement with camera-relative locomotion, sprinting, dodges and dash transitions.
- Action RPG movement with double jump, air dash, ground slam, configurable cooldowns and action cancellation.
- Multiple moving characters using optional population-aware execution.
- Your own movement feel using configurable profiles, movement presets and Blueprint-accessible components.

## Is it difficult to use?

You can begin with a standard Blueprint Third Person project. Enable REIN, run the included Quick Start tool and open the generated example level. No C++ gameplay code is required for this example. Source compilation and Shipping packaging may require a matching C++ toolchain.

## What makes REIN different?

REIN separates movement logic, input timing and execution policy from the engine's physical and visual presentation. Use the familiar Character Movement path or opt into a native movement backend for evaluating different project needs.

Four cooperating systems handle movement state (RHTA), input scheduling (RTEP), action cancellation (RACC) and population execution (RABA). The Showcase provides live telemetry so you can see the active backend and movement CPU cost on your own hardware.

## Will I get help after buying it?

Use the public documentation or contact Buffering Creative if you need help installing, configuring or troubleshooting REIN. Please include the plugin version, engine version and steps to reproduce the issue.

## Before purchasing

REIN v0.2 is a Beta for UE 5.9 / Windows x64. Legacy CMC is the default backend; Native REIN, Population Native and Entity-Native are experimental opt-in paths. Networked multiplayer prediction and replication are not currently supported. The plugin is a movement runtime, not a complete combat system or animation pack. Optional mannequin and template animations are supplied by your host project.

Check the Supported Engine Versions section for the exact available packages. Historical benchmark figures are workload-specific and measure movement pipeline CPU time, not whole-game FPS or input-to-display latency.
