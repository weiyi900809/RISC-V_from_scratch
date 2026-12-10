
  
  
  
## RV32I Conditional Branches（條件分支指令）

> **核心概念**：RV32I 共定義 6 條 B-type 條件分支指令，全部共用同一個 `opcode`（`7'b1100011`）。RISC-V 採用「單指令比較並分支」，**沒有旗標暫存器（Condition Codes）**，也不具延遲槽，大幅簡化五級 Pipeline 的 Hazard 處理。

---

### 1. 條件分支指令總表（1.1.5.2，共 6 條）

所有分支指令皆將 12-bit B-immediate（以 2 bytes 為倍數）號數擴充後加上當前 `PC`，跳轉範圍為 **±4 KiB**：

| 指令 | `funct3` | 成立條件（Taken） | 比較類型 | 備註／對應偽指令 |
| :--- | :--- | :--- | :--- | :--- |
| **`BEQ`** | `3'b000` | `rs1 == rs2` | 相等比較 | — |
| **`BNE`** | `3'b001` | `rs1 != rs2` | 不等比較 | `BEQ` 的相反條件 |
| **`BLT`** | `3'b100` | `$signed(rs1) < $signed(rs2)` | 有號比較 | 對調運算元可合成 `BGT` |
| **`BGE`** | `3'b101` | `$signed(rs1) >= $signed(rs2)` | 有號比較 | 對調運算元可合成 `BLE` |
| **`BLTU`** | `3'b110` | `rs1 < rs2` | 無號比較 | 對調運算元可合成 `BGTU` |
| **`BGEU`** | `3'b111` | `rs1 >= rs2` | 無號比較 | 對調運算元可合成 `BLEU` |

---

### 2. 核心架構特性

* **目標位址公式**：`Next PC = PC + sext(imm_b)`（`ImmGen` 輸出 `imm_b` 時最低位已補 `1'b0`）。
* **無條件碼旗標（No Condition Codes）**：不像 ARM／x86 需要透過 `CPSR`/`EFLAGS` 旗標暫存器傳遞比較結果，RISC-V 直接在分支指令內完成比較，五級 Pipeline **不需實作旗標暫存器的 Forwarding 與 Hazard 控制**。
* **對齊例外原則**：僅當分支條件成立（Taken）且目標位址未對齊 4-byte 邊界時才觸發未對齊例外；若條件不成立（Not Taken）則不觸發。

---

### 3. RTL / Verilog 實作重點（單週期與初級五級 Pipeline）

* **`funct3` 解碼規律**：
  * `funct3[0] == 0` 對應原條件（`EQ`、`LT`、`LTU`）；`funct3[0] == 1` 永遠是其相反條件（`NE`、`GE`、`GEU`），組合邏輯可直接取反簡化。
  * 有號比較（`BLT` / `BGE`）在 Verilog 中務必加上 **`$signed()`**；無號比較（`BLTU` / `BGEU`）直接比對即可。
* **Datapath 需同時完成兩件事（「比較 `rs1`/`rs2`」＋「計算 `PC + imm_b`」）**：
  * **CS61C 架構**：獨立新增一顆輕量級 **`BranchComp`（分支比較器）** 負責比對 `rs1` 與 `rs2`，主 ALU 則用來計算 `PC + imm_b`。
  * **白算盤架構**：主 ALU 負責比對 `rs1` 與 `rs2`，另外配置一顆專屬的 **32-bit 加法器** 計算 `PC + imm_b`。
* **初級五級 Pipeline 分支處理策略**：
  * 採用 **Always Predict Not Taken**（預設不跳，每拍固定取 `PC + 4`）。
  * 等到 EX 階段確認條件成立（Taken）時，再將 `PC` 切換至目標位址，並將已經進入 `IF/ID` 與 `ID/EX` 的 **2 道指令 Flush 掉**（填入標準 `NOP` `32'h0000_0013` 或清空控制訊號）。
  
  
  
  
-----------------
-----------------  




## RV32I Load and Store Instructions（載入與儲存指令）

> **核心概念**：RV32I 為 **Load-Store 架構**，僅有 Load 與 Store 指令可存取記憶體（32-bit 位元組定址）。單週期與初級五級 Pipeline 實作皆預設採用 **Little-Endian（小端序）** 與**自然對齊存取**。

---

### 1. 載入與儲存指令總表（1.1.6，共 8 條）

有效位址（Effective Address）皆由主 ALU 計算 `rs1 + sext(imm)`（Load 為 I-type、Store 為 S-type）：

| 類別 | 指令 | `opcode` | `funct3` | 存取寬度 | 資料處理方式 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Load** | **`LB`** | `7'b0000011` | `3'b000` | 8-bit（1 byte） | 讀出後**號數擴充**至 32-bit 寫入 `rd` |
| **Load** | **`LH`** | `7'b0000011` | `3'b001` | 16-bit（2 bytes） | 讀出後**號數擴充**至 32-bit 寫入 `rd` |
| **Load** | **`LW`** | `7'b0000011` | `3'b010` | 32-bit（4 bytes） | 直接寫入 `rd` |
| **Load** | **`LBU`** | `7'b0000011` | `3'b100` | 8-bit（1 byte） | 讀出後**零擴充**至 32-bit 寫入 `rd` |
| **Load** | **`LHU`** | `7'b0000011` | `3'b101` | 16-bit（2 bytes） | 讀出後**零擴充**至 32-bit 寫入 `rd` |
| **Store** | **`SB`** | `7'b0100011` | `3'b000` | 8-bit（1 byte） | 將 `rs2[7:0]` 寫入記憶體 |
| **Store** | **`SH`** | `7'b0100011` | `3'b001` | 16-bit（2 bytes） | 將 `rs2[15:0]` 寫入記憶體 |
| **Store** | **`SW`** | `7'b0100011` | `3'b010` | 32-bit（4 bytes） | 將 `rs2[31:0]` 寫入記憶體 |

---

### 2. 核心架構特性

* **小端序（Little-Endian）**：多位元組存取時，暫存器的**最低有效位元組（LSB）**對應**最低的記憶體位址**，其餘位元組依序往高位址排列。
* **自然對齊（Naturally Aligned）**：位址可被存取的 byte 數整除（`LW`/`SW` 為 4 的倍數、`LH`/`SH` 為 2 的倍數），初級實作直接假設輸入程式皆符合自然對齊，不需實作未對齊存取電路。
* **`rd = x0` 的 Load**：讀出的數值會被捨棄（`x0` 恆為 `0`），但仍視為合法記憶體存取。

---

### 3. RTL / Verilog 實作重點

* **位址計算共用主 ALU**：Load 算 `rs1 + imm_i`、Store 算 `rs1 + imm_s`，EX 階段算出的 32-bit 結果直接送入 `DMEM` 當作存取位址。
* **`funct3` 解碼規律**：
  * `funct3[1:0]` 固定代表存取寬度：`00` = 1 byte、`01` = 2 bytes、`10` = 4 bytes。
  * Load 指令的 `funct3[2]` 固定代表擴充方式：`0` = 號數擴充（Sign-Extend）、`1` = 零擴充（Zero-Extend）。
* **`DMEM` 的 Byte-Enable 與資料對齊**：
  * 硬體 `DMEM` 通常以 32-bit word 為單位（用 `addr[31:2]` 索引），再依 `addr[1:0]` 處理子字組存取：
    * **Store（寫入）**：產生 4-bit 寫入遮罩 `wstrb`（如 `SW` 為 `4'b1111`、`SB` 依 `addr[1:0]` 對應 `4'b0001`～`4'b1000`），並將 `rs2` 資料移至對應 byte 位置寫入。
    * **Load（讀取）**：讀出整條 32-bit word 後，依 `addr[1:0]` 擷取對應的 8-bit 或 16-bit，再依 `funct3[2]` 完成號數擴充或零擴充後送往 WB 階段。
* **五級 Pipeline 必考關卡——Load-Use Hazard**：
  * Load 資料直到 **MEM 階段**才讀出，若下一條指令緊接著在 **EX 階段**使用該 `rd`，單靠 Forwarding 來不及。
  * **解法**：**Hazard Detection Unit** 偵測到此情況時，必須讓管線 **Stall（停頓）1 拍**（凍結 `PC` 與 `IF/ID`，並在 `ID/EX` 插入 Bubble），下一拍再將資料從 `MEM/WB` Forward 回 EX 階段。
  
  
  
--------
--------
  
  
  
  
  ## RV32I Memory Ordering Instructions（記憶體排序指令：`FENCE`）

> **核心概念**：`FENCE` 用於多核心、亂序執行或具 Write Buffer 的系統中，強制規範記憶體與裝置 I/O 的存取順序。
在**單核心、循序執行（In-Order）**的單週期與初級五級 Pipeline 中，直接將 `FENCE` 當成 **`NOP`** 實作即完全符合規格。

---

### 1. `FENCE` 指令基本規格（1.1.7）

* **編碼位置**：`opcode = 7'b0001111`（`MISC-MEM`），`funct3 = 3'b000`（`FENCE`）。
* **架構用途**：確保 `FENCE` 之前的前驅集合（Predecessor：`PI`/`PO`/`PR`/`PW`，分別代表裝置輸入/輸出、記憶體讀/寫）操作全部完成並可見後，其他核心或外部裝置才會觀察到 `FENCE` 之後的後繼集合（Successor：`SI`/`SO`/`SR`/`SW`）操作。
* **未使用與保留欄位**：`rs1`、`rd` 與保留的 `fm` 模式在基礎實作中一律忽略；最精簡的硬體實作亦可直接忽略前驅／後繼位元，對所有操作執行保守排序。

---

### 2. RTL / Verilog 實作重點（單週期與初級五級 Pipeline）

* **直接實作為 `NOP`**：
  * 單核心、循序執行且沒有 Write Buffer 或亂序排程的 `DMEM`，所有 Load / Store 本身就已嚴格按照程式順序在 MEM 階段依序完成，天生滿足最嚴格的排序要求。
* **Decoder 解碼設定**：
  * 務必在解碼器中辨識 `opcode = 7'b0001111`，並將其控制訊號設為無效操作（`RegWrite = 0`、`MemWrite = 0`、`Branch = 0`、`Jump = 0`），讓 `PC` 正常推進至 `PC + 4`，**切勿將其誤判為非法指令**。
  
  
---------
---------



## RV32I `ImmGen`（立即數產生器）拼接規則與 RTL 實作

> **核心概念**：`ImmGen` 在硬體上僅為**「純接線（重排位元順序）＋ 號數擴充（Sign-Extension）＋ 5-to-1 MUX」**，不含任何加減法器。

---

### 1. 兩大設計鐵則
RISC-V 刻意將 B-type 與 J-type 的立即數打散，是為了讓硬體面積最小化：
* **鐵則一：符號位（Sign Bit）永遠在 `inst[31]`**
  * 不論哪種格式，號數擴充要複製的 bit 永遠是最左邊的 `inst[31]`。
* **鐵則二：能對齊的位元盡量不搬家**
  * 為減少 `ImmGen` 內部的多工器，大部分位元在不同格式下皆維持原位，僅將與 `rd`／`rs1` 衝突的少數位元移開。

---

### 2. 五種立即數拼接規則與 Verilog 公式

從 32-bit 指令 `inst[31:0]` 擷取對應位元拼成 32-bit `imm`（R-type 無立即數）：

| 格式 | 代表指令 | 位元重排與補零說明 | Verilog 拼接公式（總長必為 32 bits） |
| :--- | :--- | :--- | :--- |
| **I-type** | `ADDI`、`LW`、`JALR` | 高 20 位複製 `inst[31]` ＋ 12-bit 立即數 | `{{20{inst[31]}}, inst[31:20]}` |
| **S-type** | `SW`、`SH`、`SB` | 無 `rd`，低 5 位改放 `inst[11:7]` | `{{20{inst[31]}}, inst[31:25], inst[11:7]}` |
| **B-type** | `BEQ`、`BLT` 等 | 類 S-type，最低位補 `1'b0`，`inst[7]` 移至 `imm[11]` | `{{19{inst[31]}}, inst[31], inst[7], inst[30:25], inst[11:8], 1'b0}` |
| **U-type** | `LUI`、`AUIPC` | 高 20 位放 `inst[31:12]`，低 12 位補 `0` | `{inst[31:12], 12'b0}` |
| **J-type** | `JAL` | 最低位補 `1'b0`，中間依序拼 `19:12`、`20`、`30:21` | `{{11{inst[31]}}, inst[31], inst[19:12], inst[20], inst[30:21], 1'b0}` |

---

### 3. 三個速記與驗算技巧
1. **S → B 的變化**：S-type 為 `inst[31:25]` 接 `inst[11:7]`；B-type 因偏移量為 2 的倍數、最低位須補 `1'b0`，原本最右邊的 `inst[7]` 被擠到前面當 `imm[11]`。
2. **I / U → J 的變化**：J-type 保留 U-type 的 `inst[19:12]`（當 `imm[19:12]`）與 I-type 的 `inst[30:21]`（當 `imm[10:1]`），中間的 `inst[20]` 當 `imm[11]`，最右邊補 `1'b0`。
3. **總位元數驗算 = 32**：以 J-type 為例，`11`（擴充）＋ `1`（`inst[31]`）＋ `8`（`19:12`）＋ `1`（`inst[20]`）＋ `10`（`30:21`）＋ `1`（`1'b0`）＝ **32 bits**。

---

### 4. `ImmGen` Verilog 骨架

```verilog
always @(*) begin
    case (imm_sel)
        IMM_I:   imm = {{20{inst[31]}}, inst};
        IMM_S:   imm = {{20{inst[31]}}, inst, inst[11:7]};
        IMM_B:   imm = {{19{inst[31]}}, inst[31], inst[7], inst, inst[11:8], 1'b0};
        IMM_U:   imm = {inst, 12'b0};
        IMM_J:   imm = {{11{inst[31]}}, inst[31], inst, inst[20], inst, 1'b0};
        default: imm = 32'd0;
    endcase
end
```


  
  
-----
-----


## Step 1 總複習：RV32I 指令集架構與硬體實作重點

### 1. 架構基本鐵則
* **暫存器規則**：32 顆 32-bit 暫存器（`x0`～`x31`），**`x0` 硬線恆為 `0`**，任何寫入 `x0` 的操作均不得生效。
* **Load-Store 架構**：僅 Load/Store 可存取記憶體（32-bit 位元組定址），預設採 **Little-Endian（小端序）** 與**自然對齊**。
* **兩大簡化設計**：**沒有 Delay Slot（延遲槽）**、**沒有 Condition Codes（旗標暫存器）**，大幅簡化五級 Pipeline 的 Hazard 控制。

---

### 2. 指令固定欄位與 `ImmGen` 拼接規則
6 種格式（R / I / S / B / U / J）的共通欄位位置完全固定：`opcode[6:0]`、`rd[11:7]`、`funct3[14:12]`、`rs1[19:15]`、`rs2[24:20]`、`funct7[31:25]`，且**符號位永遠在 `inst[31]`**。

| 格式 | 代表指令 | Verilog 32-bit 拼接公式 | 關鍵特性 |
| :--- | :--- | :--- | :--- |
| **I-type** | `ADDI`、`LW`、`JALR` | `{{20{inst[31]}}, inst[31:20]}` | 12-bit 號數擴充 |
| **S-type** | `SW`、`SH`、`SB` | `{{20{inst[31]}}, inst[31:25], inst[11:7]}` | 無 `rd`，低 5 位放 `inst[11:7]` |
| **B-type** | `BEQ`、`BLT` 等 | `{{19{inst[31]}}, inst[31], inst[7], inst[30:25], inst[11:8], 1'b0}` | 最低位補 `0`（×2），範圍 **±4 KiB** |
| **U-type** | `LUI`、`AUIPC` | `{inst[31:12], 12'b0}` | 高 20 位，低 12 位補 `0` |
| **J-type** | `JAL` | `{{11{inst[31]}}, inst[31], inst[19:12], inst[20], inst[30:21], 1'b0}` | 最低位補 `0`（×2），範圍 **±1 MiB** |

---

### 3. 四大類指令與 RTL 實作地雷（面試高頻考點）

* **整數運算（R-type / I-ALU / U-type）**
  * 所有算術溢位一律忽略。
  * ALU 解碼只需看 `funct3` 與 **`inst[30]`**（區分 `ADD`/`SUB`、`SRL`/`SRA`、`SRLI`/`SRAI`）。
  * 位移量統一取 `op_b[4:0]`；`SRA`/`SRAI` 與 `SLT`/`SLTI` 在 Verilog 中務必使用 **`$signed()`**（算術右移寫 `$signed(op_a) >>> op_b[4:0]`）。
  * `LUI` 直接輸出 `imm_u`；`AUIPC` 輸出 `PC + imm_u`。

* **控制轉移（`JAL` / `JALR` / Branch）**
  * **`JAL`**：`Next PC = PC + imm_j`，寫回 `rd = PC + 4`。
  * **`JALR`**：`Next PC = {alu_out[31:1], 1'b0}`（**強制清零 LSB**），寫回 `rd = PC + 4`。
  * **6 條 Branch**：共用 `opcode = 7'b1100011`，`funct3[0]` 決定正反條件（`0` 為原條件、`1` 為相反條件）；`BLT`/`BGE` 須加 `$signed()`。

* **Load / Store（5 條 Load ＋ 3 條 Store）**
  * 有效位址共用主 ALU 計算 `rs1 + imm`。
  * `funct3[1:0]` 決定寬度（`00`=1B、`01`=2B、`10`=4B）；Load 的 `funct3[2]` 決定擴充方式（`0`=Sign-Extend、`1`=Zero-Extend）。
  * `SB`/`SH`/`SW` 須依 `addr[1:0]` 產生 4-bit **Byte Enable（`wstrb`）** 遮罩，避免覆寫相鄰 byte。

* **`NOP` / `FENCE` / `HINT`**
  * 標準 **`NOP`** 為 `ADDI x0, x0, 0`（機器碼 **`32'h0000_0013`**），**切勿用 `32'h0000_0000` 取代**（全 `0` 為非法指令）。
  * 單核循序實作中，`FENCE` 直接當 `NOP` 處理；`HINT`（多數為 `rd = x0`）靠硬體鎖死 `x0 = 0` 自然無視。
