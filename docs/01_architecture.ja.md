# システムアーキテクチャおよび防衛トポロジー (`01_architecture.ja.md`)

*English Version: [01_architecture.en.md](./01_architecture.en.md)*

> **Document ID**: POES-SPEC-01  
> **Status**: RFC Draft v1.0 (Public Tier 1 Specification)  
> **License**: MIT License  
> **Engineering Note**: AI-Assisted Structural Engineering

本ドキュメントは、**Physical Oracle & Edge Spec（物理アリバイ・センサー接続仕様）** の運用スコープ、システム境界、5つのコア防衛パッチ（`Patch-OE-01` 〜 `Patch-OE-05`）、および数理構造の骨格を定義する。

---

## 1. 運用スコープとシステム境界

### 1.1 できること（保証される機能）

1. **非シミュレート・ハードウェア実存証明（Non-Simulated Hardware Proof）**: 物理複製不可機能（PUF）を用いることで、テレメトリデータがクラウド上の仮想マシン（VM）やエミュレータではなく、現実空間の特定のシリコン／光学デバイスから出力されたことを暗号学的に証明する。
2. **アナログ層の改ざんおよび偽装治具検知（Analog-Layer Tamper & Spoofing Jig Detection）**: 消費電力（$W$）、熱散逸（$IR$）、および環境電磁ノイズ（$RF$）といった直交する物理モダリティ間の位相遅延交差相関を評価し、擬似波形注入器を排除する。
3. **光速限界に基づく時空間ロック（Speed-of-Light Spatial-Temporal Locking）**: オンライン時はナノ秒単位の往復遅延時間（RTT-ToF）および電波マルチパス空間指紋（CSI）により、オフライン時はドリフト境界付きの慣性航法により、物理的な位置および移動軌跡をアンカーする。
4. **OS非信頼前提のエンクレーブ直結バインディング（OS-Untrusted Direct Enclave Binding）**: ホストOSやハイパーバイザーを信頼せず、A/D変換器（ADC）からの生波形ストリームをハードウェア隔離実行環境（TEE）またはハードウェアセキュリティモジュール（HSM）へ直接引き込む。
5. **段階的物理アリバイ格付け（Tiered Alibi Grading）**: ハードウェアの物理的封止およびセンサー統合の深度に基づき、決定論的な物理保証ランク（`Tier 1` 〜 `Tier 3`）を付与する。

### 1.2 非目標（構造的限界）

1. **意味論的真偽の評価は行わない**: 本プロトコルは、物理センサーが特定の時空間座標において特定の物理信号を観測した事実を検証する。その周囲で行われた人間活動の道徳的・科学的・法的正当性については一切の主張を行わない。
2. **大規模な現実環境の物理的偽装（実物粉飾）に対する無敵性の否定**: 攻撃者が改ざんされていないセンサーの周囲に実物大の複製環境を構築した場合（例：人工の恒温槽内にセンサーを隔離する等）、ハードウェアはその偽装された物理的現実を忠実に報告する。
3. **主観的または非デジタル化テレメトリの対象外**: 人間による定性的な報告や、再現不可能な非物理的事象はプロトコル境界の外側に位置する。
4. **使い捨て無電源タグへの完全熱力学監査の非適用**: 低コストな無電源タグ（`Class D`）はオンチップでの熱・RF交差相関を維持できないため、リーダー側の後方散乱（Backscatter）計測（`Tier 3`）のみに依拠する。

### 1.3 4つのシステム境界（責任分界点とI/Oインターフェース）

| 境界の名称 | プロトコル内部の責任領域 | プロトコル外部（責任外） | 標準インターフェース |
| :--- | :--- | :--- | :--- |
| **1. アナログ・デジタル境界** | ADCからTEEへの直接署名、およびエンクレーブ内部での異種物理位相相関の計算。 | センサー素子自体の物理的破壊、筐体外部における大規模な現実環境のすり替え。 | Direct Enclave Bus（隔離されたSPI/I2C または単一SiP） |
| **2. ベンダー・仕様境界** | PUFチャレンジ・レスポンススキーマ、エントロピー要件、および `Tier 1–3` 認定基準。 | 半導体製造プロセス、放熱ヒートシンク設計、工場出荷時のプロビジョニング運用。 | Device Attestation Profile（`Class A–D`） |
| **3. 1階（公開）・2階（秘匿）境界** | **Tier 1（公開）**: テレメトリJSONスキーマ、ZKP回路インターフェース、ToF/CSI計測手順。 | **Tier 2（秘匿）**: 固有の位相遅延定数（$\tau^*$）、感度重み、異常検知閾値。 | Oracle Verification API（ブラックボックス・スコア評価） |
| **4. エッジ・上位レイヤー境界** | 署名済みテレメトリレシートおよび **物理実存スコア**（$O_{\text{phys}}$）の発行。 | ドメイン因果監査、金融・保険数理プライシング、AI学習パイプラインへの投入。 | Unified Physical Telemetry Schema（JSON / Protobuf） |

---

## 2. 5つの防衛パッチ（`Patch-OE-01` 〜 `05`）

マルチセンサー・エッジアーキテクチャに対する敵対的レッドチーミングにより、プライバシー保護、アナログバスの安全性、バッテリー予算、センサーの経年劣化、およびオフライン運用間の5つの構造的矛盾が特定された。本仕様は、以下の5つの必須防衛パッチによってこれらを解消する。

### Patch-OE-01: In-Enclave Correlation ZKP（隔離空間内・局所交差相関ゼロ知識証明）

* **解決する脆弱性（ジオロケーション・サイドチャネル）**: 生の電力波形、商用電源周波数（ENF）の揺らぎ、またはCSIマルチパスプロファイルを外部の検証者へ送信すると、エッジノードの地理的位置や部屋の幾何学的構造が漏洩し、ゼロ知識プライバシーが崩壊する。
* **防衛メカニズム**: 生の物理波形はエッジデバイスから一切外部へ出ない。代わりに、検証者が検証用回路バイナリをノードのTEE内部へ供給し、エンクレーブが内部でマルチモーダル位相相関を計算する。外部へ出力されるのは、相関閾値を満たしたことを証明する**ゼロ知識証明（ZKP）**と有効なPUF署名のみである。

### Patch-OE-02: Monolithic & Optical Binding（センサー・ダイ直結型ハードウェア封印）

* **解決する脆弱性（センサー配線への中間者攻撃 / Man-in-the-Sensor-Wire）**: 外部センサーが基板上の露出した配線（PCBトレース）を介してTEEと通信する場合、攻撃者はマイクロプローブを接続して合成アナログ／デジタル波形を注入でき、TEEは依然として正当なリモートアテステーションを発行してしまう。
* **防衛メカニズム**: 露出した基板レベルのセンサーバスを使用するデバイスは、厳格に `Tier 2` 以下に制限される。最高ランクである **`Tier 1 (Monolithic)`** を達成するには、センサーダイ（MEMS、フォトダイオード、熱電対）と暗号化エンクレーブを、**不可逆破壊型タンパーメッシュ（Destructive Tamper Mesh）**で包まれた単一の樹脂封止 **System-in-Package（SiP）** 内に統合・共封止することが必須となる。物理的なプローブ刺入はメッシュを断線させ、PUFルート鍵を即座にゼロ消去する。

### Patch-OE-03: Energy-Budgeted Challenge Gating（エネルギー予算連動型・非対称チャレンジ制御）

* **解決する脆弱性（検証誘発型バッテリー・熱DoS）**: バッテリー駆動のウェアラブル端末や環境発電タグに対して動的な暗号学的チャレンジを大量に送りつけると、エネルギー備蓄が枯渇するか、熱暴走が誘発される。
* **防衛メカニズム**:
  * **能動型ノード（`Class A / B / C`）**: ハードウェア強制型のエネルギーおよび熱上限キャップ（$E_{\text{budget}}$, $T_{\text{crit}}$）により、暗号処理を実行する前のアナログフロントエンド段階で過剰な検証リクエストを遮断（Drop）する。
  * **受動型ノード（`Class D`）**: オンチップでの能動的チャレンジは禁止される。読み取り機（リーダー）側がキャリブレーション済みのRF／光学パルスを照射し、受動的な**後方散乱（Backscatter）**反射波に含まれる非線形高調波および偏光歪みを計測する（エッジ側の消費電力はゼロ）。

### Patch-OE-04: Dual-Baseline Fuzzy Extractor（双対ベースライン・ファジー抽出器）

* **解決する脆弱性（経年劣化・温度変化による誤検知ロックアウト）**: 環境温度の変動や複数年にわたる半導体の経年劣化はPUF応答およびRF反射ベースラインを変化させるため、正当なハードウェアが永久にロックアウト（排除）されるリスクが生じる。
* **防衛メカニズム**: 標準的な誤り訂正符号付き **ファジー抽出器（Fuzzy Extractor）** に、**双対ベースライン状態推定器（Dual-Baseline State Estimator）**（カルマンフィルタによるドリフト追跡＋工場出荷時キャリブレーション済みの温度補償テーブル）を組み合わせる。緩やかで連続的なドリフトは期待ベースライン $\hat{R}_i(T(t), \Delta t)$ に吸収される一方、物理的改ざんに起因する急激で不連続なインピーダンス跳躍（$\ge \theta_{\text{jump}}$）は即座に拒絶される。

### Patch-OE-05: Dual-Mode Space-Time Anchor（二系統・時空間アンカー）

* **解決する脆弱性（通信断絶環境におけるRTT-ToFの破綻）**: 光速限界に基づく往復遅延時間（RTT-ToF）の検証はリアルタイムの双方向通信を必要とするため、地下、災害現場、または軌道上環境では機能しない。
* **防衛メカニズム**: 空間的連続性の検証は、通信状態に応じて2つの直交するモード間を決定論的に切り替える。
  * **オンラインモード（`Link = 1`）**: ナノ秒単位のRTT-ToFおよびCSIマルチパス類似度によるリアルタイム空間ロック。
  * **オフラインモード（`Link = 0`）**: 環境磁気・気圧異常マップおよびローカル発振器ドリフトによって境界付けられた3軸MEMS慣性航法（IMU）軌跡を積分する自律慣性推測航法（Dead-Reckoning）を実行し、再接続時に一括照合を行う。

---

## 3. コア数理定式化（Tier 1 参照骨格）

### 3.1 主方程式：物理実存スコア（$O_{\text{phys}}$）

エッジノード $i$ の時刻 $t$ における物理実存スコアは、厳格な乗算ゲートとして定義される。

$$O_{\text{phys}}(i, t) = G_{\text{env}}(i, t) \cdot \mathcal{K}_{\text{PUF}}(i, t) \cdot \mathcal{C}_{\text{modal}}(i, t) \cdot \mathcal{S}_{\text{space}}(i, t) \cdot \eta_{\text{tier}}(i)$$

### 3.2 熱力学・エネルギー予算ゲート（`Patch-OE-03`）

$$G_{\text{env}}(i, t) = \mathbb{I}\left( \int_{t - \Delta W}^{t} P_{\text{verify}}(\tau)\,d\tau \le E_{\text{budget}}(i) \;\land\; T_{\text{die}}(t) < T_{\text{crit}} \right)$$

ここで、$P_{\text{verify}}(\tau)$ は検証処理の瞬時消費電力、$E_{\text{budget}}(i)$ は時間窓 $\Delta W$ あたりの許容エネルギー予算（無電源タグ `Class D` では $E_{\text{budget}} = 0$）、$T_{\text{crit}}$ は熱クロストーク（自己発熱干渉）の臨界閾値を表す。

### 3.3 双対ベースラインPUF一致度（`Patch-OE-04`）

$$\mathcal{K}_{\text{PUF}}(i, t) = \exp\left( -\alpha_{\text{puf}} \cdot \frac{d_H\Big( R_i(t),\; \hat{R}_i\big(T(t), \Delta t\big) \Big)}{L_{\text{bit}}} \right) \cdot \mathbb{I}\left( \left\| \frac{\partial R_i(t)}{\partial t} \right\| < \theta_{\text{jump}} \right)$$

ここで、$d_H(\cdot, \cdot)$ は観測された応答 $R_i(t)$ と温度・時間補償済みベースライン $\hat{R}_i(T(t), \Delta t)$ との間の、ビット長 $L_{\text{bit}}$ にわたる補正済みハミング距離を示す。

### 3.4 隔離空間内・異種物理交差相関（`Patch-OE-01`）

$$\mathcal{C}_{\text{modal}}(i, t) = \prod_{(X, Y) \in \mathcal{P}} \max\left( 0,\; \rho_{XY}\big(\tau_{XY}^*\big) \right)^{w_{XY}}$$

ここで、$\mathcal{P} = \{ (W, IR),\; (W, RF),\; (IR, \text{Clock}_{\text{jitter}}),\; (\text{ENF}_{\text{local}}, \text{Timestamp}) \}$ は対となる物理モダリティ集合であり、$\rho_{XY}(\tau_{XY}^*)$ は不可逆な物理伝播遅延 $\tau_{XY}^*$ において評価された相互相関係数である。

### 3.5 二系統・空間時間連続性（`Patch-OE-05`）

$$\mathcal{S}_{\text{space}}(i, t) = \begin{cases} \exp\left( -\beta_{\text{tof}} \cdot \max\Big(0,\; \text{RTT}_{\text{meas}}(t) - \frac{2 d_{\text{claim}}}{c}\Big) \right) \cdot \text{Sim}_{\text{CSI}}(t) & \text{(Online: } \text{Link} = 1\text{)} \\[12pt] \mathbb{I}\left( \left\| \mathbf{x}_{\text{re}}(t_2) - \left( \mathbf{x}(t_1) + \iint_{t_1}^{t_2} \mathbf{a}_{\text{IMU}}(\tau)\,d\tau^2 \right) \right\| \le \sigma_{\text{drift}}(t_2 - t_1) + v_{\text{max}}(t_2 - t_1) \right) & \text{(Offline: } \text{Link} = 0\text{)} \end{cases}$$

ここで、$c$ は光速、$d_{\text{claim}}$ は主張される物理距離、$\mathbf{a}_{\text{IMU}}$ はオフライン区間 $[t_1, t_2]$（再接続監査時刻 $t = t_2$、最終オンラインアンカー時刻 $t_1 = t - \Delta t_{\text{offline}}$）にわたるキャリブレーション済み慣性加速度、$\sigma_{\text{drift}}$ は境界付けられたセンサードリフト誤差、$v_{\text{max}}$ は当該端末クラスの運動学的最大速度限界である。

---

## 4. 公開仕様と秘匿キャリブレーションの境界

| パラメータ / コンポーネント | 可視性 | ガバナンス配置 |
| :--- | :--- | :--- |
| $O_{\text{phys}}$ の乗算構造および `Patch-OE-01`–`05` の論理 | **公開 (MIT)** | Tier 1 公開仕様（本ドキュメント） |
| 固有物理伝播遅延定数 $\tau_{XY}^*$ および許容幅 | **非公開** | `[Foundry Core / Proprietary Calibration]` |
| 感度指数 $\alpha_{\text{puf}}, \beta_{\text{tof}}$ およびモダリティ重み $w_{XY}$ | **非公開** | `[Foundry Core / Proprietary Calibration]` |
| 不連続ジャンプ閾値 $\theta_{\text{jump}}$ およびランク上限係数 $\eta_{\text{tier}}$ | **非公開** | `[Foundry Core / Proprietary Calibration]` |