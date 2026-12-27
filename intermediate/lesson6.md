---
layout: page
title: "中階6：DAO治理"
---

# 中階 6：DAO 治理

## 為什麼要學這個

去中心化自治組織（DAO）讓社群透過代幣投票決定合約參數、財庫支出與升級方案。理解治理流程與提案生命週期，是建立社群自治專案的基礎。

## 核心概念

- 治理代幣（Governance Token）代表投票權
- 提案（Proposal）生命週期：建立 → 等待 → 活躍 → 結束 → 執行
- 投票權重通常與持有代幣數量成正比
- 時間鎖（Timelock）延遲執行，防止惡意提案立即生效
- 門檻（Quorum）：參與投票人數或代幣比例需達最低門檻
- OpenZeppelin `Governor`、`TimelockController`、`Token`
- 投票類型：For / Against / Abstain

## 實作步驟

1. 部署 ERC20 治理代幣，分配給初始成員。
2. 部署 `TimelockController`，設定最小執行延遲（例如 2 天）。
3. 部署 `Governor`，連結治理代幣與時間鎖。
4. 撰寫提案：修改合約參數或轉移財庫資金。
5. 成員以治理代幣投票，達到 Quorum 且通過後進入時間鎖隊列。
6. 等待延遲期滿後，透過 `execute` 執行提案操作。

## 作業清單

- [ ] 部署 ERC20 治理代幣並分配投票權。
- [ ] 部署 TimelockController 與 Governor。
- [ ] 建立提案並讓成員投票。
- [ ] 驗證 Quorum 與通過門檻邏輯。
- [ ] 執行時間鎖隊列中的提案，確認操作生效。

## 分級提示與摺疊答案

### 提示 A（初級）：提案流程
<details>
<summary>點擊查看提示</summary>
提案建立後進入等待期，進入活躍期才可投票，結束後若通過則排入時間鎖。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
`create` → `waiting` → `active` → `succeeded` → `queued` → `executed`。
</details>

### 提示 B（中級）：時間鎖作用
<details>
<summary>點擊查看提示</summary>
時間鎖延遲提案執行，給社群時間檢視與因應惡意提案。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
`TimelockController` 設定 `minDelay`，提案通過後必須等待該時間才能 `execute`。
</details>

### 提示 C（進階）：Quorum
<details>
<summary>點擊查看提示</summary>
Quorum 是通過所需的最低投票代幣總數，不足則提案失敗。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
```solidity
uint256 votesFor = ...;
require(votesFor >= quorum, "Quorum not reached");
```
</details>