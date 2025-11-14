# RefrigeratorControl プロジェクト仕様書

## 1. プロジェクト概要

-   [cite_start]**プロジェクト名**: RefrigeratorControl (ファイル名から推測) [cite: 88545]
-   [cite_start]**PLCプラットフォーム**: CODESYS V3.5 SP21 [cite: 88557]
-   [cite_start]**バージョン情報**: 3.5.21.10 (ターゲットデバイスに基づく) [cite: 88558]
-   [cite_start]**ターゲットハードウェア**: CODESYS Control Win V3 (WindowsベースのSoft-PLC) [cite: 88558]
-   [cite_start]**作成・更新日時**: [要確認] (最新のタイムスタンプ: 638985654682931253) [cite: 12450]
-   [cite_start]**プロジェクトの目的**: 冷蔵庫の温度制御ロジックのシミュレーションと視覚化。実温度と設定温度を比較し、コンプレッサーのON/OFFを制御します。また、ドア開放やコンプレッサー長時間のONに対するアラーム信号（ビープ音、ランプ）を管理します [cite: 11203-11210, 15935-15947, 16005-17360, 18173-18193]。

---

## 2. プロジェクト構造

### 2.1 Program Organization Units (POU構成)

[cite_start]**メインアプリケーション (`Application`) [cite: 88565] 配下の主要POU:**

-   [cite_start]`PLC_PRG` (Type: Program, Language: CFC) [cite: 12433, 12444, 12448]
    [cite_start]→ メインの温度制御ロジック。実績温度と設定温度をヒステリシスを用いて比較し、コンプレッサーを制御します [cite: 12457-13610, 15935-15947]。
-   [cite_start]`Signals` (Type: Program, Language: LD) [cite: 15986, 15989, 15993, 16004]
    [cite_start]→ アラームおよび信号処理。ドア開放やコンプレッサーONが一定時間を超えた場合にタイマー（`TON`） [cite: 16084, 17098] [cite_start]と `BLINK` [cite: 17354] [cite_start]を使用してビープ音（`Signal`） [cite: 16027] [cite_start]やランプ（`Lamp`） [cite: 17290] を作動させます。
-   [cite_start]`Simulation` (Type: Program, Language: ST) [cite: 18161, 18165, 18167]
    [cite_start]→ 温度変化のシミュレーション。コンプレッサーの状態 [cite: 18175] [cite_start]やドアの開閉 [cite: 18182] [cite_start]に応じて、タイマー（`TON`） [cite: 18210, 18213] [cite_start]をベースに `TempActual` [cite: 11203] [cite_start]の値を増減させます [cite: 18180, 18190]。

### 2.2 タスク構成 (タスク構成)

-   [cite_start]**タスク名**: `MainTask` [cite: 87990]
-   [cite_start]**実行周期**: 20ms [cite: 88065-88066]
-   [cite_start]**優先度**: 1 [cite: 88037]
-   **割り当てられた主要プログラム**:
    1.  [cite_start]`PLC_PRG` [cite: 88094]
    2.  [cite_start]`Signals` [cite: 88095]
    3.  [cite_start]`Simulation` [cite: 88096]

### 2.3 Global Variable Lists (グローバル変数リスト)

-   [cite_start]`Glob_Var` [cite: 11185] [cite_start]→ プロジェクト全体の主要変数（温度、設定値、I/O信号）を管理します [cite: 11203-11210]。

---

## 3. 機能概要

### 3.1 主要制御機能 (Core Control Functions)

1.  **温度制御 (Temperature Control)**
    -   [cite_start]**担当POU**: `PLC_PRG` [cite: 12433]
    -   [cite_start]**説明**: 実績温度 (`TempActual`) [cite: 12494] [cite_start]が「設定温度 (`TempSet`) [cite: 13442] + [cite_start]ヒステリシス (`Hysteresis`) [cite: 13687][cite_start]」を上回る（GT） [cite: 12613] [cite_start]とコンプレッサーをON（SRのSET） [cite: 13539] [cite_start]します。実績温度が設定温度を下回る（LT） [cite: 13745] [cite_start]とコンプレッサーをOFF（SRのRESET） [cite: 13550] します。
2.  **アラーム信号 (Alarm Signaling)**
    -   [cite_start]**担当POU**: `Signals` [cite: 15986]
    -   [cite_start]**説明**: 2種類のタイマー（`TON`） [cite: 16084, 17098] [cite_start]を監視します。①コンプレッサーが `AlarmThreshold` [cite: 16124] [cite_start]を超えてONし続ける、または ②ドアが `DoorOpenThreshold` [cite: 17042] [cite_start]を超えて開き続けると、`Glob_Var.Signal` [cite: 16027]（ビープ音）を作動させます。
3.  **状態表示 (Status Indication)**
    -   [cite_start]**担当POU**: `Signals` [cite: 15986]
    -   [cite_start]**説明**: `Glob_Var.DoorOpen` [cite: 17298] [cite_start]がTRUEの場合、`Glob_Var.Lamp` [cite: 17290]（ドア開放ランプ）を点灯させます。

### 3.2 補助機能 (Auxiliary Functions)

-   [cite_start]**HMI連携**: `Visualization Manager` [cite: 18274] [cite_start]が設定されており、`Visualization` [cite: 84979][cite_start], `Diagnosis` [cite: 18366][cite_start], `Live_Visu` [cite: 18451] の3つの画面が定義されています。
-   [cite_start]**診断機能**: `Diagnosis` [cite: 18366] [cite_start]画面にトレース機能が設定されており [cite: 18389][cite_start]、`Glob_Var.Compressor` [cite: 22765][cite_start], `Glob_Var.TempSet` [cite: 22847][cite_start], `Glob_Var.TempActual` [cite: 22928] の状態を時系列で監視可能です。

---

## 4. 主要処理フロー

### 4.1 初期化シーケンス (Initialization Sequence)

-   [cite_start]`Glob_Var` [cite: 11185] [cite_start]の変数が初期値（例: `TempActual:=8.0` [cite: 11203][cite_start], `TempSet:=8.0` [cite: 11204][cite_start], `AlarmThreshold:=T#10S` [cite: 11206]）でロードされます。

### 4.2 サイクリック処理 (Cyclic Processing)

-   [cite_start]`MainTask` [cite: 87990] [cite_start]が20ms周期 [cite: 88065-88066] で実行されます。
-   [cite_start]**実行順序**: `PLC_PRG` [cite: 88094] [cite_start]→ `Signals` [cite: 88095] [cite_start]→ `Simulation` [cite: 88096]
-   **ロジックフロー**:
    1.  [cite_start]`PLC_PRG` [cite: 12433] [cite_start]が現在の `TempActual` [cite: 12494] [cite_start]を読み取り、 `Compressor` [cite: 13451] のON/OFFを決定します。
    2.  [cite_start]`Signals` [cite: 15986] [cite_start]が `Compressor` [cite: 16109] [cite_start]と `DoorOpen` [cite: 17002] [cite_start]の状態を読み取り、アラームタイマーを更新し、`Signal` [cite: 16027] [cite_start]と `Lamp` [cite: 17290] の出力を決定します。
    3.  [cite_start]`Simulation` [cite: 18161] [cite_start]が `Compressor` [cite: 18175] [cite_start]と `DoorOpen` [cite: 18182] [cite_start]の状態に基づき、次のサイクルの `TempActual` [cite: 18180, 18190] を計算します。

### 4.3 イベント駆動処理 (Event-Driven Processing)

-   [cite_start]`Task Configuration` [cite: 18206] [cite_start]にはイベント駆動タスクは定義されておらず、処理はすべてサイクリック（`MainTask` [cite: 87990]）です。

---

## 5. 主要インターフェース

### 5.1 I/O概要 (I/O Summary)

-   [cite_start]物理I/Oのマッピングはありません。プロジェクトは `Glob_Var` [cite: 11185] を介したシミュレーションとして動作します。
-   **論理入力 (HMI/シミュレーション)**:
    -   [cite_start]`Glob_Var.TempSet` (REAL): 目標温度 [cite: 11204]
    -   [cite_start]`Glob_Var.DoorOpen` (BOOL): ドア開閉状態 [cite: 11205]
    -   [cite_start]`Glob_Var.AlarmThreshold` (TIME): コンプレッサーONアラーム時間 [cite: 11206]
    -   [cite_start]`Glob_Var.DoorOpenThreshold` (TIME): ドア開放アラーム時間 [cite: 11206]
-   **論理出力 (HMI/シミュレーション)**:
    -   [cite_start]`Glob_Var.TempActual` (REAL): シミュレートされた現在温度 [cite: 11203]
    -   [cite_start]`Glob_Var.Compressor` (BOOL): コンプレッサー状態 [cite: 11208]
    -   [cite_start]`Glob_Var.Signal` (BOOL): ビープ音信号 [cite: 11209]
    -   [cite_start]`Glob_Var.Lamp` (BOOL): ドア開放ランプ [cite: 11210]

### 5.2 通信インターフェース (Communication Interfaces)

-   [cite_start]プロジェクト内には、EtherNet/IP、Modbus、OPC UAなどのフィールドバスや通信プロトコルの設定は検出されません [cite: 88558]。

### 5.3 HMI/SCADAインターフェース (HMI/SCADA Interface)

-   [cite_start]CODESYSの標準ビジュアライゼーション（TargetVisu または WebVisu）が使用されています [cite: 18274]。
-   **主要画面**:
    -   [cite_start]`Visualization` [cite: 84979][cite_start]: メインの操作・監視画面。温度表示（実績 [cite: 82869][cite_start]・設定 [cite: 81634][cite_start]）、コンプレッサー [cite: 83990][cite_start]、信号 [cite: 85258][cite_start]、ドア [cite: 86458] の状態ランプを表示します。
    -   [cite_start]`Diagnosis` [cite: 18366][cite_start]: 診断用画面。主要変数（温度、コンプレッサー）のトレンドグラフ（トレース） [cite: 18389, 22765, 22847, 22928] が含まれます。
    -   [cite_start]`Live_Visu` [cite: 18451][cite_start]: ライブデータ表示用の画面 [cite: 18451-32219]。

---

## 6. ライブラリと依存関係

[cite_start]Application [cite: 88565] [cite_start]の `Library Manager` [cite: 11237] には、以下の主要なライブラリがロードされています：

-   [cite_start]`Standard` (System) [cite: 11319][cite_start]: `SR` [cite: 15956][cite_start], `TON` [cite: 16084, 17098][cite_start], `BLINK` [cite: 17354] などの標準ファンクションブロックを提供します。
-   [cite_start]`Util` (System)[cite: 11360]: 汎用ユーティリティ。
-   [cite_start]`VisuUserMgmt` (System)[cite: 11340]: ビジュアライゼーションのユーザー管理用。
-   [cite_start]`VisuDialogs` (System)[cite: 11367]: Numpadなどの標準ダイアログ。
-   [cite_start]`VisuElems`, `VisuElemMeter`, `VisuElemsSpecialControls` 他 (System)[cite: 11382, 11394, 11406]: ビジュアライゼーション要素（ランプ、メーター、ボタンなど）。
-   [cite_start]`CAA Device Diagnosis` (CAA Technical Workgroup) [cite: 12317-12320]: 診断機能（トレースなど）を提供します。

---

## 7. 特記事項

-   [cite_start]**シミュレーションプロジェクト**: このプロジェクトは、`Simulation` POU [cite: 18161] [cite_start]が `TempActual` [cite: 18180, 18190] を能動的に変更する自己完結型のシミュレーションです。実際の冷蔵庫ハードウェア（センサーやアクチュエーター）へのI/Oマッピングは含まれていません。
-   [cite_start]**ロジック言語**: 制御ロジック（`PLC_PRG` [cite: 12433][cite_start]）、信号処理（`Signals` [cite: 15986][cite_start]）、シミュレーション（`Simulation` [cite: 18161][cite_start]）で、それぞれCFC [cite: 12448][cite_start]、LD [cite: 15993, 16004][cite_start]、ST [cite: 18167] という異なるIEC 61131-3言語が使用されています。