# RefrigeratorControl プロジェクト仕様書

## 1. プロジェクト概要

-   **プロジェクト名**: RefrigeratorControl (ファイル名から推測)
-   [cite_start]**使用プラットフォーム**: CODESYS [cite: 88557]
-   [cite_start]**バージョン情報**: V3.5 SP21 [cite: 88557] [cite_start](デバイスバージョン: 3.5.21.10 [cite: 88558])
-   [cite_start]**ターゲットハードウェア**: CODESYS Control Win V3 [cite: 88558] (WindowsベースのSoft-PLC)
-   [cite_start]**作成・更新日時**: XML内にタイムスタンプ形式で含まれる [cite: 88558, 88588] (例: `638985654682931253`)
-   [cite_start]**プロジェクトの目的**: 冷蔵庫の温度制御とアラームロジックのシミュレーション [cite: 88622, 88641][cite_start]。設定温度と現在温度を比較してコンプレッサーを制御し [cite: 88622][cite_start]、ドアが開いている状態やコンプレッサーの長時間稼働を監視してアラームを発生させる [cite: 88622, 88630]。

---

## 2. プロジェクト構造

### 2.1 Program Organization Units (POU構成)

-   [cite_start]**PLC\_PRG** (Type: Program, Language: CFC) [cite: 88588]
    [cite_start]→ 現在温度と設定温度をヒステリシス(1.0)を用いて比較し、コンプレッサーのON/OFFを制御する [cite: 88622, 15957]。
-   [cite_start]**Signals** (Type: Program, Language: LD) [cite: 88622]
    [cite_start]→ コンプレッサーの連続稼働（10秒以上）またはドア開放（10秒以上）でアラーム信号（ビープ音）を生成する [cite: 88624, 88626, 88630, 88632][cite_start]。また、ドア開放状態を庫内灯（Lamp）にマッピングする [cite: 88639]。
-   [cite_start]**Simulation** (Type: Program, Language: ST) [cite: 88640, 88641]
    [cite_start]→ 冷蔵庫の熱モデルをシミュレートする。コンプレッサーON時は温度が低下し（500ms毎に0.1度）[cite: 88641][cite_start]、OFF時は温度が上昇する（ドア閉時2秒毎、ドア開時1秒毎に0.1度）[cite: 88641]。

### 2.2 タスク構成

| タスク名 | 周期 | 優先度 | 主要プログラム |
| --- | --- | --- | --- |
| [cite_start]MainTask [cite: 87990] | [cite_start]20ms [cite: 88065, 88067] | [cite_start]1 [cite: 88037] | [cite_start]PLC\_PRG, Signals, Simulation [cite: 88079, 88081, 88083] |

### 2.3 グローバル変数リスト (GVL)

-   [cite_start]**Glob\_Var** [cite: 11185] [cite_start]→ プロジェクト全体のI/O変数と制御変数を定義（温度、コンプレッサー状態、アラームなど）[cite: 11203-11210]。
-   [cite_start]**GlobalTextList** [cite: 4027] [cite_start]→ HMI/視覚化で使用されるテキスト文字列を管理 [cite: 4047-4240]。

---

## 3. 機能概要

### 3.1 主要制御機能 (Core Control Functions)

1.  **温度制御（ヒステリシス）**
    -   [cite_start]**担当POU**: `PLC_PRG` [cite: 88588]
    -   [cite_start]**機能説明**: `TempActual`（現在温度）が `TempSet`（設定温度）+ `Hysteresis`（1.0）[cite: 15957] [cite_start]を超えるとコンプレッサーをON（SET）[cite: 88594, 88598] [cite_start]し、`TempSet` - `Hysteresis` を下回るとコンプレッサーをOFF（RESET）[cite: 88604, 88598] する。
2.  **温度シミュレーション**
    -   [cite_start]**担当POU**: `Simulation` [cite: 88640]
    -   [cite_start]**機能説明**: `Glob_Var.Compressor` と `Glob_Var.DoorOpen` の状態に基づき、`Glob_Var.TempActual` の値を周期的に増減させ、冷蔵庫の動作をシミュレートする [cite: 88641]。
3.  **ドア開放アラーム**
    -   [cite_start]**担当POU**: `Signals` [cite: 88622]
    -   [cite_start]**機能説明**: `Glob_Var.DoorOpen` が `DoorOpenThreshold`（10秒）[cite: 11206] [cite_start]を超えてTRUEの場合、`TON_1`タイマーがON [cite: 88630] [cite_start]になり、`BLINK_0`（1Hz）[cite: 88629, 18182] [cite_start]と連動して `Glob_Var.Signal`（ビープ音）を点滅させる [cite: 88628, 88629]。
4.  **コンプレッサー稼働アラーム**
    -   [cite_start]**担当POU**: `Signals` [cite: 88622]
    -   [cite_start]**機能説明**: `Glob_Var.Compressor` が `AlarmThreshold`（10秒）[cite: 11206] [cite_start]を超えてONの場合、`TON_0`タイマーがON [cite: 88624] [cite_start]になり、`Glob_Var.Signal`（ビープ音）をTRUEにする [cite: 88623]。
5.  **庫内灯制御**
    -   [cite_start]**担当POU**: `Signals` [cite: 88622]
    -   [cite_start]**機能説明**: `Glob_Var.DoorOpen` 変数を `Glob_Var.Lamp` 変数に直接マッピングする [cite: 88639]。

### 3.2 補助機能 (Auxiliary Functions)

-   [cite_start]**アラーム管理**: `Signals` POUにて、ドア開放とコンプレッサー長時間の2種のアラームを管理 [cite: 88622]。
-   [cite_start]**データロギング**: `Diagnosis` 画面 [cite: 88656] [cite_start]にて、`Compressor`, `TempSet`, `TempActual` のトレンド（トレース）機能が設定されている [cite: 88656-88664]。
-   [cite_start]**通信機能**: [推測] 標準のCODESYSランタイム通信（プログラミング/HMI用）[cite: 7650-7654] 以外、特筆すべき通信プロトコル（Modbus, EtherCAT等）の使用は見られない。
-   [cite_start]**HMI連携**: `Visualization Manager` [cite: 88642] [cite_start]が設定されており、2つの画面（`Visualization` [cite: 87989][cite_start], `Diagnosis` [cite: 88656]）が定義されている。
-   [cite_start]**診断機能**: `Diagnosis` 画面 [cite: 88656] [cite_start]にて、シミュレーションパラメータ（ヒステリシス、冷却/環境時定数、アラーム閾値）の表示・編集が可能 [cite: 88673-88736]。

---

## 4. 主要処理フロー

### 4.1 初期化シーケンス (Initialization Sequence)

-   [cite_start]グローバル変数 `Glob_Var` が初期値でロードされる（例: `TempActual := 8.0`, `TempSet := 8.0`, `AlarmThreshold := T#10S`）[cite: 11203-11206]。
-   [cite_start]各POUのローカル変数（定数）が初期化される（例: `PLC_PRG.Hysteresis := 1.0`, `Simulation.P_Cooling := T#500MS`）[cite: 15957, 88641]。

### 4.2 サイクリック処理 (Cyclic Processing)

-   [cite_start]`MainTask` が20ms周期で実行される [cite: 88014, 88065, 88067]。
-   [cite_start]タスクは `PLC_PRG`, `Signals`, `Simulation` の3つのPOUを呼び出す [cite: 88079-88083]。
-   **処理順序（推測）**:
    1.  [cite_start]`Simulation` が、前サイクルの `Compressor` と `DoorOpen` 状態に基づき、現在の `TempActual` を計算（更新）する [cite: 88641]。
    2.  [cite_start]`PLC_PRG` が、更新された `TempActual` と `TempSet` を読み取り、ヒステリシス制御ロジックを実行し、`Compressor` のON/OFF状態を決定する [cite: 88588-88622]。
    3.  [cite_start]`Signals` が、更新された `Compressor` 状態と現在の `DoorOpen` 状態を読み取り、タイマーとブリンクを処理し、`Signal`（ビープ）と `Lamp`（庫内灯）の出力を決定する [cite: 88622-88640]。

### 4.3 イベント駆動処理 (Event-Driven Processing)

-   [cite_start]イベントベースのタスクは定義されていない [cite: 88641, 88014]。
-   [cite_start]HMI（`Visualization` 画面 [cite: 87989]）からのユーザー入力がイベントとして処理される:
    -   [cite_start]ポテンショメーター（`Potentiometer360`）[cite: 89016] [cite_start]操作（OnMouseDown）[cite: 20720-20774] [cite_start]により `Glob_Var.TempSet` が変更される [cite: 89024]。
    -   [cite_start]ドア開閉スイッチ（`GenElemInst_31`）[cite: 86523] [cite_start]のトグル操作（OnMouseDown）[cite: 86461, 86464] [cite_start]により `Glob_Var.DoorOpen` の値が反転される [cite: 86478]。

---

## 5. 主要インターフェース

### 5.1 I/O概要 (I/O Summary)

[cite_start]プロジェクトは `CODESYS Control Win V3`（Soft-PLC）[cite: 88558] [cite_start]上のシミュレーションであるため、物理I/Oはマッピングされていない。`Glob_Var` [cite: 11185] がインターフェースとして機能する。

-   **論理入力**:
    -   [cite_start]`Glob_Var.TempActual`: REAL (シミュレーション POU から書き込まれる) [cite: 11203, 88641]
    -   [cite_start]`Glob_Var.TempSet`: REAL (HMI から書き込み可能) [cite: 11204, 89024]
    -   [cite_start]`Glob_Var.DoorOpen`: BOOL (HMI から書き込み可能) [cite: 11205, 86478]
-   **論理出力**:
    -   [cite_start]`Glob_Var.Compressor`: BOOL (HMI に表示) [cite: 11207, 85123]
    -   [cite_start]`Glob_Var.Signal`: BOOL (HMI に表示) [cite: 11208, 85268]
    -   [cite_start]`Glob_Var.Lamp`: BOOL (HMI に表示) [cite: 11209, 86581]

### 5.2 通信インターフェース (Communication Interfaces)

-   特筆すべきフィールドバスやネットワークプロトコル（Modbus, OPC UA等）の使用は見られない。
-   [cite_start]CODESYS IDEおよびHMIクライアント接続用の標準ゲートウェイ通信のみ [cite: 7656-7703]。

### 5.3 HMI/SCADAインターフェース (HMI/SCADA Interface)

-   [cite_start]**HMI**: `Visualization Manager` [cite: 88642] により、2画面のローカルHMIが定義されている。
-   **主要画面**:
    -   [cite_start]**`Visualization`**[cite: 87989]: メイン操作画面。
        -   [cite_start]現在温度と設定温度の表示 [cite: 89057, 82832]。
        -   [cite_start]設定温度を変更するためのポテンショメーター [cite: 89016]。
        -   [cite_start]コンプレッサー、アラーム信号、ドア開放状態のランプ表示 [cite: 85123, 85268, 86457]。
    -   [cite_start]**`Diagnosis`**[cite: 88656]: 診断・サービス画面。
        -   [cite_start]主要変数（温度、コンプレッサー）のリアルタイムトレンドグラフ [cite: 88656-88664]。
        -   [cite_start]シミュレーションおよび制御パラメータの数値表示と入力フィールド [cite: 88673, 88676, 88685, 88688, 88701, 88713, 88725, 88732, 88736]。

---

## 6. ライブラリと依存関係

-   [cite_start]**Standard** (3.5.18.0, System) [cite: 12368-12369][cite_start]: `SR`, `TON`, `BLINK` などの標準ファンクションブロックを提供 [cite: 13572, 16080, 16259]。
-   [cite_start]**Util** (3.5.21.0, System) [cite: 12381-12382]: ユーティリティ関数。
-   [cite_start]**IoStandard** (3.5.17.0, System) [cite: 12277-12293]: 標準I/Oドライバ（本プロジェクトでは論理使用のみ）。
-   [cite_start]**CAA Device Diagnosis** (3.5.21.0, CAA Technical Workgroup) [cite: 12317-12320]: デバイス診断用。
-   [cite_start]**Visu\*** (各種): `VisuUserMgmt` [cite: 11339][cite_start], `VisuDialogs` [cite: 11370][cite_start], `VisuElems` [cite: 11383][cite_start], `VisuElemMeter` [cite: 11400] など、HMI機能を実現するための多数の視覚化ライブラリ。

---

## 7. 特記事項

-   [cite_start]**シミュレーションプロジェクト**: このプロジェクトの核心は、`Simulation` POU [cite: 88640] [cite_start]による冷蔵庫の熱力学の簡易シミュレーションである。`PLC_PRG` [cite: 88588] は物理的なI/Oではなく、このシミュレーションモデルを制御対象としている。
-   [cite_start]**視覚化の活用**: HMI（`Visualization` [cite: 87989] [cite_start]および `Diagnosis` [cite: 88656]）が重要な役割を担っており、ユーザー操作（設定変更）と状態監視（トレンド）の両方に使用されている。
-   **安全機能**: SILやSafety関連の専用機能やライブラリの使用は見られない。
-   **モーション制御**: モーション制御関連の機能は使用されていない。