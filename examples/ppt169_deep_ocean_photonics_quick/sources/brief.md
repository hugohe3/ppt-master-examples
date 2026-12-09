# Deep-Ocean Photonics — Architecture Brief & Scenario Model

## Topic & Audience

Technical architecture brief on **deep-ocean photonics**: high-bandwidth, tether-free subsea laser telemetry operating in the abyssal **450–500 nm blue-green optical transmission window** (centered at **470 nm**). All numerical performance figures represent an illustrative engineering scenario model rather than field-measured specifications of a single commercial product.

## Core Physical Parameters & Scenario Figures

- **Optical window & attenuation**: Beer-Lambert exponential decay $I(z) = I_0 \cdot e^{-c(\lambda)z}$, with total attenuation $c(\lambda) = a(\lambda) + b(\lambda)$ dropping to $\approx 0.04\text{ m}^{-1}$ in clear abyssal Jerlov I water.
- **100 Mbps link reach by water clarity** (5 W optical TX, 470 nm blue-green laser diode, target $\text{BER} < 10^{-6}$):
  - Jerlov I (Abyssal): **108 m**
  - Jerlov IB (Open ocean): **82 m**
  - Jerlov II (Continental shelf): **54 m**
  - Jerlov 1C (Clear coastal): **28 m**
  - Jerlov 5C (Turbid harbor): **11 m**
- **End-to-end modular titanium signal chain (6 hardware blocks)**:
  1. 470 nm Laser Diode transmitter (1.2 Gbps burst modulation)
  2. Armored Fiber Splice backhaul
  3. Seabed Optical Relay hub
  4. Autonomous AUV Rover mobile carrier (hover-free fly-by harvest)
  5. Quadrant APD Receiver photodetector
  6. Surface Gateway Buoy (LEO satcom uplink)
- **Burst link dynamics**: **1.2 Gbps** burst throughput offloads a **10 GB** sonar log in **67 s** at **< 45 µs** relay hop latency, eliminating wet-mate mechanical connectors at **4,000 m** depth.
- **Three-stage optical acquisition & tracking**:
  1. Wide-angle **±60°** diffused blue-green acquisition halo out to **120 m** (no prior GPS or tether)
  2. Four-cell avalanche photodiode (APD) array measuring sub-milliradian centroid error at **2 kHz**
  3. Fast steering mirror / closed-loop gimbal compensating **1.5 m/s** cross-current surge drift
- **Omnidirectional relay node**: 12 faceted sapphire transceiver lenses for **360°** swarm coverage, grade-5 titanium pressure hull rated to **6,000 m / 600 bar**, rotating equatorial gimbal ring, and 4-node onboard photonic switch with zero acoustic contention.
- **Subsea wireless modality trade-offs**:
  - Acoustic Modem: 1–10 km, 10–50 kbps, 1–4 s latency (command & wake-up positioning)
  - Submerged RF (VLF): 1–10 m, 1–10 Mbps, < 1 ms latency (turbid close-contact dock handshake)
  - Blue-Green Optical: 30–110 m, 100–1,200 Mbps, < 45 µs latency (bulk sonar offload & live ROV video)
  - Acoustic + Optical Hybrid: 10 km + 100 m, 1,200 Mbps burst, < 45 µs local (long-range steering into optical burst harvest)
- **Three-phase deployment roadmap**:
  - Phase I (2026 Dock Trials): hover-free 1.2 Gbps coastal pier offloads across 15–30 m harbor turbidity; retire manual wet-mate docking
  - Phase II (2027 Shelf Mesh): 4-node continental shelf handover under 1.5 m/s currents
  - Phase III (2028 Abyssal Grid): 4,000 m seabed stations linked via surface LEO satcom buoys for 24/7 uncrewed ocean monitoring
