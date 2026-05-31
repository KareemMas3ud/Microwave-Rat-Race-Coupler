# 2.4 GHz Microstrip Rat-Race Coupler: Design, Simulation, and Fabrication

## Project Overview & Objectives
This project encompasses the theoretical analysis, electromagnetic simulation, physical fabrication, and experimental validation of a 2.4 GHz Rat-Race (hybrid ring) coupler. The component was designed employing microstrip technology on a Glass Epoxy (FR4) substrate. The primary objective is to achieve equal power division (3 dB split) between output ports with precise phase manipulations of 0° (sum port) and 180° (difference port). This repository documents the entire engineering lifecycle of the coupler, highlighting the design methodology, simulation accuracy, and physical RF testing procedures.

## Theoretical Background
### S-Parameters & Microstrip Technology
The Rat-Race coupler is a fundamental microwave passive component used for power splitting and combining. It is characterized by four ports, connected by a ring of microstrip transmission lines with specific electrical lengths. 
- **Power Division**: An input signal at the sum port (Port 1) splits equally into the two output ports (Ports 2 and 3) in phase ($\Delta\phi = 0^\circ$).
- **Phase Reversal**: An input signal at the difference port (Port 4) splits equally, but out of phase ($\Delta\phi = 180^\circ$).
- **Isolation**: The isolation between the sum and difference ports, as well as between the two output ports, is theoretically infinite due to destructive interference of the traveling waves.

Microstrip technology was selected for its ease of fabrication and integration with planar microwave circuits. The FR4 substrate provides a cost-effective medium, albeit with specific dielectric properties that must be accounted for in high-frequency design to mitigate dielectric and radiation losses.

## Technical Implementation Details
* **Parameter Correction & Impedance Matching**: The physical dimensions of the microstrip lines were rigorously re-evaluated and corrected from existing literature values. A critical adjustment involved setting the feed line width to precisely 3 mm to achieve perfect 50 $\Omega$ impedance matching, ensuring maximum power transfer and minimizing reflections.
* **Electromagnetic Simulation (ANSYS HFSS)**: Comprehensive 3D full-wave electromagnetic simulations were conducted. The verified model demonstrated an exceptional magnitude response at the 2.4 GHz design frequency:
  * **Insertion Loss**: ~3 dB (ideal equal split).
  * **Return Loss ($S_{11}$)**: $< -20$ dB, indicating excellent input match.
  * **Isolation ($S_{41}$, $S_{23}$)**: $< -20$ dB, validating the isolation properties.
  * **Phase Response**: Verified the necessary 0° and 180° phase relationships between the respective output ports.

## Fabrication & Experimental Validation (VNA)
* **Prototype Fabrication**: The physical layout of the optimized Rat-Race coupler was fabricated using a chemical etching process on an FR4 substrate. The prototype was subsequently equipped with four 50 $\Omega$ SMA (SubMiniature version A) connectors for interfacial mating with measurement equipment.
* **VNA Measurements**: The fabricated prototype underwent rigorous experimental validation utilizing a Vector Network Analyzer (VNA). S-parameters were measured across a wideband sweep from 0 to 4 GHz. The empirical data corroborated the simulation results, validating the equal power splitting, impedance matching, and high isolation characteristics at the 2.4 GHz operating frequency.
* **Noise & Loss Analysis**: A practical evaluation of measurement artifacts and system losses was conducted. This analysis identified slight deviations from ideal simulation results, attributing them to SMA connector impedance discontinuities, soldering anomalies, and the inherent dielectric tangent losses of the FR4 substrate at 2.4 GHz.

## Credits & Acknowledgments
This project was prepared by:
* **Kareem Mohammed**
* **Rawan Essam**
* **Mahmoud Tarek**
* **Rawan Walaa**

**Supervision:**
* **Prof. Hani Ghali**
* **TA Malak Ibrahim**

*Department of Electrical Engineering and Communications, The British University in Egypt.*
