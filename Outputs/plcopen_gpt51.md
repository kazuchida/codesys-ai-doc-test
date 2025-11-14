# RefrigeratorControl プロジェクト仕様書（ハイレベル）

## 1. プロジェクト概要

* **プロジェクト名**: RefrigeratorControl.project
* **PLCプラットフォーム**: CODESYS V3.5 SP21 Patch 1（productName: CODESYS, productVersion より）
* **対象アプリケーション名**: Application（Configuration: Device / Resource: Application）
* **ターゲットハードウェア**:

  * Device Type: 4096
  * Device Id: `0000 0001`
  * Device Version: 3.5.21.10
  * ※具体的なCPU/PLC機種名は不明のため **[要確認]**
* **作成日時**: 2025-11-12T17:51:44.3164415
* **最終更新日時**: 2025-11-12T17:46:05.0958991
* **プロジェクト目的（推定）**:

  * 冷蔵庫の**温度制御ロジック**と、

    * コンプレッサの ON/OFF 制御（ヒステリシス付き）
    * ドア開放時のアラーム・ランプ制御
  * さらに、これらを模擬する**温度シミュレーションロジック**と
  * CODESYS ビジュアライゼーション（HMI）を用いた表示・操作
    を組み合わせた、**教育用／デモ用の冷蔵庫制御サンプルプロジェクト**。 

---

## 2. プロジェクト構造（Project Structure）

### 2.1 Program Organization Units (POU構成)

本プロジェクトで定義されているトップレベル POU（Program）は以下の3つです。
（いずれも POUタイプ: Program）

* **PLC_PRG** (Type: Program, Language: CFC)
  → 冷蔵庫の実温度・設定温度・ヒステリシスから、コンプレッサの ON/OFF を決定し、信号処理用 Program「Signals」を呼び出すメイン制御プログラム。

* **Signals** (Type: Program, Language: LD)
  → コンプレッサ運転時間およびドア開放時間に基づき、アラーム用 Signal 出力とドアランプ Lamp の ON/OFF・点滅を行う信号処理プログラム。

* **Simulation** (Type: Program, Language: ST)
  → コンプレッサの状態とドアの開閉状態に応じて、冷蔵庫内部の実温度 TempActual を時間遅れ付きで増減させる**温度シミュレーション用プログラム**。

※ VISU_TASK 内で実行される `VisuElems.Visu_Prg` は、CODESYS Visualization のライブラリ側 Program であり、本プロジェクトではソースは含まれていません（HMIロジックとして外部ライブラリに依存）。

---

### 2.2 タスク構成（Task Configuration）

アプリケーション `Application` には、以下の2つのタスクが定義されています。

| タスク名      | 種類     | 周期 (Cycle Time)  | 優先度 (Priority) | 割り当てPOU / 役割                                              |
| --------- | ------ | ---------------- | -------------- | --------------------------------------------------------- |
| MainTask  | Cyclic | 20 ms (`t#20ms`) | 1              | `PLC_PRG`, `Simulation` – メイン制御および温度シミュレーションを20ms周期で実行    |
| VISU_TASK | Cyclic | 100 ms           | 31             | `VisuElems.Visu_Prg` – HMI/Visualization 更新タスク（画面描画・操作受付） |

* いずれのタスクも Watchdog は無効化（Enabled="false"）
* MainTask が制御ロジックの中心であり、VISU_TASK は HMI 用の比較的低優先度タスクとして動作。

---

### 2.3 グローバル変数リスト（Global Variable Lists）

**定義されている GVL:**

* **Glob_Var**

  * 主な役割:

    * **プロセス値**: `TempActual`（現在温度）, `TempSet`（設定温度）
    * **状態入力**: `DoorOpen`（ドア開閉状態）
    * **閾値／タイマ設定**: `AlarmThreshold`, `DoorOpenThreshold`（TIME 型）
    * **制御出力**: `Compressor`（コンプレッサ ON/OFF）, `Signal`（アラーム信号）, `Lamp`（ドアランプ）
  * I/Oマッピングとしては、これらの変数が実 I/O や Visualization/HMI とバインドされる想定。
  * 初期値として温度関連・しきい値が設定されており、シミュレーション起動時の初期状態を与えている。

---

## 3. 機能概要（Functional Overview）

### 3.1 主要制御機能（Core Control Functions）

1. **コンプレッサ制御（温度ヒステリシス制御）**

   * 担当POU: `PLC_PRG` (CFC)
   * 機能概要:

     * 実温度 `Glob_Var.TempActual` と設定温度 `Glob_Var.TempSet`、およびローカル変数 `Hysteresis` を用いて、

       * `TempActual > TempSet + Hysteresis` のときコンプレッサを ON（SET）
       * `TempActual < TempSet - Hysteresis` のときコンプレッサを OFF（RESET）
     * `SR` 機能ブロック (Set/Reset フリップフロップ) を用いた**自己保持ロジック**で `Glob_Var.Compressor` を決定し、頻繁な ON/OFF を防ぐ。

2. **コンプレッサ運転時間監視とアラーム信号出力**

   * 担当POU: `Signals` (LD)
   * 機能概要:

     * `Glob_Var.Compressor` を入力として、タイマ `TON_0`（ONディレイタイマ）により**連続運転時間**を監視。
     * 運転時間が `Glob_Var.AlarmThreshold` を超えると `Glob_Var.Signal` を ON にし、
       冷却状態や過負荷状態の疑いを示すアラーム信号として扱う。

3. **ドア開放時間監視とブザー／アラーム制御**

   * 担当POU: `Signals` (LD)
   * 機能概要:

     * ドアスイッチ `Glob_Var.DoorOpen` を入力として、`TON_1` による**ドア開放時間の監視**を行う。
     * `DoorOpenThreshold` を超えると、ブリンク用 FB `BLINK_0` を ENABLE し、
       1秒周期 (`tSignalTime`) の ON/OFF で `Glob_Var.Signal` を点滅制御。
     * これにより、**ドアが長時間開いていることを利用者に知らせるアラーム動作**を実現。

4. **ドアランプ制御（Door Lamp Control）**

   * 担当POU: `Signals` (LD)
   * 機能概要:

     * `Glob_Var.DoorOpen` を直接 Contact として参照し、ON の場合に `Glob_Var.Lamp` を ON。
     * シンプルなラダー回路により、ドア開放時に冷蔵庫内のランプを点灯する**基本的なドア連動照明**を実現。

5. **温度シミュレーション（冷却過程の模擬）**

   * 担当POU: `Simulation` (ST)
   * 機能概要:

     * コンプレッサが ON の場合、`T1` タイマが `P_Cooling`（初期値 500ms）後に Q を TRUE にし、
       そのタイミングで `Glob_Var.TempActual` を `-0.1°C` ずつ減少。
     * 処理完了後、`T1(IN:=FALSE)` によりタイマをリセットし、**周期的な冷却ステップ**を繰り返す。
     * これにより、実センサが無くても冷却挙動を模擬できる。

6. **温度シミュレーション（周囲温度の影響・ドア開放の影響）**

   * 担当POU: `Simulation` (ST)
   * 機能概要:

     * コンプレッサが停止中の場合、`SEL` 関数により

       * ドア閉: `P_Environment`（2s）
       * ドア開: `P_EnvironmentDoorOpen`（1s）
         を切り替えて `tTemp` を決定。
     * `T2` タイマが `tTemp` 経過後に Q を TRUE にし、そのタイミングで `TempActual` を `+0.1°C` ずつ増加。
     * これにより、**ドア開放時の温度上昇が早くなる周囲環境の影響**を簡易的にモデル化。

7. **HMI可視化用データ提供**

   * 担当POU: 間接的に `PLC_PRG` / `Signals` / `Simulation` + Visualization タスク
   * 機能概要:

     * `Glob_Var` 内の温度・状態・出力フラグが HMI から参照され、
       温度計・ランプ・アラーム表示などのビジュアルコンポーネントにバインドされることを想定。
     * VISU_TASK に割り当てられた `VisuElems.Visu_Prg` がこれらの値を 100ms 周期で描画。

---

### 3.2 補助機能（Auxiliary Functions）

* **アラーム管理**

  * コンプレッサ連続運転・ドア開放時間に応じたアラーム Signal 出力（点灯／点滅）。
* **HMI連携**

  * 多数の Visualization 系ライブラリを参照しており、
    温度メータ、ランプ表示、トレース、アラームビュー等の画面実装が可能な構成になっている。
* **診断機能（[潜在的機能]）**

  * `CAA Device Diagnosis` ライブラリが含まれており、
    デバイス状態の監視・診断の拡張が可能な構成だが、本プロジェクト内コードからの直接利用は確認できない。
* **データロギング**

  * `Breakpoint Logging Functions` が参照ライブラリに含まれるが、
    サンプルコードでは積極的なロギング処理は使用していない模様（拡張余地として位置付け）。

---

## 4. 主要処理フロー（Main Processing Flow）

### 4.1 初期化シーケンス（Initialization Sequence）

* **初期値設定（GVL & ローカル変数）**

  * `Glob_Var.TempActual` = 8.0 °C
  * `Glob_Var.TempSet` = 8.0 °C
  * `Glob_Var.AlarmThreshold` = TIME#10s0ms
  * `Glob_Var.DoorOpenThreshold` = TIME#10s0ms
  * `Hysteresis` (PLC_PRG ローカル) = 1.0
  * `tSignalTime` (Signals ローカル) = TIME#1s0ms
  * その他の BOOL 変数（Compressor, Signal, Lamp, DoorOpen, xReduceTemp, xRaiseTemp 等）は FALSE 初期状態が想定される。
* **明示的な初期化ルーチンは無し**

  * 特定の「初期化 Program」や SFC は定義されておらず、
    タスク起動後、初回サイクルから現在値と設定値に基づく制御・シミュレーションがそのまま開始される構造。

---

### 4.2 サイクリック処理（Cyclic Processing）

#### MainTask（20ms周期）

1. **PLC_PRG – コンプレッサ制御と信号処理呼び出し**

   * 温度・ヒステリシスの演算:

     * `TempSet + Hysteresis`、`TempSet - Hysteresis` を CFC ブロック `ADD`, `SUB` で計算。
   * 閾値比較:

     * `GT` ブロックで `TempActual > TempSet + Hysteresis` を判定（コンプレッサ ON 要求）。
     * `LT` ブロックで `TempActual < TempSet - Hysteresis` を判定（コンプレッサ OFF 要求）。
   * SR フリップフロップ:

     * `SET1` に GT 結果、`RESET` に LT 結果を入力し、`SR_0` の `Q1` を出力。
     * `Q1` は `Glob_Var.Compressor` に書き込まれ、コンプレッサ制御出力として利用。
   * **Signals プログラム呼び出し**

     * CFC 内に `Signals`（CallType="program"）のブロックを配置し、
       `PLC_PRG` の一部として `Signals` プログラムを同一周期内で実行する構造。

2. **Signals – アラーム・ランプ処理（PLC_PRG からの呼び出し内で実行）**

   * ラダー回路で以下ネットワークを実行:

     * Network 1: `Glob_Var.Compressor` → `TON_0` → `Glob_Var.Signal`（連続運転アラーム）
     * Network 2: `Glob_Var.DoorOpen` → `TON_1` + `BLINK_0` → `Glob_Var.Signal`（ドア開放アラーム・点滅）
     * Network 3: `Glob_Var.DoorOpen` → `Glob_Var.Lamp`（ドアランプ ON/OFF）

3. **Simulation – 温度シミュレーション**

   * コンプレッサ ON 時:

     * `T1` タイマ（PT = `P_Cooling`）で遅延後、`xReduceTemp` を TRUE にし、
       `TempActual := TempActual - 0.1` を行ってから `T1(IN:=FALSE)` でリセット。
   * コンプレッサ OFF 時:

     * `tTemp := SEL(Glob_Var.DoorOpen, P_Environment, P_EnvironmentDoorOpen)` により
       ドア開閉状態に応じた加熱遅延を選択。
     * `T2` タイマ（PT = `tTemp`）で遅延後、`xRaiseTemp` を TRUE とし、
       `TempActual := TempActual + 0.1` を行ってから `T2(IN:=FALSE)` でリセット。

#### VISU_TASK（100ms周期）

* `VisuElems.Visu_Prg` が実行され、
  `Glob_Var` の値をもとに画面上のメータ・ランプ・アラームビュー等を更新。

---

### 4.3 イベント駆動処理（Event-Driven Processing）

* **割り込みタスク**:

  * 本プロジェクトでは、イベントタスク／割り込みタスクは定義されていません。
* **トリガベースの処理**:

  * タイマ FB (`TON`, `BLINK`) による時間経過イベントが、
    各種アラームや温度変動のトリガとなっているが、あくまで**周期タスク内の状態遷移**として実装。
* **非同期イベント**:

  * 外部通信や非同期コールバックに基づく処理は見られない。

---

## 5. 主要インターフェース（Key Interfaces）

### 5.1 I/O概要（I/O Summary）

本 XML には具体的な I/O マッピング（アドレス等）は含まれていませんが、
`Glob_Var` の意味から、以下のような役割が想定されます。

| 種別          | 概数 / 変数名                              | 主要用途（推定）                        |
| ----------- | ------------------------------------- | ------------------------------- |
| デジタル入力 (DI) | 1 点: `DoorOpen`                       | 冷蔵庫ドアの開閉状態検出スイッチ入力              |
| デジタル出力 (DO) | 3 点: `Compressor`, `Signal`, `Lamp`   | コンプレッサ駆動、アラーム信号、ドアランプ制御         |
| アナログ入力相当    | `TempActual`, `TempSet` (REAL)        | 温度センサ値・温度設定値（例ではシミュレーション／HMI入力） |
| 時間パラメータ     | `AlarmThreshold`, `DoorOpenThreshold` | アラームやドア開放許容時間の設定                |

※ 実際の I/O アドレス (例えば `%I0.0`, `%Q0.0` 等) はこのエクスポートからは読み取れないため **[要確認]**。

---

### 5.2 通信インターフェース（Communication Interfaces）

* プロジェクト内で明示的に使用されている通信 FB／ライブラリ（OPC UA, Modbus, CANopen 等）は確認できません。
* `IoStandard` ライブラリが参照されており、**標準的なデジタル/アナログ I/O ドライバ**が利用可能な構成ですが、
  本サンプルでは単純な I/O + Visualization に留まっていると考えられます。
* 外部上位システム（SCADA や MES など）との通信は特に実装されていません。

---

### 5.3 HMI/SCADAインターフェース（HMI/SCADA Interface）

* **HMI の有無**: 有り

  * VISU_TASK 内で `VisuElems.Visu_Prg` が実行されており、多数の Visualization 系 System ライブラリが参照されています。
* **想定される主要画面（推測）**:

  * 温度表示画面

    * 現在温度 `TempActual`、設定温度 `TempSet` のメータ／数値表示
  * ドア状態・ランプ表示

    * `DoorOpen` 状態と `Lamp` 出力のランプアイコン表示
  * アラーム表示

    * `Signal` 出力に応じたアラームランプ・メッセージ表示
  * トレンド表示（[拡張可能]）

    * `VisuElemTrace` や `VisuElemXYChart` ライブラリが参照されているため、温度トレンドやアラーム履歴の可視化が可能な構成。

---

## 6. ライブラリと依存関係（Libraries and Dependencies）

主要なライブラリ群と用途は以下の通り（抜粋）。

| ライブラリ名 / Namespace                                       | バージョン例            | 用途概要                             |
| -------------------------------------------------------- | ----------------- | -------------------------------- |
| `#Standard` / `Standard`                                 | 3.5.18.0 (System) | 基本データ型・演算 FB（`TON`, 算術関数, 標準関数群） |
| `#Util` / `Util`                                         | 3.5.21.0 (System) | 汎用ユーティリティ関数・メモリ・文字列操作など          |
| `#IoStandard` / `IoStandard`                             | 3.5.17.0 (System) | 標準 I/O アクセス用ライブラリ（デジタル/アナログ I/O） |
| `#VisuUserManagement`                                    | System            | Visualization のユーザ管理機能           |
| `#VisuDialogs`                                           | System            | ダイアログ／ポップアップ UI コンポーネント          |
| `#System_VisuElems*`                                     | 4.7.0.0 (System)  | 基本可視化要素（ランプ、ボタン、メータ等）            |
| `#System_VisuElemTrace`                                  | 4.7.0.0 (System)  | トレース・トレンド表示用の可視化コンポーネント          |
| `#System_VisuElemXYChart`                                | 4.7.0.0 (System)  | XYチャート表示コンポーネント                  |
| `#System_VisuElemCamDisplayer`, `#System_VisuElem3DPath` | 4.7.0.0 (System)  | カメラ画像表示や3Dパス表示など高度な可視化機能         |
| `#3SLicense` / `_3S_LICENSE`                             | 0.0.0.0 (CODESYS) | CODESYS ライセンス関連機能                |
| `#CAA Device Diagnosis` / `DED`                          | 3.5.21.0 (CAA)    | デバイス診断機能（状態監視・エラーログ等）            |
| `#BreakpointLogging` / `BPLog`                           | *                 | ブレークポイントベースのログ機能                 |

* これらに加え、System コンポーネント（`CmpIecTask`, `CmpSchedule`, `CmpLog`, `SysTime` 等）が PlaceholderRedirections により解決されており、
  **CODESYS ランタイム標準のタスク管理・ログ・時刻管理・メモリ管理機能**を利用する構成となっています。

---

## 7. 特記事項（Special Considerations）

* **Safety 関連機能**:

  * Safety PLC や SIL (Safety Integrity Level) に関わる専用ライブラリは使用されておらず、
    本プロジェクトは**安全認証用途ではなく、教育・デモ用途**のサンプルロジックであると考えられます。
* **モーション制御 (Motion Control)**:

  * モーション制御ライブラリ（SoftMotion 等）は参照されておらず、本プロジェクトは純粋な温度・I/O制御のみ。
* **アルゴリズムの複雑さ**:

  * 制御ロジックはヒステリシス付き ON/OFF 制御と時間遅れ付き加熱/冷却モデルであり、
    **シンプルかつ教育用にわかりやすい構成**。高度なPID制御や最適化アルゴリズム等は含まれていません。
* **シミュレーションと実機制御の分離**:

  * 実温度 `TempActual` を Simulation Program で更新しており、
    実機センサがなくても制御ロジックの動作検証が可能な構成。
    実機環境では、`TempActual` をアナログ入力やフィールドバスから取得するよう差し替えることで、
    同一ロジックを利用できる設計になっています。
* **パフォーマンス・タスク構成**:

  * MainTask は 20ms 周期、優先度 1 と比較的高速で、
    VISU_TASK は 100ms・優先度 31 と低優先度に設定されており、
    **制御ロジックを優先しつつ HMI 更新負荷を分離する、教科書的なタスク設計**になっています。
* **今後の拡張余地（例）**:

  * 実 I/O へのマッピング（DoorOpen, Lamp, Compressor, Signal の物理 I/O アドレス定義）
  * 温度履歴やアラーム履歴のトレンド記録（`VisuElemTrace`, `BreakpointLogging` の活用）
  * 外部 SCADA 連携用通信（Modbus, OPC UA 等の追加）
  * Safety 拡張（ドアインタロックや非常停止入力との連携）

---

以上が、RefrigeratorControl エクスポート XML に基づく**ハイレベルなプロジェクト仕様書**です。
もし次のステップとして、

* Mermaid/PlantUML での**ブロック図・状態遷移図**化
* I/O 信号一覧やシミュレーションシーケンスの図示

などを行いたければ、そのままこの仕様書をベースに図表生成用のプロンプトも一緒に作っていけます。
