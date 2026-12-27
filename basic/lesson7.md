---
layout: page
title: 基礎7：區塊傳播與分叉
---

# 基礎7：區塊傳播與分叉

## 為什麼要學區塊傳播與分叉

區塊鏈是分散式系統，新區塊必須傳播到全網節點並達成共識。由於網路延遲，不同節點可能在短時間內接收到不同的區塊，導致「分叉」。理解分叉與傳播機制，是認識交易確認所需區塊數、重組風險與共識安全的基礎。

## 核心概念講解

區塊傳播流程：

1. 礦工/驗證者出塊，將區塊廣播給鄰近節點（gossip 協議）。
2. 接收節點驗證區塊頭、交易有效性與工作量證明。
3. 驗證通過後，節點將區块轉發給自己的鄰居，並嘗試在該區塊上繼續挖礦。
4. 區塊如波浪般擴散，最終大部分節點採用同一條主鏈。

分叉類型：

- **暫時性分叉（软分叉/暫時分歧）**：兩個礦工幾乎同時出塊，網路分為兩組分別接收不同區塊，形成兩條競爭鏈。當下一個區塊被採其中一條鏈時，該鏈變為最長，另一條鏈被棄置（孤區塊/廢棄區塊）。
- **永久性分叉（硬分叉）**：協議規則變更導致舊節點與新節點無法相容，形成兩條獨立鏈（如比特幣與比特幣現金）。
- **軟分叉**：規則更嚴格，舊節點仍可接受新區塊，但新節點不接受舊節點區塊，通常不導致鏈分裂。

最長鏈規則：節點預設採用工作量總量最大（通常是最長）的鏈作為主鏈。短鏈上的交易會退回記憶體池，重新等待確認。

確認數：交易被包含在區塊後，每多一個區塊疊加在其上，確認數加一。確認數越高，交易被撤銷（重組）的風險越低。

## 實作步驟

以 Python 擬碼模擬簡單區塊鏈與分叉處理：

### 步驟1：定義區塊結構

區塊包含 index、timestamp、transactions、previous_hash、nonce、hash。

### 步驟2：節點維護多條鏈

每個節點記錄所有已見區塊，並以 previous_hash 連結成樹狀結構。

### 步驟3：選擇主鏈

比較各條鏈的總難度/長度，選擇最長鏈為主鏈，其餘為側鏈。

### 步驟4：處理新區塊

收到新區塊時，驗證後加入；若它延伸了側鏈使側鏈變長，進行鏈重組（reorg），切換主鏈。

### 步驟5：處理孤區塊

被棄置區塊上的交易（除 coinbase 外）重新放回記憶體池，等待下一輪打包。

## 作業清單

- [ ] 實作簡單區塊結構與區塊鏈類別，支援 `add_block(block)`。
- [ ] 模擬兩個礦工同時出塊，建立暫時性分叉（兩個區塊 previous_hash 相同）。
- [ ] 實作 `select_main_chain()`，根據鏈長度選擇主鏈。
- [ ] 實作鏈重組：當側鏈超越主鏈時，切換主鏈並將舊主鏈區塊標記為孤區塊。
- [ ] 釐清：為什麼建議等待 6 個確認才視比特幣交易為最終？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：孤區塊是什麼？</summary>
不在最長鏈上、被棄置的區塊稱為孤區塊（orphan/stale block），其上的交易需重新確認。
</details>

<details>
<summary>提示（中級）：軟分叉與硬分叉差異？</summary>
軟分叉是向下相容的規則收緊，舊節點仍認新區塊；硬分叉不向下相容，會形成兩條獨立鏈。
</details>

<details>
<summary>摺疊答案（進階）：分叉處理參考實作</summary>

```python
class Block:
    def __init__(self, index, previous_hash, transactions, nonce=0):
        self.index = index
        self.previous_hash = previous_hash
        self.transactions = transactions
        self.nonce = nonce
        self.hash = self.calculate_hash()

    def calculate_hash(self):
        import hashlib, json
        block_string = json.dumps({
            "index": self.index,
            "previous_hash": self.previous_hash,
            "transactions": self.transactions,
            "nonce": self.nonce
        }, sort_keys=True).encode()
        return hashlib.sha256(block_string).hexdigest()

class SimpleChain:
    def __init__(self):
        self.blocks = {}  # hash -> Block
        self.children = {}  # hash -> [child hashes]
        self.genesis = Block(0, "0" * 64, [])
        self.blocks[self.genesis.hash] = self.genesis
        self.children[self.genesis.hash] = []
        self.tips = [self.genesis.hash]

    def add_block(self, block):
        self.blocks[block.hash] = block
        self.children.setdefault(block.previous_hash, []).append(block.hash)
        self.children.setdefault(block.hash, [])
        # 更新 tips
        self.tips = [h for h in self.tips if h != block.previous_hash]
        self.tips.append(block.hash)
        return self.select_main_chain()

    def select_main_chain(self):
        # 從每個 tip 回溯計算長度，選最長
        best_tip = None
        best_len = 0
        for tip in self.tips:
            length = 0
            h = tip
            while h:
                length += 1
                block = self.blocks[h]
                h = block.previous_hash if block.previous_hash != "0" * 64 else None
            if length > best_len:
                best_len = length
                best_tip = tip
        return best_tip, best_len
```

</details>