# RefrigeratorControl プロジェクト仕様書（高レベル）

## 1. プロジェクト概要

* **プロジェクト名**: RefrigeratorControl.project 
* **プラットフォーム**:

  * CODESYS V3.5 SP21 Patch 1（IEC 61131-3 対応 PLC ソフトウェア環境）
* **対象ハードウェア**:

  * Device Type: `4096`, Id: `0000 0001`, Version: `3.5.21.10`
  * 一般的な CODESYS SoftPLC タイプのデバイスと推定 [推測] 
* **作成日時**: 2025-11-12T17:51:44.3164415
* **最終更新日時**: 2025-11-12T17:46:05.0958991 
* **プロジェクト目的（推定）**:

  * 冷蔵庫を想定した**温度制御および扉開放監視**の制御ロジックを CODESYS 上で実装し、
    さらに**シミュレーション用プログラム**と**CODESYS Visualization（HMI）**を用いて
    動作確認・デモを行うためのサンプルプロジェクト。
  * 主機能:

    * 温度設定値と実測温度に基づく**コンプレッサ制御（オンオフ制御＋ヒステリシス）**
    * コンプレッサ長時間運転時・扉開放時の**アラーム／信号出力**
    * **扉ランプ制御**
    * 環境シミュレーション（コンプレッサ／扉状態に応じた温度変化モデリング）
    * CODESYS Visu による状態監視・パラメータ調整 [推測] 

---

## 2. プロジェクト構造（Project Structure）

### 2.1 Program Organization Units (POU構成)

**トップレベル POU 一覧**

* **PLC_PRG** (Type: Program, Language: CFC＋内部 ST コメント)
  → 冷蔵庫のメイン制御プログラム。温度設定値・実測値・ヒステリシスを用いたコンプレッサのオン／オフ制御と、
  信号処理プログラム（`Signals`）の呼び出しを行う。

* **Signals** (Type: Program, Language: LD（ラダー）)
  → コンプレッサ運転時間・扉開放時間をタイマで監視し、アラーム信号および扉ランプの出力を行う信号処理プログラム。

* **Simulation** (Type: Program, Language: ST)
  → 実環境を模擬するシミュレーションプログラム。コンプレッサ ON による庫内温度低下や、扉開放／閉の状態による
  温度上昇を時間遅延付きでモデル化する。

* **VisuElems.Visu_Prg** (Type: Program, Language: 不明 [要確認])
  → CODESYS Visualization 用のプログラムインスタンス。温度・コンプレッサ状態・扉状態などを表示し、
  必要に応じて設定値変更を行う HMI ロジックと推定 [推測]。

### 2.2 Task 構成 (タスク構成)

**リソース名**: `Application` 

| タスク名      | 実行周期 (Cycle Time) | 優先度 (Priority) | 割り当て主要プログラム             |
| --------- | ----------------- | -------------- | ----------------------- |
| MainTask  | 20 ms (t#20ms)    | 1（高優先度）        | `PLC_PRG`, `Simulation` |
| VISU_TASK | 100 ms            | 31（低優先度）       | `VisuElems.Visu_Prg`    |

* **MainTask**

  * KindOfTask: Cyclic
  * 20 ms 周期でメイン制御（温度制御・信号処理・シミュレーション）を実行。
* **VISU_TASK**

  * 100 ms 周期で HMI 更新を行い、操作・監視を行う。

### 2.3 Global Variable Lists (グローバル変数リスト)

**GVL 名称と用途（GVL 名のみ記載）**

* **Glob_Var**

  * 冷蔵庫制御全体で参照される共通グローバル変数群。
  * 主なカテゴリ（用途）:

    * 温度実測値・設定値
    * 扉開閉状態入力
    * アラーム関連パラメータ（時間しきい値など）
    * コンプレッサ／信号／ランプなどの出力信号

  （個々の変数定義は本ドキュメントでは割愛）

---

## 3. 機能概要（Functional Overview）

### 3.1 主要制御機能 (Core Control Functions)

1. **温度制御（コンプレッサ ON/OFF 制御）**

   * **担当POU**: `PLC_PRG`
   * **概要**:

     * 実測温度 `TempActual` と設定温度 `TempSet`、ローカルパラメータ `Hysteresis` を使用した**ヒステリシス付きオンオフ制御**。
     * `TempActual` が `TempSet + Hysteresis` を超えた場合にコンプレッサを起動、
       `TempActual` が `TempSet - Hysteresis` 未満になると停止させ、頻繁な ON/OFF のチャタリングを防止する。
     * 制御結果は `Glob_Var.Compressor` に反映される。

2. **コンプレッサ長時間運転アラーム**

   * **担当POU**: `Signals`
   * **概要**:

     * コンプレッサ出力 `Glob_Var.Compressor` を入力として、タイマ `TON_0` により連続運転時間を監視。
     * 設定しきい値 `Glob_Var.AlarmThreshold` を超えてコンプレッサが ON のままの場合、
       アラーム信号 `Glob_Var.Signal` をセットし、長時間運転アラームとして扱う。

3. **扉開放監視・アラーム／ブザー制御**

   * **担当POU**: `Signals`
   * **概要**:

     * 扉状態入力 `Glob_Var.DoorOpen` をタイマ `TON_1` で監視し、
       `Glob_Var.DoorOpenThreshold` を超えて扉が開いたままの場合にタイマ出力を有効化。
     * その後、`BLINK` FB とローカル変数 `tSignalTime`（点滅周期）を用いて、
       `Glob_Var.Signal` を点滅させることで**扉開放アラーム／ブザー信号**を生成する。

4. **扉ランプ制御**

   * **担当POU**: `Signals`
   * **概要**:

     * `Glob_Var.DoorOpen` を直接評価し、扉が開いている間 `Glob_Var.Lamp` を ON にするシンプルなラダー回路により、
       冷蔵庫内の照明ランプを制御する。

5. **環境シミュレーション（庫内温度変動モデル）**

   * **担当POU**: `Simulation`
   * **概要**:

     * コンプレッサ ON のとき、TON タイマ `T1` とパラメータ `P_Cooling` を使用し、
       一定の遅延後に `Glob_Var.TempActual` を「1サイクルあたり -0.1 ℃」ずつ減少させるロジックを実行。
     * コンプレッサ OFF のときは、扉状態 `Glob_Var.DoorOpen` に応じて
       `P_Environment`（扉閉）／`P_EnvironmentDoorOpen`（扉開）から遅延時間 `tTemp` を選択し、
       TON タイマ `T2` により「1サイクルあたり +0.1 ℃」の温度上昇を模擬する。

6. **HMI／Visualization 連携**

   * **担当POU**: `VisuElems.Visu_Prg`（VISU_TASK 内で実行）
   * **概要**:

     * 各種 Visu 系ライブラリ（`VisuElems`, `VisuElemMeter`, `VisuInputs` など）を利用し、
       温度・設定値・コンプレッサ状態・扉状態・アラーム状態を画面表示する HMI を構成していると推定 [推測]。
     * 設定温度やしきい値の変更など、簡易パラメータ調整機能を持つ可能性あり [推測]。

### 3.2 補助機能 (Auxiliary Functions)

* **アラーム管理**

  * コンプレッサ長時間運転、扉開放の2系統のアラームを `Glob_Var.Signal` で共通出力。
  * ブリンク処理により視認性の高い警報生成を実施。

* **データロギング**

  * 明示的なロギング用 POU やライブラリは使用されていない [要確認]。

* **通信機能**

  * `IoStandard` や CAA 関連ライブラリが含まれるが、OPC UA / Modbus などの明示的な通信スタックは見られない。
  * 主にローカル I/O および HMI 内部通信のみと推定 [推測]。

* **HMI 連携**

  * VISU_TASK と多数の Visu 系ライブラリにより、CODESYS 内部 Visualization を利用。
  * 外部 SCADA 連携よりも、組み込み HMI（ターゲットビジュアライゼーション）を想定している構成。

* **診断機能**

  * `CAA Device Diagnosis`, `BreakpointLogging` などのライブラリは含まれるが、
    本 PLCopen XML からは明示的な診断ロジック呼び出しは見えない [要確認]。

---

## 4. 主要処理フロー (Main Processing Flow)

### 4.1 初期化シーケンス (Initialization Sequence)

* **起動時の変数初期値**（代表例）

  * `Glob_Var.TempActual` = 8.0 ℃
  * `Glob_Var.TempSet` = 8.0 ℃
  * `Glob_Var.AlarmThreshold` = 10 s
  * `Glob_Var.DoorOpenThreshold` = 10 s
  * `PLC_PRG.Hysteresis` = 1.0 ℃
  * `Signals.tSignalTime` = 1 s
  * `Simulation.P_Cooling` = 500 ms
  * `Simulation.P_Environment` = 2 s
  * `Simulation.P_EnvironmentDoorOpen` = 1 s

* **初期化の流れ**:

  1. デバイス起動時に CODESYS ランタイムが GVL・ローカル変数を定義値で初期化。
  2. `Application` リソース内の `MainTask` および `VISU_TASK` がスケジューラに登録される。
  3. 最初のサイクルから、`PLC_PRG` → `Signals` → `Simulation`（呼び出し順は CFC 実行順に依存）および HMI が動作開始。
  4. 特別なステートマシンや STARTUP 専用シーケンスは無く、**初回サイクルから定常ロジック**が動作する構成。

* **前提条件**:

  * `Glob_Var` の I/O 変数がデバイスツリー上で適切な物理 I/O またはシミュレーション／HMI バインディングに割り当てられていること [要確認]。

### 4.2 サイクリック処理 (Cyclic Processing)

**MainTask (20 ms)**

1. **温度制御（PLC_PRG）**

   * 実測温度・設定値・ヒステリシスからコンプレッサの ON/OFF を決定。
   * 出力結果は `Glob_Var.Compressor` に書き込まれる。

2. **信号処理（Signals）**

   * `Glob_Var.Compressor` をもとにコンプレッサ運転時間を監視し、アラーム信号を制御。
   * `Glob_Var.DoorOpen` をもとに扉開放時間を監視し、ブリンク信号やランプ出力を生成。

3. **環境シミュレーション（Simulation）**

   * コンプレッサ状態および扉状態に応じて `Glob_Var.TempActual` を増減し、
     システム全体の温度挙動を模擬する。

> ※ 実際の実行順は CFC/タスク内定義順に依存するが、本プロジェクトの規模では
> 相互依存が単純なため、大きな副作用はない構成と考えられる。

**VISU_TASK (100 ms)**

* Visualization プログラム `VisuElems.Visu_Prg` を周期的に実行し、
  最新の `Glob_Var` 値を画面に反映・操作入力を受け付ける。

### 4.3 イベント駆動処理 (Event-Driven Processing)

* **割り込み処理**

  * 本 XML にはハードウェア割り込みタスクやイベントタスクは定義されていない。すべてサイクリックタスクによる処理。

* **タイマベースイベント**

  * IEC タイマ FB（`TON`）および `BLINK` を用いた時間条件付きイベント処理が実装されている。

    * 一定時間以上コンプレッサ ON → アラーム信号 ON
    * 一定時間以上扉開放 → ブリンク＋アラーム
  * これらは**時間経過により状態が変化する擬似イベント**として機能。

* **非同期イベント**

  * 扉開閉や設定変更などの外部入力は、サイクリック処理内で毎周期評価。
  * HMI からの変更も次周期で反映される形で実現される。

---

## 5. 主要インターフェース (Key Interfaces)

### 5.1 I/O 概要 (I/O Summary) [推測]

XML からは物理 I/O の直接マッピングは読み取れないが、`Glob_Var` の変数名とコメントから以下のように推定される。

* **デジタル入力 (Digital Inputs)**

  * 約 1 点

    * `DoorOpen`: 扉スイッチ入力（開閉検出）

* **デジタル出力 (Digital Outputs)**

  * 約 3 点

    * `Compressor`: コンプレッサ駆動用リレー出力
    * `Signal`: ブザー／外部アラーム用出力
    * `Lamp`: 扉ランプ駆動用出力

* **アナログ入力 (Analog Inputs)**

  * 約 1 点

    * `TempActual`: 庫内温度センサ入力（実際にはシミュレーションで上書きされる構成）

* **アナログ出力 (Analog Outputs)**

  * なし（温度制御は ON/OFF 制御のみ）

* **設定・パラメータ**

  * `TempSet`, `AlarmThreshold`, `DoorOpenThreshold` などは
    HMI から変更可能なチューニングパラメータとして使用される想定 [推測]。

### 5.2 通信インターフェース (Communication Interfaces)

* **使用プロトコル**

  * 本 XML 内には OPC UA, Modbus, EtherCAT などの明示的な通信設定は記載なし。
* **ライブラリ観点**

  * `IoStandard` ライブラリにより標準 I/O アクセスを使用。
  * CAA / System 関連ライブラリは内部サービス用途であり、
    外部通信プロトコルとしては利用していないと考えられる。

### 5.3 HMI/SCADA インターフェース

* **HMI の有無**

  * `VISU_TASK` および複数の Visu 系ライブラリから、CODESYS Visualization を利用した HMI が存在。
* **HMI 主要機能（推測）**

  * 庫内温度、設定温度、コンプレッサ状態の表示
  * 扉状態、アラーム状態（Signal）の表示（点滅／色変更など）
  * 温度設定値、しきい値パラメータの変更
  * 簡易トレンド表示やゲージ（`VisuElemMeter`, `VisuElemTrace` 等）による可視化の可能性 [推測]。

---

## 6. ライブラリと依存関係 (Libraries and Dependencies)

**Library Manager で参照されている主なライブラリ**（一部抜粋）

| ライブラリ名                          | 代表バージョン           | 用途概要                         |
| ------------------------------- | ----------------- | ---------------------------- |
| #Standard                       | 3.5.18.0 (System) | IEC 標準 FB/関数（TON, SEL など）を提供 |
| #Util                           | 3.5.21.0 (System) | `BLINK` など汎用ユーティリティ FB 群     |
| #IoStandard                     | 3.5.17.0 (System) | 標準 I/O アクセス、デバイス依存 I/O 層     |
| #VisuElems / #System_VisuElems* | 4.7.0.0 (System)  | 可視化要素（ボタン、メータ、チャート等）         |
| #VisuDialogs                    | *                 | Visu ダイアログ関連                 |
| #VisuUserManagement             | *                 | HMI ユーザ管理機能                  |
| #3SLicense                      | 0.0.0.0           | ライセンス管理関連                    |
| #CAA Device Diagnosis           | 3.5.21.0          | デバイス診断用 CAA ライブラリ            |
| #BreakpointLogging              | *                 | ブレークポイントログ出力機能               |

* プロジェクトルートにも Visu 系ライブラリおよび多くの PlaceholderRedirection が定義されており、
  CODESYS ランタイムの各種コンポーネント（SysTime, CmpLog, CmpApp など）が内部的に利用される構成。

---

## 7. 特記事項 (Special Considerations)

1. **シミュレーションロジックと実機制御の切り分け**

   * `Simulation` プログラムは温度変化を模擬するためのモデルであり、
     実機接続時には不要／無効化する可能性が高い。
   * 実運用では `TempActual` を実センサ入力にマップし、`Simulation` をビルド対象外とする構成を推奨 [推測]。

2. **ヒステリシス制御のパラメータ調整**

   * `Hysteresis` の初期値は 1.0 ℃ で固定されている。
   * 頻繁なコンプレッサ ON/OFF を防ぐための重要パラメータであり、
     運用条件に応じて調整可能にする（HMI から変更、あるいは GVL 化する）と柔軟性が向上する。

3. **安全機能（Safety-related functions）**

   * デバイスタイプには SafetyInterface コネクタが存在するが、
     PLC プログラム内に安全 FB や Safety ライブラリを用いたロジックは見られない [要確認]。
   * 本プロジェクトは**安全認証用途ではなく、教育／デモ用途**である可能性が高い [推測]。

4. **モーション制御**

   * モーション制御関連ライブラリ／POU は存在せず、モーションは未使用。

5. **パフォーマンスとスケーラビリティ**

   * タスク周期 20 ms とシンプルなロジック構成のため、パフォーマンス問題はほぼ想定されない。
   * 将来的に複数コンプレッサや複数室（冷蔵／冷凍など）への拡張を行う場合は、
     POU の FB 化（`FB_Refrigerator` など）とインスタンス増加によりスケーラブルな設計へリファクタリング可能。

6. **コード品質・保守性**

   * `PLC_PRG` が CFC、`Signals` が LD、`Simulation` が ST と、言語が混在している。
   * 教育／デモとしては IEC 各言語の例として有用だが、
     実プロジェクトでは主要ロジックを ST/FB ベースに統一することで保守性が向上する余地がある [推測]。

---

以上が、RefrigeratorControl CODESYS プロジェクトの高レベル仕様の要約です。
詳細な I/O マッピングや HMI 画面構成などが必要な場合は、CODESYS プロジェクト本体（デバイスツリー／Visu エディタ）側の情報が別途必要になります。
