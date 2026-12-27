---
layout: page
title: "中階17：隱私交易概念"
---

# 中階 17：隱私交易概念

## 為什麼要學這個

區塊鏈交易預設公開，任何人都能查詢地址與餘額。隱私交易讓使用者隱藏交易金額、對象與資產類型，適用於敏感支付與身分保護，但也需符合合規要求。

## 核心概念

- 公開帳本 vs 隱私：以太坊交易預設可公開查詢
- 零知識證明（ZKP）：證明交易合法而不揭露金額與對象
- 承諾（Commitment）：以雜湊鎖定資產，後續揭開時才關聯
- 無度知識轉帳（Shielded Transfer）：資產進入隱私池，內部轉帳不公開
-  Tornado Cash 模式：存入代幣、領回時使用不同地址與證明，切斷關聯
- 監視與合規：隱私工具常被監管關注，開發者需了解 AML/KYC 邊界
- 選擇性揭露：使用者可選擇向特定方披露交易細節

## 實作步驟

1. 撰寫 `PrivacyPool` 合約，使用者存入固定面額代幣並產生承諾（commitment）。
2. 記錄承諾於 Merkle Tree，後續領取時以零知識證明證明持有有效承諾。
3. 撰寫 `withdraw`：使用者提供不同接收地址與 ZK 證明，合約驗證後釋放代幣。
4. 用 Circom 撰寫電路，證明「我知道一個未被使用的承諾」且不重複領取（nullifier）。
5. 部署到 Sepolia 並測試存入與私密領回流程。
6. 撰寫 Foundry 測試驗證重複領取被拒絕，且領回地址與存入地址無關聯。

## 作業清單

- [ ] 撰寫隱私池合約與承諾儲存邏輯。
- [ ] 實作 Merkle Tree 儲存承諾。
- [ ] 撰寫 Circom 電路產生零知識證明。
- [ ] 實作 `withdraw` 驗證證明並釋放代幣。
- [ ] 撰寫 Foundry 測試驗證隱私與防重複領取。

## 分級提示與摺疊答案

### 提示 A（初級）：隱私交易
<details>
<summary>點擊查看提示</summary>
隱私交易透過零知識證明驗證交易合法性，但不公開金額與交易對雙方。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
存入固定金額後，領取者以新地址與證明領回，外部無法連結兩筆交易。
</details>

### 提示 B（中級）：承諾與 Merkle Tree
<details>
<summary>點擊查看提示</summary>
將存入者的承諾雜湊後放入 Merkle Tree，領取時提供 Merkle 證明證明承諾存在。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
```solidity
require(merkleTree.verify(proof, root, commitment), "Invalid commitment");
```
</details>

### 提示 C（進階）：Nullifier 防重複
<details>
<summary>點擊查看提示</summary>
每筆承諾對應一個 nullifier，已使用的 nullifier 被標記，防止同一筆資產領取兩次。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
```solidity
require(!usedNullifiers[nullifier], "Already spent");
usedNullifiers[nullifier] = true;
```
</details>