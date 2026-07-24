# 🛒 Open-Source Mechatronic Vending Machine

An open-source, fully functional vending machine built with **Arduino Mega** and custom 3D-printed mechanics. 

This project integrates inventory management, digital coin processing, and precise mechanical actuation to deliver products seamlessly.

![Vending Machine Final Build](vending_overview.jpeg)

---

## 📝 Table of Contents
- [Overview](#overview)
- [Hardware Architecture](#hardware-architecture)
- [Software & Logic](#software-logic)
- [Mechanical Design & Assembly](#mechanical-design-assembly)
- [Pin Mapping](#pin-mapping)
- [Installation & Setup](#installation-setup)
- [Team & Contributions](#team-contributions)

---

## <a id="overview"></a>💡 Overview
The objective of this project is to simulate an industrial vending machine using accessible hardware. By translating circular motor motion into linear motion, the machine precisely dispenses items from 4 independent slots. 

### Key Features:
- **OOP C++ Architecture:** Clean, modular code using classes (`VendingSlot`) to manage independent motor states.
- **Smart Payment Processing:** Reads pulses from an optical coin sensor and manages dynamic credit calculations.
- **State Machine Logic:** Safely transitions between Standby, Item Selection, Payment Processing, Dispensing, and Mechanical Reset states.
- **Power Efficiency:** Stepper drivers are programmatically disabled (Enable pin HIGH) when idle to prevent overheating.

---

## <a id="hardware-architecture"></a>🛠️ Hardware Architecture
The system is divided into three main subsystems:

1. **Control & Actuation:**
   - **Arduino Mega 2560:** Chosen for its extensive I/O pin count.
   - **RAMPS 1.4 Shield:** Simplifies wiring for multiple stepper drivers.
   - **NEMA 17 Stepper Motors (x4):** Provide high-torque rotational movement.
   - **DRV8825 Stepper Drivers:** Set for precise microstepping and current limiting.
   
2. **User Interface (I/O):**
   - **16x2 I2C LCD Display:** Provides real-time feedback (stock status, price, current credit).
   - **4x4 Matrix Keypad:** Allows users to input product selections.

3. **Payment System:**
   - **Optical Coin Acceptor (LM393):** Registers inserted coins via physical interruption of the optical sensor.

---

## <a id="software-logic"></a>💻 Software & Logic
The codebase (`vending.ino`) relies on the robust `AccelStepper` library for non-blocking motor control.

### The `VendingSlot` Class
Each physical product slot is instantiated as an object, encapsulating its specific motor pins and dispensing logic. 
*   `dispense()`: Activates the driver, rotates the motor 6400 steps (configurable), and dispenses the item.
*   `resetarePozitie()`: Once a slot is empty, the pusher plate is automatically retracted to the absolute zero coordinate (0) to allow for easy restocking.

### State Machine Workflow
1. **Standby:** Displays "Alege un produs". Motors are disabled.
2. **Selection:** User presses a keypad button (1-4). System verifies stock `stoc[index] > 0`.
3. **Payment:** System waits for coin pulses, incrementing credit.
4. **Dispense:** Triggers the specific `VendingSlot` object to push the item.
5. **Reset:** Decrements stock and checks if the slot requires a mechanical reset.

---

## <a id="mechanical-design-assembly"></a>⚙️ Mechanical Design & Assembly

### 3D Printed Mechanisms
The linear actuation is achieved by connecting the NEMA 17 motor shaft to an M8 threaded rod. A custom 3D-printed pusher plate travels along this rod to eject the product.
![3D Printed Mechanism](3d_print.jpg)

### Wooden Enclosure
The chassis was constructed using 50x80 cm OSB panels, precisely cut and sanded. It features a separate secure compartment for electronics and a plexiglass front door for visibility.

![Assembly Process](me.jpg)

---

## <a id="pin-mapping"></a>🔌 Pin Mapping

| Component | Pin(s) / Details |
| :--- | :--- |
| **Coin Sensor** | Digital Pin 2 |
| **LCD Display** | I2C (Address 0x27) |
| **Keypad Rows** | 47, 45, 43, 41 |
| **Keypad Cols** | 39, 37, 35, 33 |
| **Motor Slot 1 (X)** | Step: 54, Dir: 55, En: 38 |
| **Motor Slot 2 (Y)** | Step: 60, Dir: 61, En: 56 |
| **Motor Slot 3 (Z)** | Step: 46, Dir: 48, En: 62 |
| **Motor Slot 4 (E1)**| Step: 36, Dir: 34, En: 30 |

---

## <a id="installation-setup"></a>🚀 Installation & Setup
1. Clone this repository.
2. Open `vending.ino` in the Arduino IDE.
3. Install the required libraries via the Library Manager:
   - `Wire.h` (Built-in)
   - `LiquidCrystal_I2C`
   - `Keypad`
   - `AccelStepper`
4. Assemble the RAMPS 1.4 shield on top of the Arduino Mega.
5. Connect the hardware according to the pin mapping table.
6. Upload the code to the Arduino Mega.

---

## <a id="team-contributions"></a>👥 Team & Contributions
This project was developed as a university assignment for Mechatronics:
*   **Mustață Bianca-Andreea** - Hardware and Software Actuation System (Motor control, C++ Logic).
*   **Guloiu Ionela-Daria** - User Interface & Payment System (Hardware/Software).
*   **Priboi Luca Mihai** - Mechanical Design, 3D Printing & Enclosure Assembly.
