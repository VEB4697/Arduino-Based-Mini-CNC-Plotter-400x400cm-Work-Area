# Arduino Based Mini CNC Plotter (400x400cm Work Area)

An Arduino-powered Mini CNC Plotter featuring a 400x400cm (or mm) work area. This repository contains the mechanical 3D printing (STL) models and pre-configured G-code plotting jobs to build and run the plotter.

---

## 📂 Project Structure

```text
├── Mechanical/
│   ├── STL Files/        # 3D printable mechanical parts
│   └── Gcodes/           # Pre-generated G-code jobs for plotting
├── .gitignore            # Excludes temporary and system files
└── README.md             # Project documentation (this file)
```

### ⚙️ Mechanical STL Files (`Mechanical/STL Files/`)
These are the 3D-printable parts for the CNC plotter's chassis, axis rails, gears, and pen holder mechanism:

*   **Pen Axis & Holder:**
    *   `Pen Holder.stl` - The mounting bracket and slide mechanism for the drawing pen.
    *   `Ball.stl`, `Ball-Holder.stl`, `Ball-Holder-joint.stl` - Components for the gimbal or joint mechanism.
*   **Chassis & Enclosure:**
    *   `Circuit-Enclosure.stl` & `Circuit-Enclosure-Cover.stl` - A protective casing for the Arduino board and CNC shield.
*   **X-Axis Transmission:**
    *   `X Axis Rail Part 1.stl` & `X Axis Rail Part 2.stl` - Guide rails for the X-axis carriage.
    *   `X Axis GearPart 1.stl` & `X Axis Gear Part 2.stl` - Gear teeth/rack for X-axis movement.
*   **Y-Axis Transmission:**
    *   `Y Axis Rail Part 1.stl` & `Y Axis Rail Part 2.stl` - Guide rails for the Y-axis.
    *   `Y Axis Gear Part 1.stl` & `Y Axis Gear Part 2.stl` - Gear components for Y-axis drive.
    *   `Gear.stl` - General gear for driving axis belts/racks.

### 📝 Plotting Jobs (`Mechanical/Gcodes/`)
A collection of G-code instructions ready to be streamed to the plotter, representing different designs and estimated execution times:
*   `Job1_42m.gcode` (~42 mins)
*   `Job2_2h8m.gcode` (~2 hours 8 mins)
*   `job3_2h23m.gcode` (~2 hours 23 mins)
*   `Job4_2h11m.gcode` (~2 hours 11 mins)
*   `Job5_1h58m.gcode` (~1 hour 58 mins)
*   `Job6_2h20m.gcode` (~2 hours 20 mins)
*   `Job7_2h31m.gcode` (~2 hours 31 mins)
*   `Job8_2h32m.gcode` (~2 hours 32 mins)

---

## 🛠️ Hardware Requirements

To assemble and run this CNC Plotter, you will need:
1.  **Microcontroller:** Arduino Uno (or compatible board).
2.  **Motor Driver Shield:** CNC Shield V3.
3.  **Stepper Drivers:** A4988 or DRV8825 stepper motor driver modules (minimum 2).
4.  **Stepper Motors:** NEMA 17 stepper motors (minimum 2).
5.  **Pen Lifter:** SG90 Servo motor (for lifting/lowering the drawing pen).
6.  **Power Supply:** 12V DC (minimum 3A to 5A) power adapter.
7.  **Linear Movement:** 8mm linear rods, GT2 timing belts, and pulleys (or corresponding rack/pinion gears as printed).
8.  **Structure:** 3D printed STL files, acrylic/wood base plate, and M3/M4/M5 hardware (screws and nuts).
9.  **Drawing Tools:** A fine-tip pen, pencil, or marker.

---

## 💻 Software Setup

### 1. Arduino Firmware
To interpret G-code, you need to flash the Arduino with **GRBL**.
*   If using a standard setup, download and flash the [GRBL repository](https://github.com/gnea/grbl) to your Arduino Uno.
*   *Note:* Standard GRBL does not natively support servo motors on the Z-axis. If using a servo motor for the pen lift, flash a fork of GRBL that supports servo control (often referred to as **grbl-servo** or **GRBL-M3**).

### 2. G-Code Sender
Use a G-code sender on your computer to stream `.gcode` files to the Arduino via USB:
*   [Universal Gcode Sender (UGS)](https://winder.github.io/ugs_website/)
*   [LaserGRBL](https://lasergrbl.com/)
*   [Candle](https://github.com/Denvi/Candle)

---

## 🚀 How to Run a Job

1.  **Assemble** the physical frame using the printed STL parts.
2.  **Wire** the stepper motors to the CNC Shield (X and Y drivers). Wire the pen servo to the Z-axis limits or custom servo pins depending on your GRBL version.
3.  **Connect** the Arduino to your computer and launch your G-Code Sender.
4.  **Configure** your axes step/mm settings (e.g., `$100`, `$101`, and `$102`) and feed rates.
5.  **Home** the machine and set your work coordinate system (WCS) origin `(X0, Y0, Z0)` at the bottom-left corner of the workspace.
6.  **Load** one of the `.gcode` files from the `Mechanical/Gcodes/` directory.
7.  **Start** the job and watch the plotter draw!
