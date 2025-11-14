# RefrigeratorControl プロジェクト仕様書（高レベル）

## 1. プロジェクト概要

* **プロジェクト名 (推定)**: RefrigeratorControl

  * 根拠: エクスポートファイル名 *RefrigeratorControl.export.xml* より [推測]
* **プラットフォーム**: CODESYS V3 系（CODESYS V3 プロファイル）
* **ランタイム / デバイス**: CODESYS Control Win V3（Soft-PLC for Windows, Version 3.5.21.10）
* **対象ハードウェア**:

  * Windows 上で動作する CODESYS Control Win V3 ソフトPLC
  * 物理 I/O は本プロジェクト内では直接定義されておらず、想定として「冷蔵庫筐体＋温度センサ＋ドアスイッチ＋コンプレッサ・ブザー・ランプ出力」を制御対象とする [推測]
* **バージョン情報**:

  * Device ID: Type 4096, Version 3.5.21.10（CODESYS Control Win V3）
  * ライブラリ群は 3.5.17〜3.5.21 世代のバージョンを使用（詳細は §6）
* **作成・更新日時**:

  * 各オブジェクトに `Timestamp` (long) が記録されているが、人間可読な日付には変換されていないため、本仕様書では **日付は [要確認]** とする。例: Application, Visualization Manager 等にタイムスタンプが存在。 
* **プロジェクトの目的（推定）**:
  コメントおよび変数名から、以下の目的が読み取れる。

  * 冷蔵庫の**庫内温度を設定値に保つためのコンプレッサ制御**（ヒステリシスあり）。
  * **ドア開閉および温度異常に基づくアラーム・ランプ制御**（タイマ＋点滅 FB）。
  * 物理冷蔵庫が無くても動作確認ができるよう、**温度挙動のシミュレーションロジック**を内蔵。
  * CODESYS Visualization / WebVisualization を用いた **簡易 HMI（温度表示・設定・状態表示）**。 

---

## 2. プロジェクト構造

### 2.1 Program Organization Units (POU構成)

**Program（プログラム）:**

* **PLC_PRG** (Type: Program, Language: LD + ST ヘッダ)
  → 庫内温度と設定温度の偏差に基づき、ヒステリシス付きでコンプレッサ ON/OFF を決定し、その結果を信号処理ロジックに渡すメイン制御プログラム。

* **Signals** (Type: Program, Language: LD + ST ヘッダ)
  → タイマ (TON_0, TON_1) と点滅 FB (BLINK_0) を用いて、ドア開放時間および温度異常を監視し、ブザー／ランプなどの信号出力を生成するアラーム・表示用プログラム。 

* **Simulation** (Type: Program, Language: ST)
  → コンプレッサの状態・ドア開閉に応じて庫内温度を上下させるシミュレータ。冷却遅延 (P_Cooling) と環境加熱 (P_Environment / P_EnvironmentDoorOpen) を TON で表現し、`Glob_Var.TempActual` を 0.1°C 単位で増減させる。

**Global Variable List (GVL):**

* **Glob_Var** (GVL, Language: ST)
  → 温度・ドア状態・アラームしきい値・出力信号（Compressor, Signal, Lamp）を集中管理するグローバル変数リスト。`{attribute 'qualified_only'}` により、`Glob_Var.` 修飾付きアクセスに限定。

```iecst
VAR_GLOBAL
//Inputs
    TempActual: REAL:=8.0;
    TempSet: REAL:=8.0;
    DoorOpen: BOOL;
    AlarmThreshold:TIME:=T#10S;
    DoorOpenThreshold:TIME:=T#10S;

//Outputs
    Compressor: BOOL;
    Signal: BOOL;
    Lamp: BOOL;
END_VAR
```

### 2.2 Task 構成

**タスク構成 (Task Configuration)**

| タスク名      | 周期 (Interval)    | 優先度 (Priority) | 割り当て POU            | 備考                            |
| --------- | ---------------- | -------------- | ------------------- | ----------------------------- |
| MainTask  | 20 ms (`t#20ms`) | 1              | PLC_PRG, Simulation | IEC-Tasks グループ。冷蔵庫制御のメインサイクル。 |
| VISU_TASK | 100 ms           | 1 [推測]         | VisuElems.Visu_Prg  | 可視化更新用タスク。`Visu_Prg` が登録。     |

タスク属性として、SPSTimeSlicing 使用、Watchdog 無効、イベント駆動なし、TaskGroup は `IEC-Tasks`。 

### 2.3 Global Variable Lists (グローバル変数リスト)

* **Glob_Var** → 冷蔵庫制御用の主要 I/O・しきい値・出力信号の集中管理（温度・ドア・アラーム・出力）

※ Visualization 系で自動生成される GVL（Visu Global Vars 等）も存在するが、本仕様書ではユーザロジックの中心である **Glob_Var** のみを対象とする。

---

## 3. 機能概要 (Functional Overview)

### 3.1 主要制御機能 (Core Control Functions)

1. **庫内温度制御（ヒステリシス付きコンプレッサ制御）**

   * **POU**: PLC_PRG
   * **概要**:

     * `Glob_Var.TempActual`（実温度）と `Glob_Var.TempSet`（設定温度）との差を見て、ヒステリシス値 `Hysteresis`（REAL:=1.0）を用いてコンプレッサ ON/OFF を決定。
     * 内部 SR フリップフロップ (`SR_0: SR`) により、チャタリングを抑えた ON/OFF 制御を実現。
     * 結果を `Glob_Var.Compressor` に反映し、シミュレーションおよび信号処理へ引き渡す。

2. **庫内温度挙動シミュレーション（冷却／加熱モデル）**

   * **POU**: Simulation
   * **概要**:

     * コンプレッサ ON 時は `P_Cooling` (T#500ms) の遅延後に 0.1°C/サイクルずつ温度を低下。
     * コンプレッサ OFF 時はドア開閉状態 `Glob_Var.DoorOpen` に応じて、`P_Environment` (T#2s) または `P_EnvironmentDoorOpen` (T#1s) を `SEL` で選択し、遅延後に 0.1°C/サイクルずつ上昇。
     * これにより、実機がなくても温度制御ロジックの動作を確認可能。

3. **ドア開放監視とアラーム発生**

   * **POU**: Signals
   * **概要**:

     * `Glob_Var.DoorOpen` を元に、ドア開放が一定時間 (`DoorOpenThreshold`: T#10s) 継続した場合にアラームを生成する処理が Ladder で実装されていると推測。
     * TON タイマ (`TON_0`, `TON_1`) を利用し、ドア開放時間や温度異常継続時間を計測し、`Glob_Var.Signal` や `Glob_Var.Lamp` に出力。

4. **アラーム・ランプの点滅制御**

   * **POU**: Signals
   * **概要**:

     * `BLINK_0: BLINK` FB を用いて、アラーム出力の点滅パターンを生成。点滅周期は `tSignalTime: TIME:=T#1S` で設定。
     * 温度異常、ドア開放など各条件に応じ、ブザー／ランプを点灯／点滅切替することでユーザへの視覚・聴覚的通知を行う。

5. **冷蔵庫状態の可視化（Live_Visu / Visualization）**

   * **POU / オブジェクト**: Visualization Manager, Live_Visu, WebVisualization, TargetVisualization
   * **概要**:

     * `Visualization Manager` + `Live_Visu` により、庫内温度、設定温度、コンプレッサ・ランプ・アラーム状態などを GUI 表示。 
     * `TargetVisualization` と `WebVisualization` を経由し、ローカル画面・Web ブラウザ双方から状態監視・操作が可能。`StartVisu` は `Live_Visu` に設定。 

6. **トレース／診断 (Diagnose_Trace1)**

   * **POU / オブジェクト**: Trace 設定 `Diagnose_Trace1`
   * **概要**:

     * `Diagnose_Trace1` というトレースパケットが設定され、対象タスクは `MainTask`、バッファ 501 エントリ、毎サイクルサンプリング (EveryNCycles=1)。
     * 冷蔵庫制御に関わる変数（温度・コンプレッサ状態など）を時系列で取得し、チューニングやデバッグに利用できる構成。

### 3.2 補助機能 (Auxiliary Functions)

* **アラーム管理**:

  * ドア開放時間・温度異常などを TON/BLINK で監視し、`Signal` や `Lamp` によるアラーム表示。Signals プログラム内に集約。

* **データロギング / トレース**:

  * `Diagnose_Trace1` を利用した時系列トレース機能（MainTask ベース）。

* **通信機能**:

  * 特定の通信プロトコル (OPC UA, Modbus など) 用ライブラリは使用されておらず、**IEC タスク＋Visualization＋WebVisualization によるローカル／Web HMI のみ**が外部インターフェース。

* **HMI 連携**:

  * CODESYS 内蔵 Visualization を使用した HMI。
  * `Live_Visu` をスタート画面とし、各種メータ・テキスト・ポリゴン部品で冷蔵庫状態を表示。

* **診断機能**:

  * CAA Device Diagnosis ライブラリおよび BreakpointLogging ライブラリがプロジェクトにリンクされており、ランタイム診断・ブレークポイントログ取得が可能な構成。

---

## 4. 主要処理フロー (Main Processing Flow)

### 4.1 初期化シーケンス (Initialization Sequence)

* **静的初期値**:

  * `TempActual`, `TempSet` は 8.0°C で初期化。
  * ドア開放しきい値 `DoorOpenThreshold` とアラームしきい値 `AlarmThreshold` は 10 秒。
  * `Hysteresis` は 1.0°C。
  * Simulation 内の各遅延時間 (`P_Cooling`, `P_Environment`, `P_EnvironmentDoorOpen`) も ST 内で初期化。

* **アプリケーション起動時**:

  * Application オブジェクトで Boot アプリケーションの自動作成が有効 (`CreateAtDownload=True`)。PLC 起動時に当該アプリケーションが自動的に起動する想定。

* **前提条件**:

  * CODESYS Control Win V3 ランタイムが Windows 上で起動していること。
  * 物理 I/O を使用する場合は、別途 IO マッピングで `Glob_Var` の変数に割り当てる必要がある（本プロジェクトではシミュレーションが中心）。[推測]

### 4.2 サイクリック処理 (Cyclic Processing)

**MainTask (20 ms 周期)**

1. **温度制御ロジック (PLC_PRG)**

   * 実温度と設定温度を比較し、ヒステリシス付きの ON/OFF 判定を実施。
   * `Glob_Var.Compressor` を更新し、後続処理やシミュレーションに影響を与える。

2. **信号生成ロジック (Signals)**

   * Ladder ネットワーク内で TON／BLINK FB を駆動し、ドア開放・温度異常の判定と、`Glob_Var.Signal` / `Glob_Var.Lamp` の制御を行う。

3. **温度シミュレーション (Simulation)**

   * コンプレッサ状態とドア開閉から温度変化を計算し、`Glob_Var.TempActual` を更新。

※ タスク上の POU 実行順は `PouList` に記載されており、`PLC_PRG` の後に `Simulation` が登録されている。

**VISU_TASK (100 ms 周期)**

* `VisuElems.Visu_Prg` をサイクリックに実行し、Visualization の描画更新を行う。

**状態遷移 / SFC**:

* SFC (Sequential Function Chart) は使用されておらず、状態遷移は **SR ラッチ + 条件分岐 + タイマ** によって実現されている構造。[推測]

### 4.3 イベント駆動処理 (Event-Driven Processing)

* タスクの `Event` および `ExternalEvent` は空であり、**イベントタスクや割り込みタスクは定義されていない**。
* Watchdog は無効であり、タイムアウトによる例外処理も特に設定されていない。
* よって、本プロジェクトは **完全に周期タスクベースの制御**であり、非同期イベントや割り込み処理は使用していない。

---

## 5. 主要インターフェース (Key Interfaces)

### 5.1 I/O 概要 (I/O Summary) [推測を含む]

実際の I/O マッピングは XML 内に明示されていないが、`Glob_Var` とロジック内容から以下を推定できる。

* **デジタル入力 (Digital Inputs)**

  * 約 1 点:

    * `DoorOpen: BOOL` – 冷蔵庫ドアの開閉検出用スイッチ入力。

* **アナログ入力 (Analog Inputs)**

  * 約 1〜2 点:

    * `TempActual: REAL` – 庫内温度センサ入力。
    * `TempSet: REAL` – ユーザ設定温度（HMI からの設定値か、外部ポテンショメータ入力をマッピングする想定）。

* **デジタル出力 (Digital Outputs)**

  * 約 3 点:

    * `Compressor: BOOL` – コンプレッサ用リレー制御信号。
    * `Signal: BOOL` – ブザー等のアラーム音出力。
    * `Lamp: BOOL` – 庫内照明または警告ランプ出力。

* **アナログ出力 (Analog Outputs)**

  * 本プロジェクトでは特に使用している形跡はない。

### 5.2 通信インターフェース (Communication Interfaces)

* 専用の通信ライブラリ（例: `CmpOPCUA`, `CmpModbusTcp` 等）は Library Manager に存在せず、**外部機器とのフィールドバス通信は行っていない構成**。
* Visualization / WebVisualization を介して、ブラウザや CODESYS ツールから状態を監視・操作可能。

### 5.3 HMI/SCADA インターフェース (HMI/SCADA Interface)

* **Visualization Manager**

  * `StartVisu33 = Visualization` により、標準 Visualization を起動対象として設定。

* **Live_Visu**

  * 温度表示・設定、状態アイコン（ポリゴンやメータ、テキスト）などを含むメイン画面。

* **TargetVisualization / WebVisualization**

  * `StartVisu = Live_Visu` として設定されており、ローカルターゲットおよび Web ブラウザから同一画面にアクセス可能。 

* **主要な画面/機能（推測）**

  * 温度メータ表示 (`%2.1f °C` フォーマット) による実温度の表示。
  * コンプレッサ・ドア状態・アラーム状態を示すランプ／アイコン。
  * 設定温度入力用の数値入力／スライダ。

---

## 6. ライブラリと依存関係 (Libraries and Dependencies)

Library Manager から確認できる主なライブラリは以下の通り。  

| ライブラリ名                                                                            | バージョン              | 用途 / 備考                                                    |
| --------------------------------------------------------------------------------- | ------------------ | ---------------------------------------------------------- |
| **Standard64**                                                                    | 3.5.20.0 (System)  | IEC 61131-3 基本 FB/関数群（TON, SR など）。温度制御・シミュレーション・アラームで広く使用。 |
| **Util**                                                                          | 3.5.21.0 (System)  | 補助的ユーティリティ関数。                                              |
| **Collections**                                                                   | 3.5.17.0 (System)  | コレクション／コンテナ関連機能（可視化や拡張機能で内部使用）。                            |
| **StringUtils**                                                                   | 3.5.20.0 (System)  | 文字列操作関数群。                                                  |
| **FloatingPointUtils**                                                            | 3.5.21.0 (System)  | 浮動小数点演算の補助関数。温度計算等で利用可能。                                   |
| **Common Behaviour Model (CBML)**                                                 | 4.0.0.0 (CODESYS)  | 共通動作モデルライブラリ。内部動作の拡張に利用。                                   |
| **CAA Device Diagnosis**                                                          | 3.5.21.0 (CAA TWG) | デバイス診断・エラーログ用ライブラリ。                                        |
| **BreakpointLogging Functions**                                                   | * (3S)             | 変数トレース・ブレークポイントログ取得用。Diagnose_Trace1 と連携。                  |
| **System_VisuElems*** (複数)                                                        | 4.7.0.0 など         | 標準 Visualization 要素（ボタン, ランプ, メータ, ポリゴン等）の提供。              |
| **VisuElems, VisuElemsSpecialControls, VisuElemsWinControls, VisuElemTextEditor** | 4.7.0.0 など         | 拡張可視化要素、Windows コントロール連携、テキストエディタ部品など。                     |

---

## 7. 特記事項 (Special Considerations)

* **安全機能 (Safety-related)**

  * 安全 PLC や Safety ライブラリの使用は見られず、本プロジェクトは **標準 CODESYS Control Win V3 上の非安全制御**。
  * ドア開放・温度異常に対するアラームは実装されているが、 SIL/PL 等の安全規格準拠機能ではない。

* **モーション制御 (Motion Control)**

  * モーション用ライブラリは存在せず、モータ制御・軸制御は行っていない。

* **アルゴリズムの複雑さ**

  * 核となる制御は **ヒステリシス付き ON/OFF 制御 + 単純な一次遅れ的温度モデル + タイマ／ブリンクによるアラーム**で構成されており、アルゴリズムとしてはシンプルで可読性が高い。

* **カスタムプロトコル**

  * 独自通信プロトコルの実装はなく、CODESYS が提供する標準のオンライン接続・WebVisualization のみ。

* **パフォーマンス最適化**

  * MainTask 20 ms、VISU_TASK 100 ms という比較的ゆるやかな周期設定であり、POU 内の処理も軽量なため、CPU負荷は低いと考えられる。
  * Trace (`Diagnose_Trace1`) は毎サイクルサンプルを取得するが、対象変数数が限られていれば性能問題は小さいと予想される。

* **特殊ハードウェア要件**

  * 物理的には「温度センサ＋デジタル入出力数点」を持つ比較的シンプルな I/O 構成を想定。
  * 実運用時には CODESYS Control Win V3 から**対象ハード PLC**へ移植する場合もあり、その際は I/O マッピングの変更とタスク周期の見直しが必要となる。[推測]

---

この仕様書は、CODESYS でエクスポートされた XML から読み取れる情報に基づき、高レベルの構造と機能を整理したものです。
より詳細な I/O 割り付けや画面仕様が必要な場合は、実際の CODESYS プロジェクト（.project ファイル）やデバイス設定画面を併せて確認することを推奨します。
