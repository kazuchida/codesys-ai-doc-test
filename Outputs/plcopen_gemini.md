# RefrigeratorControl プロジェクト仕様書

## 1. プロジェクト概要
- **プロジェクト名**: RefrigeratorControl.project
- **PLCプラットフォーム**: CODESYS
- **バージョン情報**: CODESYS V3.5 SP21 Patch 1
- **ターゲットハードウェア**: CODESYS 汎用ターゲット (Device Type 4096, ID 0000 0001) [推測]
- **作成日時**: 2025-11-12T17:51:44
- **更新日時**: 2025-11-12T17:46:05
- **プロジェクト目的**: 冷蔵庫の制御ロジック。実際温度と設定温度の偏差（ヒステリシスあり）に基づき、冷却コンプレッサーのON/OFFを制御する。また、関連するアラーム信号処理も行う。

---

## 2. プロジェクト構造

### 2.1 Program Organization Units (POU構成)
- `PLC_PRG` (Type: Program, Language: CFC)
  → メインの温度制御ロジック。ヒステリシスを用いてコンプレッサーを制御し、`Signals` POUを呼び出す。
- `Signals` (Type: Program, Language: LD)
  → アラームおよびランプの制御ロジック。コンプレッサーの連続運転やドアの開放時間を監視し、アラーム信号を生成する。
- `Simulation` (Type: Program, Language: ST)
  → 温度シミュレーション。コンプレッサーの状態やドアの開閉に応じて、実際温度 (`TempActual`) の変数を増減させる。

### 2.2 タスク構成 (タスク構成)
| タスク名 | 実行周期 (Cycle Time) | 優先度 (Priority) | 割り当てられた主要プログラム |
| :--- | :--- | :--- | :--- |
| `MainTask` | 20 ms | 1 | `PLC_PRG`, `Simulation` |
| `VISU_TASK` | 100 ms | 31 | `VisuElems.Visu_Prg` (HMIタスク) |

### 2.3 グローバル変数リスト (グローバル変数リスト)
- `Glob_Var`
  → プロジェクト全体のI/O、設定値（閾値）、状態変数（温度、コンプレッサー状態など）を一元管理する。

---

## 3. 機能概要 (機能概要)

### 3.1 主要制御機能 (主要制御機能)
1.  **コンプレッサー制御 (Compressor Control)**
    * 担当POU: `PLC_PRG`
    * 機能説明: 実際温度 (`TempActual`) が「設定温度 (`TempSet`) + ヒステリシス (1.0)」を超えるとコンプレッサーをONにし、実際温度が「設定温度 - ヒステリシス」を下回るとコンプレッサーをOFFにする、ヒステリシス制御（SRフリップフロップ使用）を行う。

2.  **アラーム信号処理 (Alarm Signal Processing)**
    * 担当POU: `Signals`
    * 機能説明: 2種類の条件でアラーム信号 (`Signal`) を生成する。
        1.  コンプレッサーが `AlarmThreshold` (初期値 10秒) を超えて連続運転した場合にアラームを点灯。
        2.  ドアが `DoorOpenThreshold` (初期値 10秒) を超えて開いたままの場合にアラームを点滅（1秒周期）。

3.  **庫内灯制御 (Interior Lamp Control)**
    * 担当POU: `Signals`
    * 機能説明: ドアが開いている (`DoorOpen` = TRUE) 間、庫内灯 (`Lamp`) を点灯させる。

### 3.2 補助機能 (補助機能)
- **HMI連携**: `VISU_TASK` が定義されており、CODESYSの統合可視化機能（HMI）が使用されている。
- **温度シミュレーション**: `Simulation` POUが、制御ロジックのテスト用に実際温度の変化をシミュレートする。

---

## 4. Main Processing Flow (主要処理フロー)

### 4.1 初期化シーケンス (初期化シーケンス)
- システム起動時、`Glob_Var` に定義された初期値（`TempActual`=8.0, `TempSet`=8.0, 各種閾値=10sなど）がロードされる。

### 4.2 サイクリック処理 (サイクリック処理)
プロジェクトの制御は、主に20ms周期の `MainTask` で実行される。
1.  **`PLC_PRG` (CFC)**: `Glob_Var` から現在の温度を読み取り、ヒステリシス制御ロジックを実行して `Glob_Var.Compressor` の状態を更新する。
2.  **`Signals` (LD)**: `PLC_PRG` の最後に呼び出される。`Glob_Var.Compressor` と `Glob_Var.DoorOpen` の状態を監視し、タイマー (`TON`) を更新して `Glob_Var.Signal` と `Glob_Var.Lamp` の状態を更新する。
3.  **`Simulation` (ST)**: `Glob_Var.Compressor` と `Glob_Var.DoorOpen` の状態に基づき、シミュレーション用のタイマーを更新し、`Glob_Var.TempActual` の値を周期的に増減させる。
4.  **`VISU_TASK` (100ms周期)**: HMI画面の描画更新とユーザー操作の受付を並行して実行する。

### 4.3 イベント駆動処理 (イベント駆動処理)
- 明示的な割り込み処理はない。制御はすべてサイクリックタスク内で実行される。
- `Simulation` POU内では、タイマー (`TON`) の完了をトリガーとして温度変数の増減処理が実行される。

---

## 5. Key Interfaces (主要インターフェース)
*I/Oは `Glob_Var` の定義から推測*

### 5.1 I/O概要 (I/O概要)
- **入力 (想定)**:
    - `TempActual` (REAL): 実際温度センサー
    - `TempSet` (REAL): 設定温度（HMIから）
    - `DoorOpen` (BOOL): ドア開閉センサー
- **出力 (想定)**:
    - `Compressor` (BOOL): コンプレッサー駆動リレー
    - `Signal` (BOOL): アラーム信号灯
    - `Lamp` (BOOL): 庫内灯

### 5.2 通信インターフェース (Communication Interfaces)
- このプロジェクトでは、明示的なフィールドバス通信（Modbus, CANopenなど）の設定は確認されない。

### 5.3 HMI/SCADA Interface (HMI/SCADAインターフェース)
- **HMI**: CODESYS統合可視化 (`VISU_TASK` および `VisuElems` ライブラリ) が使用されている。
- **機能 (推測)**: 実際温度の表示、設定温度の変更、ドアやコンプレッサー、アラームの状態表示。

---

## 6. Libraries and Dependencies (ライブラリと依存関係)
- **Standard** (System):
  → `SR` (セットリセットフリップフロップ)、`TON` (オンディレイタイマー)、`BLINK` (点滅) など、IEC 61131-3標準のファンクションブロックを提供。
- **Util** (System):
  → `SEL` (セレクター) などのユーティリティ関数を提供。
- **VisuElems** / **VisuDialogs** / **VisuUserManagement** 他 (System):
  → CODESYSの標準HMI（可視化）機能を実現するための一連のシステムライブラリ群。

---

## 7. Special Considerations (特記事項)
- **シミュレーション機能の内蔵**:
  `Simulation` POUがプロジェクトに組み込まれており、外部I/Oなしで制御ロジック（特に温度制御の応答）をテスト・検証することが可能になっている。
- **複合アラームロジック**:
  単なる温度逸脱アラームではなく、「コンプレッサーの連続運転時間」と「ドアの開放時間」という2つの異なる要因に基づくアラームロジックが実装されている。
- **言語の混在**:
  メイン制御 (CFC)、シグナル処理 (LD)、シミュレーション (ST) と、それぞれの機能の目的に合わせて最適なPLC言語が使い分けられている。