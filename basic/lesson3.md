---
layout: page
title: 基礎3：Merkle樹
---

# 基礎3：Merkle樹

## 為什麼要學 Merkle 樹

Merkle 樹（雜湊樹）是區塊鏈高效驗證資料的核心資料結構。比特幣用它來驗證交易是否包含在區塊中，以太坊用它來維護世界狀態與收據。輕節點（SPV）不需要下載整個區塊，只需下載區塊頭與 Merkle 證明，即可確認某筆交易確實存在。

Merkle 樹的優勢：

1. **完整性驗證**：任何葉節點資料變動，根雜湊（Merkle Root）都會改變。
2. **小證明**：證明一筆交易存在只需要 O(log n) 個雜湊，而非 O(n)。
3. **防範竄改**：攻擊者無法在不被發現的情況下修改交易內容。

## 核心概念講解

Merkle 樹由下而上建構：

- **葉節點**：交易雜湊，例如 `H(tx1)`、`H(tx2)`...
- **非葉節點**：將子節點雜湊串接後再雜湊，例如 `H(H(tx1) || H(tx2))`。
- **根節點（Merkle Root）**：頂端的單一雜湊，寫入區塊頭。

若交易數量為奇數，最後一個節點會與自身重複配對（或補齊），以維持二元樹結構。

Merkle 證明（Merkle Proof）：要證明 `tx3` 在區塊中，只需提供 `tx3` 的雜湊與其兄弟節點雜湊序列（`H(tx4)`、`H(H(tx1)||H(tx2))`...），驗證者從下往上重新雜湊，最後與 Merkle Root 比對。

## 實作步驟

以 Python 擬碼示範建構 Merkle 樹與產生證明：

### 步驟1：計算葉節點雜湊

對每筆交易內容進行雜湊（例如 SHA-256），得到葉節點清單。

### 步驟2：自下而上建構樹

每兩個相鄰雜湊串接後再雜湊，作為父節點；重複直到只剩一個根雜湊。若節點數為奇數，最後一個節點與自身配對。

### 步驟3：產生 Merkle 證明

對指定葉節點，記錄其每一層的兄弟節點雜湊，形成證明路徑。

### 步驟4：驗證證明

從葉雜湊出發，依序與證明中的兄弟雜湊串接並重新雜湊，最後與 Merkle Root 比對是否相等。

## 作業清單

- [ ] 實作 `merkle_root(leaves)`，輸入交易雜湊清單，回傳 Merkle Root。
- [ ] 實作 `merkle_proof(leaves, index)`，回傳指定索引葉節點的證明路徑。
- [ ] 實作 `verify_proof(leaf, proof, root)`，驗證證明是否正確。
- [ ] 測試偶數與奇數數量的葉節點，確認根雜湊正確。
- [ ] 釐清：修改一筆交易內容，Merkle Root 會如何變化？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：奇數節點如何處理？</summary>
當某層節點數為奇數，將最後一個節點與自身重複配對雜湊，或將其直接提升至下一層，視實作約定而定。
</details>

<details>
<summary>提示（中級）：驗證時兄弟雜湊的順序？</summary>
依據目標葉節點是左子節點還是右子節點，決定 `H(current || sibling)` 還是 `H(sibling || current)` 的順序。
</details>

<details>
<summary>摺疊答案（進階）：Merkle樹參考實作</summary>

```python
import hashlib

def H(data):
    if isinstance(data, str):
        data = data.encode()
    return hashlib.sha256(data).digest()

def merkle_root(leaves):
    if not leaves:
        return H(b'')
    layer = list(leaves)
    while len(layer) > 1:
        if len(layer) % 2 == 1:
            layer.append(layer[-1])
        layer = [H(layer[i] + layer[i+1]) for i in range(0, len(layer), 2)]
    return layer[0]

def merkle_proof(leaves, index):
    proof = []
    layer = list(leaves)
    idx = index
    while len(layer) > 1:
        if len(layer) % 2 == 1:
            layer.append(layer[-1])
        if idx % 2 == 0:
            proof.append(('right', layer[idx+1]))
        else:
            proof.append(('left', layer[idx-1]))
        idx //= 2
        layer = [H(layer[i] + layer[i+1]) for i in range(0, len(layer), 2)]
    return proof

def verify_proof(leaf, proof, root):
    current = H(leaf) if isinstance(leaf, str) else leaf
    for position, sibling in proof:
        if position == 'right':
            current = H(current + sibling)
        else:
            current = H(sibling + current)
    return current == root
```

</details>