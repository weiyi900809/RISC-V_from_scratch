# RV32I 五級 Pipeline 處理器實作：兩天核心觀念複習計畫

> **白算盤（Patterson & Hennessy）第 4 章 × UC Berkeley CS61C × RISC-V 官方規格書對照手冊**

這份兩天複習表已將 **白算盤（Patterson & Hennessy）第 4 章**、**UC Berkeley CS61C 官方線上筆記（含互動方塊圖）** 與 **RISC-V 官方規格書** 全部一對一對齊好。照著步驟由上往下讀、邊讀邊畫，兩天就能產出寫 Verilog 所需的完整架構圖。

---

## 一、兩天複習總覽表

| 時段 | 複習主題 | 白算盤（MIPS 第 5 版） | 直接對照的 RISC-V 線上資源 | 該階段產出 |
| :--- | :--- | :--- | :--- | :--- |
| **Day 1 上午** | RV32I 指令格式與立即數排列 | 略過（改看官方手冊）<br>※ 個人精簡 PDF p.11–22、p.28–30 | RV32I 規格 / 指令編碼總表 / CS61C Green Card | 手寫 6 種格式與 `ImmGen` 拼接規則 |
| **Day 1 下午** | 單週期 Datapath 與控制訊號 | 4.3 Building a Datapath<br>4.4 Simple Implementation | CS61C Single-Cycle Datapath（8.1～8.3） | 紙上畫出「RV32I 單週期方塊圖 ＋ 控制訊號表」 |
| **Day 2 上午** | 五級 Pipeline 切分與管線暫存器 | 4.5 Pipelining Overview<br>4.6 Pipelined Datapath & Control | CS61C 5-Stage Pipeline | 切出 4 組管線暫存器的欄位清單 |
| **Day 2 下午** | Data Hazard（Forwarding / Stall）與 Control Hazard（Flush） | 4.7 Data Hazards<br>4.8 Control Hazards | CS61C Data Hazards / Control Hazards | 紙上完成「RV32I 五級 Pipeline 完整方塊圖」 |

> **註**：如果你的課本是 RISC-V 版第 2 版，4.5 為多週期、五級 Pipeline 會從 4.6～4.8 開始，直接對照章節英文標題即可。搭配個人切分好的 30 頁精簡版規格書（`riscv-unprivileged_cut_by_weiyi.pdf`）時，核心精讀為 p.11–22，寫 Decoder 查表則翻 p.28–30。

---

## 二、Day 1：摸熟 RV32I 規格 ＋ 畫出單週期架構圖

### Step 1：把 RV32I 指令編碼與 `ImmGen` 搞清楚（約 1.5 小時）

打開 **CS61C Reference Card（PDF）** 當桌面速查表，細節再翻 **RV32I 官方規格書**（個人精簡 PDF p.11–22）與 **RV32I 編碼總表**（個人精簡 PDF p.28–30），這一步只需確認 4 件事：

* **暫存器規則**：32 顆 32-bit 暫存器（`x0`～`x31`），其中 `x0` 在硬體上強制永遠為 `0`，寫入 `x0` 不得生效。
* **6 種指令格式（R / I / S / B / U / J）**：確認 `opcode[6:0]`、`rd[11:7]`、`funct3[14:12]`、`rs1[19:15]`、`rs2[24:20]`、`funct7[31:25]` 的固定腳位，並把 I / S / B / U / J 五種被打散的立即數位元怎麼拼成 32-bit Sign-Extended 數值抄在紙上。
* **特殊指令行為**：
  * `SLLI` / `SRLI` / `SRAI` 的位移量看低 5 位元，右移類型（邏輯或算術）看 `inst[30]`（算術右移在 Verilog 中須使用 `$signed(op_a) >>> op_b[4:0]`）。
  * `LUI` 把 20-bit 立即數放高 20 位、低 12 位補零；`AUIPC` 再多加上當下指令的 `PC`。
  * `LB` / `LH` / `LW` 讀取後要做號數擴充，`LBU` / `LHU` 做零擴充；`SB` / `SH` / `SW` 只寫入 `rs2` 的低 8 / 16 / 32 位元（需透過 4-bit Byte Enable 遮罩避免覆寫相鄰位元組）。
* **暫時跳過**：`FENCE`、`ECALL`、`EBREAK` 與 CSR 指令在第一版單週期可先不做。

#### 速查參考：`ImmGen` 五種立即數 Verilog 拼接公式（手寫後對照用）
```verilog
imm_i = {{20{inst[31]}}, inst[31:20]};
imm_s = {{20{inst[31]}}, inst[31:25], inst[11:7]};
imm_b = {{19{inst[31]}}, inst[31], inst[7], inst[30:25], inst[11:8], 1'b0};
imm_u = {inst[31:12], 12'b0};
imm_j = {{11{inst[31]}}, inst[31], inst[19:12], inst[20], inst[30:21], 1'b0};
```

---

### Step 2：複習單週期 Datapath 元件與流向（約 2 小時）

翻開課本 **4.3 節**，同時點開 **CS61C Single-Cycle Datapath** 筆記（一路讀完左側目錄 8.1 與 8.2，最後用 Summary 總結頁對照完整圖），確認每個硬體方塊怎麼接：

* **指令擷取迴路**：`PC` 接 `IMEM` 讀出 32-bit 指令，同時算 `PC + 4`，並預留 MUX 切回跳轉目標位址（Branch / `JAL` / `JALR`）。
* **運算資料路徑**：`RegFile`（2 讀 1 寫）配 `ImmGen`，進入 ALU 前 **A 輸入**加一顆 MUX（選 `rs1` 或 `PC`，供 `AUIPC` 與分支位址用）、**B 輸入**加一顆 MUX（選 `rs2` 或 `imm`）。
* **分支比較器（Branch Comparator）**：確認要用獨立比較器還是共用 ALU 來處理 6 種條件分支（`BEQ`/`BNE`/`BLT`/`BGE`/`BLTU`/`BGEU`），並區分有號與無號比較。
* **寫回多工器（WB MUX）**：至少切三路——`ALUOut`、`DMEM Read Data`、`PC + 4`（給 `JAL` / `JALR` 存回傳位址用）。

---

### Step 3：畫出單週期控制訊號表（約 1.5 小時）

對照課本 **4.4 節** 與 CS61C 筆記的 **8.3 Single-Cycle CPU Control**，將所有控制線填入下表：

| 指令類型 | `PCSel` | `ImmSel` | `RegWEn` | `ASel` | `BSel` | `ALUSel` | `MemRW` | `WBSel` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **R-type** | | | | | | | | |
| **I-ALU** | | | | | | | | |
| **Load** | | | | | | | | |
| **Store** | | | | | | | | |
| **Branch** | | | | | | | | |
| **JAL** | | | | | | | | |
| **JALR** | | | | | | | | |
| **LUI** | | | | | | | | |
| **AUIPC** | | | | | | | | |

> **Day 1 驗收標準**：不看電腦，拿一張 A4 紙憑記憶畫出「RV32I 單週期 Datapath」，並用手指隨便挑三條指令（建議挑 `LW`、`BEQ`、`JALR`）從 PC 一路追蹤到寫回，確認每顆 MUX 選擇訊號都接得起來。

---

## 三、Day 2：升級五級 Pipeline ＋ 吃透所有 Hazard

### Step 4：切開五級管線與管線暫存器（約 2 小時）

翻開課本 **4.5～4.6 節**，對照 **CS61C 5-Stage Pipeline** 筆記（裡面的互動圖可以直接切換單週期與五級管線對比），把四道「牆」補進昨天的單週期圖裡：

| 管線暫存器 | 必須暫存的資料欄位 | 必須傳遞的控制訊號 |
| :--- | :--- | :--- |
| **`IF / ID`** | `PC`、`PC + 4`、`inst` | （於 ID 階段進行解碼） |
| **`ID / EX`** | `PC`、`PC + 4`、`rdata1`、`rdata2`、`imm`、`rs1`、`rs2`、`rd` | EX / MEM / WB 控制訊號 |
| **`EX / MEM`** | `PC + 4`、`ALUOut`、`rdata2`（給 Store 用）、`rd` | MEM / WB 控制訊號 |
| **`MEM / WB`** | `PC + 4`、`ALUOut`、`MemData`、`rd` | WB 控制訊號 |

* **寫 Verilog 時的實務微調**：CS61C 教學圖為了簡化說明，把整條 32-bit `inst` 一路往下傳到 WB；你畫自己的 RTL 架構圖時，在 ID 階段就把控制訊號解碼完，後面各級只傳該級還用得到的控制訊號、5-bit `rd`（以及 Forwarding 所需的 `rs1`/`rs2`），這樣面積最省、也最符合真實 DE 寫法。

---

### Step 5：複習 Data Hazard、RegFile 讀寫衝突與 Forwarding（約 2 小時）

翻開課本 **4.7 節**，搭配 **CS61C Intro to Hazards** 與 **Data Hazards** 筆記，重點搞定三件事：

* **WB 與 ID 同拍存取同一暫存器**：確認你的 RegFile 要採用「前半拍寫、後半拍讀」或直接在 RegFile 內做組合邏輯 Bypass（當 `RegWrite && (rd != 0) && (rd == rs1)` 時直接輸出寫入資料），先解決距離 3 拍的結構／資料衝突。
* **EX-to-EX 與 MEM-to-EX Forwarding**：在 EX 階段的兩個輸入端加上 3-to-1 Forwarding MUX，自己寫出兩條精確判斷式：
  * **EX Hazard（最高優先）**：`EX_MEM.RegWrite && (EX_MEM.rd != 0) && (EX_MEM.rd == ID_EX.rs1)`（`rs2` 同理）。
  * **MEM Hazard（次優先）**：`MEM_WB.RegWrite && (MEM_WB.rd != 0) && (MEM_WB.rd == ID_EX.rs1)`，且沒有同時命中 EX Hazard。
* **容易漏掉的 Store Forwarding**：如果 `ADD x1, x2, x3` 後面接 `SW x1, 0(x4)`，`rs2` 是要寫入記憶體的資料，一樣要靠 Forwarding MUX 把正確的 `x1` 救回來再送進 `EX/MEM` 的寫入資料暫存器。

---

### Step 6：複習 Load-Use Stall 與 Control Hazard Branch Flush（約 2 小時）

翻開課本 **4.7 後半～4.8 節**，對照 **CS61C Data Hazards 後半段** 與 **Control Hazards** 筆記，畫出 Hazard Detection Unit 的控制線：

* **Load-Use Hazard（必須 Stall 1 拍）**：
  * **觸發條件**：`ID_EX.MemRead && (ID_EX.rd != 0) && ((ID_EX.rd == IF_ID.rs1) || (ID_EX.rd == IF_ID.rs2))`
  * **硬體動作**：拉低 `PCWrite`（鎖住 PC）、拉低 `IF_ID_Write`（鎖住 `IF/ID`）、把送進 `ID/EX` 的控制訊號清零（塞入 1 個 NOP Bubble）。
* **Control Hazard（Branch / Jump Flush）**：
  * **策略**：第一版固定採用 **Predict Not Taken**——平常都照順序抓 `PC + 4`，等確認跳轉成立時再把錯抓進來的指令清成 NOP。
  * **特別注意講義差異**：CS61C 筆記示範的是「在 MEM 階段才決定跳轉，因此要 Flush `IF`/`ID`/`EX` 共 3 道指令」；但實務上標準五級管線通常在 **EX 階段**就算出分支結果與目標位址並直接改寫 PC，只需 Flush `IF/ID` 與 `ID/EX` 共 2 道指令，效能較好且不需要把分支比較往前提早到 ID 造成額外 ID Forwarding。你畫圖時直接選定「**EX 階段決定跳轉、Flush 2 拍**」即可。

> **Day 2 驗收標準**：拿一張新的 A4 紙畫出「RV32I 五級 Pipeline 完整方塊圖」，並確認上面清楚標出 **4 條跨級回頭線**（WB 回寫 RegFile、`EX/MEM` 與 `MEM/WB` 兩條 Forwarding 線、EX 分支目標回 PC），以及 **Stall（鎖 PC 與 `IF/ID`、清 `ID/EX`）** 與 **Flush（清 `IF/ID` 與 `ID/EX`）** 訊號各自接到哪裡。

---

## 四、兩天進度檢核表與 Day 3 銜接

| 完成 | 階段 | 核心檢核項目 |
| :---: | :--- | :--- |
| ☐ | **Day 1 - Step 1** | 確認 `x0` 規則、6 種指令格式與 5 種 `ImmGen` 拼接公式，釐清特殊指令行為 |
| ☐ | **Day 1 - Step 2** | 畫出單週期 Datapath 方塊圖（含 ALU A/B MUX、Branch Comparator、WB MUX） |
| ☐ | **Day 1 - Step 3** | 填完單週期控制訊號表，並用手指追蹤 `LW` / `BEQ` / `JALR` 通過整條資料路徑 |
| ☐ | **Day 2 - Step 4** | 將單週期切開為五級 Pipeline，定義好 `IF/ID`、`ID/EX`、`EX/MEM`、`MEM/WB` 欄位 |
| ☐ | **Day 2 - Step 5** | 設計 RegFile Bypass、EX/MEM Forwarding 判斷邏輯與 Store Forwarding 路徑 |
| ☐ | **Day 2 - Step 6** | 畫出 Hazard Detection Unit（Load-Use Stall 1 拍）與 EX 階段跳轉 Flush 2 拍控制線 |

> **下一步（Day 3 開工）**：兩天畫完「RV32I 單週期 Datapath」與「五級 Pipeline 完整方塊圖」這兩張紙本圖後，第 3 天就可以直接關掉講義，照自己的圖切 Verilog 檔案開寫單週期版本，並透過 Vivado / iverilog 搭配 `riscv-tests` 進行驗證。