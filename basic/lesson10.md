---
layout: page
title: 基礎10：EVM入門
---

# 基礎10：EVM入門

## 為什麼要學 EVM

EVM（以太坊虛擬機）是以太坊智慧合約的執行環境，決定合約程式碼如何在全網節點上決定性執行。所有以太坊相容鏈（BSC、Polygon、Avalanche C-Chain 等）皆支援 EVM。理解 EVM 是編寫、除錯與審計 Solidity 合約的基礎。

EVM 的核心特性：

1. **決定性**：相同輸入在任何節點都必須產生相同輸出，確保共識。
2. **隔離**：合約執行與主機系統隔離，無法直接存取檔案或網路。
3. **計量 Gas**：每條 EVM 指令都有 Gas 成本，防止無限迴圈耗盡節點資源。

## 核心概念講解

EVM 執行架構：

- **堆疊式虛擬機**：大多數指令以堆疊操作，推入與彈出 256 位元組字元。
- **記憶體（Memory）**：執行期間的暫存區，字節可尋址，執行完清除。
- **儲存（Storage）**：合約永久儲存，鍵值對（key-value），每個都是 32 位元組，寫入成本極高。
- **程式計數器（PC）**：指向下一條要執行的 EVM 位元組碼。

執行環境：

- 每個合約有自己的儲存空間，無法直接讀取其他合約儲存，只能透過呼叫其他合約介面互動。
- 交易提供 `msg.sender`（發送者）、`msg.value`（隨附 Ether）、`msg.data`（呼叫資料）、`block.timestamp`、`block.number` 等環境資訊。

常見 EVM 指令類別：

- 算術：`ADD`、`SUB`、`MUL`、`DIV`
- 儲存：`SLOAD`（讀儲存）、`SSTORE`（寫儲存，Gas 費高）
- 控制流：`JUMP`、`JUMPI`、`PC`
- 系統：`CREATE`（建合約）、`CALL`（呼叫合約）、`REVERT`、`SELFDESTRUCT`

## 實作步驟

以 Python 擬碼示範極簡 EVM 解釋器（僅示範概念，實務上使用 go-ethereum 或 py-evm）：

### 步驟1：定義狀態

建立 EVM 狀態物件，包含堆疊、記憶體、儲存、PC、Gas。

### 步驟2：解碼位元組碼

將合約編譯後的位元組碼拆解為操作碼（opcode）與操作元。

### 步驟3：執行指令

根據 opcode 操作堆疊、記憶體或儲存，消耗對應 Gas，PC 遞進。

### 步驟4：處理呼叫與建合約

`CALL` 建立新執行環境，`CREATE` 部署新合約並記錄其程式碼。

### 步驟5：回傳結果

執行結束後回傳堆疊頂端結果與剩餘 Gas；若 Gas 用盡，拋出 Out of Gas 例外。

## 作業清單

- [ ] 使用 Remix IDE 部署一個最簡單的 Solidity 合約（例如只儲存一個數字）。
- [ ] 在 Remix 中呼叫合約函式，觀察 Gas 消耗與儲存變化。
- [ ] 用 `eth_getCode` 查詢已部署合約的 EVM 位元組碼。
- [ ] 閱讀 Solidity 編譯輸出的 opcode 清單，找出 `SSTORE` 與 `CALL` 的位置。
- [ ] 釐清：為什麼 EVM 儲存（Storage）寫入比記憶體（Memory）貴很多？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：EVM 是堆疊還是暫存器機器？</summary>
EVM 是堆疊式虛擬機，指令主要操作 256 位元組的堆疊。
</details>

<details>
<summary>提示（中級）：Gas 用盡會怎樣？</summary>
交易失敗，狀態回復至交易前（除了已付給礦工的 Gas 費），合約變更皆被撤銷。
</details>

<details>
<summary>摺疊答案（進階）：極簡 EVM 解釋器參考（概念版）</summary>

```python
class TinyEVM:
    def __init__(self):
        self.stack = []
        self.memory = bytearray()
        self.storage = {}  # key: int, value: int (32 bytes)
        self.pc = 0
        self.gas = 1000000

    def push(self, value):
        self.stack.append(value % (2**256))

    def pop(self):
        return self.stack.pop()

    def run(self, bytecode):
        while self.pc < len(bytecode):
            opcode = bytecode[self.pc]
            if opcode == 0x01:  # ADD
                b = self.pop(); a = self.pop()
                self.push(a + b)
                self.gas -= 3
            elif opcode == 0x55:  # SSTORE
                key = self.pop(); value = self.pop()
                self.storage[key] = value
                self.gas -= 20000
            elif opcode == 0x54:  # SLOAD
                key = self.pop()
                self.push(self.storage.get(key, 0))
                self.gas -= 800
            elif opcode == 0x00:  # STOP
                break
            else:
                raise Exception(f"Unknown opcode {opcode:#x}")
            self.pc += 1
        return self.stack, self.gas
```

</details>