---
layout: page
title: "中階4：借貸協議"
---

# 中階 4：借貸協議

## 為什麼要學這個

借貸協議（如 Aave、Compound）是 DeFi 基礎設施，使用者存入資產賺利息，或以抵押品借入其他資產。理解抵押率、利率模型與清算機制，是開發金融合約的關鍵。

## 核心概念

- 供款人（lender）存入資產獲得 aToken/cToken，累積利息
- 借款人需存入抵押品，借入額度受抵押率限制
- 抵押率（Collateral Factor）與清算閾值（Liquidation Threshold）
- 利率模型：利用率越高，借款利率越高
- 健康係數（Health Factor）低於 1 時觸發清算
- 清算人（liquidator）償還部分借款並折扣取得抵押品
- 價格依賴預言機（Oracle）來判斷抵押品價值

## 實作步驟

1. 撰寫 `LendingPool` 合約，記錄使用者存入與借出餘額。
2. 實作 `deposit` 與 `withdraw`，使用者存入 ERC20 代幣賺利息。
3. 實作 `borrow`，檢查抵押品價值與借款上限。
4. 實作 `repay`，歸還借款並釋放抵押額度。
5. 實作 `liquidate`，當健康係數低於閾值時允許清算。
6. 用 Foundry 模擬價格波動，測試清算機制是否正常啟動。

## 作業清單

- [ ] 實作 `deposit` / `withdraw` 與利息累積。
- [ ] 實作 `borrow` 與抵押率檢查。
- [ ] 計算健康係數，低於 1 時標記可清算。
- [ ] 實作 `liquidate`，清算人取得折扣抵押品。
- [ ] 撰寫 Foundry 測試覆蓋正常借還與清算情境。

## 分級提示與摺疊答案

### 提示 A（初級）：抵押品與借款
<details>
<summary>點擊查看提示</summary>
使用者必須先存入抵押品，才能借出不超過抵押價值比例的資產。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
`borrowAmount <= collateralValue * collateralFactor`。
</details>

### 提示 B（中級）：健康係數
<details>
<summary>點擊查看提示</summary>
`Health Factor = (抵押品價值 × 清算閾值) / 借款總價值`，低於 1 即可清算。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
```solidity
uint256 hf = (collateralValue * liquidationThreshold) / debtValue;
if (hf < 1e18) revert UnsafeHealthFactor();
```
</details>

### 提示 C（進階）：清算獎勵
<details>
<summary>點擊查看提示</summary>
清算人償還部分借款，以折扣價取得等值抵押品作為報酬。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
清算人償還 `debtRepay`，取得 `debtRepay × (1 + liquidationBonus)` 的抵押品。
</details>