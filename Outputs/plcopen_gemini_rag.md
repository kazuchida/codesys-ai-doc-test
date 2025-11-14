# RefrigeratorControl プロジェクト仕様書

## 1. プロジェクト概要

-   **プロジェクト名**: RefrigeratorControl.project
-   **プラットフォーム**: CODESYS
-   **バージョン情報**: CODESYS V3.5 SP21 Patch 1
-   **作成日時**: 2025-11-12T17:51:44 (日本時間)
-   **最終更新日時**: 2025-11-12T17:46:05 (日本時間)
-   **プロジェクトの目的**: [推測] 冷蔵庫の温度制御ロジック、および関連するアラーム、ドア開閉、庫内灯の動作をシミュレートおよび制御するプロジェクト。HMI（視覚化）機能も含まれています。

---

## 2. プロジェクト構造

### 2.1 Program Organization Units (POU構成)

プロジェクトは、制御ロジック、信号処理、およびシミュレーションの3つの主要なプログラムで構成されています。

-   **PLC\_PRG** (Type: Program, Language: CFC / ST)
    → メインの制御プログラム。CFC (Continuous Function Chart) を使用し、温度とヒステリシスに基づきコンプレッサーを制御します。また、`Signals` プログラムを呼び出します。
-   **Signals** (Type: Program, Language: LD)
    → ラダーダイアグラム (LD) で記述された信号処理プログラム。コンプレッサーの稼働時間やドアの開放状態を監視し、アラーム信号（`Signal`）や庫内灯（`Lamp`）のロジックを処理します。
-   **Simulation** (Type: Program, Language: ST)
    → 構造化テキスト (ST) で記述されたシミュレーションプログラム。コンプレッサーとドアの状態に基づき、庫内の実績温度 (`TempActual`) を仮想的に増減させます。

### 2.2 タスク構成 (Task Configuration)

プロジェクトは、高速なメイン制御タスクと、低速なHMI更新タスクで構成されています。

| タスク名 | 周期 (Interval) | 優先度 (Priority) | 主要プログラム |
| :--- | :--- | :--- | :--- |
| **MainTask** | 20 ms | 1 (最高) | `PLC_PRG`, `Simulation` |
| **VISU\_TASK**| 100 ms | 31 (低) | `VisuElems.Visu_Prg` (HMI処理) |

### 2.3 グローバル変数リスト (Global Variable Lists)

-   **Glob\_Var (GVL)**
    → プロジェクト全体の主要変数を管理します。実績温度、設定温度、ドアの状態、およびコンプレッサーやランプなどのI/O信号が含まれます。

---

## 3. 機能概要

### 3.1 主要制御機能 (Core Control Functions)

1.  **コンプレッサー制御 (Compressor Control)**
    * **担当POU**: `PLC_PRG`
    * **機能**: 実績温度 (`TempActual`) が「設定温度 (`TempSet`) ＋ ヒステリシス」を上回った場合にコンプレッサーをONにし、「設定温度 － ヒステリシス」を下回った場合にOFFにします（SRラッチ使用）。
2.  **温度シミュレーション (Temperature Simulation)**
    * **担当POU**: `Simulation`
    * **機能**: `Compressor` がONの場合、一定時間ごと（500ms）に温度を0.1度低下させます。OFFの場合、ドアの状態（開/閉）に応じた時間（1sまたは2s）ごとに温度を0.1度上昇させます。
3.  **ドア開放アラーム (Door Open Alarm)**
    * **担当POU**: `Signals`
    * **機能**: ドア (`DoorOpen`) がしきい値 (`DoorOpenThreshold`, 10秒) を超えて開いたままである場合、アラーム信号 (`Signal`) を点滅（Blink）させます。
4.  **コンプレッサー長時間稼働アラーム (Compressor Alarm)**
    * **担当POU**: `Signals`
    * **機能**: コンプレッサー (`Compressor`) がしきい値 (`AlarmThreshold`, 10秒) を超えて連続稼働した場合、アラーム信号 (`Signal`) を点灯させます。
5.  **庫内灯制御 (Lamp Control)**
    * **担当POU**: `Signals`
    * **機能**: ドア (`DoorOpen`) が開いている間、庫内灯 (`Lamp`) を点灯させます。

### 3.2 補助機能 (Auxiliary Functions)

-   **HMI / 視覚化 (HMI / Visualization)**:
    * `VISU_TASK` と多数の `Visu...` ライブラリがロードされており、CODESYS統合ビジュアライゼーションが設定されています。

---

## 4. 主要処理フロー

### 4.1 初期化シーケンス (Initialization Sequence)

-   プロジェクト起動時、`Glob_Var` に定義された初期値が適用されます。
    * `TempActual` (実績温度): 8.0
    * `TempSet` (設定温度): 8.0
    * `AlarmThreshold` (アラームしきい値): 10秒
    * `DoorOpenThreshold` (ドア開放しきい値): 10秒

### 4.2 サイクリック処理 (Cyclic Processing)

1.  **MainTask (20ms周期)**:
    * `PLC_PRG` (CFC) が実行されます。
        * 入力（`TempActual`, `TempSet`, `Hysteresis`）を読み込みます。
        * 温度比較（GT, LT）とSRラッチにより、`Compressor` の状態を決定します。
    * `PLC_PRG` 内から `Signals` (LD) が呼び出されます。
        * タイマー (`TON_0`, `TON_1`) と点滅 (`BLINK_0`) ロジックが実行され、`Signal` と `Lamp` の出力が更新されます。
    * `Simulation` (ST) が実行されます。
        * `Compressor` と `DoorOpen` の状態に基づき、次のサイクルの `TempActual` 値を計算します。
2.  **VISU\_TASK (100ms周期)**:
    * `VisuElems.Visu_Prg` が実行され、HMI画面の表示変数が更新されます。

### 4.3 イベント駆動処理 (Event-Driven Processing)

-   このプロジェクトでは、特定のイベント駆動処理や割り込み処理は定義されていません。すべてサイクリックタスク内で処理されます。

---

## 5. 主要インターフェース

### 5.1 I/O概要 (I/O Summary)

I/Oは `Glob_Var` GVLを介してシミュレートされています。

-   **入力 (Inputs)**:
    * `TempActual` (REAL): 庫内実績温度
    * `TempSet` (REAL): ユーザー設定温度
    * `DoorOpen` (BOOL): ドア開閉センサー
-   **出力 (Outputs)**:
    * `Compressor` (BOOL): 冷却コンプレッサー
    * `Signal` (BOOL): アラーム信号灯
    * `Lamp` (BOOL): 庫内灯

### 5.2 通信インターフェース (Communication Interfaces)

-   [要確認] XML定義上、特定のフィールドバス（EtherNet/IP, Modbus TCPなど）の設定は含まれていません。

### 5.3 HMI/SCADAインターフェース (HMI/SCADA Interface)

-   CODESYS統合ビジュアライゼーション (`VisuElems`ライブラリ群) が使用されています。`VISU_TASK` により、`Glob_Var` の変数がHMIに表示・操作されると推測されます。

---

## 6. ライブラリと依存関係

-   **Standard (System)**: `SR`, `TON`, `BLINK` などの標準ファンクションブロックを使用。
-   **Util (System)**: ユーティリティライブラリ。
-   **Visu... (System)**: HMI表示に関連する多数のライブラリ（`VisuElems`, `VisuDialogs`, `VisuInputs` など）。
-   **IoStandard (System)**: 標準I/Oドライバ。
-   **CAA Device Diagnosis (System)**: デバイス診断ライブラリ。

---

## 7. 特記事項

-   **シミュレーションプロジェクト**: このプロジェクトは、`Simulation` POUによって物理的な温度変化をシミュレートする自己完結型の構成になっています。実際のI/Oハードウェアなしでロジックを検証するために使用される可能性が高いです。
-   **安全機能**: IEC 61508やISO 13849に準拠するような専用の安全ロジック（セーフティPLC機能）は含まれていません。