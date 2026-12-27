---
layout: page
title: "中階12：合約升級模式"
---

# 中階 12：合約升級模式

## 為什麼要學這個

以太坊合約一旦部署無法修改，但實際專案常需修補漏洞或新增功能。合約升級模式讓合約邏輯可更換，同時保留地址與狀態資料，是生產環境合約的重要設計。

## 核心概念

- 代理合約（Proxy）：使用者固定呼叫的地址，將呼叫轉發至實作合約
- 實作合約（Implementation）：包含真實邏輯，可被替換
- 委派呼叫（delegatecall）：以 Proxy 的狀態執行 Implementation 的程式碼
- 存儲衝突（Storage Collision）：Proxy 與 Implementation 變數佈局必須一致
- UUPS（Universal Upgradeable Proxy Standard）：升級邏輯在 Implementation 端
- Transparent Proxy：管理員與使用者呼叫路徑分離，避免衝突
- 不可變代理（Immutable Proxy）與 Beacon Proxy 簡介
- OpenZeppelin Upgradeable Plugins 與 Foundry 部署升級

## 實作步驟

1. 撰寫 `BoxV1` 合約，包含 `store` 與 `retrieve`，繼承 `Initializable`。
2. 部署 `TransparentUpgradeableProxy`，指向 `BoxV1` 作為實作合約。
3. 透過 Proxy 呼叫 `store(42)`，確認狀態儲存在 Proxy 中。
4. 撰寫 `BoxV2`，新增 `increment` 函式，保留相同變數佈局。
5. 部署 `BoxV2`，呼叫 Proxy 的 `upgradeTo(address)` 切換實作。
6. 透過 Proxy 呼叫 `increment`，確認舊狀態保留且新功能可用。
7. 用 Foundry 撰寫升級測試，驗證狀態不遺失與存儲不衝突。

## 作業清單

- [ ] 撰寫 `BoxV1` 與 `BoxV2`，保持變數佈局一致。
- [ ] 部署 Transparent Proxy 並連結 V1。
- [ ] 透過 Proxy 存取與修改狀態。
- [ ] 升級至 `BoxV2` 並驗證新函式可用。
- [ ] 撰寫 Foundry 測試確認升級後狀態完整。

## 分級提示與摺疊答案

### 提示 A（初級）：代理合約
<details>
<summary>點擊查看提示</summary>
Proxy 固定地址，所有呼叫經 delegatecall 轉發到目前的 Implementation。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
使用者與 Proxy 互動，Proxy 再執行 Implementation 邏輯，狀態存在 Proxy。
</details>

### 提示 B（中級）：delegatecall
<details>
<summary>點擊查看提示</summary>
delegatecall 在 Proxy 的儲存上下文執行 Implementation 程式碼，不切換狀態。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
```solidity
(bool success, ) = implementation.delegatecall(msg.data);
```
</details>

### 提示 C（進階）：存儲衝突
<details>
<summary>點擊查看提示</summary>
Proxy 與 Implementation 的狀態變數宣告順序必須一致，否則會誤寫錯誤位置。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
V1 與 V2 都先宣告 `uint256 private value;`，新變數只能追加在最後。
</details>