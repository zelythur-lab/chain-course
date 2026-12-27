---
layout: page
title: "中階8：Rollup深入"
---

# 中階 8：Rollup 深入

## 為什麼要學這個

Rollup 是以太坊擴容方案，將交易移到鏈下處理，僅將壓縮後的資料或證明上傳主網。理解 Rollup 架構是開發 Layer 2 應用與跨鏈橋的基礎。

## 核心概念

- Rollup 將交易執行移至鏈下，資料上傳以太坊主網
- Optimistic Rollup：預設交易正確，設有挑戰期與欺詐證明
- ZK Rollup：每筆狀態變更附帶零知識證明，立即驗證
- 序列者（Sequencer）：排序並打包鏈下交易
- 欺詐證明（Fraud Proof）：在挑戰期內證明交易不正確
- 資料可用性（Data Availability）：確保鏈下狀態可被重建
- 橋（Bridge）：將資產在 L1 與 L2 之間轉移

## 實作步驟

1. 部署以太坊 Sepolia 上的 L1 橋合約，儲存鎖定資產。
2. 撰寫 L2 合約模擬，處理鏈下交易並產生狀態根。
3. 實作 `deposit`：使用者在 L1 鎖定 ERC20，L2 鑄造等值代幣。
4. 實作 `withdraw`：L2 燒燬代幣，經過挑戰期後 L1 解鎖。
5. 撰寫欺詐證明驗證邏輯（簡化版），驗證狀態轉移正確性。
6. 用 Foundry 模擬 L1 存取與 L2 提領流程。

## 作業清單

- [ ] 部署 L1 橋合約並鎖定 ERC20 資產。
- [ ] 實作 L2 存入與鑄造邏輯。
- [ ] 實作 L2 燒燬與 L1 提領邏輯。
- [ ] 加入挑戰期與欺詐證明檢查。
- [ ] 撰寫 Foundry 測試覆蓋跨層存取流程。

## 分級提示與摺疊答案

### 提示 A（初級）：Rollup 是什麼
<details>
<summary>點擊查看提示</summary>
交易在鏈下執行，只把壓縮後的交易資料或狀態根上傳到以太坊。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
L2 處理大量交易降低 Gas，以太坊僅負責資料存取與安全性。
</details>

### 提示 B（中級）：Optimistic vs ZK
<details>
<summary>點擊查看提示</summary>
Optimistic 預設正確並設挑戰期；ZK 每批次附上有效性證明。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
Optimistic 提領需等待挑戰期（約 7 天），ZK 驗證後可立即提領。
</details>

### 提示 C（進階）：資料可用性
<details>
<summary>點擊查看提示</summary>
若鏈下資料不可用，使用者無法重建狀態，橋可能無法提領資產。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
Rollup 將交易資料（calldata）發布到以太坊，確保任何人都能下載並驗證。
</details>