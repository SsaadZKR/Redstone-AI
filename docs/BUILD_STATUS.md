# Redstone AI — Build Status

_Last updated: 8 December 2026_

This file records the current design direction, decisions and known test results. It separates confirmed tests from selected parts and future plans.

## 1. Project direction

Redstone AI is being developed as a compact, all-in-one desktop AI companion. The goal is to make everyday interactions simpler by combining voice, touch and physical controls in one device.

The first target is an independent desktop device. Smart-home connectivity is a possible later extension, not a completed feature.

The Minecraft/redstone look is a visual identity for the project; the device itself is not intended to be limited to Minecraft.

## 2. Current hardware direction

| Part | Intended role | Status / notes |
|---|---|---|
| Raspberry Pi Zero 2 W | Main computer | Selected. Reliable power and boot still need to be verified. |
| INMP441 | Microphone input | Audio capture worked in an earlier test, but the input was quiet. |
| MAX98357A | I2S audio amplifier | Selected; integration pending. |
| One 4 Ω speaker | Audio output | Current setup uses one speaker; integration pending. |
| ADS1115 | Analog-to-digital conversion | Selected for reading analog controls. |
| Potentiometer | Physical control input | Selected; wiring and software integration pending. |
| Touchscreen | Main display and touch input | Selection/integration ongoing. |

Do not treat a selected component as acquired, wired or tested unless a later test confirms it.

## 3. Raspberry Pi setup and power

- The target main board is the Raspberry Pi Zero 2 W.
- A recent attempt to power the Pi did not show the expected green activity LED.
- That attempt was made without an SD card inserted. The result is inconclusive; the board still needs a proper boot test with a prepared SD card and a known-good power source.
- The current preference is to power the Pi through its normal micro-USB power input using a suitable 5 V supply and cable.
- A separate power-distribution board is not part of the current preferred setup.
- The complete power arrangement for the Pi, screen and audio amplifier still needs to be checked for adequate current, voltage stability, wiring safety and common ground.
- Battery operation and charging/protection circuitry remain under evaluation. No final battery architecture should be treated as confirmed.

## 4. Audio progress

### Microphone input
The INMP441 has captured audio on the Pi in an earlier test. The recorded input was quiet, so microphone placement, wiring, configuration and gain/software processing still need investigation.

### Speaker output
The current direction is:
- MAX98357A amplifier
- One 4 Ω speaker

The output chain has not yet been confirmed working as a complete assembly.

## 5. Screen and physical interface

The planned front layout is:
1. A screen centred on the front face.
2. Four customizable hybrid buttons below the screen.
3. A rotary knob for physical adjustment or navigation.

For the touchscreen being considered:
- HDMI is used for the display signal.
- USB must also connect to the Pi to provide touch input.

A screen that displays through HDMI is not necessarily fully integrated until USB touch is also verified.

## 6. Enclosure / CAD progress

The enclosure direction is a desktop wedge:
- Flat bottom.
- Tilted screen.
- Approximate target envelope: 150 mm wide × 90 mm deep × 100 mm high.
- Central screen opening.
- Four button positions and a rotary-knob opening.
- Internal mounting space for the Raspberry Pi and other electronics.
- Cable clearance and access to internal connections.
- A removable rear/access section is being considered.

CAD work is being developed with SolidCraft / 3D printing in mind. No physical print has yet verified the fit. Before printing, check:
- Actual component dimensions, including connectors.
- Screen opening and mounting method.
- Pi mounting and port access.
- Speaker opening and clearance.
- Button travel and return mechanism.
- Potentiometer and knob clearance.
- USB, HDMI and power cable bends.
- Wall thickness, supports and print tolerances.

The intention is to make a carefully reviewed first functional enclosure rather than spend money on repeated prototypes. That makes checking the complete assembly in CAD especially important; an untested fit should not be described as guaranteed.

## 7. Current checklist

### Confirmed progress
- [x] Project concept and main use direction defined.
- [x] Raspberry Pi Zero 2 W selected.
- [x] INMP441 audio capture tested previously.
- [x] Current audio output components selected.
- [x] Physical interface concept defined.
- [x] Wedge-shaped enclosure direction defined.

### In progress
- [ ] Reliable Pi power and boot test with an SD card.
- [ ] Improve microphone input level and quality.
- [ ] Integrate MAX98357A and speaker.
- [ ] Select and verify the touchscreen, including USB touch.
- [ ] Wire and test ADS1115 and potentiometer.
- [ ] Finalize the power architecture.
- [ ] Complete enclosure CAD and verify component/cable clearances.

### Not yet completed
- [ ] Print and assemble the enclosure.
- [ ] Build the interaction software.
- [ ] Integrate all hardware into one working device.
- [ ] Test the complete device.
- [ ] Explore smart-home connectivity.

## 8. Important documentation rule

Update this log whenever a component is acquired, wired, tested or replaced. Use precise labels:
- **Selected** — chosen for the design.
- **Acquired** — physically obtained.
- **Connected** — wired into the system.
- **Tested** — tested with a recorded result.
- **Working** — the intended function has been verified.
- **Planned** — a future feature or task.

This keeps the repository honest and makes the project's progress clear to teammates, mentors and reviewers.
