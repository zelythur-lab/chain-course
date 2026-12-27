---
layout: page
title: 基礎12：ERC20代幣
---

# 基礎12：ERC20代幣

## 為什麼要學 ERC20

ERC20 是以太坊最廣泛使用的同質化代幣標準（Fungible Token）。USDT、USDC、UNI、LINK 等主流代幣皆採此標準。理解 ERC20 是與錢包、交易所、DeFi 協議整合的基礎。

標準化讓不同合約介面相容，錢包無需針對每個代幣撰寫專屬程式碼即可顯示餘額與轉帳。

## 核心概念講解

ERC20（EIP-20）規定合約必須實作的函式與事件：

必備函式：

- `totalSupply() view returns (uint256)`：代幣總供應量。
- `balanceOf(address account) view returns (uint256)`：查詢地址餘額。
- `transfer(address recipient, uint256 amount) returns (bool)`：轉移代幣給接收者。
- `allowance(address owner, address spender) view returns (uint256)`：查詢 `spender` 獲 `owner` 授權可動用的數量。
- `approve(address spender, uint256 amount) returns (bool)`：授權 `spender` 最多可動用 `amount`。
- `transferFrom(address sender, address recipient, uint256 amount) returns (bool)`：在授權額度內，從 `sender` 轉帳給 `recipient`。

必備事件：

- `Transfer(address indexed from, address indexed to, uint256 value)`：轉帳時觸發（鑄幣時 `from` 為 0x0，銷毀時 `to` 為 0x0）。
- `Approval(address indexed owner, address indexed spender, uint256 value)`：授權時觸發。

選擇性但常見：

- `name() view returns (string memory)`：代幣名稱。
- `symbol() view returns (string memory)`：代幣代號。
- `decimals() view returns (uint8)`：小數位數，通常為 18。

數學與安全：

- 代幣金額使用 `uint256`，以最小單位表示（例如 18 位小數）。
- `transfer` 與 `transferFrom` 需檢查餘額足夠並防止溢位（Solidity 0.8.x 內建溢位檢查）。

## 實作步驟

以 OpenZeppelin 函式庫建立 ERC20 合約：

### 步驟1：安裝依賴

在 Remix 或 Hardhat 專案中引入 `@openzeppelin/contracts/token/ERC20/ERC20.sol`。

### 步驟2：繼承 ERC20

建立合約繼承 `ERC20(name, symbol)`，在建構函式中鑄造初始供應給部署者。

### 步驟3：設定小數位數

`ERC20` 預設 `decimals()` 為 18，若需調整需覆寫。

### 步驟4：部署與轉帳

部署合約，查詢部署者餘額，向另一地址 `transfer` 部分代幣，確認餘額變動。

### 步驟5：授權與代轉

使用 `approve` 授權第三方，再由第三方呼叫 `transferFrom` 執行代轉，驗證 `allowance` 扣減。

## 作業清單

- [ ] 部署一個 ERC20 合約，名稱「測試幣」、代號「TST」、供應量 1,000,000。
- [ ] 查詢部署者與接收者的 `balanceOf`。
- [ ] 執行 `transfer` 將 100 幣轉給另一地址，確認 `Transfer` 事件觸發。
- [ ] 執行 `approve` 授權第三方 50 幣，再以第三方身分呼叫 `transferFrom`。
- [ ] 嘗試轉帳超過餘額，確認交易失敗（revert）。
- [ ] 釐清：ERC20 轉帳時誰支付 Gas？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：ERC20 轉帳誰付 Gas？</summary>
發起 `transfer` 交易的地址支付以太坊 Gas（ETH），代幣本身不收取額外手續費，除非合約額外設計。
</details>

<details>
<summary>提示（中級）：approve 與 transferFrom 搭配用途？</summary>
`approve` 讓代幣持有人授權第三方代為轉帳，`transferFrom` 由第三方在授權額度內執行，常用於 DEX 與 DeFi 質押。
</details>

<details>
<summary>摺疊答案（進階）：ERC20 合約參考（OpenZeppelin 風格）</summary>

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;
import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract TestToken is ERC20 {
    constructor(uint256 initialSupply) ERC20("TestToken", "TST") {
        _mint(msg.sender, initialSupply);
    }
}
```

部署參數 `initialSupply` 以最小單位計算，例如 1,000,000 幣且 decimals 為 18，則傳入 `1000000 * 10**18`。
</details>