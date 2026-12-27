---
layout: page
title: "中階18：中階總複習"
---

# 中階 18：中階總複習

## 為什麼要學這個

中階課程涵蓋 Solidity 進階、合約安全、DeFi 協議、預言機、DAO、MEV、Layer 2、零知識證明、跨鏈、帳戶抽象、升級、Gas 優化、測試與部署。本課將知識串聯，協助你準備進入進階專案開發。

## 核心概念總覽

- Solidity：修飾子、自定義錯誤、繼承、可見性、immutable、事件
- 安全：重入攻擊、Checks-Effects-Interactions、nonReentrant、pull 付款
- DeFi：AMM 常數乘積、借貸抵押率、健康係數、清算
- 預言機：Chainlink 讀取價格、stale 檢查、偏差保護
- DAO：治理代幣、提案生命週期、時間鎖、Quorum
- MEV：前置交易、三明治攻擊、Flashbots 私有交易、滑點保護
- Layer 2：Optimistic 與 ZK Rollup、序列者、欺詐證明、資料可用性
- zk：電路、SNARK/STARK、可信設定、Solidity 驗證器
- 跨鏈：中繼者、訊息驗證、nonce 防重放、Lock/Mint 橋
- 帳戶抽象：ERC-4337、UserOperation、EntryPoint、Paymaster
- 升級：代理合約、delegatecall、UUPS、存儲衝突
- Gas：calldata、immutable、storage packing、unchecked
- 測試：Foundry、setUp、vm.expectRevert、vm.prank、Gas 報告
- 部署：部署腳本、.env 私鑰管理、Etherscan 驗證

## 實作步驟

1. 回顧每課作業，補齊未完成項目。
2. 撰寫一個綜合合約：使用帳戶抽象錢包、預言機價格與斷路機制的借貸原型。
3. 加入重入防護、Gas 優化與升級代理架構。
4. 撰寫 Foundry 測試覆蓋正常流程、攻擊情境與邊界條件。
5. 部署到 Sepolia 並完成 Etherscan 原始碼驗證。
6. 撰寫複習筆記，記錄每個模組的關鍵風險與最佳實踐。

## 作業清單

- [ ] 複習 17 課的核心概念與程式碼片段。
- [ ] 撰寫綜合借貸原型合約。
- [ ] 加入重入防護、斷路與升級代理。
- [ ] 撰寫 Foundry 測試，達成高覆蓋率。
- [ ] 部署到 Sepolia 並完成 Etherscan 驗證。
- [ ] 整理複習筆記，準備進階課程。

## 分級提示與摺疊答案

### 提示 A（初級）：從哪開始複習
<details>
<summary>點擊查看提示</summary>
先從自己覺得最薄弱的課開始，重新閱讀該課的實作步驟與作業。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
建議按課程順序快速瀏覽，標記不熟悉的主題後集中補強。
</details>

### 提示 B（中級）：綜合合約架構
<details>
<summary>點擊查看提示</summary>
將預言機價格讀取、重入防護與升級代理分層，避免單一合約過於臃腫。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
Proxy → LendingLogic → OracleReader，各層職責分離，方便獨立測試與升級。
</details>

### 提示 C（進階）：進階課準備
<details>
<summary>點擊查看提示</summary>
確認你能獨立撰寫 Foundry 測試、部署驗證合約，並說明重入與 MEV 風險。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
達成上述能力即可進入進階課程，專注於複雜協議與系統級安全設計。
</details>