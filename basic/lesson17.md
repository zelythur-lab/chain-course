---
layout: page
title: 基礎17：Layer2概念
---

# 基礎17：Layer2概念

## 為什麼要學 Layer2

以太坊主網（Layer1）安全性高但交易吞吐量有限，擁擠時 Gas 費高昂。Layer2（L2）是建立在 Layer1 之上的擴展網路，將交易移到鏈下處理，再將結果或證明回傳到 Layer1 結算，以提升速度、降低費用，同時繼承 Layer1 的安全性。

理解 L2 是使用低成本鏈上應用與處理跨層提領的基礎。

## 核心概念講解

Layer2 與 Layer1 的關係：

- Layer1 負責安全、共識與最終結算。
- Layer2 負責執行交易、排序與狀態更新，定期將壓縮的交易數據或零知識證明發布到 Layer1。

主要 L2 技術類型：

### 1. 滾動匯總（Rollup）

將大量交易打包在鏈下執行，只將壓縮後的交易數據（calldata）或狀態承諾發布到以太坊。

- **樂觀滾動匯總（Optimistic Rollup）**：預設交易有效，設有挑戰期（如 7 天），任何人可提交欺詐證明反駁無效交易。例如 Arbitrum、Optimism。
  - 優點：相容 EVM，遷移合約較容易。
  - 缺點：提領至 Layer1 需等待挑戰期。

- **零知識滾動匯總（ZK Rollup）**：每批次交易附上零知識證明（SNARK/STARK），證明狀態轉移正確，無需挑戰期。例如 zkSync、Starknet。
  - 優點：提領快、安全性強。
  - 缺點：EVM 相容性較難實現，證明生成計算量大。

### 2. 狀態通道（State Channel）

參與者鏈下多次交易，只在開通與關閉通道時上鏈。適合高頻小額支付（如閃電網路是比特幣的狀態通道，以太坊有 Raiden）。

### 3. Plasma

將子鏈區塊根雜湊提交到 Layer1，有退出與挑戰機制。因複雜與安全性考量，近年較少新項目採用。

L2 提領流程（以 Rollup 為例）：

1. 使用者在 L2 發起提領交易，鎖定 L2 資產。
2. L2 節點將提領證明（或欺詐證明窗口）發布到 Layer1。
3. 樂觀 Rollup 等待挑戰期結束；ZK Rollup 驗證零知識證明後即可。
4. Layer1 鏈上橋合約將資產釋放給使用者 Layer1 地址。

## 實作步驟

以 Arbitrum / Optimism 風格理解用戶流程：

### 步驟1：橋接資產進 L2

在 Layer1 橋合約鎖定 ETH 或 ERC20，L2 對應地址收到相同金額資產。

### 步驟2：在 L2 進行交易

使用 L2 錢包（如 MetaMask 切換 Arbitrum 網路）進行轉帳、DEX 交換，Gas 費極低。

### 步驟3：從 L2 提領回 Layer1

發起提領，樂觀 Rollup 需等待挑戰期（數天），ZK Rollup 則較快。

### 步驟4：使用 L2 專屬 DApp

連接 L2 網路與 DeFi 協議（如 Uniswap on Arbitrum），體驗低手續費交易。

### 步驟5：比較 Gas 費用

記錄同一筆交易在 Layer1 與 L2 的 Gas 消耗與費用差異。

## 作業清單

- [ ] 在 MetaMask 新增 Arbitrum Sepolia 或 Optimism Sepolia 測試網。
- [ ] 從以太坊 Sepolia 將少量測試 ETH 橋接到 L2，觀察時間與手續費。
- [ ] 在 L2 上進行一筆 Uniswap 交換，比較與以太坊主網預估 Gas 費。
- [ ] 嘗試從 L2 提領回 Layer1，記錄樂觀 Rollup 的挑戰期等待時間。
- [ ] 列出三個主流 L2 及其類型（Optimistic / ZK）。
- [ ] 釐清：L2 是否有自己的共識機制，還是完全依賴 Layer1？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：L2 與 Layer1 差異？</summary>
Layer1 是以太坊主網負責安全與結算；L2 在其之上處理交易以降低費用與提升速度，最終結果仍回到 Layer1。
</details>

<details>
<summary>提示（中級）：樂觀與 ZK Rollup 最大差異？</summary>
樂觀 Rollup 預設有效並設挑戰期；ZK Rollup 須附零知識證明，驗證後即確定，無挑戰期，提領較快。
</details>

<details>
<summary>摺疊答案（進階）：L2 提領延遲比較參考</summary>

| 類型 | 提領至 Layer1 延遲 | 原因 |
|------|------------------|------|
| Optimistic Rollup | 約 7 天 | 欺詐證明挑戰期 |
| ZK Rollup | 約 10-30 分鐘 | 零知識證明生成與驗證時間 |

實際時間依各專案橋設計而異，部分 L2 提供第三方「快速提領」服務，以流動性換取即時性，但需額外費用與信任。
</details>