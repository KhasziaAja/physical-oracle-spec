# エッジ端末分類および保証ランク定義 (`02_device_classes.ja.md`)

*English Version: [02_device_classes.en.md](./02_device_classes.en.md)*

> **Document ID**: POES-SPEC-02
> **Status**: RFC Draft v1.0 (Public Specification)
> **License**: MIT License
> **Engineering Note**: AI-Assisted Structural Engineering

本ドキュメントは、**Physical Oracle & Edge Spec（物理アリバイ・センサー接続仕様）** を実装するエッジデバイスに対するハードウェア分類体系（**端末クラス A 〜 D**）および認定基準の階層（**物理保証ランク Assurance Level A 〜 3**）を定義する [定義済み（基準）]。ただし、その基準を満たすハードウェアが含意される保証水準を実際に与えるかは未確立である [仮説] [要実証]（`../ISSUES.ja.md` Issue #01〜#05、#10）。

## 1. エッジ端末分類（`Class A` – `Class D`）

エッジノードは電力予算、熱容量、および物理的移動性において数桁の差があるため、本仕様ではハードウェアを以下の4つの標準クラスに区分する。

### 1.1 Class A: 高出力演算・インフラ基盤ノード（Compute & High-Power Infrastructure）

* **物理プロファイル**: エッジAIサーバー、データセンター計算ブレード、産業用プログラマブルロジックコントローラ（PLC）、および暗号学的検証ゲートウェイ。

* **主要エントロピー・アンカー**:

  * **熱散逸証明（Proof of Thermal Dissipation: PoTD）**: 演算消費電力（$W$）、筐体表面の熱拡散（$IR$）、および環境電磁ノイズ（$RF$）間の連続的な位相遅延交差相関。

  * **シリコン / 光学 PUF**: 高エントロピーSRAM／アービタPUF、または光学散乱キャビティ指紋。

  * **空間アンカー**: ナノ秒単位の往復遅延時間（RTT-ToF）および電波マルチパス空間指紋（CSI）。

* **レガシー設備後付けプロファイル**: 単一SiP統合を持たない既存のブラウンフィールド産業機器に対しては、外部非接触型の変流器（CTクランプ）およびピエゾ音響振動センサーが二次的な交差検証を提供することを意図する [仮説] [要実証]（`../ISSUES.ja.md` Issue #10）。

* **最大保証ランク**: **`Assurance Level A (Monolithic)`**（既存設備向け後付けアダプタの場合は `Assurance Level B`）。

### 1.2 Class B: 移動体・自律・輸送ノード（Mobility, Autonomous & Transit）

* **物理プロファイル**: 自律走行車両・ドローン、物流テレマティクス端末、車両車載故障診断（OBD-II）インターフェース、およびモバイルセンサーリレー。

* **主要エントロピー・アンカー**:

  * **二系統・時空間アンカー（`Patch-OE-05`）**: オンライン時のセルラー／衛星RTT-ToF＋CSIと、オフライン時の3軸MEMS慣性推測航法（IMU）＋環境磁気・気圧異常マップへの切替を意図する [仮説] [要実証]（`../ISSUES.ja.md` Issue #06、#07）。

  * **自然時計同期（Natural Clock Synchronization）**: 商用電源周波数（ENF）の位相追跡（系統連系時）またはチップスケール発振器のドリフト境界付け。

  * **エンクレーブ直結バス**: ハードウェア隔離されたCAN／OBD-IIトランシーバからTEEへの直接入力。

* **最大保証ランク**: **`Assurance Level A (Monolithic)`**（統合SiP実装）または **`Assurance Level B (Enclave-Bound)`**（外付け診断モジュール）。

### 1.3 Class C: 生体計測・ウェアラブルエッジノード（Biometric & Wearable）

* **物理プロファイル**: 臨床生理学モニター、連続バイタルサイン計測ウェアラブル端末、および個人用暗号認証デバイス。

* **主要エントロピー・アンカー**:

  * **温度補償付きPUF（`Patch-OE-04`）**: 工場出荷時キャリブレーション済みのドリフト曲線により、皮膚接触に伴う温度勾配（$32^\circ\text{C}–40^\circ\text{C}$）を補正。

  * **生体実存・接触インピーダンス**: 多波長光学式容積脈波（PPG）と皮膚電極間の生体インピーダンス位相相関の組み合わせ。

  * **厳格なエネルギー制限（`Patch-OE-03`）**: 検証処理によるバッテリー枯渇や熱的負担の防止を意図する、ハードウェア強制型のミリワット単位エネルギー上限キャップ [仮説] [要実証]（$E_{\text{budget}}$）。

* **最大保証ランク**: **`Assurance Level B (Enclave-Bound)`**（センサーダイとエンクレーブが単一SiP内に共封止されている場合は `Assurance Level A`）。

### 1.4 Class D: 無電源タグ・物理シール（Passive & Battery-Free Tags / Physical Seals）

* **物理プロファイル**: 低コストなNFC／UHF-RFIDサプライチェーンタグ、物理暗号アクセス鍵、および改ざん検知コンテナシール。

* **主要エントロピー・アンカー**:

  * **無給電後方散乱歪み（`Patch-OE-03`）**: オンチップでの能動的な暗号学的チャレンジは禁止される。読み取り機（リーダー）がキャリブレーション済みのRFまたは光学パルスを照射し、タグの微細物理構造（RF-PUF / Optical-PUF）によって誘発される非線形高調波および偏光歪みを計測する。

  * **不可逆破壊型タンパーメッシュ（`Patch-OE-02`）**: 基板内に埋め込まれた極細導電メッシュ。物理的な剥離や穿孔によって回路が断線し、後方散乱の共振特性が不可逆的に変化する。

* **最大保証ランク**: **`Assurance Level C (Edge Lite)`**。

## 2. 物理保証ランク（`Assurance Level A` – `Assurance Level C`）

**物理保証ランク（Assurance Level）** は、対象ノードの **物理実存スコア**（$O_{\text{phys}}$）に適用される上限係数 $\eta_{\text{assurance}}(i)$ を決定し、必須となるハードウェア封止要件を規定する。

| 要件 / 評価指標 | Assurance Level A: Monolithic | Assurance Level B: Enclave-Bound | Assurance Level C: Edge Lite | 
| ----- | ----- | ----- | ----- | 
| **センサー・TEE間実装** | **単一 System-in-Package (SiP)**。露出PCB配線ゼロ（`Patch-OE-02`） | 分離されたセンサーとTEEダイを暗号化・認証済みバスで接続 | 受動基板のみ。オンチップ能動TEEなし | 
| **耐タンパー防衛** | **不可逆破壊型タンパーメッシュ**による即時鍵ゼロ消去 | 改ざん検知筐体＋不連続インピーダンス跳躍検知 | 不可逆な物理配線断線（後方散乱共振の変化） | 
| **異種物理交差相関** | TEE内部での完全4次元相関（$W \times IR \times RF \times \text{Clock}$） | 二重モダリティ相関（例：電力 $\times$ クロック、または接触 $\times$ 光学） | なし（単一の物理散乱指紋のみ） | 
| **ZKPプライバシー証明** | **隔離空間内・交差相関ZKP**（`Patch-OE-01`）が必須 | 軽量ZKPまたはブラインド化されたエンクレーブ署名 | リーダー側でのZKPアテステーション | 
| **保証上限係数** $\eta_{\text{assurance}}$ | $\eta_{\text{assurance}} = 1.0$ **（定義上の上限値。計測された保証水準ではない）** | $\eta_{\text{assurance}} = w_2 < 1.0$ (`[Foundry Core]`) | $\eta_{\text{assurance}} = w_3 < w_2$ (`[Foundry Core]`) | 
| **ルート認証** | `[Foundry Core]` ルートCAによる認定 | ベンダーHSM証明書＋プロトコル・アテステーション | リーダー検証済みのPUFチャレンジ・レスポンス |

*注：表は要件を示す [定義済み]。実現可能性と実際に与えられる保証——組み込み予算内でのエンクレーブ内ZKP（`../ISSUES.ja.md` Issue #02）、誤爆なきタンパーメッシュ寿命（Issue #03）、SiP内部の熱クロストーク（Issue #01）、受動後方散乱の分離（Issue #05）——は [仮説] [要実証] のままである。* 

## 3. 既存レガシー設備への後付け（Retrofit Oracle プロファイル）

既存の産業機械、車両、および社会インフラが最初から `Assurance Level A` モノリシック・シリコンを搭載しているケースは稀である。ハードウェアの全面交換を伴わずに段階的な導入を可能にするため、**Physical Oracle & Edge Spec** は **Retrofit Oracle Profile** を定義する。

1. **外部非接触観測**: 未認証のレガシーアナログ配線（4–20 mA 電流ループや生の RS-485 等）を無条件に信頼する代わりに、`Assurance Level B` Retrofit Oracle を電源主幹（非侵入型負荷モニタリング：NILM / 電流波形）および筐体表面（ピエゾ音響振動・熱流束）へ外部からクランプ装着する。

2. **物理的交差検証**: レガシーバスから報告されるデジタルテレメトリ値が、機械の実際の電磁負荷および音響高調波と物理的に相関しているかをオラクルが確認することを意図する [仮説] [要実証]（`../ISSUES.ja.md` Issue #10）。

3. **スコア上限**: センシング部とエンクレーブ全体がタンパーメッシュ付きモジュール内に気密ポッティング封止されていない限り、Retrofit Oracle の保証ランクは **`Assurance Level B (Enclave-Bound)`** を上限とする。ポッティング封止された後付け構成が上記の Assurance Level A 単一SiP／露出配線ゼロ基準とどう関係するかは公開仕様で未だ整合されておらず、確立した Assurance Level A 経路として読んではならない [仮説]。

## 4. 端末クラス選定マトリクス

```text
エッジノードは能動的な電源（バッテリーまたは外部給電）を持つか？
 ├── NO  ──> Class D (Passive Tag) ──> 最大 Assurance Level C (後方散乱計測)
 └── YES ──> センサーダイとTEEはタンパーメッシュ付き単一SiP内に共封止されているか？
              ├── NO  ──> 最大 Assurance Level B (Enclave-Bound / Retrofit Oracle)
              └── YES ──> 主要な物理ドメインを判定:
                           ├── 高出力演算・産業インフラ ──> Class A (最大 Assurance Level A)
                           ├── 移動体・輸送・空間移動   ──> Class B (最大 Assurance Level A)
                           └── 生体計測・ウェアラブル   ──> Class C (最大 Assurance Level A/B)
```