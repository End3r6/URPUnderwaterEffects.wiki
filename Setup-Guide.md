# Setup Guide

This guide covers the basic setup process for URP Underwater Effects.

---

# Requirements

- Unity 6
- Universal Render Pipeline (URP)

---

# Installation

Install the package using one of the following methods:

## Stable Version

Download the latest release from GitHub.

Recommended for production projects.

## Source Version

Clone the repository directly.

Recommended if you want the newest features or plan to contribute.

---

# Renderer Setup

Open the URP Renderer Asset used by your project.

Add:

```text
Underwater Effects
```

as a Renderer Feature.

Only a single renderer feature is required.

---

# Volume Setup

Create a Global Volume or Local Volume.

Add the underwater effects you want to use.

Examples:

```text
Underwater Fog
Underwater Caustics
Underwater Refraction
Underwater Sun Shafts
```

All effect configuration is performed through the Volume system.

---

# Water Line Setup

The Water Line effect is responsible for determining which pixels are underwater.

Assign the layer containing your water surface geometry.

This layer is used to build the water line mask shared by the framework.

---

# Transparent Depth Setup

Transparent objects can participate in underwater fog.

Add:

```csharp
TransparentDepthSettings
```

to any renderer that should contribute to the transparent depth system.

Available settings:

```text
Thickness
Opacity
```

Examples:

- Glass
- Observation Domes
- Force Fields
- Portals
- Shields

---

# Verifying The Setup

A basic setup should contain:

```text
URP Renderer
    └─ Underwater Effects Renderer Feature

Volume
    └─ Underwater Effect Overrides

Water Surface
    └─ Water Layer
```

If everything is configured correctly:

- The water line should appear at the water surface.
- Fog should render underwater.
- Caustics should be visible underwater.
- Refraction should appear below the water line.

---

# Next Step

Once the system is running, see:
[Custom Underwater Effects Tutorial](https://github.com/End3r6/URPUnderwaterEffects/wiki/Creating-Custom-Effects)

for information about creating your own underwater rendering effects.
