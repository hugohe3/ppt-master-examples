# 01_cover
Deep-ocean exploration has long faced a severe communications bottleneck because radio waves die within meters and acoustic modems crawl at tens of kilobits per second. This architecture brief outlines a scenario model for 470-nanometer subsea optical communications exploiting the abyssal 450 to 500 nanometer blue-green transmission window. Across clear deep ocean water, the architecture targets 1.2 gigabits per second burst optical throughput, up to 108 meters of abyssal link reach, and relay hop latency under 45 microseconds.

---

# 02_water_clarity_attenuation
Water clarity governs subsea optical link budgets through the Beer-Lambert exponential attenuation law, where received intensity decays with range according to the total attenuation coefficient c of lambda, equal to absorption plus scattering. In clear abyssal Jerlov I water, c drops near 0.04 inverse meters, allowing a 5-watt 470-nanometer transmitter to sustain 100 megabits per second out to 108 meters at a bit error rate below ten to the minus six. Moving shoreward from Jerlov IB at 82 meters through shelf water at 54 meters and coastal water at 28 meters down to turbid harbor water at 11 meters, particulate scattering drives nearly a tenfold contraction in reach. Even so, blue-green optical links deliver three to four orders of magnitude more bandwidth than subsea acoustic links.

---

# 03_subsea_signal_chain
Six modular subsea assemblies bridge seabed fiber trunks all the way to shore operations. On the seabed transmit segment, a 5-watt solid-state 470-nanometer laser diode feeds through an armored pressure-rated fiber splice into fixed seabed optical relay hubs. Across the water column, free-space 470-nanometer optical bursts transfer data to and from tether-free autonomous underwater vehicles patrolling down to 4,000 meters. High-gain quadrant avalanche photodiode receivers lock onto incoming beam centroids and pass aggregated telemetry upward to solar-powered surface gateway buoys for radio and satellite backhaul.

---

# 04_optical_burst_link
In operation, coherent 470-nanometer optical bursts turn multi-hour data recoveries into brief hovering passes. Operating at the pelagic absorption minimum, a 1.2 gigabit-per-second link offloads a 10-gigabyte multibeam sonar archive in just 67 seconds while keeping propagation latency below 45 microseconds for closed-loop robotic teleoperation. Crucially, this removes the need for fragile mechanical wet-mate plugs at 4,000 meters depth: autonomous vehicles simply hover inside beam range, dump mission logs, and resume patrol without surfacing.

---

# 05_optical_lock_acquisition
Holding gigabit optical alignment in deep cross-currents requires a three-stage acquisition and tracking pipeline anchored by an omnidirectional sapphire dome beacon. First, wide-angle beacon sweep projects a plus-or-minus 60-degree acquisition halo that detects approaching vehicles up to 120 meters away without pre-alignment. Second, a four-quadrant avalanche photodiode samples beam centroid offset at 2 kilohertz, converging to sub-milliradian lock within milliseconds. Finally, closed-loop gimbal steering compensates for 1.5 meter-per-second surge currents and thruster sway to sustain error-free optical bursts.

---

# 06_geodesic_relay_orb
To support multi-vehicle swarms without shadowing, fixed seabed hubs evolve into 360-degree geodesic relay spheres housed inside Grade-5 titanium hulls rated to 600 bar at 6,000 meters depth. Twelve faceted sapphire lenses eliminate hemispherical blind arcs around the sphere, while an internal four-node photonic switch routes four simultaneous autonomous vehicle links with zero contention. Around the equator, a continuous rotary gimbal ring maintains steady cross-link alignment as swarm members maneuver around the observatory.

---

# 07_modality_tradeoff_table
Comparing subsea communication modalities clarifies why no single physical layer solves every mission requirement. Acoustic modems span 1 to 10 kilometers for wide-area command and positioning, yet peak at 10 to 50 kilobits per second with 1 to 4 seconds of latency. Submerged VLF radio provides sub-millisecond contact handshakes only within 1 to 10 meters, whereas blue-green optical links deliver 100 to 1,200 megabits per second at under 45 microseconds across 30 to 110 meters. The architectural verdict is a hybrid stack: acoustic links handle kilometer-scale fleet dispatch and homing, then hand off inside 100 meters to 470-nanometer optical bursts to break the ten-thousand-fold acoustic throughput bottleneck.

---

# 08_rollout_closing
Scaling from single-vehicle trials to persistent ocean observatories follows a disciplined three-phase roadmap. Phase one in 2026 validates single-vehicle optical docking at 500 meters depth, proving 1.2 gigabit-per-second offloads and 2-kilohertz lock stability under surge. Phase two in 2027 expands to a four-node geodesic shelf mesh at 2,000 meters with acoustic homing handoff across multi-vehicle swarms. By 2028, phase three deploys 6,000-meter titanium abyssal nodes tied to surface gateway buoys, demonstrating how tether-free blue-green photonics turns subsea fleets into real-time ocean observatories.
