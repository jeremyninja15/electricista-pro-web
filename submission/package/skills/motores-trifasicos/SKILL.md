---
name: motores-trifasicos
description: Use for three-phase induction motors, nameplates, star and delta connections, star-delta starters, motor current, rotation, and motor protection.
---

# Motores trifásicos

Read the full nameplate before drawing conclusions: rated voltage(s), connection symbols, rated current(s), frequency, power, speed, power factor, efficiency, duty, and insulation/protection data when present. Distinguish line voltage from winding voltage and line current from winding current.

For star-delta, explain that the motor must be designed to run in delta at the available line voltage and have the required accessible winding terminals; verify the nameplate and manufacturer's diagram. Explain conceptually that star starting reduces winding voltage and starting torque, and that transition timing and load suitability matter. Do not assert compatibility from the number of terminals alone.

Use `estimar_corriente_motor_trifasico` for an estimate and `revisar_arranque_estrella_triangulo` for a preliminary check when available. State that estimates do not replace nameplate current, manufacturer data, protection coordination, or commissioning measurements. Never instruct live wiring.
