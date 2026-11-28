# System Architecture & Defense Topologies (`01_architecture.en.md`)

*日本語版: [01_architecture.ja.md](./01_architecture.ja.md)*

> **Document ID**: POES-SPEC-01  
> **Status**: RFC Draft v1.0 (Public Tier 1 Specification)  
> **License**: MIT License  
> **Engineering Note**: AI-Assisted Structural Engineering

This document defines the operational scope, system boundaries, five core defense patches (`Patch-OE-01` through `Patch-OE-05`), and the mathematical skeleton of **Physical Oracle & Edge Spec**.

---

## 1. Operational Scope and System Boundaries

### 1.1 Capabilities (Intended Guarantees)
1. **Non-Simulated Hardware Proof**: Cryptographically proves that telemetry originates from a specific physical silicon or optical device via Physical Unclonable Functions (PUF), eliminating cloud VM emulation.
2. **Analog-Layer Tamper & Spoofing Jig Detection**: Evaluates phase-lagged cross-correlations across orthogonal physical modalities—electrical power draw ($W$), thermal dissipation ($IR$), and ambient electromagnetic noise ($RF$)—to reject synthetic waveform injectors.
3. **Speed-of-Light Spatial-Temporal Locking**: Anchors physical location and trajectory via nanosecond Round-Trip Time (RTT-ToF) and Channel State Information (CSI) multipath signatures online, or bounded inertial navigation offline.
4. **OS-Untrusted Direct Enclave Binding**: Bypasses host operating systems and hypervisors by routing raw Analog-to-Digital Converter (ADC) streams directly into a Trusted Execution Environment (TEE) or Hardware Security Module (HSM).
5. **Tiered Alibi Grading**: Assigns a deterministic assurance rank (`Tier 1` through `Tier 3`) based on the physical packaging and sensor integration depth of the hardware node.

### 1.2 Non-Goals (Structural Limitations)
1. **No Semantic Truth Evaluation**: The protocol verifies that a physical sensor observed a specific physical signal at a given space-time coordinate. It makes no assertions regarding the ethical, scientific, or legal validity of the surrounding human activity.
2. **No Immunity Against Macro-Scale Physical Staging**: If an adversary constructs a full-scale replica physical environment around an uncompromised sensor (e.g., enclosing a sensor inside a synthetic climate chamber), the hardware faithfully reports the staged physical conditions.
3. **No Subjective or Non-Digitizable Telemetry**: Human qualitative reports or unrepeatable non-physical events fall outside the protocol boundary.
4. **No Full Thermodynamic Auditing on Disposable Tags**: Sub-dollar passive tags (`Class D`) cannot sustain on-chip thermal/RF cross-correlation and rely exclusively on reader-side backscatter interrogation (`Tier 3`).

### 1.3 Four System Boundaries (Responsibility & I/O Interfaces)

| Boundary | Inside Protocol Responsibility | Outside Protocol Responsibility | Standard Interface |
| :--- | :--- | :--- | :--- |
| **1. Analog vs. Digital Edge** | Direct ADC-to-TEE signing; cross-modal phase correlation inside enclave. | Physical destruction of sensor element; macro-scale physical staging outside enclosure. | Direct Enclave Bus (Isolated SPI/I2C or Monolithic SiP) |
| **2. Vendor vs. Spec** | PUF challenge-response schema, entropy requirements, and `Tier 1–3` criteria. | Semiconductor fabrication processes, thermal heatsink design, factory provisioning logistics. | Device Attestation Profile (`Class A–D`) |
| **3. Tier 1 Open vs. Tier 2 Closed** | **Tier 1 (Public)**: Telemetry JSON schema, ZKP circuit interface, ToF/CSI procedures. | **Tier 2 (Proprietary)**: Exact phase-lag constants ($\tau^*$), sensitivity weights, anomaly thresholds. | Oracle Verification API (Black-box score evaluation) |
| **4. Edge vs. Upper Layers** | Issuance of signed telemetry receipts and **Physical Origin Score** ($O_{\text{phys}}$). | Causal domain auditing, financial/actuarial pricing, AI model training ingestion. | Unified Physical Telemetry Schema (JSON / Protobuf) |

---

## 2. Five Defense Patches (`Patch-OE-01` – `05`)

Adversarial red-teaming against multi-sensor edge architectures exposes five structural contradictions between privacy, analog bus security, battery budgets, sensor aging, and offline operation. The specification resolves these via five mandatory defense patches:

### Patch-OE-01: In-Enclave Correlation ZKP
* **Vulnerability Addressed (Geolocation Side-Channel)**: Transmitting raw power waveforms, Electrical Network Frequency (ENF) fluctuations, or CSI multipath profiles to an external verifier leaks the physical geographic location and room geometry of the edge node, violating zero-knowledge privacy.
* **Defense Mechanism**: Raw physical waveforms never leave the edge device. Instead, the verifier supplies a verification circuit binary into the node's TEE. The enclave computes the multi-modal phase correlation internally and emits only a **Zero-Knowledge Proof (ZKP)** attesting that correlation thresholds were met, alongside a valid PUF signature.

### Patch-OE-02: Monolithic & Optical Binding
* **Vulnerability Addressed (Man-in-the-Sensor-Wire)**: When external sensors communicate with a TEE over exposed PCB traces, an adversary can attach micro-probes to inject synthetic analog/digital waveforms while the TEE still generates a valid remote attestation.
* **Defense Mechanism**: Any device utilizing exposed board-level sensor buses is strictly capped at `Tier 2` or lower. Achieving **`Tier 1 (Monolithic)`** requires co-packaging the sensor die (MEMS, photodiode, thermocouple) and the cryptographic enclave within a single resin-encapsulated **System-in-Package (SiP)** wrapped in a **Destructive Tamper Mesh**. Physical probing severs the mesh, immediately zeroizing the PUF root key.

### Patch-OE-03: Energy-Budgeted Challenge Gating
* **Vulnerability Addressed (Verification-Induced Battery/Thermal DoS)**: Flooding battery-powered wearables or energy-harvesting tags with dynamic cryptographic challenges depletes energy reserves or induces thermal runaway.
* **Defense Mechanism**:
  * **Active Nodes (`Class A / B / C`)**: Hardware-enforced energy and thermal caps ($E_{\text{budget}}$, $T_{\text{crit}}$) drop excess verification requests at the analog front-end before cryptographic execution.
  * **Passive Nodes (`Class D`)**: Active on-chip challenges are prohibited. The interrogating reader emits a calibrated RF/optical pulse and measures non-linear harmonic and polarization distortions in the passive **backscatter** reflection (zero edge power consumption).

### Patch-OE-04: Dual-Baseline Fuzzy Extractor
* **Vulnerability Addressed (False-Positive Lockout from Aging/Temperature)**: Ambient temperature swings and multi-year silicon aging alter PUF responses and RF reflection baselines, risking permanent lockout of legitimate hardware.
* **Defense Mechanism**: Combines a standard error-correcting **Fuzzy Extractor** with a **Dual-Baseline State Estimator** (Kalman-filtered drift tracking + factory-calibrated thermal compensation table). Gradual continuous drift is absorbed into the expected baseline $\hat{R}_i(T(t), \Delta t)$, whereas abrupt discontinuous impedance jumps ($\ge \theta_{\text{jump}}$) caused by physical tampering trigger immediate rejection.

### Patch-OE-05: Dual-Mode Space-Time Anchor
* **Vulnerability Addressed (RTT-ToF Failure in Disconnected Environments)**: Speed-of-light Round-Trip Time verification requires live bidirectional communication and fails in subterranean, disaster, or orbital environments.
* **Defense Mechanism**: Spatial continuity switches deterministically between two orthogonal modes:
  * **Online Mode (`Link = 1`)**: Real-time spatial locking via nanosecond RTT-ToF and CSI multipath similarity.
  * **Offline Mode (`Link = 0`)**: Autonomous inertial dead-reckoning integrating 3-axis MEMS IMU trajectories bounded by environmental magnetic/barometric anomaly maps and local oscillator drift, reconciled upon reconnection.

---

## 3. Core Mathematical Formulations (Tier 1 Reference Skeleton)

### 3.1 Master Equation: Physical Origin Score ($O_{\text{phys}}$)
For edge node $i$ at time $t$, the Physical Origin Score is defined as a strict multiplicative gate:

$$O_{\text{phys}}(i, t) = G_{\text{env}}(i, t) \cdot \mathcal{K}_{\text{PUF}}(i, t) \cdot \mathcal{C}_{\text{modal}}(i, t) \cdot \mathcal{S}_{\text{space}}(i, t) \cdot \eta_{\text{tier}}(i)$$

### 3.2 Thermodynamic Energy-Budget Gate (`Patch-OE-03`)

$$G_{\text{env}}(i, t) = \mathbb{I}\left( \int_{t - \Delta W}^{t} P_{\text{verify}}(\tau)\,d\tau \le E_{\text{budget}}(i) \;\land\; T_{\text{die}}(t) < T_{\text{crit}} \right)$$

Where $P_{\text{verify}}(\tau)$ is instantaneous verification power draw, $E_{\text{budget}}(i)$ is the energy allowance over window $\Delta W$ ($E_{\text{budget}} = 0$ for `Class D` passive tags), and $T_{\text{crit}}$ is the thermal crosstalk threshold.

### 3.3 Dual-Baseline PUF Consistency (`Patch-OE-04`)

$$\mathcal{K}_{\text{PUF}}(i, t) = \exp\left( -\alpha_{\text{puf}} \cdot \frac{d_H\Big( R_i(t),\; \hat{R}_i\big(T(t), \Delta t\big) \Big)}{L_{\text{bit}}} \right) \cdot \mathbb{I}\left( \left\| \frac{\partial R_i(t)}{\partial t} \right\| < \theta_{\text{jump}} \right)$$

Where $d_H(\cdot, \cdot)$ denotes the corrected Hamming distance over bit-length $L_{\text{bit}}$ between observed response $R_i(t)$ and thermally/temporally compensated baseline $\hat{R}_i(T(t), \Delta t)$.

### 3.4 In-Enclave Cross-Modal Entanglement (`Patch-OE-01`)

$$\mathcal{C}_{\text{modal}}(i, t) = \prod_{(X, Y) \in \mathcal{P}} \max\left( 0,\; \rho_{XY}\big(\tau_{XY}^*\big) \right)^{w_{XY}}$$

Where $\mathcal{P} = \{ (W, IR),\; (W, RF),\; (IR, \text{Clock}_{\text{jitter}}),\; (\text{ENF}_{\text{local}}, \text{Timestamp}) \}$ represents paired physical modalities and $\rho_{XY}(\tau_{XY}^*)$ is the cross-correlation evaluated at the irreversible physical propagation lag $\tau_{XY}^*$.

### 3.5 Dual-Mode Space-Time Continuity (`Patch-OE-05`)

$$\mathcal{S}_{\text{space}}(i, t) = \begin{cases} \exp\left( -\beta_{\text{tof}} \cdot \max\Big(0,\; \text{RTT}_{\text{meas}}(t) - \frac{2 d_{\text{claim}}}{c}\Big) \right) \cdot \text{Sim}_{\text{CSI}}(t) & \text{(Online: } \text{Link} = 1\text{)} \\[12pt] \mathbb{I}\left( \left\| \mathbf{x}_{\text{re}}(t_2) - \left( \mathbf{x}(t_1) + \iint_{t_1}^{t_2} \mathbf{a}_{\text{IMU}}(\tau)\,d\tau^2 \right) \right\| \le \sigma_{\text{drift}}(t_2 - t_1) + v_{\text{max}}(t_2 - t_1) \right) & \text{(Offline: } \text{Link} = 0\text{)} \end{cases}$$

Where $c$ is the speed of light, $d_{\text{claim}}$ is claimed physical distance, $\mathbf{a}_{\text{IMU}}$ is calibrated inertial acceleration over offline interval $[t_1, t_2]$ (with reconnection audit time $t = t_2$ and last online anchor time $t_1 = t - \Delta t_{\text{offline}}$), $\sigma_{\text{drift}}$ is bounded sensor drift, and $v_{\text{max}}$ is the kinematic velocity limit of the device class.

---

## 4. Public vs. Proprietary Calibration Boundary

| Parameter / Component | Visibility | Governance Location |
| :--- | :--- | :--- |
| Multiplicative structure of $O_{\text{phys}}$ and `Patch-OE-01`–`05` logic | **Public (MIT)** | Tier 1 Specification (This Document) |
| Physical propagation lag constants $\tau_{XY}^*$ and tolerance bands | **Private** | `[Foundry Core / Proprietary Calibration]` |
| Sensitivity exponents $\alpha_{\text{puf}}, \beta_{\text{tof}}$ and modal weights $w_{XY}$ | **Private** | `[Foundry Core / Proprietary Calibration]` |
| Discontinuous jump threshold $\theta_{\text{jump}}$ and tier caps $\eta_{\text{tier}}$ | **Private** | `[Foundry Core / Proprietary Calibration]` |