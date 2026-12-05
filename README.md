# CO2 Measuring Device with drift control For IEEE IMS student contest
This project  builds a specific  CO2 Measuring Device wich uses an ulterior sensor as a dummy for drift control in order to achieve higher measurement reliability and accuracy. 
the instrument combines remote sensing with reliable performace without the typical errors in the 

The system integrates sensing electronics and communication interfaces into a compact, purpose-built design. The hardware is supported by a custom-designed PCB, while the enclosure and filter cartridge are developed using 3D modeling. These solutions protect the components and provide proper mechanical integration for the complete instrument, making it suitable for remote environmental monitoring.

## Key Characteristics
* **Drift compensation:** Uses a reference sensor to detect and correct sensor drift.
* **CO₂ monitoring:** Measures and reports carbon dioxide concentration.
* **Remote sensing:** Supports remote environmental monitoring.
* **Digital signal processing:** Processes sensor readings to improve measurement stability and accuracy.
* **Custom hardware:** Integrates the sensors and supporting electronics on a purpose-designed PCB.
* **Mechanical integration:** Uses a 3D-designed enclosure and filter cartridge to support and protect the sensing system.

## PCB Project Choices

The electronics use a two-board architecture: a **Power Module** and a **Data Acquisition Module**, connected by a full-featured USB-C cable. Separating the boards keeps heat-generating power components away from the CO₂ sensors and makes each module easier to test and maintain.

* **Data Acquisition Module:** An ESP32-C6 interfaces with two SCD41 sensors on separate I²C buses because both sensors use the same fixed address. The OLED display shares one bus with a sensor. A ferrite-bead π filter and an AP7361C low-dropout regulator provide a cleaner 3.3 V rail for the sensors and logic.
* **Power Module:** A protected 18650 cell, TP4056 charger, battery-protection circuitry, and TPS61023 boost converter provide battery-powered 5 V output. A USB-C port supports charging and connection to the acquisition board; the design includes role management, ESD protection, and battery/fault telemetry.
* **Modularity and serviceability:** The two-board layout supports independent testing and upgrades. A replaceable 18650 cell and accessible battery connection simplify maintenance and current measurements.
* **Design trade-offs:** The two-board approach and additional filtering prioritize sensor stability and modularity, at the cost of more components and a USB-C interconnect compared with a single-board design.



### GitHub Repository & Team Contributions
Project responsibilities were divided among the team members as follows:

* **Oleg Petryshyn** — System architecture, hardware engineering, and PCB design
* **Daria Polidoro** — 3D CAD modeling and mechanical design of the enclosure and filter cartridge
* **Riccardo Sbardelatti** — Embedded firmware programming and digital signal processing
