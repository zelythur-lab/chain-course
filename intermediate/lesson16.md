---
layout: page
title: "中階16：MEV保護"
---

# 中階 16：MEV 保護

## 為什麼要學這個

MEV 攻擊如三明治與前置交易會造成使用者滑點損失。開發者需在合約與交易發送層加入防護，降低使用者被搜索者剝削的風險。

## 核心概念

- 交易隱私：避免交易進入公開記憶池（mempool）
- Flashbots Protect：私有 RPC 端點，交易直接送給區塊生產者
- 私有交易通道：避免被前置交易監聽與攻擊
- 滑點保護：交易設定 `amountOutMin`，價格偏差過大則回復
- 批次交易：將多個操作合併，降低被夾擊的機會
- 順序依賴性：避免合約邏輯過度依賴交易在區塊中的位置
- MEV-shield：錢包層級保護，將交易路由至私有通道

## 實作步驟

1. 撰寫 `SwapWithSlippage` 合約，交易時設定 `amountOutMin` 嚴格限制。
2. 使用 Flashbots Protect RPC 發送交易，避免進入公開 mempool。
3. 撰寫測試腳本模擬三明治攻擊，比較公開與私有交易的滑點損失。
4. 在合約中加入 `onlyTrustedCaller`，限制可呼叫關鍵函式的地址。
5. 實作批次交易函式，一次處理多個操作減少暴露次數。
6. 用 Foundry 撰寫測試，驗證滑點保護與私有交易路徑。

## 作業清單

- [ ] 在合約中加入 `amountOutMin` 滑點保護。
- [ ] 透過 Flashbots 發送私有交易。
- [ ] 模擬三明治攻擊並比較損失。
- [ ] 實作批次交易減少 mempool 曝光。
- [ ] 撰寫 Foundry 測試驗證 MEV 防護效果。

## 分級提示與摺疊答案

### 提示 A（初級）：滑點保護
<details>
<summary>點擊查看提示</summary>
使用者設定可接受的最低輸出量，實際輸出低於此值則交易回復，避免被三明治攻擊榨乾。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
```solidity
require(amountOut >= amountOutMin, "Slippage too high");
```
</details>

### 提示 B（中級）：私有交易
<details>
<summary>點擊查看提示</summary>
Flashbots Protect 將交易直接送給礦工/驗證者，不廣播至公開 mempool。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
使用 `https://protect.flashbots.net` RPC 端點發送交易。
</details>

### 提示 C（進階）：批次交易
<details>
<summary>點擊查看提示</summary>
將多個操作封裝為一筆交易，減少在 mempool 中暴露的次數，降低被夾擊機會。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
```solidity
function batchSwap(address[] calldata tokens, uint256[] calldata amounts) external {
    for (uint256 i = 0; i < tokens.length; i++) {
        swap(tokens[i], amounts[i]);
    }
}
```
</details>