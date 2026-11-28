# Solar System Simulation – Blender 3D

## Overview

This project is a 3D visualization of our Solar System, created using **Blender**. It features the Sun and the eight planets, each with individual colors, materials, and positioning to represent the Solar System.

The project explores 3D modeling, material design, lighting, and rendering using Blender.

## Project Preview

The following image shows the completed Solar System model.

![Solar System Model](images/solar_system.png)

## Solar System Components

The model includes the following celestial bodies:

1. Sun
2. Mercury
3. Venus
4. Earth
5. Mars
6. Jupiter
7. Saturn
8. Uranus
9. Neptune

## Planetary Color Palette

Each celestial body has been assigned a hexadecimal color value to distinguish its appearance.

| Celestial Body | Hex Color | Description |
|---|---|---|
| Sun | `#FCE570` | Soft, natural yellow |
| Mercury | `#B7B8B9` | Metallic grey |
| Venus | `#FFC649` | Golden yellow |
| Earth | `#6B93D6` | Ocean blue |
| Mars | `#C1440E` | Rust red |
| Jupiter | `#E9DCC6` | Cream beige |
| Saturn | `#FAE5BF` | Pale golden |
| Uranus | `#B2D6DB` | Light cyan |
| Neptune | `#2E5D9D` | Deep blue |

## Sun Lighting Configuration

The Sun serves as the primary light source in the scene.

Its material uses an **Emission Shader** to produce a self-illuminating appearance. A Point Light is positioned at the center of the Sun to illuminate the surrounding planets.

### Sun Material

- Shader: Emission
- Hex Color: `#FCE570`
- Emission Strength: Adjustable depending on scene exposure and lighting setup.

### Point Light

- Light Type: Point
- Position: Center of the Sun
- Power: Adjustable in watts depending on the scale of the model.
- Radius: Adjusted to control shadow softness.

### Lighting Objectives

- Make the Sun appear luminous.
- Illuminate the planets from a central light source.
- Create realistic day-and-night shading.
- Maintain visibility of planetary surface colors.

## Technologies and Tools

- **Blender:** 3D modeling, material creation, lighting, and rendering.
- **Emission Shader:** Self-illumination of the Sun.
- **Point Light:** Central illumination of the planetary system.
- **Hexadecimal Color Values:** Planetary material customization.

<img width="1126" height="767" alt="image" src="https://github.com/user-attachments/assets/102ba8af-b4f0-4f2c-adcd-37c9e1930eb0" />


## Project Structure

```text
Solar-System/
│
├── README.md
├── solar_system.blend
│
├── images/
│   └── solar_system.png
│
├── renders/
│   └── solar_system_render.png
│
└── assets/
    └── textures/
```

## How to Open the Project

1. Download or clone this repository.
2. Install Blender.
3. Open the `solar_system.blend` file.
4. Switch to Rendered View to preview the lighting.
5. Render the scene to view the completed Solar System.

## Project Goals

- Practice 3D modeling and scene organization.
- Explore material properties and emission shaders.
- Understand lighting and shadow behavior in Blender.
- Create a visually appealing representation of the Solar System.

## Author

Created as a personal 3D modeling project using Blender.

## License

This project is available for educational and personal learning purposes.
