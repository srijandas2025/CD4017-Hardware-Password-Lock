



# 🔐 Microcontrollerless CD4017 Keypad Password Unlock System

A low-cost, purely hardware-based electronic combination lock designed using the **CD4017 CMOS Decade Counter IC**. This project replaces expensive microcontrollers and firmware with pure sequential digital logic, tactile switches, and steering diodes.

---

## 📸 Project Gallery
### Working Video 

https://github.com/user-attachments/assets/bee87fff-bf91-41bf-a550-a48e04d8e21f

### Circuit Diagram
![Circuit Diagram](Microcontrollerless_KeyPad_Password_Unlock_System_Circuit_Diagram.jpeg)

### Hardware Prototype
| CD4017 Core Circuit (Top View) | Keypad & 9V Battery Assembly |
| :---: | :---: |
| ![View 1](Microcontrollerless_KeyPad_Password_Unlock_System_View1.jpeg) | ![View 2](Microcontrollerless_KeyPad_Password_Unlock_System_View2.jpeg) |

| IC Soldering & Connections | Backside Wiring View |
| :---: | :---: |
| ![View 3](Microcontrollerless_KeyPad_Password_Unlock_System_View3.jpeg) | ![View 4](Microcontrollerless_KeyPad_Password_Unlock_System_View4.jpeg) |

---

## ✨ Key Features

- **Zero Microcontroller / No Coding:** Operates completely on hardwired digital logic—no Arduino, ESP32, or software flashing required.
- **Ultra Low Cost:** Built using common, inexpensive discrete components available locally.
- **Anti-Brute-Force Reset:** Pressing any wrong digit immediately triggers the Reset pin (Pin 15), wiping the sequence back to zero.
- **Expandable Load Control:** Includes a BC547 transistor and relay driver stage to control external loads (solenoid locks, lamps, buzzers, etc.) alongside an indicator LED.
- **Hardware-Configurable Passcode:** You can easily change the 4-digit unlock sequence just by rearranging the button-to-pin wiring (A, B, C, D).
- **Compact & Portable:** Powered by a standard 9V battery with a manual power slide switch.

---

## 💡 Importance of This Project

- **Fundamentals of Digital Logic:** Demonstrates how decade counters, pull-down resistors, steering diodes, and sequential state stepping work at the hardware level.
- **Reliability & Simplicity:** With no firmware to crash or get corrupted, it offers a straightforward, low-power alternative for basic access control and educational demos.
- **Ideal for Students & Makers:** A great hands-on build for ECE students and electronics hobbyists learning to move beyond software-dependent designs.

---

## 🛠️ Components Required

| Component | Quantity | Purpose / Notes |
| :--- | :---: | :--- |
| **CD4017BE / HCF4017BE IC** | 1 | CMOS Decade Counter IC |
| **Tactile Push Buttons** | 10 | 0–9 Numeric Keypad (4 Unlock, 6 Reset) |
| **1N4007 Diodes** | 5 | Logic isolation / steering diodes (4 for outputs, 1 flyback for relay) |
| **100kΩ Resistors** | 2 | Pull-down resistors for Clock (Pin 14) and Reset (Pin 15) |
| **470Ω Resistor** | 1 | Current-limiting resistor for the output indicator LED |
| **LED (5mm)** | 1 | Visual unlock status indicator |
| **BC547 NPN Transistor** | 1 | Relay driver switch (for external load version) |
| **5V / 6V Relay Module** | 1 | Optional: Switches high-power AC/DC loads |
| **9V Battery & Snap Connector** | 1 | Main power supply |
| **Slide Switch** | 1 | Optional: Master power ON/OFF switch |
| **Wires & Perfboard/Base** | — | For keypad mounting and point-to-point soldering |

---

## ⚙️ How the Circuit Works

The **CD4017** is a 10-stage decade counter that activates one output pin (`Q0` to `Q9`) at a time, advancing sequentially each time it receives a high pulse on its **Clock pin (Pin 14)**.

### 1. Default State (Locked)
- On power-up, the IC starts at **Q0**.
- The two **100kΩ resistors** act as pull-down resistors, keeping the **Clock (Pin 14)** and **Reset (Pin 15)** pins at logic `LOW` (0V) so the IC does not trigger falsely from electrical noise.

### 2. Entering the Correct Password
- Four specific keypad buttons are wired as **Unlock Buttons** (`2`, `9`, `4`, `6` in this schematic) connected to the IC's sequential outputs (`Q0`, `Q1`, `Q2`, `Q3` via steering diodes `A`, `B`, `C`, `D` in order).
- **Correct Sequence (`2 → 9 → 4 → 6`):**
  1. Pressing **`2`** takes the `HIGH` signal from the active first output and feeds it to the **Clock pin (Pin 14)**, stepping the counter forward.
  2. Pressing **`9`** sends the next `HIGH` signal to the Clock pin, advancing another step.
  3. Pressing **`4`** advances the counter again.
  4. Pressing **`6`** sends the final pulse, turning **`HIGH`** the final unlock output pin.

### 3. Unlock State & Load Activation
- When the final unlock output goes `HIGH`:
  - The **indicator LED** turns ON via the **470Ω** current-limiting resistor.
  - Current flows to the base of the **BC547 NPN transistor**, switching it ON to energize the **Relay coil**, which powers the connected **Load** (such as a door lock or bulb).
  - A **1N4007 flyback diode** across the relay coil protects the transistor from voltage spikes when switching off.

### 4. Wrong Key Press (Auto-Reset)
- The remaining six buttons (`0`, `1`, `3`, `5`, `7`, `8`) are all wired directly between `+9V` and the **Reset pin (Pin 15)**.
- Pressing **any** wrong button immediately sends a `HIGH` signal to Reset, snapping the CD4017 back to its initial locked state.
- Similarly, pressing the Unlock buttons **out of order** won't provide a valid pulse to the Clock pin because only the active sequential output is `HIGH` at that moment.

### 5. Role of the 1N4007 Diodes
- Diodes are placed on the outputs to prevent reverse current flow and short circuits between active and inactive pins if multiple buttons are pressed simultaneously.

---

## 🔧 How to Change the Password

To set a new 4-digit passcode, simply swap the jumper wires connecting your chosen 4 buttons to outputs `A`, `B`, `C`, and `D` (in sequence) and wire all remaining 6 buttons to the **Reset** bus.

---

## 👤 Author

**Srijan Das**  
- B.Tech ECE Student, Academy of Technology 
- GitHub: [@srijandas2025](https://github.com/srijandas2025)
