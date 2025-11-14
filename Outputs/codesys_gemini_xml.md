# RefrigeratorControl プロジェクト仕様書

## 1. プロジェクト概要

-   **プロジェクト名**: RefrigeratorControl（ファイル名から推測）
-   **使用プラットフォーム**: CODESYS V3.5 SP21
-   **バージョン情報**: 3.5.21.10（デバイスバージョン）
-   **ターゲットハードウェア**: CODESYS Control Win V3（[推測]）
-   **作成・更新日時**: [要確認]（最新のPOUタイムスタンプ: 638985654682931253）
-   **プロジェクトの目的**: 冷蔵庫の温度制御ロジック（ヒステリシス制御）の実装、および関連するアラーム処理（ドア開放、コンプレッサー長時間稼働）。温度変化を模倣するシミュレーション機能 と、診断・操作用のHMI画面 を含む。

---

## 2. プロジェクト構造

### 2.1 Program Organization Units (POU構成)

-   **PLC\_PRG** (Type: Program, Language: CFC)
    → 現在温度と設定温度に基づき、ヒステリシスロジック を用いて冷却コンプレッサーを制御するメインプログラム。
-   **Signals** (Type: Program, Language: LD)
    → コンプレッサーの稼働時間 やドアの開放状態 を監視し、タイマー（`TON_0`, `TON_1`） を使用してアラーム信号（ビープ音）や庫内灯（`Lamp`）を制御する。
-   **Simulation** (Type: Program, Language: ST)
    → コンプレッサーの状態やドアの開閉に応じて、`TempActual`（現在温度） を増減させ、冷蔵庫内の温度変化をシミュレートする。

### 2.2 タスク構成

| タスク名 | 周期 | 優先度 | 主要プログラム |
| :--- | :--- | :--- | :--- |
| MainTask | 20ms | 1 | `PLC_PRG`, `Simulation` |
| VISU_TASK | 100ms | 20 | `VISU_PRG`（可視化処理） |

### 2.3 グローバル変数リスト (グローバル変数リスト)

-   **Glob\_Var** → プロジェクト全体の主要な状態変数（温度、設定値、I/O信号）を保持する。

---

## 3. 機能概要

### 3.1 主要制御機能 (主要制御機能)

1.  **温度制御（ヒステリシス）**
    * 担当POU: `PLC_PRG`
    * 機能説明: 設定温度 `TempSet` と現在温度 `TempActual` を比較。`TempActual` が `TempSet` + `Hysteresis` を超えるとコンプレッサーをONにし、`TempSet` を下回るとOFFにする（SRフリップフロップ を使用）。
2.  **コンプレッサー長時間稼働アラーム**
    * 担当POU: `Signals`
    * 機能説明: `Compressor` がONの間、タイマー `TON_0` が作動。`AlarmThreshold`（例: 10秒）を超えると `Signal`（ビープ音）をONにする。
3.  **ドア開放アラーム**
    * 担当POU: `Signals`
    * 機能説明: `DoorOpen` がONの間、タイマー `TON_1` が作動。`DoorOpenThreshold`（例: 10秒）を超えると、`BLINK_0`（点滅FB） と組み合わせて `Signal` を点滅させる。
4.  **庫内灯制御**
    * 担当POU: `Signals`
    * 機能説明: `DoorOpen` がONの場合、`Lamp` 出力をONにする。
5.  **温度シミュレーション**
    * 担当POU: `Simulation`
    * 機能説明: `Compressor` がONの場合、`P_Cooling` 周期（例: 500ms）で温度を0.1度ずつ減少 させる。`Compressor` がOFFの場合、`DoorOpen` 状態に応じて `P_Environment` または `P_EnvironmentDoorOpen` の周期で温度を0.1度ずつ上昇 させる。

### 3.2 補助機能 (補助機能)

-   **アラーム管理**: `Signals` POUにて、コンプレッサーおよびドア開放に関するタイマーベースのアラームを実装。
-   **HMI連携**: `Visualization Manager` が設定されており、`Glob_Var` を介してHMI（`Live_Visu`, `Diagnosis`）とデータ交換を行う。
-   **診断機能**: `Diagnosis` 画面が提供され、主要変数（温度、コンプレッサー状態） のトレース や、シミュレーションパラメータの変更 が可能。

---

## 4. 主要処理フロー

### 4.1 初期化シーケンス (初期化シーケンス)

-   起動時、`Glob_Var` の変数が宣言時の初期値（例: `TempActual:=8.0`, `TempSet:=8.0`）で初期化される。
-   `MainTask` と `VISU_TASK` が開始される。

### 4.2 サイクリック処理 (サイクリック処理)

-   **MainTask (20ms周期)**:
    1.  `PLC_PRG` が実行され、温度ヒステリシス制御ロジックに基づき `Glob_Var.Compressor` が更新される。
    2.  `PLC_PRG` 内から `Signals` POUが呼び出され、アラームタイマーの更新と `Glob_Var.Signal` および `Glob_Var.Lamp` の状態が決定される。
    3.  `Simulation` POUが実行され、現在の状態に基づいて `Glob_Var.TempActual` が更新される。
-   **VISU_TASK (100ms周期)**:
    1.  HMI画面（`Live_Visu`, `Diagnosis`）の表示更新と、ユーザー入力（`TempSet` の変更など）の受信を行う。

### 4.3 イベント駆動処理 (イベント駆動処理)

-   [要確認] このプロジェクトでは、周期タスク 以外の明示的なイベント駆動処理（割り込みなど）は使用されていない模様。HMI操作もサイクリックな `VISU_TASK` で処理される。

---

## 5. 主要インターフェース

### 5.1 I/O概要 (I/O概要)

`Glob_Var` GVLに基づき、以下のI/O変数が定義されている（シミュレーション用の内部変数の可能性が高い）。

-   **デジタル入力**: `DoorOpen` (BOOL)
-   **デジタル出力**: `Compressor` (BOOL), `Signal` (BOOL), `Lamp` (BOOL)
-   **アナログ入力**: `TempActual` (REAL)
-   **アナログ出力**: なし

### 5.2 通信インターフェース (通信インターフェース)

-   CODESYS標準通信（`StdCommunicationLink`）が有効になっており、HMIやデバッグツールとの接続に使用される。
-   他のフィールドバス（Modbus, EtherCATなど）の使用は確認できない。

### 5.3 HMI/SCADAインターフェース (HMI/SCADAインターフェース)

-   `Visualization Manager` により、内蔵HMI機能が有効化されている。
-   **`Live_Visu` 画面**:
    * 現在温度（`TempActual`）の表示。
    * 設定温度（`TempSet`）をポテンショメータ で変更。
    * コンプレッサー状態、ビープ音状態 をランプで表示。
    * ドア開閉状態（`DoorOpen`）のトグルスイッチ。
-   **`Diagnosis` 画面**:
    * 主要変数（`TempActual`, `TempSet`, `Compressor`） のリアルタイムトレース。
    * シミュレーションパラメータ（`P_Cooling`, `P_Environment`, `P_EnvironmentDoorOpen`）の入力フィールド。
    * アラーム閾値（`AlarmThreshold`, `DoorOpenThreshold`） の入力フィールド。
    * ヒステリシス値（`PLC_PRG.Hysteresis`）の入力フィールド。

---

## 6. ライブラリと依存関係

| ライブラリ名 | バージョン | 用途 |
| :--- | :--- | :--- |
| Standard | 3.5.18.0 (System) | 標準ファンクションブロック（`SR`, `TON`, `BLINK`） |
| Util | 3.5.21.0 (System) | ユーティリティ関数 |
| IoStandard | 3.5.17.0 (System) | 標準I/Oドライバ |
| VisuUserMgmt | \* (System) | 可視化ユーザー管理 |
| VisuDialogs | \* (System) | 可視化標準ダイアログ |
| VisuElems | 4.7.0.0 (System) | 可視化基本エレメント（ランプ、メータ 等） |
| VisuElemMeter | 4.7.0.0 (System) | メータ、ポテンショメータ |
| VisuElemTrace | 4.7.0.0 (System) | トレース（オシロスコープ）エレメント |
| CAA Device Diagnosis | 3.5.21.0 (CAA TWG) | デバイス診断機能 |
| 3SLicense | 0.0.0.0 (CODESYS) | CODESYSライセンス管理 |

---

## 7. 特記事項

-   **シミュレーション内蔵**: このプロジェクトは、`Simulation` POUにより、制御対象（冷蔵庫の温度）の振る舞いを自己完結でシミュレートしている。物理I/Oなしでの動作検証やデモを目的としている可能性が高い。
-   **安全機能**: `SafetyInterface` という名称のコネクタが定義されているが、具体的な安全ロジックの実装は含まれていない。
-   **モーション制御**: モーション制御に関連する機能は含まれていない。