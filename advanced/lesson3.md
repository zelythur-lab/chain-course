---
layout: page
title: "進階3：數據可用性"
---

# 進階 3：數據可用性（Data Availability）

## 為什麼要學數據可用性

數據可用性（Data Availability, DA）是指區塊鏈上的交易數據是否真的被發布並可供任何人下載驗證。若排序器（sequencer）只發布區塊頭（header）而隱藏交易內容，輕節點無法驗證狀態轉換是否正確，惡意排序器可發生「數據隱藏攻擊」並竊取資金。了解 DA 與數據可用性取樣（DAS），是評估 Rollup 與模組化區塊鏈安全性的關鍵。

## 核心概念講解

### 數據可用性問題

區塊包含交易數據與區塊頭。輕節點只下載區塊頭，無法確認交易內容是否完整發布。若排序器隱藏交易，輕節點仍可能接受無效區塊，導致資金被鎖定或被盜。

### 消除碼（Erasure Coding）

將原始數據擴展為較大的編碼塊，任意部分（如 1/2 或 2/3）塊即可還原原始數據。即使部分數據缺失，只要足夠編碼塊可用，數據即可復原。

### 數據可用性取樣（DAS）

輕節點隨機抽取少量編碼塊進行檢查。若所有輕節點各自抽樣通過，則以極高機率推斷整區塊數據可用，無需下載完整區塊。

### 欺詐證明（Fraud Proof）

若排序器發布無效狀態轉換，全節點可產生簡短的欺詐證明，向輕節點證明區塊不正確，輕節點據此拒絕該區塊。

### DA 層項目

Celestia、Avail、EigenDA 與以太坊 EIP-4844（blob）皆提供數據可用性服務，讓 Rollup 將數據發布外包給專屬 DA 層。

## 實作步驟

以 Python 擬碼實作消除碼編碼與隨機取樣驗證：

### 步驟1：將原始數據分塊

將交易數據切分為 k 個等大小的資料塊（data shards）。

### 步驟2：消除碼編碼

使用 Reed-Solomon 編碼，將 k 個資料塊擴展為 n 個編碼塊（n > k），任意 k 個編碼塊即可還原原始數據。

### 步驟3：發布編碼塊與承諾

計算每個編碼塊的雜湊承諾（commitment），發布區塊頭包含所有承諾的根雜湊。

### 步驟4：輕節點隨機取樣

輕節點隨機選取 s 個塊索引，向節點請求對應編碼塊與 Merkle 證明，驗證塊是否與承諾一致。

### 步驟5：判斷數據可用

若輕節點全部取樣通過，則以高機率認定區塊數據可用；若任一取樣失敗，發出欺詐警告。

## 作業清單

- [ ] 用 Python 實作 Reed-Solomon 簡易編碼，將 k 個資料塊擴展為 n 個編碼塊。
- [ ] 實作 Merkle 承諾樹，計算所有編碼塊雜湊的根雜湊。
- [ ] 實作輕節點隨機取樣函式，驗證取樣塊的 Merkle 證明。
- [ ] 模擬部分編碼塊缺失，驗證剩餘 k 個塊仍能還原原始數據。
- [ ] 撰寫說明：隨機取樣多少塊才能以 99% 機率確認數據可用？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：消除碼的用途？</summary>
將資料擴展後，即使部分塊遺失，只要剩餘足夠塊就能還原全部原始資料。
</details>

<details>
<summary>答案（初級）：擴展與還原擬碼</summary>
```python
encoded = reed_solomon_encode(data_shards, n)  # k -> n
original = reed_solomon_decode(any_k_encoded, k)
```
</details>

<details>
<summary>提示（中級）：輕節點如何驗證取樣塊？</summary>
下載編碼塊與對應的 Merkle 證明，驗證塊雜湊是否對應到區塊頭承諾的葉節點。
</details>

<details>
<summary>答案（中級）：取樣驗證擬碼</summary>
```python
proof = get_merkle_proof(root, index, encoded_shards)
assert verify_merkle_proof(root, index, shard, proof)
```
</details>

<details>
<summary>提示（進階）：取樣數量與安全機率關係？</summary>
取樣越多塊，隱藏數據的機率越低；通常抽樣數十個塊即可將欺騙機率降至極低。
</details>

<details>
<summary>答案（進階）：機率估算擬碼</summary>
```python
# 若惡意隱藏比例為 p，單次取樣命中可用塊機率為 1-p
# s 次獨立取樣皆通過機率為 (1-p)^s，欺騙機率為 1-(1-p)^s
cheat_prob = 1 - (1 - p) ** s
```
</details>

</details>
