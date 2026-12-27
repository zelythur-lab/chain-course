---
layout: page
title: "中階3：AMM與Uniswap"
---

# 中階 3：AMM 與 Uniswap

## 為什麼要學這個

自動化做市商（AMM）是去中心化交易所的核心，Uniswap 是最具代表的實作。理解常數乘積公式與流動性池，是進入 DeFi 開發的必修課。

## 核心概念

- 常數乘積公式：`x * y = k`
- 流動性池（Liquidity Pool）與 LP Token
- 兩種代幣的價格比例由池子儲備量決定
- 交易費用（fee）計入 `k`，讓池子隨時間增長
- 滑點（slippage）與最小接收量 `amountOutMin`
- Uniswap V2 路由器：`swapExactTokensForTokens`
- 無常損失（Impermanent Loss）簡介

## 實作步驟

1. 撰寫簡易 `AMM` 合約，儲備 `tokenA` 與 `tokenB`。
2. 實作 `addLiquidity`，按比例存入兩代幣並鑄造 LP Token。
3. 實作 `removeLiquidity`，燒燬 LP Token 並按比例領回代幣。
4. 實作 `swap`，依 `x * y = k` 計算輸出量，扣除交易費後更新儲備。
5. 使用 OpenZeppelin `ERC20` 部署兩組測試代幣。
6. 用 Foundry 撰寫測試：流動性提供、交易換算、滑點檢查。

## 作業清單

- [ ] 撰寫 `x * y = k` 計算邏輯，處理整數除法無尾數。
- [ ] 實作 `addLiquidity` 與 `removeLiquidity`。
- [ ] 加入 0.3% 交易費，計入儲備量 `k`。
- [ ] 實作 `amountOutMin` 滑點保護。
- [ ] 撰寫 Foundry 測試驗證交換正確性與防滑點。

## 分級提示與摺疊答案

### 提示 A（初級）：常數乘積公式
<details>
<summary>點擊查看提示</summary>
`x * y = k` 意味著兩代幣儲備量乘積固定，交換一種代幣會改變另一種的價格。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
輸入 `dx` 數量 tokenA，輸出 tokenB 數量 `dy = y - (x * y) / (x + dx)`。
</details>

### 提示 B（中級）：滑點保護
<details>
<summary>點擊查看提示</summary>
使用者設定 `amountOutMin`，實際輸出低於此值則交易回復。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
```solidity
require(amountOut >= amountOutMin, "Excessive slippage");
```
</details>

### 提示 C（進階）：無常損失
<details>
<summary>點擊查看提示</summary>
當兩代幣價格偏離初始比例時，持有 LP 的價值低於單純持有兩代幣。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
價格變動越大，無常損失越顯著；交易費可部分抵銷此損失。
</details>