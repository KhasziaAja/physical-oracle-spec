# Unified Physical Telemetry Schema & Enclave-ZKP Protocol (03_schema_protocol.en.md)

*日本語版: [03_schema_protocol.ja.md](./03_schema_protocol.ja.md)*

> **Document ID**: POES-SPEC-03  
> **Status**: RFC Draft v1.0 (Public Specification)  
> **License**: MIT License  
> **Engineering Note**: AI-Assisted Structural Engineering

This document defines the standardized data serialization format (**Unified Physical Telemetry Receipt**), the **In-Enclave Correlation ZKP** input/output interface (`Patch-OE-01`), and the **Offline Batch Reconciliation Protocol** (`Patch-OE-05`) for interoperability with upper-layer cryptographic provenance oracles and actuarial risk engines.

---

## 1. Unified Physical Telemetry Receipt (JSON Schema v1.1)

With the intention of reducing side-channel geolocation leaks (`Patch-OE-01`), raw analog waveforms ($W, IR, RF, \text{ENF}$) are by design not serialized at the enclave boundary [Defined schema]. Attested proofs, bounded spatial anchors, and the computed **Physical Origin Score** ($O_{\text{phys}}$) are serialized for downstream ingestion, together with metadata—exact timestamps, device class/tier, `rtt_bound_ns`, and precise gate-component values—that may itself leak information. Location/payload privacy for the receipt as a whole is therefore not established [Hypothesis] [Needs empirical validation] (`../ISSUES.en.md` Issue #02).

### 1.1 JSON Schema Definition

> **Terminology correspondence:** Schema identifiers `assurance_tier`, `eta_tier_applied`, and enum values `TIER_1_MONOLITHIC` / `TIER_2_ENCLAVE_BOUND` / `TIER_3_EDGE_LITE` are kept unchanged for compatibility; they denote Assurance Level A / B / C respectively (A strongest, C weakest). The disclosure layer is Public / Foundry Core; "Tier" is reserved for economic access / license tiers.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://physical-oracle.org/schemas/telemetry-receipt-v1.1.json",
  "title": "Unified Physical Telemetry Receipt",
  "type": "object",
  "required": [
    "schema_version",
    "receipt_id",
    "timestamp_utc",
    "device_profile",
    "physical_origin_score",
    "gate_components",
    "enclave_zkp",
    "space_time_anchor",
    "payload_commitment",
    "calibration_binding"
  ],
  "properties": {
    "schema_version": {
      "type": "string",
      "const": "1.1.0"
    },
    "receipt_id": {
      "type": "string",
      "format": "uuid"
    },
    "timestamp_utc": {
      "type": "string",
      "format": "date-time"
    },
    "device_profile": {
      "type": "object",
      "required": ["device_class", "assurance_tier", "ephemeral_nullifier", "firmware_measurement_hash", "sensor_config_hash", "enrollment_epoch"],
      "properties": {
        "device_class": {
          "type": "string",
          "enum": ["CLASS_A_COMPUTE", "CLASS_B_MOBILITY", "CLASS_C_BIOMETRIC", "CLASS_D_PASSIVE"]
        },
        "assurance_tier": {
          "type": "string",
          "enum": ["TIER_1_MONOLITHIC", "TIER_2_ENCLAVE_BOUND", "TIER_3_EDGE_LITE"]
        },
        "ephemeral_nullifier": {
          "type": "string",
          "description": "Device session identifier intended to be unlinkable and derived from Dual-Baseline PUF; unlinkability is not yet established, as generation and rotation rules are not defined in the public specification."        },
        "firmware_measurement_hash": {
          "type": "string",
          "description": "Hash of the enclave/firmware measurement that produced this receipt. Only pre-registered, signed measurements may execute verifier-supplied circuits; the attestation binds the circuit hash (calibration_binding.circuit_hash) so the trust direction is not inverted."
        },
        "sensor_config_hash": {
          "type": "string",
          "description": "Hash of the sensor configuration (channels, sampling, pairing) under which gate components were computed."
        },
        "enrollment_epoch": {
          "type": "integer",
          "minimum": 0,
          "description": "Enrollment epoch of the device identity; re-enrollment increments it, so receipts from a prior enrollment cannot be silently re-presented as current."
        }
      }
    },
    "physical_origin_score": {
      "type": "number",
      "minimum": 0.0,
      "maximum": 1.0,
      "description": "Composite multiplicative score O_phys(i, t) with the assurance level cap eta_tier(i) already applied by the [Foundry Core] authority."
    },
    "gate_components": {
      "type": "object",
      "required": ["g_env", "k_puf", "c_modal", "s_space", "eta_tier_applied"],
      "properties": {
        "g_env": { "type": "integer", "enum": [0, 1] },
        "k_puf": { "type": "number", "minimum": 0.0, "maximum": 1.0 },
        "c_modal": { "type": "number", "minimum": 0.0, "maximum": 1.0 },
        "s_space": { "type": "number", "minimum": 0.0, "maximum": 1.0 },
        "eta_tier_applied": {
          "type": "boolean",
          "description": "Boolean flag attesting that the assurance level cap eta_tier(i) has been applied to physical_origin_score."
        }
      }
    },
    "enclave_zkp": {
      "type": "object",
      "required": ["proof_system", "circuit_id", "proof_hex", "public_inputs_hash"],
      "properties": {
        "proof_system": {
          "type": "string",
          "enum": ["NOVA_FOLDING", "HALO2", "GROTH16", "READER_BACKSCATTER_ATTESTATION"]
        },
        "circuit_id": { "type": "string" },
        "proof_hex": { "type": "string" },
        "public_inputs_hash": { "type": "string" }
      }
    },
    "space_time_anchor": {
      "type": "object",
      "required": ["link_mode", "clock_source"],
      "properties": {
        "link_mode": {
          "type": "string",
          "enum": ["ONLINE_RTT_CSI", "OFFLINE_INERTIAL_BOUNDED"]
        },
        "clock_source": {
          "type": "string",
          "enum": ["GNSS_AUTHENTICATED", "ENF_NATURAL_CLOCK", "CSAC_ATOMIC", "TCXO_BOUNDED"]
        },
        "rtt_bound_ns": { "type": "integer", "minimum": 0 },
        "offline_interval_sec": {
          "type": "integer",
          "minimum": 0,
          "description": "Elapsed offline duration in seconds (Delta t_offline = t_2 - t_1) from last online anchor t_1 to reconnection audit t_2 (= t)."
        }
      }
    },
    "calibration_binding": {
      "type": "object",
      "description": "Calibration binding envelope (batch 4 (A)). Binds this receipt to the exact non-public calibration parameter set, circuit, and verification key behind O_phys, without disclosing thresholds, correlation weights/lags, or drift curves. parameter_commitment MUST be salted or a Merkle root over individually salted leaves (plain hashes of low-entropy values are dictionary-attackable). parameter_commitment, circuit_hash, and verification_key_hash MUST be public inputs of enclave_zkp. Identity/consistency/validity/attribution: [Bound but non-public]. Threshold adequacy and FAR/FRR: [Unverified].",
      "required": ["parameter_set_id", "parameter_commitment", "circuit_id", "circuit_hash", "verification_key_hash", "proof_system", "schema_version", "issuer_key_id", "valid_from", "valid_until", "revocation_ref"],
      "additionalProperties": false,
      "properties": {
        "parameter_set_id": { "type": "string", "minLength": 1 },
        "parameter_commitment": { "type": "string", "minLength": 1 },
        "circuit_id": { "type": "string", "minLength": 1 },
        "circuit_hash": { "type": "string", "minLength": 1 },
        "verification_key_hash": { "type": "string", "minLength": 1 },
        "proof_system": { "type": "string", "minLength": 1 },
        "schema_version": { "type": "string", "minLength": 1 },
        "issuer_key_id": { "type": "string", "minLength": 1 },
        "valid_from": { "type": "string", "format": "date-time" },
        "valid_until": { "type": "string", "format": "date-time" },
        "supersedes": { "type": "string" },
        "revocation_ref": { "type": "string", "minLength": 1 }
      }
    },
    "payload_commitment": {
      "type": "object",
      "required": ["hash_alg", "sensor_data_root", "enclave_signature"],
      "properties": {
        "hash_alg": { "type": "string", "const": "SHA-3-256" },
        "sensor_data_root": { "type": "string" },
        "enclave_signature": { "type": "string" }
      }
    }
  }
}
```

### 1.2 Reference Telemetry Receipt Example (Class A / Assurance Level A)

```json
{
  "schema_version": "1.1.0",
  "receipt_id": "9f8c2d14-6b3e-4a91-8e20-3c7b5a19d402",
  "timestamp_utc": "2026-11-27T13:35:00Z",
  "device_profile": {
    "device_class": "CLASS_A_COMPUTE",
    "assurance_tier": "TIER_1_MONOLITHIC",
    "ephemeral_nullifier": "0x7a9f...e41c",
    "firmware_measurement_hash": "sha256:5555555555555555555555555555555555555555555555555555555555555555",
    "sensor_config_hash": "sha256:6666666666666666666666666666666666666666666666666666666666666666",
    "enrollment_epoch": 1
  },
  "physical_origin_score": 0.964,
  "gate_components": {
    "g_env": 1,
    "k_puf": 0.988,
    "c_modal": 0.981,
    "s_space": 0.995,
    "eta_tier_applied": true
  },
  "enclave_zkp": {
    "proof_system": "NOVA_FOLDING",
    "circuit_id": "poes-cross-modal-v1",
    "proof_hex": "0x1b4e89...90fa",
    "public_inputs_hash": "0x5c2d11...88ab"
  },
  "space_time_anchor": {
    "link_mode": "ONLINE_RTT_CSI",
    "clock_source": "ENF_NATURAL_CLOCK",
    "rtt_bound_ns": 1420,
    "offline_interval_sec": 0
  },
  "calibration_binding": {
    "parameter_set_id": "ps-example-0001",
    "parameter_commitment": "sha256:1111111111111111111111111111111111111111111111111111111111111111",
    "circuit_id": "poes-cross-modal-v1",
    "circuit_hash": "sha256:2222222222222222222222222222222222222222222222222222222222222222",
    "verification_key_hash": "sha256:3333333333333333333333333333333333333333333333333333333333333333",
    "proof_system": "NOVA_FOLDING",
    "schema_version": "1.1",
    "issuer_key_id": "example-enclave-key-1",
    "valid_from": "2026-11-01T00:00:00Z",
    "valid_until": "2027-02-01T00:00:00Z",
    "revocation_ref": "registry-example:v1:position-0001"
  },
  "payload_commitment": {
    "hash_alg": "SHA-3-256",
    "sensor_data_root": "0x8e3a77...12cd",
    "enclave_signature": "0x4f902b...77de"
  }
}
```


### 1.3 Calibration Binding (schema v1.1) [Defined format] [Not implemented registry]

The gate thresholds, correlation pairs/weights/lags, PUF drift separation, and Class × Assurance Level assignment behind $O_{\text{phys}}$ remain non-public in `[Foundry Core]` by design. Schema v1.1 therefore requires every receipt to carry a `calibration_binding` envelope (see schema description above; canonical policy in the profile repository), plus `firmware_measurement_hash`, `sensor_config_hash`, and `enrollment_epoch` in `device_profile`. `parameter_commitment`, `circuit_hash`, and `verification_key_hash` MUST be public inputs of `enclave_zkp`, and `calibration_binding.circuit_id` MUST match `enclave_zkp.circuit_id`.

- Publicly verifiable: enclave signature, binding identity/consistency, validity window, attribution — [Bound but non-public].
- Not publicly verifiable: threshold and correlation-weight adequacy, FAR/FRR — [Unverified] pending empirical validation. The envelope does not upgrade those claims.
- Legacy v1.0 receipts carry no envelope; their calibration identity is [Unverified] and they MUST NOT be presented as bound.
- Gate-component values in `gate_components` SHOULD be disclosed rounded (bucketed) rather than at full precision, to limit metadata leakage, while the binding envelope carries the exact-set identity. Rounding granularity is not yet fixed [Hypothesis].
- Only pre-registered, signed firmware measurements may execute verifier-supplied circuits; an attestation that does not bind `circuit_hash` and `firmware_measurement_hash` does not establish which code ran.


---

## 2. In-Enclave Correlation ZKP Interface (Patch-OE-01)

The interface below is specified with the intention of executing cross-modal verification without exposing raw physical signals to external verifiers [Defined interface]. Whether the enclave can execute the zero-knowledge circuit within embedded power/latency budgets is unresolved [Hypothesis] [Not implemented] [Needs empirical validation] (`../ISSUES.en.md` Issue #02). The circuit is structured around private witnesses and public commitments:

### 2.1 Private Witnesses (Strictly Confined Inside TEE)
* Raw time-series analog buffers: Power draw $W(t)$, thermal flux $IR(t)$, ambient electromagnetic spectrum $RF(t)$, and local Electrical Network Frequency $\text{ENF}_{\text{local}}(t)$.
* Raw PUF challenge-response bits $R_i(t)$ and factory thermal drift coefficients.
* Continuous impedance derivative $\partial R_i(t) / \partial t$.

### 2.2 Public Inputs & Circuit Assertions
* **Public Inputs**: Verifier nonce $N_v$, timestamp commitment $T_{\text{commit}}$, ephemeral session nullifier, hash of the `[Foundry Core]` verification circuit binary, and — required since receipt schema v1.1 — `parameter_commitment`, `circuit_hash`, and `verification_key_hash` from `calibration_binding` (§1.3), so the proof is bound to the exact calibration set and cannot be re-presented under a different envelope [Defined requirement] [Not implemented].
* **Circuit Assertions**:
  1. $G_{\text{env}}(i, t) = 1$ (Energy budget and die-temperature limits respected).
  2. $\mathcal{K}_{\text{PUF}}(i, t) \ge \tau_{\text{puf}}$ and $\|\partial R_i / \partial t\| < \theta_{\text{jump}}$ (Valid hardware identity without physical probe tampering).
  3. $\mathcal{C}_{\text{modal}}(i, t) \ge \tau_{\text{modal}}$ at calibrated lag constants $\tau_{XY}^*$ (Genuine thermodynamic/electromagnetic phase coupling).
  4. $\text{sensor\_data\_root} = \text{SHA3-256}(\text{Sanitized\_Telemetry\_Payload})$.

---

## 3. Offline Batch Reconciliation Protocol (Patch-OE-05)

When an edge node (`Class B` or `Class C`) operates without network connectivity over interval $[t_1, t_2]$ (where $t = t_2$ is the reconnection audit timestamp and $t_1 = t - \Delta t_{\text{offline}}$ is the last online anchor timestamp, with $\Delta t_{\text{offline}}$ recorded as `offline_interval_sec`), it transitions to `OFFLINE_INERTIAL_BOUNDED` mode:

```text
[t1: Last Online Anchor] ──> [Offline Window: t1 -> t2] ──> [t2: Reconnection Anchor]
  (RTT-ToF + CSI Lock)        (Local Hash-Chain of Receipts    (New RTT-ToF + CSI Lock
                               + Bounded IMU Trajectory)        + Kinematic Reconciliation)
```

1. **Pre-Disconnect Anchor ($t_1$)**: The node seals its last verified online spatial coordinate $\mathbf{x}(t_1)$ and timestamp inside the TEE hash chain.
2. **Offline Hash-Chained Accumulation**: During $[t_1, t_2]$, each telemetry receipt commits to the previous receipt hash ($H_k = \text{SHA3-256}(H_{k-1} \parallel \text{Receipt}_k)$) while integrating calibrated 3-axis MEMS inertial measurements ($\mathbf{a}_{\text{IMU}}$) bounded by geomagnetic/barometric reference profiles.
3. **Reconnection Audit ($t_2$)**: Upon re-establishing connectivity, the node submits the chained batch along with a fresh online RTT-ToF/CSI measurement $\mathbf{x}_{\text{re}}(t_2)$. The verifier validates that the spatial displacement $\|\mathbf{x}_{\text{re}}(t_2) - \mathbf{x}(t_1)\|$ obeys both the accumulated inertial integral (within drift tolerance $\sigma_{\text{drift}}$) and the physical kinematic velocity limit $v_{\text{max}}$ of the device class. Under the defined rule, a detected teleportation or impossible velocity collapses $\mathcal{S}_{\text{space}}$ to zero across the entire offline batch [Defined rule]; detection power is conditional on the unresolved offline drift bound and tamper-resistant time synchronization, so a passing batch bounds movement plausibility rather than proving the offline trajectory [Hypothesis] [Needs empirical validation] (`../ISSUES.en.md` Issue #06, #07).