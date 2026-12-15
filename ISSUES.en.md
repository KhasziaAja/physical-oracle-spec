# Open Engineering & Physics Challenges (`ISSUES.en.md`)

*日本語版: [ISSUES.ja.md](./ISSUES.ja.md)*

> **Document ID**: POES-ISSUES-01  
> **Status**: Open Call for Research & Contributions (Public)  
> **License**: MIT License  
> **Engineering Note**: AI-Assisted Structural Engineering

This document catalogs the ten primary unresolved semiconductor, cryptographic, signal-processing, and supply-chain bottlenecks (`Issue #01` through `Issue #10`) required to transition **Physical Oracle & Edge Spec** from formal specification to mass-producible hardware. Pull requests, formal proofs, SPICE/Verilog simulations, and prototype benchmarks are welcomed.

---

## Layer A: Semiconductor Packaging & Hardware Physics

### Issue #01: `[Packaging / Physics]` Thermal Crosstalk Isolation Inside Monolithic SiPs (`Patch-OE-02`)
* **Problem Statement**: `Patch-OE-02` mandates co-packaging the physical sensor die (thermal, optical, MEMS) and the cryptographic enclave (TEE/PUF) inside a single System-in-Package (SiP) to eliminate exposed PCB traces. However, intense cryptographic computation (such as ZKP generation) generates localized die heat that conducts across the millimeter-scale package and contaminates co-packaged thermal or optical sensors.
* **Open Challenge**: Design a micro-scale thermal isolation trench (e.g., etched air-gap interposer or thermoelectric barrier) within a sub-$5\text{ mm}$ SiP footprint, or formulate an on-chip thermal transfer function capable of subtracting self-heating transients in real time without leaking side-channel power profiles.

### Issue #02: `[Cryptography / Silicon]` Sub-Milliwatt Enclave ZKP Execution Latency (`Patch-OE-01`)
* **Problem Statement**: `Patch-OE-01` requires computing multi-modal phase correlations and generating a Zero-Knowledge Proof strictly inside the edge TEE so raw waveforms never leave the device. Current embedded enclaves (e.g., ARM TrustZone with $< 4\text{ MB}$ secure RAM) experience multi-second stalls and prohibitive energy spikes when executing standard SNARK circuits over time-series buffers.
* **Open Challenge**: Specify an ultra-lightweight folding ZKP circuit (e.g., Nova or Sangria variants) and minimal hardware gate accelerator profile capable of proving phase-lagged cross-correlation over $10^3$ time-series samples in $< 50\text{ ms}$ under a $< 10\text{ mW}$ power envelope.

### Issue #03: `[Material Science]` Mitigating Aging-Induced False Triggers in Destructive Tamper Meshes (`Patch-OE-02`)
* **Problem Statement**: Ultra-fine conductive tamper meshes wrapping `Assurance Level A` SiPs must sever and zeroize keys upon micro-probe insertion. However, industrial, automotive, and outdoor deployments subject packages to thermal cycling ($-40^\circ\text{C}$ to $+85^\circ\text{C}$), humidity, and mechanical vibration, causing natural metal electromigration or micro-fractures that falsely trigger key erasure ("self-bricking").
* **Open Challenge**: Develop an elastic conductive polymer/composite mesh or differential impedance-spectrum classifier capable of distinguishing localized micron-scale mechanical piercing from gradual macro-scale thermal expansion and vibration over a 10-year operational lifespan.

---

## Layer B: Signal Processing & Factory Calibration

### Issue #04: `[Signal Processing]` Eliminating Thermal Chamber Bottlenecks in Factory PUF Calibration (`Patch-OE-04`)
* **Problem Statement**: `Patch-OE-04` relies on factory-calibrated temperature compensation curves $\hat{R}_i(T(t), \Delta t)$ to prevent false lockouts across ambient temperature swings. Sweeping every manufactured chip across $-20^\circ\text{C}$ to $+85^\circ\text{C}$ in thermal test chambers multiplies testing time and cost by orders of magnitude, breaking commercial viability.
* **Open Challenge**: Formulate a Physics-Informed Neural Network (PINN) or semiconductor process-parameter estimator that predicts a chip's non-linear high/low-temperature PUF drift trajectory solely from a single millisecond-scale room-temperature pulse test on the assembly line.

### Issue #05: `[RF / Sensing]` Multipath Clutter Cancellation in Zero-Power Backscatter Interrogation (`Patch-OE-03`)
* **Problem Statement**: Passive `Class D` tags rely on reader-side measurement of non-linear harmonic and polarization distortions in reflected RF or optical backscatter (`Assurance Level C`). In dense metal warehouses or dynamic human environments, ambient multipath reflections severely degrade the Signal-to-Noise Ratio (SNR), masking the tag's microscopic PUF signature.
* **Open Challenge**: Define a multi-frequency harmonic modulation and spatial beamforming protocol that isolates sub-millimeter tag-intrinsic backscatter non-linearities from dynamic environmental clutter without adding active power circuitry to the tag.

---

## Layer C: Space-Time Continuity & Natural Synchronization

### Issue #06: `[Physics / Navigation]` Bounding Double-Integration Drift in Offline Inertial Anchors (`Patch-OE-05`)
* **Problem Statement**: During disconnected intervals (`Link = 0`), `Patch-OE-05` bounds spatial displacement using 3-axis MEMS inertial navigation (IMU). Because position requires double integration of acceleration, consumer and industrial MEMS IMUs accumulate hundreds of meters of positional drift within tens of minutes, invalidating offline spatial alibis.
* **Open Challenge**: Standardize an offline sensor-fusion filter that locks MEMS IMU trajectories against zero-infrastructure environmental fingerprints—specifically local geomagnetic crustal anomalies, barometric altitude gradients, floor vibration spectra, and 50/60 Hz ambient lighting flicker phases—to bound drift within $< 5\text{ m}$ over 24 hours without GNSS or network links.

### Issue #07: `[Time Sync]` Infrastructure-Free Natural Clock Synchronization (`Patch-OE-05`)
* **Problem Statement**: Verifying speed-of-light RTT bounds and cross-node simultaneity requires tamper-resistant timestamps. Network Time Protocol (NTP) is vulnerable to delay attacks, GNSS signals are easily spoofed, and Chip-Scale Atomic Clocks (CSAC) exceed the cost and power budgets of most edge nodes.
* **Open Challenge**: Design a consensus-free clock anchoring protocol enabling low-cost Temperature-Compensated Crystal Oscillators (TCXOs) to discipline clock drift against wide-area natural physical broadcasts—such as continental Electrical Network Frequency (ENF) micro-fluctuations, cosmic-ray muon coincidence showers, or VLF atmospheric lightning pulses.

---

## Layer D: Supply Chain, Lifecycle & Brownfield Integration

### Issue #08: `[Supply Chain]` Post-Fabrication Entropy Injection Against Foundry Key Cloning
* **Problem Statement**: If a device's PUF response table or root key is provisioned during semiconductor wafer fabrication or packaging, a compromised foundry or test-house operator could clone the physical secret prior to shipment.
* **Open Challenge**: Specify a post-fabrication, field-activatable entropy injection mechanism (e.g., user-triggered eFuse/anti-fuse laser burn-in or controlled dielectric breakdown) that irreversibly randomizes and locks the PUF challenge-response space at the deployment site, ensuring the manufacturer never possesses the final hardware secret.

### Issue #09: `[Governance / Lifecycle]` Cryptographic Handover & Revocation Upon Hardware Destruction
* **Problem Statement**: Because cryptographic identity is permanently fused to a specific physical silicon die, accidental destruction of a sensor in the field or transfer of industrial asset ownership creates a continuity deadlock: how to revoke a destroyed node and transfer historical lineage to a replacement unit without enabling "double-counting" (running old and new sensors simultaneously).
* **Open Challenge**: Define a multi-signature physical handover protocol combining destructive proof-of-death telemetry (or physical shard verification) with a time-locked transition window to prevent dual-node Sybil forks.

### Issue #10: `[Legacy Integration]` Non-Contact Acoustic & Load Verification for Brownfield Retrofits
* **Problem Statement**: Over 95% of existing industrial machinery and vehicles communicate over unauthenticated legacy buses (RS-485, raw CAN, 4–20 mA analog loops). When attaching an external `Assurance Level B` Retrofit Oracle, an adversary can spoof the legacy wire interface between the machine and the adapter.
* **Open Challenge**: Establish a standardized non-contact cross-validation profile fusing Non-Intrusive Load Monitoring (NILM current harmonic signatures on external power mains) with chassis piezo-acoustic vibration spectra to physically verify machine state independently of legacy data wires.