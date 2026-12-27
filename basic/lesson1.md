---
layout: page
title: 基礎1：比特幣UTXO
---

# 基礎1：比特幣UTXO

## 為什麼要學 UTXO

比特幣沒有「帳戶餘額」這個概念。你的錢包顯示的餘額，實際上是一堆尚未花掉的「未花費交易輸出」（UTXO, Unspent Transaction Output）總和。理解 UTXO 是懂比特幣交易結構、防範重複花費與設計輕節點的基礎。

比特幣採用 UTXO 模型的原因：

1. **防止重複花費**：每個 UTXO 只能被消費一次，消費後變成已花費輸出（spent output）。
2. **並行驗證**：不同 UTXO 之間互不干擾，可以平行驗證交易。
3. **可審計**：每筆 UTXO 都可追溯到產生它的交易，形成完整的資金鏈條。

## 核心概念講解

一筆比特幣交易包含輸入（Inputs）與輸出（Outputs）：

- **輸入**：引用一個先前的 UTXO，並提供解鎖該 UTXO 的簽章（scriptSig / witness）。
- **輸出**：建立新的 UTXO，鎖定到某個地址（scriptPubKey），指定金額。

交易驗證規則：

- 每個輸入引用的 UTXO 必須存在且尚未被花費。
- 總輸入金額必須大於或等於總輸出金額，差額成為礦工費。
- 輸入的解鎖條件必須滿足被引用 UTXO 的鎖定腳本。

UTXO 的生命週期：

1. 礦工挖出區塊獎勵，產生新 UTXO（coinbase）。
2. 用戶 A 將 UTXO 轉給用戶 B，原 UTXO 被標記為 spent，產生給 B 的新 UTXO。
3. B 後續再花費該 UTXO，重複上述過程。

## 實作步驟

這裡以 Python 擬碼示範如何建立一筆簡單的 UTXO 交易：

### 步驟1：準備 UTXO 集合（UTXO Set）

維護一個字典，key 為交易雜湊 + 輸出索引，value 為 UTXO 物件（地址、金額、鎖定腳本）。

### 步驟2：挑選輸入

從 UTXO 集合中挑出屬於發送者、且未花費的 UTXO，直到總金額 >= 轉帳金額 + 手續費。

### 步驟3：建立輸出

- 第一個輸出：發給接收者，金額 = 轉帳金額。
- 第二個輸出（找零）：發回發送者自己，金額 = 總輸入 - 轉帳金額 - 手續費（若有餘額）。

### 步驟4：簽署輸入

對每個輸入，用發送者私鑰對交易雜湊簽章，將簽章放入輸入的解鎖欄位。

### 步驟5：廣播與驗證

將交易廣播到網路，節點驗證輸入的 UTXO 是否存在、未花費、簽章是否正確，通過後加入記憶體池（mempool）。

## 作業清單

- [ ] 用 Python 實作一個最小 UTXO 集合，支援 `add_utxo(tx_hash, index, address, amount)` 與 `spend_utxo(tx_hash, index)`。
- [ ] 實作 `create_transaction(sender, recipient, amount, fee, utxo_set)`，回傳輸入與輸出清單，並處理找零。
- [ ] 撰寫驗證函式，檢查輸入 UTXO 是否存在、未花費、金額是否足夠。
- [ ] 模擬三筆交易，印出每筆交易前後的 UTXO 集合變化。
- [ ] 釐清：為什麼不能花費「部分 UTXO」？必須整個 UTXO 花光並產生找零。

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：如何挑選輸入 UTXO？</summary>
遍歷 UTXO 集合，篩選地址等於發送者且未被花費的項目，累加金額直到達到轉帳金額加手續費即可停止。
</details>

<details>
<summary>提示（中級）：找零輸出什麼時候需要建立？</summary>
當總輸入金額嚴格大於轉帳金額加手續費時，才需要額外建立一筆發回發送者的找零輸出；否則不需要。
</details>

<details>
<summary>摺疊答案（進階）：最小 UTXO 交易實作參考</summary>

```python
class UTXO:
    def __init__(self, tx_hash, index, address, amount):
        self.tx_hash = tx_hash
        self.index = index
        self.address = address
        self.amount = amount
        self.spent = False

class UTXOSet:
    def __init__(self):
        self.utxos = {}

    def add(self, tx_hash, index, address, amount):
        key = (tx_hash, index)
        self.utxos[key] = UTXO(tx_hash, index, address, amount)

    def spend(self, tx_hash, index):
        key = (tx_hash, index)
        if key in self.utxos:
            self.utxos[key].spent = True

    def select_inputs(self, address, needed):
        chosen = []
        total = 0
        for key, u in self.utxos.items():
            if u.address == address and not u.spent:
                chosen.append(key)
                total += u.amount
                if total >= needed:
                    break
        return chosen, total

def create_transaction(sender, recipient, amount, fee, utxo_set):
    needed = amount + fee
    inputs, total = utxo_set.select_inputs(sender, needed)
    if total < needed:
        raise ValueError("餘額不足")
    outputs = [(recipient, amount)]
    change = total - needed
    if change > 0:
        outputs.append((sender, change))
    return inputs, outputs
```

</details>