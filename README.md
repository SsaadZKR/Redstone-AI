<div align="center">

![Redstone AI](assets/Redstone-AI-Pixel-Logo-Banner.png)

# REDSTONE AI

### A little redstone. A lot of possibilities.

**An interactive AI companion designed to bring useful everyday interactions into one compact device.**

[![Status](https://img.shields.io/badge/BUILD-IN_PROGRESS-c45b42?style=for-the-badge)](#current-status)
[![Platform](https://img.shields.io/badge/MAIN_BLOCK-Raspberry_Pi_Zero_2_W-3b8b58?style=for-the-badge&logo=raspberrypi&logoColor=white)](#hardware)
[![Made in Morocco](https://img.shields.io/badge/CRAFTED-IN_MOROCCO-397b63?style=for-the-badge)](#the-builder)

**[The idea](#the-idea) · [Hardware](#hardware) · [Device design](#device-design) · [Progress](#current-status)**

</div>

---

> **The goal:** bring different ways of interacting with technology into one helpful companion. Less switching between devices. More getting things done.

## The idea

A simple task can sometimes require several devices, apps and interfaces. That can be frustrating for anyone, especially people who find conventional interfaces difficult to use.

**Redstone AI explores a simpler approach:** one compact assistant that brings together voice, touch and physical controls, with room to explore additional interaction methods in the future.

The device is intended to work as a standalone desktop companion first, with possible smart-home connectivity later. It is an ongoing student engineering project: planned features are not presented as finished ones.

## Hardware

The current hardware direction is built around a Raspberry Pi Zero 2 W.

| Component | Role | Current status |
|---|---|---|
| **Raspberry Pi Zero 2 W** | Main computer | Selected; power/boot testing is ongoing |
| **INMP441 microphone** | Voice input | Audio capture tested; input was quiet and needs improvement |
| **MAX98357A amplifier** | Drives the speaker | Selected; integration and testing pending |
| **4 Ω speaker** | Audio output | One speaker in the current setup; integration pending |
| **ADS1115 ADC** | Reads analog controls | Selected for the control interface |
| **Potentiometer** | Physical input/control | Selected; wiring and software integration pending |
| **Touchscreen** | Main visual and touch interface | Screen selection/integration ongoing |
| **Battery and charging circuit** | Portable power | Architecture still being evaluated |

The list reflects the current design direction, not a claim that every component has been acquired or tested. Components may change as the build develops.

### Audio

The INMP441 microphone has previously captured audio on the Raspberry Pi, but the recorded input was quiet. Improving microphone input is still an open task.

The planned output chain uses a MAX98357A amplifier and one 4 Ω speaker. The amplifier and speaker still need to be connected and tested together.

### Screen and controls

The intended front interface combines:

- A screen positioned in the centre.
- Four customizable hybrid buttons below the screen.
- A rotary knob for physical control.

The touchscreen needs both video and touch connections: HDMI carries the display signal, while USB is used for touch input on the screen being considered.

## Device design

The enclosure is being designed as a compact, wedge-shaped desktop device with a flat base and a tilted screen.

Current design direction:
- Approximate enclosure target: **150 mm wide × 90 mm deep × 100 mm high**.
- Central screen, four physical buttons and a rotary knob.
- Internal mounting space for the Pi and supporting electronics.
- Access for internal cables and future maintenance.
- A removable rear/access section is being considered.

The enclosure is being developed in CAD with 3D printing in mind. The model has not yet been validated with a physical print, so fit, clearances, cable routing and button mechanisms still need careful checking.

## System concept

Redstone AI is designed as a system of connected parts, not one magic component.

```text
             [ USER ]
       voice / touch / buttons / knob
                  |
                  v
        +----------------------+
        |      REDSTONE AI     |
        |                      |
        |  INMP441 microphone  |
        |  Touchscreen         |
        |  Physical controls   |
        +----------+-----------+
                   |
                   v
        +----------------------+
        | Raspberry Pi Zero 2 W|
        |     Main computer    |
        +------+----------+----+
               |          |
               v          v
          [ Speaker ]  [ Network ]
          MAX98357A    Online services
          + 4 Ω        (when useful)

        Future direction: smart-home
        connectivity and more interaction
        options
```

The Raspberry Pi handles device-side interaction and hardware control. Online services may provide capabilities that are too demanding to run locally. The final software architecture is still being evaluated.

## Current status

<badge color="success">Tested</badge> Audio capture from the INMP441 microphone has worked in an earlier test, although the input level was quiet.

<badge color="warning">In progress</badge> Raspberry Pi power and boot setup. A recent power-on attempt did not show the expected activity LED; that test was made without an SD card inserted, so it did not establish whether the board boots correctly.

<badge color="info">Design</badge> Hardware layout, touchscreen connections, physical controls and the 3D-printed enclosure are being worked out.

### Build checklist

- [x] Define the Redstone AI concept and its accessibility goals.
- [x] Select the Raspberry Pi Zero 2 W as the main computer.
- [x] Test INMP441 microphone audio capture.
- [x] Choose the current audio-output direction: MAX98357A + one 4 Ω speaker.
- [x] Define the physical interface direction: screen, four buttons and a rotary knob.
- [ ] Complete reliable Raspberry Pi power and boot testing.
- [ ] Improve microphone input quality.
- [ ] Integrate and test the amplifier and speaker.
- [ ] Finalize the touchscreen and verify HDMI display plus USB touch.
- [ ] Integrate the ADS1115 and potentiometer.
- [ ] Finalize a safe, reliable power solution.
- [ ] Finish and review the enclosure CAD model.
- [ ] Check component fit, cable routing and button movement.
- [ ] Print and assemble the enclosure.
- [ ] Develop the device interaction software.
- [ ] Test the complete device as one working system.

For more detailed notes and decisions, see [the build status log](docs/BUILD_STATUS.md).

## Design principles

- **Keep it simple:** everyday interactions should not require a pile of separate devices.
- **Make it accessible:** explore voice, touch and physical controls.
- **Build what can be tested:** distinguish working hardware from planned ideas.
- **Use the right computer for the job:** keep the Pi's workload realistic.
- **Document the real progress:** record decisions, tests and problems honestly.

## The builder

Redstone AI is an independent student engineering project by **Saad Zakaria**, developed in Morocco.

The project brings together artificial intelligence, embedded systems, electronics, robotics and practical problem-solving.

---

<div align="center">

### ONE BLOCK AT A TIME.

*Plan it. Build it. Test it. Improve it.*

</div>
