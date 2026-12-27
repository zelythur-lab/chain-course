---
layout: page
title: 基礎2：以太坊帳戶模型
---

# 基礎2：以太坊帳戶模型

## 為什麼要學以太坊帳戶模型

與比特幣的 UTXO 模型不同，以太坊採用「帳戶模型」（Account Model），類似銀行帳戶：每個地址都有一個餘額與 nonce，交易直接調整餘額。理解帳戶模型是學習以太坊交易、智慧合約與 EVM 的前提。

以太坊有兩類帳戶：

1. **外部擁有帳戶（EOA）**：由私鑰控制，用戶持有私鑰可簽署交易。
2. **合約帳戶（Contract Account）**：由合約程式碼控制，沒有私鑰，收到交易時會執行合約程式碼。

## 核心概念講解

每個帳戶的狀態包含四個欄位：

- **nonce**：EOA 表示已發送的交易數量，防止重放攻擊；合約表示建立的合約數量。
- **balance**：帳戶持有的 Wei 數量（1 ETH = 10^18 Wei）。
- **storageRoot**：合約的儲存狀態雜湊（EOA 為空）。
- **codeHash**：合約的程式碼雜湊（EOA 為空雜湊）。

交易執行流程：

1. 用戶用私鑰簽署交易，指定 `from`、`to`、`value`、`gasLimit`、`gasPrice`、`data`、`nonce`。
2. 交易進入記憶體池，等待被打包。
3. 礦工/驗證者執行交易：扣除 `from` 的 gas 費用、增加 nonce、調整餘額。
4. 若 `to` 是合約帳戶，EVM 執行合約程式碼，可能修改合約儲存與產生內部交易。
5. 交易寫入區塊，狀態更新，新的世界狀態雜湊（state root）計算出來。

關鍵差異（UTXO vs 帳戶模型）：

| 項目 | 比特幣 UTXO | 以太坊帳戶模型 |
|------|-------------|----------------|
| 餘額表示 | 多個未花費輸出總和 | 單一帳戶餘額欄位 |
| 交易結構 | 引用特定 UTXO | 指定帳戶與金額 |
| 狀態更新 | UTXO 集合增減 | 帳戶餘額與 nonce 變更 |
| 並行性 | 較易平行驗證 | 較難，需處理 nonce 順序 |

## 實作步驟

以 Python 擬碼示範以太坊帳戶狀態轉移：

### 步驟1：建立帳戶狀態

用字典儲存每個地址的餘額與 nonce。

### 步驟2：驗證交易

檢查 `from` 帳戶餘額是否足夠支付 `value + gasLimit * gasPrice`，且交易 nonce 等於帳戶目前 nonce。

### 步驟3：應用狀態轉移

- `from` 餘額 -= `value + gasLimit * gasPrice`
- `from` nonce += 1
- `to` 餘額 += `value`
- 若 `to` 是合約，執行 EVM 程式碼（此處略，見 EVM 課）。

### 步驟4：計算新世界狀態雜湊

對所有帳戶狀態進行 Merkle Patricia Tr 雜湊，得出新的 state root，寫入區塊頭。

## 作業清單

- [ ] 用 Python 實作 `Account` 類別，欄位包含 `balance` 與 `nonce`。
- [ ] 實作 `apply_transaction(state, tx)`，執行餘額轉移與 nonce 遞增，並驗證餘額足夠。
- [ ] 防重放：同一 nonce 的交易只能被應用一次，重複 nonce 應被拒絕。
- [ ] 模擬 A 轉 1 ETH 給 B、B 轉 0.5 ETH 給 C，印出每步驟後的帳戶狀態。
- [ ] 釐清：為什麼帳戶模型需要 nonce？沒有 nonce 會發生什麼問題？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：餘額不足該如何判定？</summary>
檢查 `from.balance >= tx.value + tx.gasLimit * tx.gasPrice`，若不滿足則拒絕交易。
</details>

<details>
<summary>提示（中級）：nonce 防重放的原理？</summary>
每個帳戶 nonce 只遞增一次，已使用過的 nonce 再次出現的交易會被視為無效，防止同一筆交易被重複執行。
</details>

<details>
<summary>摺疊答案（進階）：帳戶狀態轉移參考實作</summary>

```python
class Account:
    def __init__(self, balance=0, nonce=0):
        self.balance = balance
        self.nonce = nonce

class EthereumState:
    def __init__(self):
        self.accounts = {}

    def get_or_create(self, address):
        if address not in self.accounts:
            self.accounts[address] = Account()
        return self.accounts[address]

    def apply_transaction(self, tx):
        sender = self.get_or_create(tx.from_addr)
        cost = tx.value + tx.gasLimit * tx.gasPrice
        if sender.balance < cost:
            raise ValueError("餘額不足")
        if tx.nonce != sender.nonce:
            raise ValueError("nonce 不匹配")
        sender.balance -= cost
        sender.nonce += 1
        recipient = self.get_or_create(tx.to_addr)
        recipient.balance += tx.value
        return True
```

</details>