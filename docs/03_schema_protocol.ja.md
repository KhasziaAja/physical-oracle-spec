# 統一物理テレメトリスキーマおよび Enclave-ZKP プロトコル (03_schema_protocol.ja.md)

*English Version: [03_schema_protocol.en.md](./03_schema_protocol.en.md)*

> **Document ID**: POES-SPEC-03  
> **Status**: RFC Draft v1.0 (Public Specification)  
> **License**: MIT License  
> **Engineering Note**: AI-Assisted Structural Engineering

本ドキュメントは、上位レイヤーの暗号学的来歴検証オラクルおよび保険数理リスクエンジンとの相互運用性を確保するための、標準データシリアライズ形式（**統一物理テレメトリレシート / Unified Physical Telemetry Receipt**）、**隔離空間内・局所交差相関ゼロ知識証明（In-Enclave Correlation ZKP）**の入出力インターフェース（`Patch-OE-01`）、および**オフラインバッチ照合プロトコル（Offline Batch Reconciliation Protocol）**（`Patch-OE-05`）を定義する。

---

## 1. 統一物理テレメトリレシート（JSON Schema v1.1）

サイドチャネルによる物理位置の逆算漏洩（`Patch-OE-01`）の低減を意図し、設計上、生のアナログ波形（$W, IR, RF, \text{ENF}$）はエンクレーブ境界でシリアライズされない [定義済み（スキーマ）]。下流システムへの送信向けにシリアライズされるのは、アテストされた証明、境界付けられた空間アンカー、算出済みの**物理実存スコア**（$O_{\text{phys}}$）に加え、正確なタイムスタンプ、端末クラス／保証ランク、`rtt_bound_ns`、ゲート構成値といった、それ自体が情報を漏らしうるメタデータである。したがってレシート全体の位置・ペイロードプライバシーは確立していない [仮説] [要実証]（`../ISSUES.ja.md` Issue #02）。

### 1.1 JSON スキーマ定義

> **用語対応:** スキーマ識別子 `assurance_tier`、`eta_tier_applied` および列挙値 `TIER_1_MONOLITHIC` / `TIER_2_ENCLAVE_BOUND` / `TIER_3_EDGE_LITE` は互換性のため維持し、それぞれ Assurance Level A / B / C（Aが最強、Cが最弱）を指す。公開層は Public / Foundry Core と呼び、「Tier」は経済的アクセス／ライセンス階層の専用語とする。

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
          "description": "双対ベースラインPUFから導出され、非リンク性を意図したデバイスセッション識別子。生成・ローテーション規則が公開仕様で未定義のため、非リンク性は未確立である。"        },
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
      "description": "[Foundry Core] 認証局により保証ランク上限係数 eta_tier(i) が乗算適用済みの複合物理実存スコア O_phys(i, t)。"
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
          "description": "該当保証ランクの上限係数 eta_tier(i) が physical_origin_score に適用済みであることを示すブール値フラグ。"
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
          "description": "最終オンラインアンカー時刻 t_1 から再接続監査時刻 t_2 (= t) までのオフライン経過秒数 (Delta t_offline = t_2 - t_1)。"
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

### 1.2 参照テレメトリレシート例（Class A / Assurance Level A）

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


### 1.3 束縛エンベロープ（スキーマ v1.1）[定義済み（形式）] [未実装（レジストリ）]

$O_{\text{phys}}$ の背後にあるゲート閾値、相関ペア・重み・遅れ、PUFドリフト分離、Class×Assurance Level割当ては、設計として `[Foundry Core]` 側に非公開で置かれる。そのためスキーマ v1.1 では、すべてのレシートに `calibration_binding` エンベロープ（上記スキーマ説明参照。正準ポリシーはプロフィールリポジトリ）を必須とし、あわせて `device_profile` に `firmware_measurement_hash`、`sensor_config_hash`、`enrollment_epoch` を必須とする。`parameter_commitment` / `circuit_hash` / `verification_key_hash` は `enclave_zkp` のpublic inputでなければならず、`calibration_binding.circuit_id` は `enclave_zkp.circuit_id` と一致しなければならない。

- 公開検証可能: エンクレーブ署名、束縛の同一性・一貫性、有効期間、帰属 — [Bound but non-public]。
- 公開検証不能: 閾値・相関重みの妥当性、FAR/FRR — 実証を待つ [Unverified]。エンベロープはこれらの主張を格上げしない。
- 旧 v1.0 レシートはエンベロープを持たず、その校正の同一性は [Unverified] であり、束縛済みであるかのように提示してはならない。
- `gate_components` のゲート成分値は、メタデータ漏洩を抑えるため全精度ではなく丸めて（バケット化して）開示すべきであり、正確な集合の同一性は束縛エンベロープが担う。丸めの粒度は未確定である [仮説]。
- 検証者が供給する回路を実行できるのは事前登録・署名済みのファームウェアmeasurementのみとする。`circuit_hash` と `firmware_measurement_hash` を束縛しないattestationは、どのコードが実行されたかを確立しない。


---

## 2. 隔離空間内・局所交差相関ゼロ知識証明インターフェース（Patch-OE-01）

以下のインターフェースは、生の物理信号を外部の検証者へ露出させることなく異種物理交差相関を実行することを意図して定義される [定義済み（インターフェース）]。組み込み電力・遅延予算内でエンクレーブがゼロ知識回路を実行できるかは未解決である [仮説] [未実装] [要実証]（`../ISSUES.ja.md` Issue #02）。回路はプライベート証人（Private Witnesses）と公開コミットメント（Public Commitments）で構成される。

### 2.1 プライベート証人（TEE内部に厳格に隔離されるデータ）
* 生の時系列アナログバッファ：消費電力 $W(t)$、熱流束 $IR(t)$、環境電磁スペクトル $RF(t)$、およびローカル商用電源周波数 $\text{ENF}_{\text{local}}(t)$。
* 生のPUFチャレンジ・レスポンスビット列 $R_i(t)$ および工場出荷時の熱ドリフト補償係数。
* 連続インピーダンス時間微分値 $\partial R_i(t) / \partial t$。

### 2.2 公開入力および回路アサーション
* **公開入力（Public Inputs）**: 検証者ノンス $N_v$、タイムスタンプコミットメント $T_{\text{commit}}$、エフェメラルセッション・ナリファイア、`[Foundry Core]` 検証回路バイナリのハッシュ値、およびレシートスキーマ v1.1 以降必須の `calibration_binding` の `parameter_commitment` / `circuit_hash` / `verification_key_hash`（§1.3）。これにより証明は正確な校正集合に束縛され、別のエンベロープの下で再提示できない [定義済み（要件）] [未実装]。
* **回路アサーション（Circuit Assertions）**:
  1. $G_{\text{env}}(i, t) = 1$（検証エネルギー予算およびダイ温度制限が遵守されていること）。
  2. $\mathcal{K}_{\text{PUF}}(i, t) \ge \tau_{\text{puf}}$ かつ $\Vert\partial R_i / \partial t\Vert < \theta_{\text{jump}}$（物理的プローブ改ざんのない正当なハードウェア個体であること）。
  3. キャリブレーション済み固有物理遅延定数 $\tau_{XY}^*$ において $\mathcal{C}_{\text{modal}}(i, t) \ge \tau_{\text{modal}}$（真の熱力学的・電磁気的位相結合が存在すること）。
  4. $\text{sensor\_data\_root} = \text{SHA3-256}(\text{Sanitized\_Telemetry\_Payload})$。

---

## 3. オフラインバッチ照合プロトコル（Patch-OE-05）

エッジノード（`Class B` または `Class C`）がネットワーク接続のない環境下で区間 $[t_1, t_2]$（再接続監査時刻 $t = t_2$、最終オンラインアンカー時刻 $t_1 = t - \Delta t_{\text{offline}}$、ここで $\Delta t_{\text{offline}}$ は `offline_interval_sec` に相当）にわたり稼働する場合、`OFFLINE_INERTIAL_BOUNDED` モードへ移行する。

```text
[t1: 最終オンラインアンカー] ──> [オフライン区間: t1 -> t2] ──> [t2: 再接続アンカー]
  (RTT-ToF + CSI ロック)          (レシートのローカルハッシュ連鎖    (新規 RTT-ToF + CSI ロック
                                   ＋ 境界付きIMU軌跡積分)          ＋ 運動学的整合性照合)
```

1. **切断前アンカー（$t_1$）**: ノードは最後に検証されたオンライン空間座標 $\mathbf{x}(t_1)$ とタイムスタンプをTEE内のハッシュ連鎖へ封印する。
2. **オフライン・ハッシュ連鎖蓄積**: 区間 $[t_1, t_2]$ の間、各テレメトリレシートは直前のレシートハッシュへコミット（$H_k = \text{SHA3-256}(H_{k-1} \parallel \text{Receipt}_k)$）しつつ、地磁気・気圧参照プロファイルで境界付けられたキャリブレーション済み3軸MEMS慣性計測値（$\mathbf{a}_{\text{IMU}}$）を積分する。
3. **再接続監査（$t_2$）**: 通信が復旧した際、ノードは連鎖されたバッチデータと最新のオンライン RTT-ToF/CSI 計測値 $\mathbf{x}_{\text{re}}(t_2)$ を提出する。検証者は、空間変位 $\Vert\mathbf{x}_{\text{re}}(t_2) - \mathbf{x}(t_1)\Vert$ が蓄積された慣性積分（ドリフト許容誤差 $\sigma_{\text{drift}}$ 内）および当該端末クラスの物理的最大速度限界 $v_{\text{max}}$ の双方を満たしているかを検証する。定義された規則の下では、瞬間移動（テレポート）や物理的に不可能な速度が検知された場合、オフラインバッチ全体の $\mathcal{S}_{\text{space}}$ がゼロに崩壊する [定義済み（規則）]。ただし検知能力は未解決のオフライン・ドリフト境界と改ざん耐性のある時刻同期を条件とし、通過したバッチはオフライン軌跡の証明ではなく移動の尤もらしさの上限を与えるものにとどまる [仮説] [要実証]（`../ISSUES.ja.md` Issue #06、#07）。