# Bicycle Speedometer (Prędkościomierz Rowerowy)

A compact, energy-efficient, and low-cost digital bicycle speedometer designed as a complete hardware and software system. The device measures the wheel's rotational speed using a magnetic sensor and displays real-time data on an OLED screen.

---

## Features
* **Full System Design:** Developed from scratch, including schematics, PCB layout, and simulation.
* **Low-Power Optimization:** Powered by two standard AAA batteries with a high-efficiency step-up converter.
* **Reverse Polarity Protection:** Features a low-loss P-MOSFET circuit to protect internal components from incorrect battery insertion.
* **Compact Ergonomics:** Tailor-made, small-footprint PCB featuring integrated battery clips and accessible programming headers.

---

## Hardware Architecture & Components

The system is split into distinct functional blocks optimized for low current draw:

* **Microcontroller:** **STM32G030F6P6** (ARM Cortex-M0+), chosen for its low cost, efficiency, and rich peripheral set.
* **Sensor & Signal Conditioning:** **DRV5055** linear Hall effect sensor paired with an **LM393** comparator. It detects a wheel-mounted magnet and triggers precise external interrupts on the MCU.
* **Display:** **128x64 OLED** screen communicating via the I2C protocol.
* **Power Management:** **LT1615** step-up DC-DC converter, boosting the variable 2x AAA battery voltage (~2.4V - 3V) up to a stable 3.3V rail.
* **Protection:** **IRLML6402** P-channel MOSFET combined with a **BAT54J** Schottky diode for near-zero voltage drop reverse polarity safety.

---

## PCB Design Specification

The printed circuit board was designed using **KiCad**.

* **Dimensions:** 64.5 mm × 34.0 mm (highly compact).
* **Trace Widths:** 0.3 mm for standard signals, 0.4 mm for power supply traces to mitigate voltage drops.
* **Layout Design:** The AAA battery holder and SWD programming header are mounted on the bottom side to minimize overall dimensions and simplify enclosure manufacturing.
