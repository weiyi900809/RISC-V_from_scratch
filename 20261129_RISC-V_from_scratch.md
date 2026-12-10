## CS61C 單週期處理器導論：寫 RTL 前的 5 個核心硬體思維

---

### 1. 硬體天生是並行的（Hardware is Parallel）
* 軟體是一行一行執行，但硬體裡**所有邏輯閘都是同時運作的**。
* 在單週期 CPU 裡，一個時脈週期內，組合邏輯在資料還沒傳到位之前可能會算出「垃圾值（garbage）」，但沒關係——只要在**下一個時脈正緣到來前（滿足 Setup Time）**全部穩定下來即可。

---

### 2. Datapath（資料路徑）vs. Control（控制單元）
CPU 內部切成兩大塊（兩者底層都是由組合邏輯＋暫存器組成）：
* **Datapath（肌肉／國際太空站）**：真正搬運、計算資料的硬體方塊（如 PC、RegFile、ALU、MUX、Memory）。
* **Control（大腦／地面控制中心）**：負責看指令，並送出控制訊號（例如 MUX 要選哪一路、ALU 要做加法還是減法、要不要寫入暫存器／記憶體）來指揮 Datapath。

---

### 3. 單週期處理器的運作節奏
CPU 只有兩種元件：**狀態元件（State Elements，如 PC、RegFile、Memory）** 與 **組合邏輯（Combinational Logic，如 ALU、MUX）**。
* **週期中**：狀態元件吐出舊值 → 經過一堆組合邏輯運算 → 結果傳到下一個狀態元件的輸入端 `D` 等待。
* **下一個時脈正緣（Rising Edge）**：所有狀態元件**同時鎖存更新**，接著直接進入下一條指令的週期。

---

### 4. 為什麼要拆成 5 個步驟（而不是做一個超大 FSM）？
如果把每條指令都做成獨立的邏輯區塊再用 MUX 選，電路會大到爆炸；因為不同指令其實共用大部分硬體，所以拆成 **5 個模組化步驟（Phases）**：

1. **IF（Instruction Fetch）**：用 PC 去 IMEM 抓指令，並算出 `PC + 4`。
2. **ID（Instruction Decode）**：解碼指令位元，並從 RegFile 讀出暫存器數值。
3. **EX（Execute）**：用 ALU 進行運算（算數值、算記憶體位址、或算分支）。
4. **MEM（Memory Access）**：從 DMEM 讀資料（Load），或準備寫資料進 DMEM（Store）。
5. **WB（Write Back）**：把結果寫回 RegFile。

* **不是每條指令都用滿 5 步**：例如 R-type 不用 MEM、Store 不用 WB。
* **資料流向**：大致上由**左到右**流過這 5 步，但有 **2 個「由右往左回頭」的例外**：
  1. **WB 寫回 RegFile**（結果往回寫進中間的 RegFile）。
  2. **PC 更新**（分支／跳轉目標位址往回拉到最左邊的 PC）。
  > *註：這兩條回頭線在單週期沒問題，但到了 Pipeline 就會變成 Data Hazard 與 Control Hazard 的來源。*

---

### 5. 寫 Verilog 必看的 3 個細節（藏在頁尾與註腳）
* **Phase vs. Stage**：單週期裡這 5 步都在「同一拍」內跑完，叫 **5 Phases**；之後切開成管線、每步佔 1 拍，才叫 **5 Stages**。
* **註腳 2 & 3（對應 RTL 寫法）**：
  * 嚴格來說，**Store 寫進 DMEM** 與 **WB 寫回 RegFile**，在週期內只是先把資料與位址準備好（Setup）放在輸入端，**真正寫進去的那一瞬間，是發生在「下一個時脈正緣」**。
* **單週期的致命缺點**：時脈週期（Clock Period）必須拉長到**遷就最慢的那條指令（通常是 `LW`，因為它 5 步全走完）**，所以效能很差，這也是後面要學 Pipeline 的原因。




--------
--------





## 單週期 RV32I 的 4 個核心狀態元件（State Elements）

> **整頁最關鍵的硬體觀念**：為了讓一條指令在 1 個時脈週期內跑完，這幾個元件的**「讀取（Read）」全部當作組合邏輯**，只有**「寫入（Write）」才看時脈正緣（`posedge clk`）**。

---

### 1. Program Counter（PC，程式計數器）
* **本質**：一顆 32-bit 暫存器，存放「目前正在執行的指令位址」。
* **行為**：
  * **讀取**：隨時穩定輸出目前的 PC 值。
  * **寫入**：**時脈正緣觸發**。當 Write Enable 為 `1` 時，在 `posedge clk` 更新為新的 PC 值（經過 `clk-to-q` 延遲後輸出）。

---

### 2. Register File（RegFile，暫存器檔）
* **本質**：包含 32 顆 32-bit 暫存器（`x0`～`x31`），支援 **2 讀 1 寫（2R1W）**。
* **腳位一覽**：
  * **輸入**：`rs1` (5-bit)、`rs2` (5-bit)、`rd` (5-bit)、`wdata` (32-bit)、`RegWEn` (1-bit)、`clk` (1-bit)
  * **輸出**：`rdata1` (32-bit)、`rdata2` (32-bit)
* **行為（寫 Verilog 重點）**：
  * **讀取（純組合邏輯）**：**不看 `clk`，也不看 `RegWEn`**。只要 `rs1`、`rs2` 一改變，經過存取延遲後 `rdata1`、`rdata2` 就會立刻吐出對應暫存器的值。
  * **寫入（同步觸發）**：只有在 **`posedge clk`** 且 **`RegWEn == 1`** 時，才會把 `wdata` 寫進 `R[rd]`。（實作時務必加保護：`rd != 5'd0`，確保 `x0` 永遠是 `0`。）

#### 補充：什麼是「2 讀 1 寫（2R1W）」？
指的是**在同一個 Clock Cycle 內，RegFile 可以「同時讀出 2 顆暫存器的值」，並且「寫入 1 顆暫存器」**。

* **為什麼 RISC-V 需要 2 讀 1 寫？**
  以最基本的 R-type 指令 `add x3, x1, x2`（`x3 = x1 + x2`）為例：
  * **同時 2 讀**：必須在 ID 階段**同時**讀出 `x1`（`rs1` → `rdata1`）與 `x2`（`rs2` → `rdata2`）送進 ALU，否則單讀埠得花 2 拍。
  * **同時 1 寫**：ALU 算完的結果在週期末尾（下一個 `posedge clk`）寫回 `x3`（透過 `rd`、`wdata`、`RegWEn`）。
* **硬體（SystemVerilog）實作長相**：
  ```systemverilog
  logic [31:0] regs [0:31]; // 32 顆 32-bit 暫存器

  // 【2 讀】：兩組完全獨立的組合邏輯讀取，互不干擾
  assign rdata1 = (rs1 == 5'd0) ? 32'd0 : regs[rs1];
  assign rdata2 = (rs2 == 5'd0) ? 32'd0 : regs[rs2];

  // 【1 寫】：一組同步寫入，只在 posedge clk 且 RegWEn=1 時生效
  always_ff @(posedge clk) begin
      if (RegWEn && (rd != 5'd0))
          regs[rd] <= wdata;
  end
  ```
* **硬體代價與 Pipeline 延伸**：
  * 每多開 1 個讀埠，硬體上就要多長出一顆 32-bit 寬的 **32-to-1 MUX**，因此通常只開剛好夠用的 2 個讀埠。
  * 在**五級 Pipeline** 中，同一拍內「第 1 條指令在 WB 做 1 寫」與「第 4 條指令在 ID 做 2 讀」會同時發生，靠獨立的讀寫埠才能不撞車（同暫存器讀寫衝突則靠 RegFile Bypass 解決）。

---

### 3. DMEM（Data Memory，資料記憶體）
* **為什麼要拆成 IMEM 和 DMEM 兩塊記憶體？**
  因為在**單週期**架構裡，同一拍內「IF 要讀指令」且「MEM 可能要 Load/Store 資料」，若只有一塊單埠記憶體會撞車，所以拆成兩塊（在真實 CPU 裡對應 **L1i 指令快取**與 **L1d 資料快取**）。
* **腳位一覽**：
  * **輸入**：`addr` (32-bit)、`wdata` (32-bit)、`MemRW` (1-bit：`0` 讀 / `1` 寫)、`clk` (1-bit)
  * **輸出**：`rdata` (32-bit)
* **行為**：
  * **讀取（純組合邏輯）**：當 `MemRW == 0` 且 `addr` 有效時，直接輸出該位址的資料。
  * **寫入（同步觸發）**：在 **`posedge clk`** 且 **`MemRW == 1`** 時，將 `wdata` 寫入 `addr`。
  > *註：此階段先假設每次都讀寫完整 32-bit word；實作 `LB/LH/SB/SH` 時會再擴充成 Partial Load/Store。*

---

### 4. IMEM（Instruction Memory，指令記憶體）
* **本質**：**唯讀（Read-Only）**記憶體，專門給 IF 階段抓指令用（假設程式已預先載入）。
* **腳位一覽**：
  * **輸入**：`addr` (32-bit，接 PC)
  * **輸出**：`inst` (32-bit，吐出指令)
* **行為**：**完全不接 `clk`**，純粹像一塊組合邏輯，給 `addr` 就直接吐出 `inst`。

---

### 總結對照表（寫 Verilog 時直接照表切 `always_comb` / `always_ff`）

| 元件 | 讀取（Read）方式 | 寫入（Write）方式 | 需要接 `clk` 嗎？ |
| :--- | :--- | :--- | :--- |
| **PC** | 隨時輸出 | `posedge clk` 更新 | 要 |
| **RegFile** | **非同步（組合邏輯）** | `posedge clk` 且 `RegWEn == 1` | 要（僅寫入用） |
| **DMEM** | **非同步（組合邏輯）** | `posedge clk` 且 `MemRW == 1` | 要（僅寫入用） |
| **IMEM** | **非同步（組合邏輯）** | 唯讀（不寫入） | **不需要** |




-----
-----

## R-Type Datapath 與 ALU 設計（漸進式建構）

> **建構思路**：採取**「漸進式建構（Iterative Build）」**的方法，把狀態元件用線連起來——從只能跑 `add` 的極簡 CPU 開始，一路擴充到支援所有 **R-Type 指令與完整的 ALU 設計**。

---

### 1. 從最簡單的「只會做 `add` 的處理器」開始
因為 `add` 不會存取記憶體，這階段先暫時把 **DMEM 拔掉**，只留 `PC`、`IMEM`、`RegFile` 和一顆加法器。追蹤 `add rd, rs1, rs2` 在一個週期內的 5 步流向：

1. **IF（抓指令）**：
   * `posedge clk` 後，`PC` 輸出當前位址給 `IMEM`，`IMEM` 吐出 32-bit `inst`。
   * 同時 `PC` 拉一條線進一顆專門的 **`+4` 加法器**，算好 `PC + 4` 接回 `PC` 的輸入端，等下一個時脈正緣更新。
2. **ID（解碼＋讀暫存器）**：
   * 直接把 `inst` 的固定位元切出來接進 `RegFile`：
     * `inst[11:7]` → `rd`
     * `inst[19:15]` → `rs1`
     * `inst[24:20]` → `rs2`
     > *註：原文寫 `inst[7:11]` 是 CS61C 慣用的反向標法，寫 Verilog 時一律要寫成 `[11:7]`。*
   * `RegFile` 立刻（組合邏輯）吐出 `rdata1` 和 `rdata2`。
3. **EX（執行）**：`rdata1` 與 `rdata2` 送進加法器算出 `A + B`。
4. **MEM（記憶體）**：`add` 用不到，直接跳過。
5. **WB（寫回）**：把加法器結果接回 `RegFile` 的 `wdata`，並把 `RegWEn` 設為 `1`。等下一個 `posedge clk` 到來前滿足 Setup/Hold Time，就把結果鎖存進 `R[rd]`。

---

### 2. 擴充支援 `add` 與 `sub`：引入 Control Logic
`sub` 的資料路徑和 `add` 幾乎一模一樣，差別只在 ALU 要做減法。這時就要正式加入 **Control Logic（控制單元）**：

* **輸入**：32-bit `inst`。
* **輸出**：`RegWEn`（設為 `1`）與 **`ALUSel`**（決定 ALU 做加法還是減法）。
* **硬體怎麼分辨 `add` 和 `sub`？**
  兩者的 `opcode` 和 `funct3` 完全相同，差別只在 `funct7` 中的第 30 位元——**`inst[30] == 0` 是 `add`，`inst[30] == 1` 是 `sub`**。

---

### 3. 擴充到完整 R-Type 與 ALU 設計
只要把加法器升級成完整的 **ALU**，並讓 Control Logic 依據 `inst` 輸出對應的 `ALUSel`，就能支援所有 R-Type 指令。

#### ALU 腳位定義
* **輸入**：`A` (32-bit)、`B` (32-bit)、`ALUSel` (4-bit)
* **輸出**：`ALUResult` (32-bit)

#### ALU 在完整 RV32I 中身兼的 5 種任務
1. **R-Type**：暫存器對暫存器的算術與邏輯運算。
2. **I-Type**：暫存器對立即數的運算。
3. **Load / Store**：計算記憶體位址（`Base + Immediate`）。
4. **Branch / Jump**：計算 PC 相對跳轉位址（`PC + Immediate`）。
5. **U-Type**：處理高位立即數（`LUI` 直接讓 `B` 通道直通輸出）。

---

### 4. 寫 Verilog 實作 ALU 的 4 個關鍵筆記
1. **`ALUSel` 編碼可以自訂**：RISC-V ISA 規格書**不會規定** `add` 一定要是 `ALUSel = 0`，這完全是硬體工程師自己訂的（在 Verilog 用 `localparam` 定義即可）。
2. **移位指令只看 `B[4:0]`**：`sll`、`srl`、`sra` 最多只移 31 位，所以移位量一律只取輸入 `B` 的低 5 位元。
3. **記得留一個 `PASS_B` 模式（原文叫 `bsel`）**：讓 `ALUResult = B`，這是為了後面實作 `LUI` 時，能直接把 `imm_u` 送過 ALU 寫回暫存器。
4. **乘法指令（`mul` / `mulh` / `mulhu`）可先跳過**：CS61C 專案多加了這三個指令，但它們屬於 **RV32M（乘法擴充）**，不在基本 **RV32I** 範圍內；第一版 RV32I 處理器不需要做乘法器。
   > *附帶觀念：兩個 32-bit 相乘結果是 64-bit，所以才分取低 32 位元的 `mul` 與取高 32 位元的 `mulh` / `mulhu`。*
   
   
-------
-------





## Supporting Immediates（支援立即數與 `ImmGen` 設計）

> **建構思路**：延續上一節的 R-Type 資料路徑，只需額外加入 **2 個組合邏輯方塊**，就能讓處理器支援 **I-Type 立即數運算（從 `addi` 開始）**，並為後續所有帶立即數的指令打好基礎。

---

### 1. 從 R-Type 擴充支援 `addi`：新增 2 個方塊
`addi rd, rs1, imm` 要更新的狀態元件跟 R-Type 完全一樣（`PC = PC + 4`、`R[rd] = R[rs1] + imm`），差別只在 **ALU 的輸入 B 不再是 `rdata2`，而是指令裡的立即數 `imm`**。

沿用原本的 `PC`、`IMEM`、`RegFile` 和 `ALU`，新增兩個組合邏輯方塊：
1. **`BSel` 多工器（2-to-1 MUX）**：插在 ALU 的 `B` 輸入端前面。
   * `BSel = 0`：選 `rdata2`（給 R-Type 用）。
   * `BSel = 1`：選 `imm`（給 `addi` 等立即數指令用）。
2. **`ImmGen`（Immediate Generator，立即數產生器）**：純組合邏輯，吃進 32-bit `inst`，根據控制訊號 `ImmSel` 拼出 32-bit 的 `imm`。

---

### 2. 追蹤 `addi` 的 5 步流向（與重要硬體觀念）
1. **IF**：`PC` 讀 `IMEM` 拿 `inst`，同時算 `PC + 4`。
2. **ID**：
   * `RegFile` 讀出 `R[rs1]`，並把 `rd` 準備好。
   * `ImmGen` 抓取 `inst[31:20]` 做符號擴充（Sign-Extend）成 32-bit `imm`。
   * **Control Logic 設定**：`ImmSel = I-type`、`RegWEn = 1`、`BSel = 1`、`ALUSel = Add`。
3. **EX**：因為 `BSel = 1`，ALU 收到 `R[rs1]` 與 `imm`，算出 `R[rs1] + imm`。
4. **MEM**：用不到，跳過。
5. **WB**：將 ALU 結果接回 `RegFile` 的 `wdata`，在下一個 `posedge clk` 寫入 `R[rd]`。

> **硬體重要觀念：`RegFile` 其實還是在讀 `rs2`！**
> 因為 `RegFile` 的讀取是純組合邏輯，沒辦法「關掉」。跑 `addi` 時，`inst[24:20]`（其實是立即數的一部分）一樣會送進 `RegFile` 的 `rs2` 並吐出一個無意義的 `rdata2`；但因為 **`BSel = 1`**，MUX 直接忽略了 `rdata2`，所以完全不影響結果。

---

### 3. `ImmGen`（立即數產生器）設計細節
* **腳位定義**：
  * **輸入**：`inst` (32-bit)、`ImmSel` (3-bit，由 Control Logic 控制)
  * **輸出**：`imm` (32-bit)
* **支援 5 種格式**（`ImmSel` 編碼可自訂，CS61C 預設如下）：
  * `3'b000`：**I-Type**
  * `3'b001`：**S-Type**
  * `3'b010`：**B-Type**
  * `3'b011`：**U-Type**
  * `3'b100`：**J-Type**
* **實作重點**：所有立即數輸出都是 **32-bit 且做好 Sign-Extension**（高位補 `inst[31]`）。寫 Verilog 時直接用 `always_comb` 搭配 `case (ImmSel)` 與位元拼接 `{}` 即可完成。

---

### 4. 寫 Verilog 實作 `ImmGen` 的 3 個省事技巧
1. **移位立即數（`slli` / `srli` / `srai`，原文稱 I*-type）不用另外做格式**：直接當成一般 **I-Type** 處理就好，因為 ALU 做移位時只會看 `B[4:0]`，高位就算有 `inst[30]` 也會被 ALU 自動忽略。
2. **U-Type（`lui` / `auipc`）直接在 `ImmGen` 裡左移 12 位**：直接拼成 `{inst[31:12], 12'b0}`，這樣後面的 Datapath 就不需要額外再放一顆移位器。
3. **B-Type 與 J-Type 最低位元固定補 `1'b0`**：因為 RISC-V 指令位址至少是 2-byte 對齊，指令裡省掉了 bit 0，`ImmGen` 拼接時記得補回 `1'b0`。





-------
-------




## Supporting Loads and Stores（DMEM 接入與 Partial Load / Store）

> **核心重點**：正式將 **DMEM（資料記憶體）** 接回 Datapath，支援 **Load（I-Type）** 與 **Store（S-Type）**，並掌握寫 Verilog 實作 `lb/lh/sb/sh` 必備的 **Partial Load / Store（位元組遮罩與對齊處理）**。

---

### 1. 接回 DMEM：只需多加 1 顆 `WBSel` MUX
Load 和 Store 都會用到 **MEM 階段**，且兩者計算記憶體位址的公式都是 `R[rs1] + imm`，可直接沿用原本的 `ALU` 與 `ImmGen`，唯一新增的元件是放在寫回前的 **`WBSel` 多工器**：

* **`WBSel` MUX（決定寫回 `RegFile` 的來源）**：
  * 選 **`ALUOut`**：給 R-Type 與 I-Type 算術／邏輯指令用。
  * 選 **`DMEM rdata`**：給 Load 指令用（CS61C 預設 `WBSel = 0` 選 DMEM、`1` 選 ALU）。

---

### 2. 追蹤 Load（`lw`）與 Store（`sw`）的資料流與控制訊號

#### Load（`lw`，I-Type）
讀 1 個暫存器 `rs1`＋立即數，算位址去 DMEM 讀資料，最後寫回 `rd`：
* **IF**：讀 `inst`，算 `PC + 4`。
* **ID**：讀 `R[rs1]`，`ImmGen` 產出 I-Type `imm`。
* **EX**：`BSel = 1`、`ALUSel = Add`，算出 `addr = R[rs1] + imm`。
* **MEM**：`MemRW = Read (0)`，DMEM 吐出該位址的 32-bit 資料。
* **WB**：`WBSel` 選 DMEM 輸出，`RegWEn = 1`，在下一個 `posedge clk` 寫進 `R[rd]`。

#### Store（`sw`，S-Type）
讀 2 個暫存器（`rs1` 當基底位址、`rs2` 當要存的資料）＋立即數，寫進 DMEM，**不寫回 RegFile**：
* **硬體改動**：不需要加新方塊，只需把 `ImmGen` 升級支援 S-Type，並把 `RegFile` 的 **`rdata2` 直接拉一條線接到 `DMEM` 的 `wdata`**。
* **控制訊號**：`ImmSel = S-type`、`RegWEn = 0`、`BSel = 1`、`ALUSel = Add`、`MemRW = Write (1)`。
* **Don't Care（`*`）觀念**：因為 `RegWEn = 0`（不寫暫存器），所以 **`WBSel` 設 `0` 或 `1` 都無所謂**，在控制表上記作 `*`。

---

### 3. Partial Load & Store（實作 `lb/lh/sb/sh` 的核心機制）
真實硬體與 Verilog 實作中，DMEM 每次都是以 **4-byte（1 個 32-bit Word）為單位對齊存取**：

* **Word-aligned DMEM 規則**：無論輸入什麼位址，DMEM 都會自動把最低 2 位元 `addr[1:0]` 歸零（往下對齊到 4 的倍數），一次讀寫該 Word 的 4 個 byte（例如給位址 `19`，DMEM 會去存取 `16~19`）。
* **不跨界假設**：RV32I 標準假設單次存取不會跨過 4-byte 邊界（`lw/sw` 尾數必為 `00`；`lh/lhu/sh` 尾數為 `00/01/10`；`lb/lbu/sb` 任意位址皆可）。

#### A. Partial Load（從讀出來的 32-bit 裡「切」出目標資料）
DMEM 永遠先吐出完整的 32-bit `DataFromMem`，接著由 **Partial Load 組合邏輯**根據指令類型與 **`MemAddress[1:0]`** 決定切哪幾位，並做 **Sign-Extension**（若是 `lbu`/`lhu` 則做 Zero-Extension）：

| 指令 | `MemAddress[1:0]` | 擷取區間與擴充方式 |
| :--- | :---: | :--- |
| **`lb`** | `00` / `01` / `10` / `11` | 依序切 `[7:0]`、`[15:8]`、`[23:16]`、`[31:24]` 後 SignExt |
| **`lh`** | `00` / `01` / `10` | 依序切 `[15:0]`、`[23:8]`、`[31:16]` 後 SignExt |
| **`lw`** | `00` | 直接輸出完整 32-bit `DataFromMem` |

#### B. Partial Store（把資料「移」到對應位置 ＋ 產生 4-bit Write Mask）
`sb` 和 `sh` 要存的資料永遠放在 `rs2` 的最低 8 位或 16 位。寫進 DMEM 前，**Partial Store 組合邏輯**要做兩件事：
1. **資料移位對齊（`DataToMem`）**：依照 `MemAddress[1:0]` 把 `DataFromReg[7:0]` 或 `[15:0]` 移到對應的 byte 欄位（其餘不寫入的 byte 補 `0`）。
2. **產生 4-bit 寫入遮罩（`MemWriteMask` / Byte Enable）**：每個 bit 控制對應的 1 個 byte，`1` 代表寫入、`0` 代表保持原值不覆寫。

| 指令 | `MemAddress[1:0]` | `DataToMem` 擺放位置 | `MemWriteMask` |
| :--- | :---: | :--- | :---: |
| **`sb`** | `00` / `01` / `10` / `11` | 移到 byte 0 / 1 / 2 / 3 | `0001` / `0010` / `0100` / `1000` |
| **`sh`** | `00` / `10` | 移到 byte `[1:0]` / `[3:2]` | `0011` / `1100` |
| **`sw`** | `00` | 完整 32-bit 直接輸出 | `1111` |

* **寫 Verilog 必記保護條件**：只要當前指令**不是 Store（`MemWEn == 0`）**，務必把 **`MemWriteMask` 強制設為 `4'b0000`**，才不會誤改記憶體內容。



-------
-------





## Supporting Branches（支援條件分支與 Branch Comparator）

> **核心重點**：分支指令（B-Type：`beq`、`bne`、`blt`、`bltu`、`bge`、`bgeu`）在同一拍內須同時完成 3 件事：算 `PC + 4`、算跳轉目標 `PC + imm`、比較 `R[rs1]` 與 `R[rs2]`。由於主 ALU 已拿去算 `PC + imm`，因此必須額外新增專門的 **Branch Comparator（分支比較器）**。

---

### 1. 狀態元件的更新行為
* **RegFile**：讀出 `rs1` 與 `rs2` 來比較，**不寫回任何暫存器**（`RegWEn = 0`）。
* **PC**：依據比較結果決定下一拍的位址：
  * **Taken（成立跳轉）**：更新為 `PC + imm`。
  * **Not Taken（不跳轉）**：更新為 `PC + 4`。
* **DMEM**：不讀也不寫（`MemRW = Read`）。

---

### 2. 為了支援 Branch，新增的 3 個硬體方塊
延用原本的 Datapath，另外補上這三塊（並升級 `ImmGen` 支援 B-Type）：

1. **Branch Comparator（分支比較器）**：純組合邏輯，專門負責比較 `R[rs1]` 和 `R[rs2]`。
2. **`PCSel` 多工器（接在 PC 輸入端前）**：在 `PC + 4` 與 `ALUOut`（即 `PC + imm`）之間二選一，決定下一拍的 PC。
3. **`ASel` 多工器（接在 ALU 輸入 A 前）**：讓 ALU 的 A 通道可以切換輸入來源：
   * `ASel = 0`：選 `R[rs1]`（給 R-Type、I-Type、Load、Store 用）。
   * `ASel = 1`：選 **`PC`**（給 Branch 算 `PC + imm` 用）。

---

### 3. Branch Comparator 腳位與判斷邏輯
這顆比較器只需要輸出 **`BrEq`** 和 **`BrLT`** 這兩個 1-bit 旗標，就能涵蓋 RV32I 全部 6 種分支指令：

* **輸入**：
  * `A` (32-bit)：接 `R[rs1]`
  * `B` (32-bit)：接 `R[rs2]`
  * `BrUn` (1-bit 控制訊號)：`1` 代表**無號比較**（給 `bltu`/`bgeu`），`0` 代表**有號比較**。
* **輸出（送回 Control Logic 來決定 `PCSel`）**：
  * `BrEq` (1-bit)：`A == B` 時為 `1`。
  * `BrLT` (1-bit)：`A < B` 時為 `1`（依 `BrUn` 決定有號或無號）。

#### Control Logic 如何用這兩個旗標決定 `PCSel`？

| 指令 | 條件成立（`PCSel = Taken`）的判斷式 | 說明 |
| :--- | :--- | :--- |
| **`beq`** | `BrEq == 1` | 相等就跳 |
| **`bne`** | `BrEq == 0` | 不相等就跳 |
| **`blt` / `bltu`** | `BrLT == 1` | 小於就跳（`bltu` 須設 `BrUn = 1`） |
| **`bge` / `bgeu`** | **`BrLT == 0`** | 大於等於等價於「不小於」（`bgeu` 須設 `BrUn = 1`） |

---

### 4. 追蹤 Branch 指令的控制訊號設定
執行 B-Type 指令時，Control Logic 會送出以下訊號：
* `ImmSel` = **B-Type**（記得尾端隱含補 `1'b0`）
* `RegWEn = 0`（不寫暫存器）
* `BrUn` = `1`（`bltu`/`bgeu`）或 `0`（其餘）
* `ASel = 1`（選 `PC`）、`BSel = 1`（選 `imm`）、`ALUSel = Add`（算出 `PC + imm`）
* `MemRW = Read (0)`（不寫記憶體）
* `WBSel = *`（Don't Care，因為 `RegWEn = 0`）
* `PCSel` = 依 `BrEq` / `BrLT` 動態決定 `Taken` 或 `Not Taken`

> **寫 Verilog 時的關鍵細節**：Control Logic 在這裡有一個「一進一出」的互動——它先根據 `inst` 送出 `BrUn` 給 Branch Comparator，再**接收** Branch Comparator 算回來的 `BrEq` / `BrLT`，最後才算出 `PCSel` 送去 PC MUX（全程皆為純組合邏輯）。


-------
-------




## Supporting Jumps（支援無條件跳轉：`jal` 與 `jalr`）

> **核心重點**：RISC-V 的兩條無條件跳轉指令 **`jal`**（J-Type）與 **`jalr`**（I-Type）有兩個共同特徵：一、都必須把 `PC + 4` 存回 `rd`（Link，記錄副程式返回位址）；二、因為是無條件跳轉，**完全用不到 Branch Comparator**。

---

### 1. 支援 `jal`（Jump and Link，唯一的 J-Type 指令）

#### 狀態元件更新行為
* **RegFile**：不讀任何暫存器，寫入 `R[rd] = PC + 4`。
* **PC**：跳轉至 `PC + imm`（J-Type 立即數）。
* **DMEM**：不讀也不寫（`MemRW = Read`）。

#### 硬體 Datapath 只需更新 2 處
沿用前面 R / I / S / B-Type 的電路，只要微調兩個方塊：
1. **升級 `ImmGen`**：加入 **J-Type** 立即數的拼接邏輯。
2. **擴充 `WBSel` 多工器（從 2-to-1 變 3-to-1）**：新增第 3 路輸入 **`PC + 4`** 給跳轉指令寫回用：
   * `WBSel = 0`：DMEM 輸出（`mem`，給 Load 用）
   * `WBSel = 1`：ALU 輸出（`alu`，給 R-Type / I-Type 算術邏輯用）
   * **`WBSel = 2`**：**`PC + 4`**（給 `jal` / `jalr` 用）

#### 追蹤 `jal` 的 5 步資料流
1. **IF**：從 IMEM 抓指令，並將 `PC` 與 `PC + 4` 往後送。
2. **ID**：`ImmGen` 拼出 J-Type `imm`，Control Logic 送出控制訊號。
3. **EX**：`ASel = 1`（選 `PC`）、`BSel = 1`（選 `imm`）、`ALUSel = Add`，ALU 算出 `PC + imm`；同時 `PCSel = taken` 直接把這個位址拉回 PC 輸入端。
4. **MEM**：跳過（`MemRW = Read`）。
5. **WB**：`WBSel = 2` 選出 `PC + 4` 送進 `wdata`，`RegWEn = 1`，在下一個 `posedge clk` 寫入 `R[rd]`。

---

### 2. 支援 `jalr`（Jump and Link Register，I-Type 指令）

#### 狀態元件更新行為
* **RegFile**：讀出 `R[rs1]`，寫入 `R[rd] = PC + 4`。
* **PC**：跳轉至 **`R[rs1] + imm`**（I-Type 立即數）。

#### 硬體 Datapath 需要改嗎？**完全不用！**
* `jalr` 屬於 **I-Type**，`ImmGen` 已經支援。
* ALU 算 `R[rs1] + imm` 只需把 `ASel` 切回 `0`、`BSel` 設 `1`，現有 MUX 全部接好了。
* 寫回 `PC + 4` 直接共用剛擴充好的 `WBSel = 2`。
* 只需在 Control Logic 調整控制訊號即可完成。

---

### 3. `jal` vs. `jalr` 控制訊號對照表

兩條指令的控制訊號幾乎完全相同，**差別只在 `ImmSel` 與 `ASel` 這兩個訊號**：

| 控制訊號 | `jal`（J-Type） | `jalr`（I-Type） | 說明 |
| :--- | :---: | :---: | :--- |
| **`ImmSel`** | **J-Type** | **I-Type** | 立即數格式不同 |
| **`ASel`** | **`1`（`PC`）** | **`0`（`R[rs1]`）** | 跳轉基底不同：`PC + imm` vs. `R[rs1] + imm` |
| **`BSel`** | `1`（`imm`） | `1`（`imm`） | B 輸入皆選立即數 |
| **`ALUSel`** | `Add` | `Add` | 皆用 ALU 計算跳轉目標位址 |
| **`BrUn`** | `*`（Don't Care） | `*`（Don't Care） | 無條件跳轉，不看 Branch Comparator |
| **`PCSel`** | `Taken`（選 ALU） | `Taken`（選 ALU） | 無條件更新為目標位址 |
| **`MemRW`** | `Read`（`0`） | `Read`（`0`） | 不寫入 DMEM |
| **`WBSel`** | `2`（選 `PC + 4`） | `2`（選 `PC + 4`） | 將返回位址寫回暫存器 |
| **`RegWEn`** | `1` | `1` | 致能寫回 `R[rd]` |

---

### 4. 寫 Verilog 時的 2 個實務提醒
* **為什麼不用 Branch Comparator？** 因為無條件跳轉不需要比較 `rs1` 和 `rs2`，`BrEq` 與 `BrLT` 的輸出完全被 Control Logic 忽略，所以 `BrUn` 標成 Don't Care（`*`）。
* **別忘記 RV32I 規格書對 `jalr` 的 LSB 規定**：講義方塊圖為了簡化直接把 `ALUOut` 接進 PC MUX，但實作 Verilog 時，針對 `jalr` 務必把跳轉目標位址的最低位元清零（`{alu_out[31:1], 1'b0}`），才能通過完整的 `riscv-tests`。



-------
-------



## Supporting U-Type（支援高位立即數：`lui` 與 `auipc`）

> **核心重點**：U-Type（`lui` 與 `auipc`）是完整 RV32I 單週期 Datapath 的最後一塊拼圖。補完 `ImmGen` 的 U-Type 格式與 ALU 的「直通 B（`bsel`）」模式後，所有 RV32I 指令的資料路徑方塊即全部到位。

---

### 1. 狀態元件更新與硬體改動

#### 狀態元件行為
* **RegFile**：不讀任何暫存器，寫入 1 顆目標暫存器 `rd`。
* **PC**：照順序前進，更新為 `PC + 4`（`PCSel = Not Taken`）。
* **DMEM**：不讀也不寫（`MemRW = Read`）。

#### 硬體 Datapath 只需補 2 處
1. **升級 `ImmGen`**：加入 **U-Type** 立即數格式（高位放 `inst[31:12]`、低 12 位補零 `{inst[31:12], 12'b0}`）。
2. **ALU 新增「直通 B」模式（CS61C 稱為 `bsel`）**：讓 ALU 直接輸出輸入端 `B`、完全忽略輸入端 `A`，專門用來讓 **`lui`** 不必額外加 MUX 就能把 `imm` 送到寫回路徑。

---

### 2. 追蹤 `lui` 與 `auipc` 的 5 步資料流

#### A. `lui`（Load Upper Immediate：`R[rd] = imm`）
1. **IF**：讀 PC 抓 `inst`，準備 `PC + 4` 更新下一拍 PC。
2. **ID**：`ImmGen` 拼出 U-Type `imm`，Control Logic 送出控制訊號。
3. **EX**：`BSel = 1` 選 `imm` 送進 ALU B 端，ALU 切到 **`bsel`（直通 B）模式**直接吐出 `imm`（此時 A 端輸入被忽略，因此 `ASel = *`）。
4. **MEM**：跳過（`MemRW = Read`）。
5. **WB**：`WBSel = 1` 選 ALU 輸出、`RegWEn = 1`，在下一個 `posedge clk` 寫入 `R[rd]`。

#### B. `auipc`（Add Upper Immediate to PC：`R[rd] = PC + imm`）
1. **IF**：讀 PC 抓 `inst`，同時把當前 `PC` 往 EX 送，並準備 `PC + 4` 更新下一拍 PC。
2. **ID**：`ImmGen` 拼出 U-Type `imm`，Control Logic 送出控制訊號。
3. **EX**：`ASel = 1`（選 `PC`）、`BSel = 1`（選 `imm`）、`ALUSel = Add`，ALU 算出 **`PC + imm`**。
4. **MEM**：跳過（`MemRW = Read`）。
5. **WB**：`WBSel = 1` 選 ALU 輸出、`RegWEn = 1`，在下一個 `posedge clk` 寫入 `R[rd]`。

---

### 3. `lui` vs. `auipc` 控制訊號對照表

兩條指令的控制訊號幾乎相同，**差別只在 `ASel` 與 `ALUSel`**：

| 控制訊號 | `lui` | `auipc` | 說明 |
| :--- | :---: | :---: | :--- |
| **`ImmSel`** | U-Type | U-Type | 皆為 `{inst[31:12], 12'b0}` |
| **`ASel`** | **`*`（Don't Care）** | **`1`（`PC`）** | `lui` 不看 A 端；`auipc` 須加上當前 `PC` |
| **`BSel`** | `1`（`imm`） | `1`（`imm`） | B 端皆選立即數 |
| **`ALUSel`** | **`bsel`（直通 B）** | **`Add`** | `lui` 直接輸出 `B`；`auipc` 做 `PC + imm` |
| **`BrUn`** | `*`（Don't Care） | `*`（Don't Care） | 不使用 Branch Comparator |
| **`PCSel`** | `Not Taken`（`PC + 4`） | `Not Taken`（`PC + 4`） | 皆不跳轉，照順序執行下一條 |
| **`MemRW`** | `Read`（`0`） | `Read`（`0`） | 不寫入 DMEM |
| **`WBSel`** | `1`（選 ALU） | `1`（選 ALU） | 皆將 ALU 結果寫回暫存器 |
| **`RegWEn`** | `1` | `1` | 致能寫回 `R[rd]` |

---

### 4. 寫 Verilog 的實務補充
* **為何不擴充 `WBSel` MUX 給 `lui`？** 因為 ALU 已在資料路徑上，在 ALU 的 `case (ALUSel)` 中多加一行 `ALU_PASS_B: alu_out = B;` 幾乎不佔額外繞線與 MUX 寬度，比把 `WBSel` 擴成 4-to-1 MUX 更乾淨。



------
------




## Control Logic Design（控制單元設計與硬體實作）

> **核心重點**：將所有 RV32I 指令的控制訊號收斂為純組合邏輯的 **Controller（大腦）**，並比較 **ROM 查表法** 與 **組合邏輯法** 兩種硬體實作方式。

---

### 1. Control Logic 的輸入輸出規格總整理
Controller 為**純組合邏輯**模組：
* **輸入**：指令位元 `inst`、以及從 Branch Comparator 回傳的 `BrEq` 與 `BrLT`。
* **輸出（共 9 條控制訊號，總寬度 15-bit）**：

| 控制訊號 | 位寬 | 功能摘要 |
| :--- | :---: | :--- |
| **`PCSel`** | 1 | `1` 選 ALU 輸出（Branch 成立或 Jump）；`0` 選 `PC + 4` |
| **`ImmSel`** | 3 | 決定 `ImmGen` 要用哪種格式（I / S / B / U / J） |
| **`RegWEn`** | 1 | `1` 寫回暫存器；`0` 不寫（Store、Branch） |
| **`BrUn`** | 1 | `1` 無號比較（`bltu`/`bgeu`）；`0` 有號比較；其餘指令 `*` |
| **`ASel`** | 1 | `0` 選 `rdata1`；`1` 選 `PC`（Branch / `jal` / `auipc`） |
| **`BSel`** | 1 | `0` 選 `rdata2`；`1` 選 `imm` |
| **`ALUSel`** | 4 | 選擇 ALU 運算模式（加減、移位、邏輯、`bsel` 等） |
| **`MemRW`** | 1 | `1` 寫入 DMEM（Store）；`0` 讀取／不寫入 |
| **`WBSel`** | 2 | `0` 選 DMEM、`1` 選 ALU、`2` 選 `PC + 4` |

> *註：Branch 指令的 `PCSel` 須搭配 `BrEq`（`beq`/`bne`）與 `BrLT`（`blt`/`bltu`/`bge`/`bgeu`）動態決定。*

---

### 2. 實作 Control Logic 的兩種硬體架構

| 方法 | 原理 | 優缺點與適用場景 |
| :--- | :--- | :--- |
| **1. ROM 查表法** | 把指令位元當成「位址」去查唯讀記憶體（ROM），直接輸出對應的控制訊號字組 | 結構規整、好修改（加新指令或修 Bug 只需改表），適合**手繪電路／教學原型**；但面積較大、速度較慢 |
| **2. 組合邏輯法** | 用 AND / OR / NOT 邏輯閘（透過布林代數化簡）直接算出每個控制訊號 | **面積小、速度快**，是**真實晶片設計（ASIC / FPGA）的標準做法**——寫好真值表或 RTL 後由合成工具自動最佳化成邏輯閘網路 |

---

### 3. ROM 實作法拆解（含 4 個關鍵問題解答）
CS61C 的 ROM 設計分為兩部分：**Part 1（ROM 查表）** 負責輸出除了 `PCSel` 以外的 8 個控制訊號（共 14-bit）；**Part 2（Take branch? 組合邏輯）** 專門負責產生 `PCSel`。

1. **為什麼 ROM 位址只需要 9 個位元 `inst[30, 14:12, 6:2]`？**
   * 所有標準 32-bit RV32I 指令的 **`inst[1:0]` 固定為 `2'b11`**，無鑑別度，因此 `opcode` 只需看 `inst[6:2]`（5 bits）。
   * **`inst[14:12]`** 為 `funct3`（3 bits）。
   * 在基本 RV32I 中，`funct7` 只需看 **`inst[30]`**（1 bit）即可區分 `add`/`sub` 與 `srl`/`sra`（含 `srli`/`srai`）。
   * 合計 `5 + 3 + 1 = 9 bits`，查表空間由 $2^{32}$ 降至 $2^9 = 512$ 筆。
2. **Decoder（分線器）在做什麼？**
   * ROM 一次輸出 14-bit 完整字組，Decoder 將這 14 條線照順序拆開，分別拉到 `ImmSel`、`RegWEn`、`ALUSel` 等對應腳位。
3. **為什麼需要 Part 2，不把 `PCSel` 直接放進 ROM？**
   * 分支跳不跳轉取決於**執行當下的暫存器比較結果（`BrEq`、`BrLT`）**，非靜態指令位元能決定；若硬把 `BrEq`、`BrLT` 塞進 ROM 位址，ROM 容量會白白膨脹成 4 倍。
4. **如何確保 `PCSel` 訊號穩定？**
   * `PCSel` 位於分支路徑末端（`PC → IMEM → RegFile → Branch Comparator → Take branch? → PCSel`），只需確保時脈週期夠長，讓整條組合邏輯路徑在**下一個 `posedge clk` 的 Setup Time 之前**穩定即可。

---

### 4. 組合邏輯實作法：布林化簡範例

* **範例 1：判斷是否為 R-Type 指令**
  * R-Type 的 `opcode`（`inst[6:0]`，*原文誤植為 `inst[7:0]`*）為 `0110011`。略去固定的 `inst[1:0] = 11`，只需檢查高 5 位：
    $$\text{R-Type} = \overline{\text{inst}[6]} \cdot \text{inst}[5] \cdot \text{inst}[4] \cdot \overline{\text{inst}[3]} \cdot \overline{\text{inst}[2]}$$

* **範例 2：產生 `BrUn`（無號比較控制訊號）**
  * 觀察 6 條 B-Type 指令（`opcode = 1100011`）的 `funct3`（`inst[14:12]`）：
    * `beq` (`000`)、`bne` (`001`)、`blt` (`100`)、`bge` (`101`) → **`inst[13]` 皆為 `0`**
    * **`bltu` (`110`)、`bgeu` (`111`)** → **`inst[13]` 皆為 `1`**
  * 因此只需判斷「是 B-Type **且** `inst[13] == 1`」即可極省硬體地算出 `BrUn`：
    $$\text{BrUn} = (\text{B-Type}) \cdot \text{inst}[13]$$

---

### 5. 寫 Verilog（RTL）時的實務建議
* 實作 RV32I 時，**不需要**真的開一塊 512×14 的 ROM，也**不需要**手動化簡所有訊號的卡諾圖。
* 標準寫法：建立一個 `always_comb` 模組，先給所有輸出賦予預設值（避免推斷出 Latch），再用 `case (opcode)` 搭配巢狀 `case (funct3)` 指定控制訊號，交由合成工具自動最佳化成最精簡的組合邏輯閘。


------
------




## Instruction Timing（指令時序分析與 Critical Path）

> **核心重點**：回答兩個單週期 CPU 設計的關鍵問題——「**最高時脈頻率該怎麼算？**」以及「**為什麼單週期架構註定很慢、必須切 Pipeline？**」。

---

### 1. 以 `add` 為例：單週期時序波形（Timing Diagram）
假設連續執行 `0x100` 的 `add x1, x2, x3` 與 `0x104` 的 `add x6, x7, x9`，一個週期內的訊號傳遞順序如下：

1. **IF（抓指令）**：
   * `posedge clk` 觸發後，經過暫存器延遲 $t_{\text{clk-to-q}}$，`pc` 輸出 `0x100`。
   * 接著**兩件事平行執行**：
     * `+4` 加法器算出 `0x104` 送至 `PCSel` MUX 前等待。
     * `IMEM` 讀出 `add x1, x2, x3` 的機器碼 `inst[31:0]`。
   > *註：`PC` 為並聯 DFF，32 位元會同時翻轉；但 `pc+4` 加法器有進位鏈（Carry Chain），低位元比高位元先穩定，波形圖標示的是**最高位元（MSB）穩定**的時刻。*
2. **ID（解碼＋讀暫存器）**：**兩件事平行執行**——`RegFile` 讀出 `x2`、`x3`；同時 Control Logic 解碼控制訊號（實務上解碼通常比讀 `RegFile` 快，延遲由 `RegFile` 主導）。
3. **EX（執行）**：
   * `ASel` 與 `BSel` 兩顆 MUX 為**並聯同時切換**，因此只計入 **1 顆** $t_{\text{mux}}$。
   * 接著 `ALU` 算出 `x2 + x3`。
4. **MEM（記憶體）**：`add` 不存取 DMEM，不計入 `add` 的關鍵路徑。
5. **WB（寫回）**：結果經 `WBSel` MUX 送到 `RegFile` 的 `wdata`，並須在下一個 `posedge clk` 到來前提前穩住一段 $t_{\text{setup}}$。

---

### 2. 各指令的關鍵路徑（Critical Path）推導

> **Critical Path 定義**：只看「對該指令真正有影響」的狀態元件到狀態元件之間最慢的那條路徑（例如 `add` 不看 DMEM、`sw` 不看 RegFile WB）。

#### ① `add` 的關鍵路徑（選項 **B**）
`add` 會更新 `PC` 與 `RegFile` 兩個狀態元件，比較兩條路徑取較大值：
* **更新 PC**：$t_{\text{clk-to-q}} + t_{\text{add}} + t_{\text{mux}} + t_{\text{setup}}$
* **寫回 RegFile**：$t_{\text{clk-to-q}} + t_{\text{IMEM}} + t_{\text{RegFile}} + t_{\text{mux}} + t_{\text{ALU}} + t_{\text{mux}} + t_{\text{setup}}$

寫回 RegFile 遠慢於 `PC + 4`，合併兩顆 MUX（`ASel/BSel` 與 `WBSel`）得：
$$T_{\text{add}} = t_{\text{clk-to-q}} + t_{\text{IMEM}} + t_{\text{RegFile}} + 2 \cdot t_{\text{mux}} + t_{\text{ALU}} + t_{\text{setup}}$$

#### ② `lw` 的關鍵路徑（選項 **C**）
`lw` 是**唯一用滿全部 5 個步驟**的指令（既要讀 DMEM，又要寫回 RegFile）。在 ID 階段，`RegFile` 讀基底位址與 `ImmGen` 拼立即數為**平行運作**，須等較慢者完成（$\max\{t_{\text{RegFile}}, t_{\text{Imm}}\}$），再依序通過 `BSel` MUX → `ALU` → `DMEM` → `WBSel` MUX：
$$T_{\text{lw}} = t_{\text{clk-to-q}} + t_{\text{IMEM}} + \max\{t_{\text{RegFile}}, t_{\text{Imm}}\} + t_{\text{ALU}} + 2 \cdot t_{\text{mux}} + t_{\text{DMEM}} + t_{\text{setup}}$$

#### ③ `beq` 的關鍵路徑（選項 **E：Something else**）
`beq` 不寫 `RegFile` 與 `DMEM`，唯一更新的狀態元件是 **`PC`**。在 `PCSel` MUX 會合前，須同時等待兩條平行路徑完成：
* **路徑 A（計算跳轉目標 `PC + imm`）**：`IMEM` → `ImmGen` → `BSel` MUX → `ALU`
  $$t_{\text{IMEM}} + t_{\text{Imm}} + t_{\text{mux}} + t_{\text{ALU}}$$
* **路徑 B（計算分支結果 `PCSel`）**：`IMEM` → `RegFile` → `Branch Comparator`（→ Control 產出 `PCSel`）
  $$t_{\text{IMEM}} + t_{\text{RegFile}} + t_{\text{BrComp}} \quad (\text{若計入控制邏輯延遲則再加上 } t_{\text{ctrl}})$$

兩路於 `PCSel` MUX 會合後通過 `PCSel` MUX 並滿足 `PC` 的 $t_{\text{setup}}$：
$$T_{\text{beq}} = t_{\text{clk-to-q}} + t_{\text{IMEM}} + \max\{t_{\text{Imm}} + t_{\text{mux}} + t_{\text{ALU}},\; t_{\text{RegFile}} + t_{\text{BrComp}}\} + t_{\text{mux}} + t_{\text{setup}}$$

---

### 3. 簡化時序估算（5 大主要硬體單元）
忽略 MUX、Control、ImmGen 等微小延遲，僅計入各階段主要硬體耗時：

| 階段 | 耗時 | 主要硬體操作 |
| :--- | :---: | :--- |
| **IF** | `200 ps` | 讀 `IMEM` |
| **ID** | `100 ps` | 讀 `RegFile` |
| **EX** | `200 ps` | `ALU` 運算 |
| **MEM** | `200 ps` | 讀寫 `DMEM` |
| **WB** | `100 ps` | 寫回 `RegFile`（含 `WBSel` MUX 與 Setup Time） |

#### 各類指令總耗時對照

| 指令 | IF (200ps) | ID (100ps) | EX (200ps) | MEM (200ps) | WB (100ps) | 總耗時 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`add`** | ✓ | ✓ | ✓ | — | ✓ | `600 ps` |
| **`beq`** | ✓ | ✓ | ✓ | — | — | `500 ps` |
| **`jal`** | ✓ | ✓ | ✓ | — | ✓ | `600 ps` |
| **`sw`** | ✓ | ✓ | ✓ | ✓ | — | `700 ps` |
| **`lw`** | ✓ | ✓ | ✓ | ✓ | ✓ | **`800 ps`（最慢）** |

---

### 4. 單週期處理器的兩大死穴（引出 Pipeline）
1. **時脈週期必須遷就最慢指令（`lw`）**：
   即使 `beq` 僅需 `500 ps`、`add` 僅需 `600 ps`，全晶片共用單一固定時脈，週期 $T_{\text{clk}}$ 仍須拉長至 **`800 ps`**，最高頻率被鎖死在：
   $$f_{\max} = \frac{1}{800 \text{ ps}} = 1.25 \text{ GHz}$$
   > *對比：單一階段最長其實僅 `200 ps`（理論可達 `5 GHz`）。*
2. **硬體利用率極低**：
   由於 5 個步驟依序串接執行，當指令走到 EX 時，前面的 `IMEM` 與後面的 `DMEM` 皆處於閒置（Idle）狀態。下一章 **Pipelining** 即是透過插入 Pipeline Registers 將 5 級切開，藉此提升時脈頻率與硬體吞吐量。