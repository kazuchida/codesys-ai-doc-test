添付ファイルを対象に以下の分析を実行してください。

## Objective
Analyze the exported PLC project XML file and generate a high-level project specification document. Focus on the overall project structure, key functionalities, and main processing logic without overwhelming detail.

---

## Analysis Instructions

Please analyze the provided PLC project XML file and generate a concise project specification document with the following sections:

### 1. Project Overview (プロジェクト概要)
Extract and summarize:
- **Project Name**: プロジェクト名
- **PLC Platform**: 使用プラットフォーム（CODESYS / TwinCAT / Siemens / etc.）
- **Version Information**: バージョン情報
- **Target Hardware**: ターゲットハードウェア（判明する場合）
- **Creation/Modification Date**: 作成・更新日時
- **Project Purpose**: プロジェクトの目的（READMEやコメントから推測）

### 2. Project Structure (プロジェクト構造)
Provide a hierarchical overview:

#### 2.1 Program Organization Units (POU構成)
List only the **top-level POUs** (Programs, Function Blocks, Functions) with:
- POU名
- 種別（Program / Function Block / Function）
- 使用言語（ST / LD / FBD / SFC / CFC）
- 簡単な説明（1行）

**Format:**
```
- [POU Name] (Type: Program, Language: ST)
  → Brief description
- [POU Name] (Type: FB, Language: CFC)
  → Brief description
```

#### 2.2 Task Configuration (タスク構成)
Identify task structure:
- タスク名
- 実行周期（Cycle Time）
- 優先度（Priority）
- 割り当てられた主要プログラム

#### 2.3 Global Variable Lists (グローバル変数リスト)
List only the **GVL names** with their purpose:
```
- GVL_Config → 設定パラメータ
- GVL_IO → I/O マッピング
- GVL_HMI → HMIインターフェース変数
```

Do NOT list individual variables at this stage.

### 3. Functional Overview (機能概要)
Identify and categorize the **main functional areas**:

#### 3.1 Core Control Functions (主要制御機能)
List 5-10 primary control functions:
- 機能名
- 担当POU（メインとなるProgramまたはFB）
- 簡単な機能説明（2-3行）

**Example:**
```
1. Temperature Control (温度制御)
   - POU: FB_TempController
   - Description: Manages heating/cooling based on setpoint with PID control
   
2. Motor Sequencing (モーターシーケンス)
   - POU: PRG_MotorControl
   - Description: Coordinates startup/shutdown sequence for 3 motors
```

#### 3.2 Auxiliary Functions (補助機能)
Briefly mention supporting functions:
- アラーム管理
- データロギング
- 通信機能（OPC UA / Modbus / etc.）
- HMI連携
- 診断機能

### 4. Main Processing Flow (主要処理フロー)
Describe the **high-level execution flow**:

#### 4.1 Initialization Sequence (初期化シーケンス)
- 起動時に実行される主要処理
- 初期化の順序
- 前提条件

#### 4.2 Cyclic Processing (サイクリック処理)
- メインループで実行される処理の流れ
- 主要な状態遷移（SFCがある場合）
- 処理の優先順位

#### 4.3 Event-Driven Processing (イベント駆動処理)
- 割り込み処理（ある場合）
- トリガーベースの処理
- 非同期イベント

### 5. Key Interfaces (主要インターフェース)
Summarize external connections:

#### 5.1 I/O Summary (I/O概要)
- デジタル入力: 概数と主要用途
- デジタル出力: 概数と主要用途
- アナログ入力: 概数と主要用途
- アナログ出力: 概数と主要用途

#### 5.2 Communication Interfaces (通信インターフェース)
- 使用されている通信プロトコル
- 接続先デバイス（判明する場合）
- 通信の目的

#### 5.3 HMI/SCADA Interface (HMI/SCADAインターフェース)
- HMIの有無
- 主要な画面/機能（推測可能な場合）

### 6. Libraries and Dependencies (ライブラリと依存関係)
List:
- 使用されているライブラリ名
- バージョン（判明する場合）
- ライブラリの用途

### 7. Special Considerations (特記事項)
Note any:
- 安全機能（Safety-related functions）
- モーション制御（Motion control）
- 複雑なアルゴリズム
- カスタムプロトコル
- パフォーマンス最適化
- 特殊なハードウェア要件

---

## Output Format Requirements

### Document Structure
Generate the specification in **Markdown format** with:
- Clear hierarchical headings (##, ###, ####)
- Bullet points for lists
- Tables for structured data where appropriate
- Code blocks for any code snippets (use ```iecst or ```ladder)

### Language
- Use **Japanese** for all descriptions
- Keep technical terms in English where standard (e.g., POU, FB, ST)
- Use bilingual format for key terms: "機能ブロック (Function Block)"

### Level of Detail
- **High-level overview only** - no detailed variable lists
- **Summarize, don't enumerate** - group similar items
- **Focus on "what" not "how"** - describe purpose, not implementation
- **Maximum 3-5 pages** of output

### Tone
- Professional and technical
- Concise but informative
- Suitable for project handover or initial review

---

## Analysis Guidelines

### What to Focus On
✅ Overall architecture and organization
✅ Major functional blocks and their relationships
✅ Task and execution structure
✅ Main control logic and sequences
✅ External interfaces and communication

### What to Minimize
❌ Individual variable definitions (unless critical)
❌ Detailed line-by-line code analysis
❌ Internal FB/FC implementation details
❌ Complete I/O lists (summarize instead)
❌ Minor helper functions

### Handling Ambiguity
If the XML structure is unclear:
1. State assumptions explicitly
2. Mark uncertain items with "[推測]" or "[要確認]"
3. Ask clarifying questions if critical information is missing

### Special Handling for Large Projects
For projects with >50 POUs:
- Group POUs by functional area
- Show only top 10-15 most important POUs
- Provide summary statistics (e.g., "23 additional motor control FBs")

---

## Example Output Structure

```markdown
# [Project Name] プロジェクト仕様書

## 1. プロジェクト概要
- プロジェクト名: ConveyorSystem_Main
- プラットフォーム: CODESYS V3.5 SP19
- 作成日: 2024-08-15
- 対象機器: WAGO PFC200
...

## 2. プロジェクト構造

### 2.1 Program Organization Units (POU構成)
**メインプログラム:**
- PLC_PRG (Program, ST) → システム全体の制御ロジック
- PRG_Conveyor (Program, CFC) → コンベア制御

**主要Function Blocks:**
- FB_MotorControl (FB, ST) → モーター個別制御
- FB_SequenceManager (FB, SFC) → シーケンス管理
...

### 2.2 タスク構成
| タスク名 | 周期 | 優先度 | 主要プログラム |
|---------|------|--------|---------------|
| MainTask | 10ms | 1 | PLC_PRG |
| SlowTask | 100ms | 10 | PRG_DataLogging |
...

## 3. 機能概要

### 3.1 主要制御機能
1. **コンベア速度制御**
   - 担当POU: FB_ConveyorSpeed
   - 機能: インバーター経由でコンベア速度を0-100%で制御
   ...
```
