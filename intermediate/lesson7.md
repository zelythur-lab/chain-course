---
layout: page
title: "中階7：MEV概念"
---

# 中階 7：MEV 概念

## 為什麼要學這個

最大可提取價值（MEV）是區塊鏈驗證者或搜索者透過重新排序、插入或刪除交易而獲得的額外利潤。理解 MEV 幫助開發者與使用者避免被三明治攻擊與前置交易損害。

## 核心概念

- MEV：Maximum Extractable Value，原稱 Miner Extractable Value
- 前置交易（Front-running）：搶在目標交易之前插入
- 後置交易（Back-running）：在目標交易之後緊跟
- 三明治攻擊（Sandwich）：前置買入、目標買入推高價格、後置賣出
- 清算 MEV：借貸協議清算時搶先執行
- 區塊空間拍賣：搜索者透過高 Gas 費搶佔區塊位置
- Flashbots：私有交易通道，避免交易進入公開記憶池

## 實作步驟

1. 在本地 Anvil 建立兩筆 ERC20 交換交易，觀察交易順序對價格的影響。
2. 撰寫前置交易腳本，在受害者交易前以較高 Gas 費搶先執行。
3. 模擬三明治攻擊，計算受害者滑點損失與攻擊者利潤。
4. 使用 Flashbots Protect RPC 發送交易，避免進入公開記憶池。
5. 撰寫 `MEVProtection` 合約，限制單筆交易價格偏差上限。
6. 用 Foundry 撰寫測試，驗證私有通道交易不被前置。

## 作業清單

- [ ] 模擬前置交易並紀錄受害者滑點損失。
- [ ] 實作三明治攻擊腳本並計算攻擊者利潤。
- [ ] 透過 Flashbots 發送私有交易。
- [ ] 在合約中加入價格偏差保護（slippage control）。
- [ ] 撰寫 Foundry 測試驗證 MEV 防護效果。

## 分級提示與摺疊答案

### 提示 A（初級）：MEV 是什麼
<details>
<summary>點擊查看提示</summary>
MEV 是區塊生產者透過調整交易順序而能額外賺取的價值。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
例如驗證者將大額買單插入其他買單之前，先買低價再賣高價賺取差額。
</details>

### 提示 B（中級）：三明治攻擊
<details>
<summary>點擊查看提示</summary>
攻擊者在受害者買單前買入推高價格，受害者買入後攻擊者立即賣出獲利。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
前置買入 → 受害者買入（價格上升）→ 後置賣出，利用價差套利。
</details>

### 提示 C（進階）：Flashbots
<details>
<summary>點擊查看提示</summary>
Flashbots 讓交易直接送給礦工/驗證者，不經過公開記憶池，避免被前置。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
使用 Flashbots Protect RPC 或 `eth_sendPrivateTransaction` 發送交易。
</details>