# Security Policy & Institutional Access (`SECURITY.en.md`)

*日本語版: [SECURITY.ja.md](./SECURITY.ja.md)*

> **Document ID**: POES-SEC-01  
> **Scope**: Public Governance & Assurance Level B Institutional Gateway  
> **License**: MIT License  
> **Engineering Note**: AI-Assisted Structural Engineering

## 1. Public / Foundry Core Security Architecture

To prevent adversarial spoofing jigs, replay generators, and foundry supply-chain attacks from tuning against static validation thresholds, **Physical Oracle & Edge Spec** enforces a strict separation between open interface standards and proprietary physical calibration:

| Governance Layer | Visibility | Scope & Responsibility |
| :--- | :--- | :--- |
| **Assurance Level A: Public Protocol Specification** | **Public (MIT License)** | System architecture (`Patch-OE-01` – `05`), mathematical skeleton ($O_{\text{phys}}$), device classification (`Class A–D`), Unified Telemetry JSON schema, and open research issues. |
| **Assurance Level B: Foundry Core Calibration** | **Private / Institutional** | Specific cross-modal phase-lag constants ($\tau_{XY}^*$), sensitivity exponents ($\alpha_{\text{puf}}, \beta_{\text{tof}}$), modal weights ($w_{XY}$), jump thresholds ($\theta_{\text{jump}}$), lower-assurance-level caps ($\eta_{\text{assurance}}$), and `Assurance Level A (Monolithic)` Root CA signing authority. |

## 2. Reporting Protocol Vulnerabilities

We welcome responsible security disclosures from hardware security researchers, cryptographers, and embedded systems engineers regarding:

1. **Mathematical or Cryptographic Flaws**: Soundness vulnerabilities in the In-Enclave Correlation ZKP (`Patch-OE-01`) or Dual-Baseline Fuzzy Extractor (`Patch-OE-04`) reference formulations.
2. **Physical Side-Channel Leaks**: Unintended leakage of geographic location, ENF phase, or raw PUF entropy through the `Unified Physical Telemetry Receipt` JSON schema.
3. **Space-Time Anchor Bypasses**: Analytical or physical exploits bypassing the online RTT-ToF/CSI lock or offline bounded inertial reconciliation (`Patch-OE-05`).

### Disclosure Procedure

* **Do Not Open Public Issues for Exploits**: If you have discovered an exploitable vulnerability in the reference ZKP circuit or telemetry schema, do **not** post reproduction steps in public GitHub issues.
* **Encrypted Channel**: Submit findings via PGP-encrypted communication to the security maintainers listed in the institutional registry, or initiate a private security advisory through GitHub's native **Security Advisories** tab.
* **Acknowledgment**: Validated structural vulnerability reports will be acknowledged in release changelogs (with attribution or pseudonymously, per researcher preference).

## 3. Institutional Access (`[Foundry Core / Proprietary Calibration]`)

Access to Assurance Level B calibration binaries, verification circuit hashes, and `Assurance Level A (Monolithic)` silicon certification is restricted to vetted hardware manufacturers, cryptographic infrastructure operators, and institutional audit partners.

### Eligibility Criteria

1. **Semiconductor & Edge Hardware Vendors**: Manufacturers seeking `Assurance Level A` Root CA provisioning for monolithic System-in-Package (SiP) sensor-enclave dies (`Patch-OE-02`).
2. **Enterprise & Industrial Telemetry Operators**: Organizations deploying `Class A` or `Class B` infrastructure nodes requiring live verification against `[Foundry Core]` dynamic lag calibration.
3. **Actuarial & Provenance Verification Nodes**: Downstream cryptographic provenance oracles and risk-underwriting engines validating $O_{\text{phys}}$ receipts at institutional scale.

### Onboarding & Verification Steps

1. **Entity Attestation**: Provide verifiable organizational credentials (corporate registration, hardware security audit history, or academic/institutional affiliation).
2. **Cryptographic Key Exchange**: Exchange out-of-band PGP public keys to establish an encrypted channel for receiving verification circuit binaries and calibration parameters.
3. **Hardware Sample Audit (For `Assurance Level A` Vendors)**: Submit engineering samples of SiP-integrated sensor modules for physical probing and thermal crosstalk validation (`Issue #01` & `#03`) prior to Root CA key injection.