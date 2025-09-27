# Piano Glove Project

## Project Overview

This project was developed for the **2025 NTU Electrical Engineering MakeNTU Hackathon**, where it won the **Conference Award – Best Application** and the **Infineon Enterprise Award – Second Prize**.  
The goal of this project is to build a "Piano Glove" system that integrates **computer vision** and **pressure sensing**.  
With smartphone camera tracking of finger positions, combined with PSoC6 development board pressure sensor data, users can experience playing a virtual piano anytime, anywhere.  
Slides and demo video: https://reurl.cc/AM9ymj

---

## Table of Contents

- [Project Overview](#project-overview)
- [System Features](#system-features)
- [Project Structure](#project-structure)
- [Execution Flow](#execution-flow)
- [Development Requirements](#development-requirements)
- [Installation](#installation)
- [Current Progress](#current-progress)
- [Current Limitations](#current-limitations)
- [Future Expansion](#future-expansion)
- [Team Members & Contributions](#team-members--contributions)
- [Version History](#recent-updates-summary)

---

## System Features

- **Camera Tracking**: Real-time finger position detection (via Mediapipe)
- **Multi-Finger Detection**: Supports simultaneous tracking of multiple fingers
- **Size Calibration**: User inputs real thumb–pinky distance, automatically calculating pixel/cm ratio
- **On-Screen Keyboard Mapping**: Automatically splits white and black key areas according to screen width
- **Sound Playback**: Outputs notes based on finger position and pressure data
- **Embedded Sensor Integration**: PSoC6 reads pressure values and sends data via UART to the main program
- **3D-Printed Glove Components**: STL files provided for assembly and physical prototyping

---

## Project Structure

```plaintext
piano_glove_project/
├── src/
│   ├── ADC_basic_1/             # PSoC6 firmware project (pressure sensing & data transfer)
│   ├── calibration.py           # Finger length calibration
│   ├── hand_detector.py         # Hand keypoint detection (Mediapipe)
│   ├── main.py                  # Main control flow
│   ├── new_screen_mapper.py     # Screen segmentation & note mapping
│   ├── new_sound_manager.py     # Sound management module
│   └── pressure_reader.py       # Reads pressure data via UART
├── 3D_printer.zip               # 3D-print files (STL) for glove design
├── README.md                    # Project documentation
```

---

## Execution Flow

1. Launch the program
2. 🖐️ User enters real thumb–pinky distance (cm)
3. 📷 Camera captures pixel distance automatically
4. 📏 System calculates pixel/cm → estimates real screen width
5. 🎹 White and black key positions are mapped automatically
6. 🖐️ Finger coordinates detected (currently integrated with index finger + pressure sensing)
7. 🎵 If a finger press is detected in a specific area → play corresponding note

---

## Development Requirements

- Python 3.9+
- PSoC Creator / ModusToolbox (for embedded firmware compilation)

Required Python packages:

```
numpy
scipy
opencv-python
mediapipe
sounddevice
```

---

## Installation

It is recommended to use a virtual environment and manually install the required packages:

```
pip install numpy scipy opencv-python mediapipe sounddevice
```

---

## Current Progress

- [✅] Camera integration (DroidCam)
- [✅] Calibration system (thumb–pinky distance → pixel/cm)
- [✅] Multi-finger tracking & pressure sensing integration
- [✅] Pressure-based volume control (note playback synced with physical sensor)
- [✅] Black key visualization & playback
- [✅] Chord support (multiple notes simultaneously)
- [✅] On-screen keyboard mapping & rendering (white and black keys)
- [✅] Pressure sensor data transfer completed (PSoC → UART → Python)

---

## Current Limitations

- ⚡ **Wired transmission only**: PSoC6 must connect via USB; wireless transmission (Bluetooth/Wi-Fi) not yet supported
- 📉 **Limited pressure sensitivity**: Current sensor lacks precision in distinguishing press intensity, affecting real-time volume and expressiveness

---

## Future Expansion

- 📶 Add Bluetooth module: Upgrade PSoC6 transmission to wireless for greater convenience
- 📱 Package the system as a mobile app or web UI
- 🎵 Extend performance techniques (glissando, vibrato, etc.)
- 🎹 Allow custom scale/key definition
- 🧠 Integrate machine learning to recognize playing style or provide intelligent note completion

---

## Team Members & Contributions

| Name        | Contribution                                                        |
| ----------- | ------------------------------------------------------------------- |
| Han Yu-Min  | 🎹 Main program architecture, gesture recognition & vision tracking |
| Wu Yi-En    | 🧤 Pressure sensor integration & PSoC firmware development          |
| Liu You-Tzu | 🖨️ Glove structure design & 3D printing models                      |
| Hsu Mi-Chi  | 🖨️ Glove structure design & 3D printing models                      |

---

## Recent Updates (Summary)

- **2025/05/05**: Added `3D_printer.zip` description and 3D printing folder structure
- **2025/05/05**: Added team member roles & awards
