## VoiceMouse

**Status:** this repository contains only a written specification, [PROMPT_SPEC.md](PROMPT_SPEC.md), for an Android app that moves a Windows mouse pointer with voice pitch (X) and volume (Y). No app code has been written yet; the spec is meant to be handed to an AI model to generate the code.

### Overview

The planned "VoiceMouse" is an Android app designed to allow users to control their mouse pointer on a Windows computer using their pitch to move the pointer along the X-axis and volume to move it along the Y-axis. This app provides a way to interact with your computer, enhancing accessibility and offering a hands-free alternative to traditional mouse control.

### Goal

The goal of this tool is to provide an funny way for users to control their computer mouse pointer using voice pitch and volume. By leveraging these audio cues, users can gain a new level of interaction with their computer, potentially benefiting those with physical disabilities or anyone looking for a novel way to control their mouse.

### Features

- Control the mouse pointer using voice pitch (X-axis) and volume (Y-axis).
- Configurable minimum, maximum, and default values for pitch and volume.
- Connects to the computer via USB cable or Bluetooth for seamless interaction.
- User-friendly interface for setting up and calibrating voice controls.
- Real-time feedback to help users understand their pitch and volume levels.

### Connectivity

- **USB Cable:** Allows the phone to act as a mouse pointer when connected to a computer.
- **Bluetooth:** Provides a wireless option for connecting the phone to the computer (preferred if possible).

### Prompt Specification

This project is based on a detailed [Prompt Specification](PROMPT_SPEC.md) designed to guide its creation. The prompt provides high-level information that fully describes the application with the least amount of details necessary to ensure the final product meets the intended goals without writing the actual code. It covers aspects such as input constraints, connectivity options, real-time feedback, and additional details.
