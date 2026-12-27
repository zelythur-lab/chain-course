---
layout: page
title: "中階10：跨鏈訊息"
---

# 中階 10：跨鏈訊息

## 為什麼要學這個

多鏈生態下，資產與訊息需要在以太坊、Polygon、Arbitrum 等鏈之間傳遞。跨鏈訊息協議（Cross-chain Messaging）讓合約能呼叫另一條鏈上的合約，是構建多鏈應用的核心。

## 核心概念

- 跨鏈訊息：鏈 A 合約發送訊息，鏈 B 合約接收並執行
- 中繼者（Relayer）：將訊息從來源鏈傳遞到目的鏈
- 訊息驗證：目的鏈確認訊息確實來自來源鏈且未被竄改
- 光客戶端（Light Client）：在目的鏈驗證來源鏈的區塊頭
- 原生資產橋 vs 合成資產：Lock/Mint 與 Burn/Release 模式
- Chainlink CCIP、LayerZero、Wormhole 等協議簡介
- 重複執行保護（Replay Protection）：同一訊息不應執行兩次

## 實作步驟

1. 在兩個本地 Anvil 鏈（鏈 A 與鏈 B）分別部署 `CrossChainSender` 與 `CrossChainReceiver`。
2. 實作 `sendMessage(targetChain, recipient, data)` 發送跨鏈訊息。
3. 模擬中繼者抓取來源鏈事件，在目的鏈呼叫 `executeMessage`。
4. 加入訊息識別碼（messageId）與 nonce，防止重放攻擊。
5. 實作 Lock/Mint：鏈 A 鎖定 ERC20，鏈 B 鑄造等值代幣。
6. 撰寫 Foundry 測試跨兩鏈的訊息傳遞與資產轉移。

## 作業清單

- [ ] 在兩鏈部署發送與接收合約。
- [ ] 實作跨鏈訊息發送與執行邏輯。
- [ ] 模擬中繼者傳遞訊息。
- [ ] 加入 nonce 防重放機制。
- [ ] 撰寫 Foundry 測試驗證跨鏈資產轉移。

## 分級提示與摺疊答案

### 提示 A（初級）：跨鏈訊息
<details>
<summary>點擊查看提示</summary>
鏈 A 發出事件，中繼者監聽後在鏈 B 呼叫對應函式，完成訊息傳遞。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
`MessageSent` 事件 → Relayer 抓取 → `executeMessage` on Chain B。
</details>

### 提示 B（中級）：防重放
<details>
<summary>點擊查看提示</summary>
每條訊息帶有唯一 nonce，目的鏈紀錄已處理的 nonce，重複訊息被拒絕。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
```solidity
require(!processed[messageId], "Message already processed");
processed[messageId] = true;
```
</details>

### 提示 C（進階）：Lock/Mint 模式
<details>
<summary>點擊查看提示</summary>
使用者在來源鏈鎖定代幣，目的鏈根據驗證訊息鑄造等值代幣，提領時反向燒燬與解鎖。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
Chain A `lock(token, amount)` → 訊息 → Chain B `mint(to, amount)`；提領 `burn` 後 Chain A `unlock`。
</details>