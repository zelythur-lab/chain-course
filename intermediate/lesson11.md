---
layout: page
title: "中階11：帳戶抽象"
---

# 中階 11：帳戶抽象

## 為什麼要學這個

傳統外部帳戶（EOA）依賴私鑰，遺失即無法找回，且每筆交易都需持有 ETH 支付 Gas。帳戶抽象（Account Abstraction，ERC-4337）讓合約帳戶擁有自訂驗證邏輯，支援社交恢復、Gas 代付與批次交易。

## 核心概念

- ERC-4337：不修改共識層的帳戶抽象標準
- UserOperation：使用者簽名的操作請求，而非傳統交易
- Bundler：將 UserOperation 打包並送入 EntryPoint 合約
- EntryPoint：驗證與執行 UserOperation 的單一進入點合約
- 合約錢包（Smart Contract Wallet）：使用者資產由合約持有，驗證邏輯可自訂
- Paymaster：第三方支付 Gas 或以代幣支付 Gas
- 簽名驗證：合約錢包可支援 ECDSA、多重簽名、Passkey 等

## 實作步驟

1. 部署 EntryPoint 合約與簡易合約錢包 `SimpleAccount`。
2. 實作 `validateUserOp`，檢查簽名與 nonce，驗證使用者身分。
3. 實作 `execute`，由 EntryPoint 呼叫執行合約錢包內的操作。
4. 撰寫 Bundler 簡化版，將 UserOperation 封裝並發送。
5. 實作 Paymaster，允許第三方贊助 Gas 或接受代幣作為 Gas 費。
6. 用 Foundry 撰寫測試，驗證合約錢包執行轉帳與批次操作。

## 作業清單

- [ ] 部署 EntryPoint 與合約錢包。
- [ ] 實作 `validateUserOp` 驗證簽名。
- [ ] 實作 `execute` 執行使用者操作。
- [ ] 撰寫 Paymaster 贊助 Gas。
- [ ] 撰寫 Foundry 測試驗證 UserOperation 執行流程。

## 分級提示與摺疊答案

### 提示 A（初級）：UserOperation
<details>
<summary>點擊查看提示</summary>
UserOperation 類似交易，但由合約錢包帳戶簽名，由 Bundler 提交上鏈。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
包含 sender、nonce、initCode、callData、gasLimits、signature 等欄位。
</details>

### 提示 B（中級）：EntryPoint
<details>
<summary>點擊查看提示</summary>
EntryPoint 先呼叫合約錢包的 `validateUserOp` 驗證，再執行 `callData` 內的操作。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
```solidity
entryPoint.handleOps(userOps, beneficiary);
```
</details>

### 提示 C（進階）：Paymaster
<details>
<summary>點擊查看提示</summary>
Paymaster 可在 `validatePaymasterUserOp` 中同意贊助 Gas，以降低使用者門檻。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
Paymaster 錢包預先存入 ETH，EntryPoint 從 Paymaster 扣 Gas 費而非使用者。
</details>