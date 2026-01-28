### Compatible with Blender 4.5 and 5.x

Magic Bundle Nodes (MBN) dramatically speeds up node workflow by automating the creation and setup of Bundle nodes and Panels.
Instead of manually connecting sockets one by one, MBN handles everything with a single click—so you can spend more time creating and less time organizing.

Inspired by Blender’s Parent Object workflow, MBN lets you reuse existing Bundle setups effortlessly:
- Select nodes and an existing Combine Bundle node to reuse both the node and its Panel.
- Select a Separate Bundle node to reuse its Panel, its Combine node, and itself.

Inputs can be enabled, disabled, and renamed individually. Vector inputs can be automatically separated into channels, allowing full per-channel control. When enabled, MBN creates a Combine XYZ node, connects it to the input, and includes it in the batch process.

## Features

- One-click creation of Bundle nodes and Panels
- Automatic setup from selected inputs or outputs
- Optional workflow without Bundle nodes (Blender 4.5 compatible)
- Per-input enable/disable and renaming
- Automatic Vector input separation (per-channel control)
- Curve and Driver preservation and auto-setup
- Reuse existing Bundle and Panel structures
- Experimental recursive Group support

## Hotkeys
### From Inputs

Ctrl + R / Shift + R
Connects all unconnected inputs to a new Panel and automatically creates the required Combine and Separate Bundle setup.

### From Outputs

Ctrl + Shift + R
Creates a Combine Bundle from all outputs and connects it to a new Separate Bundle.

### Without Bundles (Blender 4.5)

Ctrl + R / Shift + R
Creates Panels and organizes inputs without using Bundle nodes.

## Settings Overview

Add all inputs / outputs – Includes inactive sockets

Add Texture Vector inputs – Includes Vector inputs (disabled by default)

Only connected outputs – Processes only already connected outputs

Uppercase Panel names – Toggle automatic uppercase naming

Use Frame name – Uses the parent Frame’s name for new Panels

Recursive Groups (Experimental) – Replaces multiple group inputs with a single Bundle while preserving links, keyframes, and drivers

Designed to integrate seamlessly into Blender’s native node workflow, Magic Bundle Nodes is an essential tool for anyone working with complex node trees.