```markdown
# RefrigeratorControl プロジェクト仕様書  
（RefrigeratorControl.export 解析結果）

---

## 1. プロジェクト概要

- **プロジェクト名 (Project Name)**:  
  RefrigeratorControl　※ファイル名より [推測]

- **プラットフォーム (PLC Platform)**:  
  CODESYS V3.5 SP21 （`ProfileName = "CODESYS V3.5 SP21"` より）

- **バージョン情報 (Version Information)**:
  - 開発プロファイル: CODESYS V3.5 SP21
  - 標準ライブラリ: Standard / Standard64 3.5.x 系
  - Visualization ライブラリ: VisuElems, VisuElemXYChart, VisuElemTrace など 4.7.0.0 系
  - システムコンポーネント: CmpIecTask, SysTask, CmpVisuHandler, CmpTraceMgr 等 3.5.x 系

- **ターゲットハードウェア (Target Hardware)**:
  - XML から特定の PLC CPU 型番・メーカー名は取得できず  
  - **CODESYS 汎用ランタイム（ソフト PLC）上でのシミュレーション用プロジェクト**である可能性が高い [推測]
  - 外部フィールドバス（EtherCAT / Modbus / CANopen 等）の専用ライブラリは確認できず、**内部シミュレーション + Visu デモ用**構成と考えられる

- **作成・更新日時 (Creation / Modification Date)**:
  - 最も古いタイムスタンプ: 2021-01-05 頃  
  - 最も新しいタイムスタンプ: 2025-11-12 頃  
  （.NET Ticks と思われる `Timestamp` 値から換算した概算。XML 単体からは正確な意味づけは不明のため日付のみ記載）

- **プロジェクトの目的 (Project Purpose)**:
  - 冷蔵庫の **温度制御**（コンプレッサ ON/OFF）と **ドア開放時間に基づくアラーム動作**を、  
    シミュレーション用の温度モデルと HMI 画面を通じて学習・デモンストレーションするサンプルプロジェクト
  - コメントおよび変数名から以下のような用途が読み取れる：
    - 実温度 `TempActual` と設定温度 `TempSet` の偏差に基づく **ヒステリシス付きコンプレッサ制御**
    - ドア開放時間 `DoorOpen` と `DoorOpenThreshold` による **アラーム判定**
    - HMI 上での「Refrigerator Diagnosis & Service Menu」画面を用いた **診断・サービス用メニュー**の提供
  - CODESYS Example として、**制御ロジック + シミュレーション + HMI + トレース**を一通り体験させる教材的プロジェクトと考えられる [推測]

---

## 2. プロジェクト構造 (Project Structure)

### 2.1 Program Organization Units (POU構成)

**メインプログラム (Programs)**

- **PLC_PRG** (Type: Program, Language: ST ヘッダ + グラフィカル実装[FBD/CFC系 推測])  
  → 冷蔵庫の温度制御メインロジック。`TempActual` と `TempSet` の偏差にヒステリシスを持たせてコンプレッサ出力 `Compressor` の ON/OFF を決定し、その結果を信号処理部に受け渡す。

- **Signals** (Type: Program, Language: ST ヘッダ + グラフィカル実装[推測])  
  → コンプレッサ状態やドア開状態に応じた **アラーム信号・ランプ点滅などの信号処理**を行う。`TON` タイマや `BLINK` FB を利用して、アラーム用出力 `Signal`, 表示用 `Lamp` 等を生成する役割。

- **Simulation** (Type: Program, Language: ST ヘッダ + グラフィカル実装[推測])  
  → 冷蔵庫内部温度の挙動をモデル化する **プロセスシミュレーション**。コンプレッサ ON 時の温度低下遅延 `P_Cooling`、扉開放時・閉扉時の環境影響 `P_Environment` / `P_EnvironmentDoorOpen` などを `TON` タイマを用いて表現し、`TempActual` を擬似生成する。

※3 つの Program の宣言部のみ ST としてエクスポートされており、本体ロジックは FBD/CFC 等のグラフィカル言語で実装されていると考えられます [推測]。

**Function Block / Function**

- XML 内に ST コードとして明示された独自 FB/Function は存在せず、標準 FB（`TON`, `BLINK`, `SR` 等）を組み合わせた構成が中心。
- そのため、**ユーザー定義 FB / Function は少なく、サンプルとしてシンプルな Program ベース**で構成されている。

---

### 2.2 タスク構成 (Task Configuration)

XML 内の `TaskConfiguration` 相当のエントリから読み取れるタスクは以下の 2 つです。

| タスク名       | 周期 (Cycle Time) | 優先度 (Priority) | 主要プログラム / 用途             |
|----------------|-------------------|-------------------|------------------------------------|
| MainTask       | 20 ms (`t#20ms`)  | 1                 | **PLC_PRG** を実行するメイン制御タスクと推定 [推測] |
| VISU_TASK      | 100 ms            | 31                | CODESYS Visualization の画面更新処理（`Visualization`, `Live_Visu` 等） |

- **MainTask**  
  - 高優先度 (1) で 20ms 周期と比較的高速。  
  - 温度制御・シミュレーション・信号処理など、実質的な制御ロジックはこのタスク内で呼び出される構成が想定される。

- **VISU_TASK**  
  - 100ms 周期 / 優先度 31 と低めであり、HMI 画面更新・トレース・ユーザー操作反映など非リアルタイム処理を担当。

※タスクと具体的 Program のバインド情報は XML から直接は読み取れないため、CODESYS のデフォルト動作（`MainTask` → `PLC_PRG`）に基づき [推測] としています。

---

### 2.3 グローバル変数リスト (Global Variable Lists)

XML 内の `VAR_GLOBAL` 宣言から判明する GVL は以下の通りです。

- **Glob_Var** → 冷蔵庫プロセスの入出力としきい値パラメータ
  - Inputs 相当:
    - `TempActual: REAL`：実際の庫内温度（シミュレーションで生成）
    - `TempSet: REAL`：設定温度
    - `DoorOpen: BOOL`：扉開状態
    - `AlarmThreshold: TIME`：アラームの遅延時間しきい値
    - `DoorOpenThreshold: TIME`：ドア開放に対するしきい時間
  - Outputs 相当:
    - `Compressor: BOOL`：コンプレッサ ON/OFF 出力
    - `Signal: BOOL`：アラーム信号
    - `Lamp: BOOL`：表示ランプ

**その他の関連リソース**

- **GlobalTextList**  
  → HMI 上で使用されるテキスト（例: “Refrigerator Diagnosis & Service Menu”）を一元管理するテキストリスト。  
  GVL ではないため、別リソースとして扱うが、HMI 仕様上は重要。

---

## 3. 機能概要 (Functional Overview)

### 3.1 主要制御機能 (Core Control Functions)

1. **温度制御（コンプレッサ ON/OFF 制御）**
   - 担当POU: `PLC_PRG`
   - 機能概要:
     - `TempActual` と `TempSet` の偏差に基づき、**ヒステリシスを持った ON/OFF 制御**で `Compressor` を駆動。
     - 内部で `SR` ラッチを利用し、条件を満たした際にコンプレッサ状態を安定的に保持する。
     - コンプレッサ状態は後段の信号処理 Program (`Signals`) に渡される。

2. **信号処理・アラーム管理**
   - 担当POU: `Signals`
   - 機能概要:
     - `Compressor`, `DoorOpen`, 各種 Threshold を入力として、アラーム用信号 `Signal` やランプ表示 `Lamp` を生成。
     - 標準 FB `TON` や `BLINK` を用いて、**ドア開放時間がしきい値を超えた場合のアラーム発生**や、ランプ点滅などのユーザ通知機能を実装。

3. **温度シミュレーション（プロセスモデル）**
   - 担当POU: `Simulation`
   - 機能概要:
     - コンプレッサ ON 時の温度低下や、扉開/閉の状態に応じた温度上昇を `TON` タイマを用いてモデル化。
     - `P_Cooling`, `P_Environment`, `P_EnvironmentDoorOpen` などの遅延パラメータに基づき、**時間的な温度変化を模擬**し、`TempActual` に反映。
     - 実機のセンサがなくても制御ロジックを検証できるようにする **シミュレータ機能**。

4. **HMI 表示・操作インターフェース**
   - 担当 POU/オブジェクト: `Visualization`, `Live_Visu`, `WebVisualization`, `Visualization Manager`
   - 機能概要:
     - 冷蔵庫の状態（温度・コンプレッサ状態・ドア開状態・アラーム状態）を HMI 上に表示。
     - “Refrigerator Diagnosis & Service Menu” 画面を通じて診断・サービス用情報を提供。
     - 必要に応じて設定値（`TempSet`, しきい時間 など）を操作可能にする UI を提供 [推測]。

5. **トレース・診断可視化**
   - 担当コンポーネント: `CmpTraceMgr`, `VisuElemTrace` など
   - 機能概要:
     - `MainTask` と紐づくトレース設定（TaskName を持つ Packet）があり、**周期ごとの値をバッファリングして可視化**可能。
     - 温度・コンプレッサ状態・ドア開状態等を時系列で表示し、制御動作の振る舞いを確認できる診断用機能。

6. **デモ / 教育用フレームワーク**
   - 担当POU: 上記全体
   - 機能概要:
     - 実機 I/O がなくても、**制御ロジック → シミュレーション → HMI → トレース**という一連の流れを CODESYS 上で試せる構成。
     - FA エンジニア向けの学習用サンプルとして、温度制御・シーケンス・タイマ・HMI・タスク構成の基本を確認できる。

---

### 3.2 補助機能 (Auxiliary Functions)

- **アラーム管理**
  - `Signals` プログラム内で `DoorOpen` などを監視し、しきい値時間を超過した場合に `Signal`, `Lamp` を生成。
  - HMI および診断メニューと連携してユーザへ通知。

- **データロギング / トレース**
  - `CmpTraceMgr` + `VisuElemTrace` により、値をタスクに紐づけたパケットとしてトレース可能。
  - HMI 上のトレンド表示により、動作評価・チューニングに利用できる。

- **通信機能**
  - 専用のフィールドバス / OPC UA / Modbus ライブラリは明示的には検出されず、**本プロジェクト内での外部通信機能は最小限または非使用**と推定。

- **HMI連携**
  - `GlobalTextList` と各 Visualization オブジェクトにより、テキスト・スタイルを統合管理。
  - “Diagnosis & Service Menu” など、運転状態やアラーム情報のモニタリング画面を提供。

- **診断機能**
  - トレースによる波形確認と、HMI 上の診断メニューを通じて、**擬似故障・閾値調整時の挙動確認**などに用いることが可能。

---

## 4. 主要処理フロー (Main Processing Flow)

### 4.1 初期化シーケンス (Initialization Sequence)

- **起動トリガ**
  - PLC RUN への遷移（CODESYS ランタイム起動時）  
  - HMI を含めた全コンポーネントの初期化

- **主な初期化手順 [推測]**
  1. `Glob_Var` の初期値設定  
     - `TempActual`, `TempSet` 初期温度値  
     - `AlarmThreshold`, `DoorOpenThreshold` のデフォルトしきい値
  2. シミュレーション状態のリセット  
     - タイマ `T1`, `T2` のリセット 
     - 内部フラグ `xReduceTemp`, `xRaiseTemp` 初期化
  3. コンプレッサ状態・信号状態の初期化  
     - `Compressor`, `Signal`, `Lamp` を安全側（OFF）に設定
  4. HMI / Visu コンポーネントの初期化  
     - `Visualization`, `Live_Visu`, `TargetVisualization`, `WebVisualization` と `VISU_TASK` の起動
  5. ステートマシン初期状態への遷移  
     - 実装詳細は XML から直接は読めないが、`IDLE`/`READY` 状態相当から開始する簡易ステートマシンを想定 [推測]

- **前提条件**
  - CODESYS ランタイム・Visu ランタイムが正常起動していること
  - 外部 I/O が無い構成のため、ハードウェアの初期化依存度は低い

---

### 4.2 サイクリック処理 (Cyclic Processing)

**MainTask (20ms 周期)** 内で以下の処理が繰り返し実行されると考えられます：

1. **入力の読込**
   - `DoorOpen` 等の離散状態
   - シミュレーションにより計算された `TempActual`
   - HMI またはユーザ設定による `TempSet`, 各種 Threshold

2. **温度制御ロジック**
   - `TempActual` と `TempSet` の比較
   - ヒステリシス処理 + `SR` ラッチにより、`Compressor` の ON/OFF を決定

3. **シミュレーション更新**
   - `Simulation` プログラム内で、`Compressor` の状態やドア開状態に基づきタイマを駆動
   - 次サイクル用の `TempActual` を再計算

4. **信号処理**
   - `Signals` プログラムによるアラーム評価・ランプ制御
   - `TON` タイマでドア開時間を監視し、しきい値超過時に `Signal`, `Lamp` 更新

5. **出力の更新**
   - 物理 DO にマッピングされている場合は `Compressor`, `Signal`, `Lamp` を出力更新  
     （本プロジェクトではシミュレーション・HMI 用論理信号である可能性が高い）

6. **トレース・診断**
   - 指定された変数をトレースパケットに格納し、`VISU_TASK` 側で可視化

**状態遷移 (ステートマシン) [推測]**

- 明示的な SFC は XML からは確認できないものの、概念的には以下のような状態を想定：
  - `IDLE`：システム待機
  - `RUN`：通常制御動作中
  - `ALARM`：アラーム発生（ドア開放時間超過など）
  - `SERVICE`：診断・サービスメニュー操作中

---

### 4.3 イベント駆動処理 (Event-Driven Processing)

- **タスクレベル**
  - `VISU_TASK` により HMI 更新が 100ms 周期で駆動される。
  - 非同期イベント（ボタン操作等）は Visualization ランタイム側でコールバック的に処理される。

- **トリガーベースの処理**
  - `DoorOpen` 変化や設定値変更などを契機に、内部トリガフラグをセットしてタイマやアラーム処理を開始する構成が想定される。

- **割り込み処理**
  - 専用の高速割り込みタスクやハードウェア割り込みは XML からは確認されず、**基本的には周期タスク駆動のみ**と考えられる。

---

## 5. 主要インターフェース (Key Interfaces)

### 5.1 I/O概要 (I/O Summary)

本プロジェクトでは、`Glob_Var` 内の変数が **論理的な入出力**として扱われます。

- **デジタル入力 (DI) 相当**
  - 概数: 1 点
  - 主用途:
    - `DoorOpen: BOOL`  
      → 扉の開閉状態判定

- **デジタル出力 (DO) 相当**
  - 概数: 3 点
  - 主用途:
    - `Compressor: BOOL` → コンプレッサ駆動信号
    - `Signal: BOOL` → アラーム信号
    - `Lamp: BOOL` → ランプ表示

- **アナログ入力 (AI) 相当**
  - 概数: 2 点
  - 主用途:
    - `TempActual: REAL` → 実温度（シミュレーション値）
    - `TempSet: REAL` → 設定温度

- **アナログ出力 (AO)**
  - 明示的な AO はなし。  
  - 温度制御は ON/OFF コンプレッサ駆動が中心であり、連続値出力は利用していない。

※実際に物理 I/O にマッピングされているかは XML からは不明であり、**デモ・教育用の論理 I/O**として扱われている可能性が高いです。

---

### 5.2 通信インターフェース (Communication Interfaces)

- オプションの通信ライブラリ（OPC UA, Modbus, EtherCAT 等）は XML からは確認できず、  
  このプロジェクトでは **外部機器との通信は想定していない**と考えられます。
- 上位 SCADA / MES との連携も定義されていないため、**スタンドアロン + ローカル HMI**を前提とした構成。

---

### 5.3 HMI/SCADAインターフェース

- **HMI の有無**: 有
  - `Visualization`, `Live_Visu`, `WebVisualization`, `Visualization Manager` 等のオブジェクトが存在
  - “Refrigerator Diagnosis & Service Menu” というテキストが GlobalTextList に定義されている

- **主要画面 / 機能 [推測]**
  - メイン監視画面:
    - `TempActual`, `TempSet`, `DoorOpen`, `Compressor`, `Signal`, `Lamp` などの状態表示
  - 診断・サービスメニュー:
    - アラーム状態・動作履歴・トレース波形の閲覧
  - 設定画面:
    - `TempSet` やしきい値 (`AlarmThreshold`, `DoorOpenThreshold`) の調整
  - トレンド/履歴画面:
    - 温度・コンプレッサ状態の時系列表示（`VisuElemTrace` 等）

---

## 6. ライブラリと依存関係 (Libraries and Dependencies)

代表的なライブラリ・コンポーネントと用途は以下の通りです。（※ System / CAA / Visualization のみ抜粋）

- **Standard / Standard64 (3.5.x)**  
  - IEC 61131-3 の基本データ型および標準 FB (`TON`, `SR`, `BLINK` 等) を提供。
  - 本プロジェクトの Program が利用する基本機能の大部分をカバー。

- **IoStandard (3.5.x)**  
  - 標準 I/O アクセスのためのライブラリ。  
  - 本プロジェクトでは論理 I/O が中心だが、将来的な物理 I/O マッピングにも利用可能。

- **CmpIecTask / SysTask (3.5.x)**  
  - IEC タスクスケジューリングを提供。`MainTask`, `VISU_TASK` の実行周期・優先度管理を担当。

- **CmpVisuHandler, VisuElems*, VisuElemTrace, VisuElemXYChart (4.7.x)**  
  - CODESYS Visualization ランタイムおよび各種可視化要素（ランプ、メーター、トレース、XY チャートなど）を提供。
  - 冷蔵庫状態の可視化およびトレース表示を実現。

- **CmpTraceMgr (3.5.x)**  
  - ランタイムトレース機能。  
  - `MainTask` に紐づくトレースパケットが定義されており、制御信号の時系列取得が可能。

- **CAA 系ライブラリ (CAA Behaviour Model, CAA Types Extern, CAA Storage 等)**  
  - CAA (Controller Application Architecture) に基づく汎用機能。  
  - 本プロジェクトでは主に内部的なフレームワークとして利用されている。

---

## 7. 特記事項 (Special Considerations)

- **安全機能 (Safety-related Functions)**
  - 専用の Safety ライブラリ（SIL 対応等）は使用されておらず、  
    本プロジェクトは **学習・デモ用の非安全系サンプル**として位置付けられる。
  - `DoorOpen` / `DoorOpenThreshold` によるアラーム検出はあるが、あくまで論理的なアラームであり、規格準拠の Safety 機能ではない。

- **モーション制御 (Motion Control)**
  - モーションライブラリは使用されておらず、本プロジェクトには軸制御は含まれない。

- **複雑なアルゴリズム**
  - 主に ON/OFF 制御 + ヒステリシス + タイマを組み合わせた比較的シンプルな制御ロジック。
  - 高度な最適化アルゴリズムやモデル予測制御等は含まれていない。

- **カスタムプロトコル**
  - 独自通信プロトコルや外部シリアル通信等は定義されていない。

- **パフォーマンス最適化**
  - `MainTask`=20ms, `VISU_TASK`=100ms という設定から、  
    小規模なシミュレーション・教材用途として十分なレスポンスを確保する設計。
  - 高負荷分散などの高度な最適化は不要な規模。

- **特殊ハードウェア要件**
  - 特定ベンダの I/O モジュールやドライブ装置への依存は見られず、  
    CODESYS ソフト PLC 上で完結するサンプルとして利用しやすい構成。

---

以上が、`RefrigeratorControl.export`（XML）解析に基づくハイレベルなプロジェクト仕様のまとめです。  
より詳細なレベル（各 POU のロジック分解、HMI 画面構成の詳細、トレースパケット内容など）が必要であれば、  
その粒度を指定していただければ、今回の解析結果をベースに **次の層のドキュメント**も作成できます。
```
