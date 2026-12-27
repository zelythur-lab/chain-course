---
layout: page
title: "中階15：部署與驗證"
---

# 中階 15：部署與驗證

## 為什麼要學這個

合約寫完測試通過後，還需部署到測試網或主網，並公開原始碼讓使用者驗證。驗證後 Etherscan 可顯示可讀合約程式碼，提升專案透明度與可信度。

## 核心概念

- 部署網路：本地 Anvil、測試網（Sepolia、Amoy）、主網
- 私鑰管理：`.env` 儲存私鑰，切勿上傳到版本控制
- 部署腳本：Foundry `script` 與 `Broadcast`，或 Hardhat/Thirdweb
- 合約驗證：將原始碼與編譯輸出上傳至 Etherscan / Sourcify
- 构建參數（Constructor arguments）：驗證時需提供正確建構子參數
- 版本控制：部署後紀錄合約地址、區塊高度、交易雜湊
- 多網路部署：使用 `foundry.toml` 或環境變數切換 RPC

## 實作步驟

1. 撰寫 `Deploy.s.sol` 部署腳本，使用 `vm.broadcast` 發送部署交易。
2. 設定 `.env` 儲存 `PRIVATE_KEY` 與各網路 `RPC_URL`。
3. 部署合約到 Sepolia 測試網，紀錄合約地址。
4. 使用 `forge verify-contract` 或 Etherscan API 上傳原始碼進行驗證。
5. 提供建構子參數（如初始擁有者地址）以完成驗證比對。
6. 在 Etherscan 確認合約顯示為 Verified，並可與合約直接互動。

## 作業清單

- [ ] 撰寫 Foundry 部署腳本。
- [ ] 設定 `.env` 管理私鑰與 RPC URL。
- [ ] 部署合約到 Sepolia 測試網。
- [ ] 上傳原始碼並完成 Etherscan 驗證。
- [ ] 紀錄部署地址與交易雜湊至部署日誌。

## 分級提示與摺疊答案

### 提示 A（初級）：部署腳本
<details>
<summary>點擊查看提示</summary>
Foundry 用 Solidity 撰寫腳本，繼承 `Script`，在 `run` 函式中呼叫 `create` 部署合約。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
```solidity
function run() public {
    vm.broadcast();
    new Vault();
}
```
</details>

### 提示 B（中級）：驗證參數
<details>
<summary>點擊查看提示</summary>
驗證時若合約有建構子參數，需以 ABI 編碼格式提供，否則比對失敗。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
```bash
forge verify-contract --constructor-args args.json <address> <contract>
```
</details>

### 提示 C（進階）：私鑰安全
<details>
<summary>點擊查看提示</summary>
私鑰不得寫死在程式碼，應從環境變數讀取，且 `.env` 列入 `.gitignore`。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
```bash
export PRIVATE_KEY=0x...
forge script script/Deploy.s.sol --rpc-url sepolia --broadcast
```
</details>