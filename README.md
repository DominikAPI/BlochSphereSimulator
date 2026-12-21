# Bloch Sphere Simulator

An interactive single-qubit simulator built in Unity (C#). It shows pure qubit states as arrows on the Bloch sphere, applies quantum gates with animated rotations, and keeps the quantum model completely independent from the Unity view code.

**[Play in the browser (itch.io)](https://dominik-biro.itch.io/bloch-sphere-simulator?password=kvantumhazi)**

**Sceenshots:**

![Screenshot](docs/media/screenshot1.png)
![Screenshot](docs/media/screenshot2.png)

## Features

- **11 gates:** X, Y, Z, H, S, T, S†, T†, plus parametric Rx(θ), Ry(θ), Rz(θ).
- **Animated gates:** every gate is shown as the rotation of the sphere it really is (axis and angle), and the arrow tip leaves a trail on the surface.
- **Gate chaining:** gates are appended to a shared circuit. The last one can be undone, and the circuit can be reset.
- **Multiple states at once:** up to 4 independent pure states are shown as differently coloured arrows. All of them go through the same circuit, so you can see that a gate rotates the whole sphere and preserves the angles between states.
- **Arbitrary initial state:** set the polar (θ) and azimuthal (φ) angle of the active state with sliders. Moving a slider is not a gate: it does not enter the circuit.
- **Live readout:** measurement probabilities P(0) and P(1) of the active state, shown as bars.
- **Orbit camera:** right mouse drag to rotate, scroll to zoom.

## Controls

| Action | Input |
|---|---|
| Apply a gate | Gate buttons (parametric gates use the angle input box) |
| Edit the active state | θ and φ sliders |
| Add or remove a state | Add / Remove buttons (max. 4 states) |
| Select the active state | State list |
| Undo / reset | Undo and Reset buttons |
| Orbit camera | Left mouse button + drag |
| Zoom | Mouse wheel |

## How it works

A qubit state is `α|0⟩ + β|1⟩`. The simulator stores it as two complex numbers and displays the Bloch vector

```
x = 2·Re(α*β),  y = 2·Im(α*β),  z = |α|² − |β|²
P(0) = (1 + z) / 2,  P(1) = (1 − z) / 2
```

Every single-qubit gate is a 2×2 unitary matrix, which acts on the Bloch sphere as a rotation. Each gate therefore stores both its matrix (used for the actual state) and its rotation axis and angle (used for the animation). The simulator always recomputes the displayed states from `(initial state, circuit)`, so the animation can never drift away from the maths.

## Architecture

```
UI (buttons, sliders)  ->  SimulationController  ->  BlochSimulator (model)
                                                          |
                                      BlochView (arrows, trails, camera) <- events
```

- **`BlochSim.Model`**: a separate assembly with no Unity references. Contains the state, the 2×2 complex matrices (`System.Numerics.Complex`), the gate definitions and the simulator (initial states plus the shared circuit). It raises a change event that tells the view what happened.
- **Controller**: owns the model, handles the active state and forwards user actions.
- **View**: arrows, cones, trails, orbit camera, probability bars. It only draws what the model says, coordinates are converted from Bloch space to Unity space at draw time.

Setting an arbitrary current state works by back-propagating it through the inverse of the circuit, so the circuit stays untouched.

## Build and run

- Unity version: 6000.4.9f1
- Render pipeline: Universal Render Pipeline
- Packages: Input System, TextMeshPro
- Open the project, load the main scene and press Play, or build for WebGL or Windows.

## Limitations

- Single qubit only: no multi-qubit systems, entanglement or mixed states (all arrows have unit length).
- The "several states" feature shows independent states with a shared circuit, the states do not interact.
