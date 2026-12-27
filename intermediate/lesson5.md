---
layout: page
title: "中階5：預言機"
---

# 中階 5：預言機

## 為什麼要學這個

區塊鏈合約無法直接讀取鏈外資料（如代幣價格、天氣、體育賽果）。預言機（Oracle）將鏈外資訊安全地傳入鏈上，是 DeFi 借貸、保險與合成資產的關鍵元件。

## 核心概念

- 預言機的角色：鏈外數據來源 → 鏈上合約
- 推送模式（Push）與拉取模式（Pull）
- Chainlink 數據源（Aggregator）與 `latestRoundData`
- 預言機延遲與價格偏差（stale / deviation）
- 去中心化預言機網路（DON）與多節點簽名
- 價格操縵風險：使用單一來源易被攻擊
- VRF（可驗證隨機函數）簡介

## 實作步驟

1. 在 Sepolia 部署 Chainlink ETH/USD 價格預言機介面合約。
2. 撰寫 `PriceConsumer`，透過 `AggregatorV3Interface` 讀取最新價格。
3. 實作 `getPrice` 回傳價格，並檢查 `updatedAt` 是否過期（stale）。
4. 加入偏差檢查：若價格與上一輪差異過大，拒絕使用。
5. 撰寫 `Insurance` 合約，依預言機價格判斷是否觸發理賠。
6. 用 Foundry 模擬預言機回傳錯誤價格，測試合約防護邏輯。

## 作業清單

- [ ] 使用 Chainlink 介面讀取 ETH/USD 價格。
- [ ] 檢查 `updatedAt` 避免使用過時價格。
- [ ] 加入價格偏差上限保護。
- [ ] 撰寫依預言機觸發的合約邏輯（如理賠）。
- [ ] 撰寫 Foundry 測試覆蓋正常與異常價格情境。

## 分級提示與摺疊答案

### 提示 A（初級）：讀取 Chainlink 價格
<details>
<summary>點擊查看提示</summary>
建立 `AggregatorV3Interface` 實例，呼叫 `latestRoundData()` 取得價格與時間戳。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
```solidity
AggregatorV3Interface priceFeed = AggregatorV3Interface(0x...");
(int80 roundID, int256 price, , uint256 updatedAt, ) = priceFeed.latestRoundData();
```
</details>

### 提示 B（中級）：防止過時價格
<details>
<summary>點擊查看提示</summary>
比較 `block.timestamp` 與 `updatedAt`，超過設定閾視為 stale 並回復。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
```solidity
require(block.timestamp - updatedAt <= maxStaleness, "Stale price");
```
</details>

### 提示 C（進階）：去中心化與操縵
<details>
<summary>點擊查看提示</summary>
單一數據來源可被操縵，建議取多個預言機中位數或使用 Chainlink 聚合器。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
Chainlink Aggregator 已由多節點計算中位數，合約直接調用即可獲得較強抗操縵性。
</details>