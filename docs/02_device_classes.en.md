# Device Classes & Assurance Levels (`02_device_classes.en.md`)

*日本語版: [02_device_classes.ja.md](./02_device_classes.ja.md)*

> **Document ID**: POES-SPEC-02
> **Status**: RFC Draft v1.0 (Public Specification)
> **License**: MIT License
> **Engineering Note**: AI-Assisted Structural Engineering

This document defines the hardware classification taxonomy (**Device Classes A through D**) and the certification-criteria hierarchy (**Assurance Levels A through C**) [Defined criteria]. That hardware meeting a tier's criteria delivers the implied assurance level is not yet established [Hypothesis] [Needs empirical validation] (`../ISSUES.en.md` Issue #01–#05, #10) for edge devices implementing **Physical Oracle & Edge Spec**.

---

## 1. Edge Device Classification (`Class A` – `Class D`)

Because edge nodes vary by orders of magnitude in power budgets, thermal mass, and physical mobility, the specification partitions hardware into four canonical classes:

### 1.1 Class A: Compute & High-Power Infrastructure Nodes
* **Physical Profile**: Edge AI servers, data center blades, industrial programmable logic controllers (PLCs), and cryptographic verification gateways.
* **Primary Entropy Anchors**:
  * **Proof of Thermal Dissipation (PoTD)**: Continuous phase-lagged cross-correlation between compute power draw ($W$), chassis thermal dissipation ($IR$), and ambient electromagnetic emissions ($RF$).
  * **Silicon / Optical PUF**: High-entropy SRAM/arbiter PUFs or optical scattering cavities.
  * **Spatial Anchor**: Nanosecond Round-Trip Time (RTT-ToF) and Channel State Information (CSI).
* **Legacy Retrofit Profile**: For brownfield industrial equipment lacking native SiP integration, external non-contact Current Transformers (CT clamps) and piezo-acoustic vibration sensors are intended to provide secondary cross-validation [Hypothesis] [Needs empirical validation] (`../ISSUES.en.md` Issue #10).
* **Maximum Assurance Level**: **`Assurance Level A (Monolithic)`** (or `Assurance Level B` for brownfield retrofit adapters).

### 1.2 Class B: Mobility, Autonomous & Transit Nodes
* **Physical Profile**: Autonomous ground/aerial vehicles, logistics telematics units, onboard diagnostic (OBD-II) interfaces, and mobile sensor relays.
* **Primary Entropy Anchors**:
  * **Dual-Mode Space-Time Anchor (`Patch-OE-05`)**: Intended transition between live cellular/satellite RTT-ToF + CSI and offline 3-axis MEMS inertial dead-reckoning (IMU) fused with geomagnetic/barometric anomaly maps [Hypothesis] [Needs empirical validation] (`../ISSUES.en.md` Issue #06, #07).
  * **Natural Clock Synchronization**: Electrical Network Frequency (ENF) phase tracking (where grid-coupled) or chip-scale oscillator drift bounding.
  * **Direct Enclave Bus**: Hardware-isolated CAN/OBD-II transceiver routed directly into a Trusted Execution Environment (TEE).
* **Maximum Assurance Level**: **`Assurance Level A (Monolithic)`** (integrated SiP) or **`Assurance Level B (Enclave-Bound)`** (plug-in diagnostic modules).

### 1.3 Class C: Biometric & Wearable Edge Nodes
* **Physical Profile**: Clinical physiological monitors, continuous vital-sign wearables, and personal cryptographic authenticators.
* **Primary Entropy Anchors**:
  * **Thermally Compensated PUF (`Patch-OE-04`)**: Compensates for skin-contact thermal gradients ($32^\circ\text{C}–40^\circ\text{C}$) via factory-calibrated drift curves.
  * **Liveness & Contact Impedance**: Multi-spectral optical photoplethysmography (PPG) combined with skin-electrode bio-impedance phase correlation.
  * **Strict Energy Gating (`Patch-OE-03`)**: Hardware-enforced milliwatt energy caps ($E_{\text{budget}}$) intended to prevent verification-induced battery drain or thermal discomfort [Hypothesis] [Needs empirical validation].
* **Maximum Assurance Level**: **`Assurance Level B (Enclave-Bound)`** (or `Assurance Level A` if sensor die and enclave share a monolithic SiP).

### 1.4 Class D: Passive & Battery-Free Tags / Physical Seals
* **Physical Profile**: Sub-dollar NFC/UHF-RFID supply-chain tags, physical cryptographic access keys, and tamper-evident container seals.
* **Primary Entropy Anchors**:
  * **Zero-Power Backscatter Distortion (`Patch-OE-03`)**: Active on-chip cryptographic challenges are prohibited. An interrogating reader emits a calibrated RF or optical pulse and measures non-linear harmonic and polarization distortions induced by the tag's physical microstructure (RF-PUF / Optical-PUF).
  * **Destructive Tamper Mesh (`Patch-OE-02`)**: Micro-trace conductive mesh embedded in the substrate; physical peeling or drilling severs the circuit and alters backscatter resonance permanently.
* **Maximum Assurance Level**: **`Assurance Level C (Edge Lite)`**.

---

## 2. Assurance Levels (`Assurance Level A` – `Assurance Level C`)

The **Assurance Level** determines the upper bound $\eta_{\text{assurance}}(i)$ applied to the node's **Physical Origin Score** ($O_{\text{phys}}$) and dictates mandatory hardware packaging requirements.

| Requirement / Metric | Assurance Level A: Monolithic | Assurance Level B: Enclave-Bound | Assurance Level C: Edge Lite |
| :--- | :--- | :--- | :--- |
| **Sensor-to-TEE Packaging** | **Single System-in-Package (SiP)**; zero exposed PCB traces (`Patch-OE-02`) | Separate sensor & TEE dies connected via encrypted/authenticated bus | Passive substrate; no active on-chip TEE |
| **Tamper Defense** | **Destructive Tamper Mesh** with instantaneous key zeroization | Tamper-evident enclosure + discontinuous impedance jump detection | Irreversible physical trace break (altering backscatter) |
| **Cross-Modal Entanglement** | Full 4D correlation ($W \times IR \times RF \times \text{Clock}$) inside TEE | Dual-modal correlation (e.g., Power $\times$ Clock or Contact $\times$ Optical) | None (single physical scattering signature) |
| **ZKP Privacy Proof** | Mandatory **In-Enclave Correlation ZKP** (`Patch-OE-01`) | Lightweight ZKP or blinded enclave signature | Reader-side ZKP attestation |
| **Assurance Cap $\eta_{\text{assurance}}$** | $\eta_{\text{assurance}} = 1.0$ **(Defined cap value; not a measured assurance level)** | $\eta_{\text{assurance}} = w_2 < 1.0$ ([Foundry Core]) | $\eta_{\text{assurance}} = w_3 < w_2$ ([Foundry Core]) |
| **Root Certification** | Certified against `[Foundry Core]` Root CA | Vendor HSM certificate + protocol attestation | Reader-verified PUF challenge-response |

*Note: The table states requirements [Defined]. Feasibility and assurance delivered— in-enclave ZKP within embedded budgets (`../ISSUES.en.md` Issue #02), tamper-mesh lifetime without false zeroization (Issue #03), thermal crosstalk inside the SiP (Issue #01), and passive backscatter separation (Issue #05)—remain [Hypothesis] [Needs empirical validation].*

---

## 3. Retrofitting Legacy Brownfield Hardware

Existing industrial machinery, vehicles, and infrastructure rarely possess native `Assurance Level A` monolithic silicon. To enable incremental adoption without hardware replacement, **Physical Oracle & Edge Spec** defines a **Retrofit Oracle Profile**:

1. **External Non-Contact Observation**: Instead of trusting unauthenticated legacy analog wires (e.g., 4–20 mA loops or raw RS-485), a `Assurance Level B` Retrofit Oracle clamps externally onto power mains (Non-Intrusive Load Monitoring / current waveform) and chassis surfaces (piezo-acoustic vibration & thermal flux).
2. **Physical Cross-Validation**: The oracle is intended to check whether claimed digital telemetry from the legacy bus correlates physically with the machine's actual electromagnetic load and acoustic harmonics [Hypothesis] [Needs empirical validation] (`../ISSUES.en.md` Issue #10).
3. **Score Ceiling**: Retrofit Oracles are capped at **`Assurance Level B (Enclave-Bound)`** unless the entire sensing and enclave assembly is hermetically potted inside a tamper-meshed module. How a potted retrofit assembly relates to the Assurance Level A single-SiP / zero-exposed-trace criteria above is not yet reconciled in the public specification and must not be read as an established Assurance Level A path [Hypothesis].

---

## 4. Device Class Selection Matrix

```text
Does the edge node have an active power source?
 ├── NO  ──> Class D (Passive Tag) ──> Max Assurance Level C (Backscatter Interrogation)
 └── YES ──> Is the sensor die co-packaged inside a tamper-meshed SiP with TEE?
              ├── NO  ──> Max Assurance Level B (Enclave-Bound / Retrofit Oracle)
              └── YES ──> Evaluate Primary Physical Domain:
                           ├── High-Power Compute / Industrial ──> Class A (Max Assurance Level A)
                           ├── Mobile / Transit / Spatial      ──> Class B (Max Assurance Level A)
                           └── Biometric / Wearable            ──> Class C (Max Assurance Level A/B)
```