---
layout: page
title: 基礎9：SPV輕節點
---

# 基礎9：SPV輕節點

## 為什麼要學 SPV 輕節點

完整節點需下載並驗證所有區塊與交易，儲存需求高（比特幣完整節點數百 GB）。SPV（Simplified Payment Verification，簡易支付驗證）輕節點只下載區塊頭，利用 Merkle 證明驗證交易是否包含在區塊中，適合手機錢包與資源受限設備。

SPV 擴大了區塊鏈的可用性，但犧牲了部分信任模型（依賴節點不誤導交易存在與否）。

## 核心概念講解

SPV 節點只儲存區塊頭（80 bytes，比特幣），不儲存交易內容。區塊頭包含：

- 前一區塊雜湊
- Merkle Root（交易雜湊根）
- 時間戳記
- 難度目標
- Nonce

SPV 驗證交易流程：

1. 輕節點向全節點詢問特定交易的 Merkle 證明與所在區塊頭。
2. 輕節點從區塊頭的 Merkle Root 與證明中的兄弟雜湊，重新計算根雜湊。
3. 若計算結果與區塊頭 Merkle Root 一致，即確認該交易確實包含在該區塊中。
4. 輕節點檢查該區塊是否在最長鏈上（可詢問多個節點比對區塊頭）。

SPV 的局限：

- 無法驗證輸入 UTXO 是否已被花費（需全節點協助）。
- 易受「隔離攻擊」（攻擊者只提供偽造區塊頭給輕節點）。
- Bloom Filter（比特幣舊版 SPV 隱私機制）已被證實隱私較弱，新錢包多改用 BIP-157/158 客戶端側過濾。

## 實作步驟

以 Python 擬碼示範 SPV 驗證 Merkle 證明：

### 步驟1：取得區塊頭與 Merkle 證明

從全節點獲取目標區塊頭（含 Merkle Root）與指定交易的 Merkle Proof。

### 步驟2：重新計算 Merkle Root

從交易雜湊出發，依證明路徑逐層與兄弟雜湊串接並雜湊。

### 步驟3：比對 Merkle Root

將計算結果與區塊頭中的 Merkle Root 比較，相等則交易存在。

### 步驟4：確認區塊在主鏈

比對多個節點提供的區塊頭鏈結，確認該區塊未被重組棄置。

### 步驟5：監控新區塊

輕節點持續接收新區塊頭，更新最長鏈視圖。

## 作業清單

- [ ] 實作 SPV 驗證函式：輸入交易雜湊、Merkle 證明與區塊頭 Merkle Root，回傳是否存在。
- [ ] 撰寫模擬全節點：提供區塊頭與正確 Merkle 證明。
- [ ] 測試篡改交易內容後，驗證應失敗。
- [ ] 閱讀 BIP-157/158，理解客戶端側過濾與 Bloom Filter 的差異。
- [ ] 釐清：SPV 節點能否獨立驗證一筆交易的輸入 UTXO 未被花費？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：SPV 下載什麼？</summary>
SPV 只下載區塊頭（block header），不下載完整交易內容。
</details>

<details>
<summary>提示（中級）：Merkle 證明包含什麼？</summary>
包含目標交易的雜湊，以及從該葉節點到根節點路徑上每一層的兄弟節點雜湊。
</details>

<details>
<summary>摺疊答案（進階）：SPV 驗證參考實作</summary>

```python
class SPVNode:
    def verify_transaction(self, tx_hash, merkle_proof, block_merkle_root):
        current = tx_hash if isinstance(tx_hash, bytes) else tx_hash.encode()
        current = hashlib.sha256(current).digest() if isinstance(tx_hash, str) else tx_hash
        for position, sibling in merkle_proof:
            if position == 'right':
                current = hashlib.sha256(current + sibling).digest()
            else:
                current = hashlib.sha256(sibling + current).digest()
        return current == block_merkle_root

# 使用範例
spv = SPVNode()
is_valid = spv.verify_transaction(tx_hash, proof, block_header.merkle_root)
print("交易存在於區塊中:", is_valid)
```

SPV 節點無法自行知道 UTXO 是否已花費，必須信賴全節點不說謊，或使用擔保服務；這是 SPV 與完整節點的核心信任差異。
</details>