---
layout: page
title: 基礎11：Solidity基礎
---

# 基礎11：Solidity基礎

## 為什麼要學 Solidity

Solidity 是以太坊最主流的智慧合約語言，語法類似 JavaScript，編譯後以 EVM 位元組碼執行。學習 Solidity 基礎是開發去中心化應用（DApp）、代幣與 DeFi 協議的第一步。

合約一旦部署即無法修改（除非預先設計升級機制），因此程式碼錯誤可能導致資產永久鎖定或被盜，安全意識貫穿整個學習過程。

## 核心概念講解

合約結構：

```solidity
contract 合約名稱 {
    // 狀態變數：儲存在區塊鏈上
    // 函式：定義合約行為
    // 事件：對外通知
    // 修飾詞：修改函式行為
}
```

常見資料型別：

- `uint256` / `int256`：無符號/有符號 256 位元整數
- `address`：以太坊地址，20 位元組
- `bool`、`string`、`bytes`
- `mapping(key => value)`：鍵值儲存，類似字典
- `array`：陣列，可固定長度或動態

可見性與狀態可變性：

- `public`：內部與外部皆可呼叫，自動產生 getter（僅對狀態變數）。
- `external`：僅外部可呼叫，Gas 較省。
- `internal`：僅合約內部與繼承合約可呼叫。
- `private`：僅當前合約內部可呼叫。
- `view`：不修改狀態，不消耗呼叫者 Gas（離鏈呼叫）。
- `pure`：不讀也不寫狀態。
- `payable`：可接受 Ether 轉帳。

特別全域變數：

- `msg.sender`：呼叫者地址
- `msg.value`：隨附 Ether 數量（Wei）
- `block.timestamp`：區塊時間
- `block.number`：區塊高度

## 實作步驟

以 Remix 部署與互動：

### 步驟1：建立合約檔

新增 `SimpleStorage.sol`，指定 SPDX 授權標識與 Solidity 版本（如 `^0.8.0`）。

### 步驟2：宣告狀態變數與函式

建立一個 `uint256` 狀態變數，提供 `set` 與 `get` 函式。

### 步驟3：編譯與部署

在 Remix 中選擇編譯器版本，編譯後以「Deploy & run transactions」頁籤部署到本地區塊鏈或測試網。

### 步驟4：呼叫函式

透過 Remix 介面呼叫 `set(42)`，再呼叫 `get()` 確認回傳值。

### 步驟5：檢視交易資料

查看部署與呼叫交易的 Gas 消耗、輸入資料與事件日誌。

## 作業清單

- [ ] 在 Remix 建立 `Greeter` 合約，包含 `greeting` 狀態變數、`setGreeting(string)` 與 `greet()` view 函式。
- [ ] 部署合約並呼叫 `setGreeting("Hello, World!")`，確認 `greet()` 回傳正確。
- [ ] 將函式可見性改為 `external`，觀察 Remix 提示與 Gas 差異。
- [ ] 加入 `onlyOwner` 修飾詞，限制只有部署者可呼叫 `setGreeting`。
- [ ] 釐清：為什麼 `view` 函式在離鏈呼叫時不消耗 Ether？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：public 與 external 差異？</summary>
`public` 可內部與外部呼叫，`external` 僅外部可呼叫，對外部呼叫較省 Gas。
</details>

<details>
<summary>提示（中級）：view 與 pure 的差異？</summary>
`view` 只讀不寫狀態；`pure` 不讀也不寫狀態，只依賴輸入參數與區塊鏈全域資訊。
</details>

<details>
<summary>摺疊答案（進階）：Solidity 基礎合約參考</summary>

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract Greeter {
    string public greeting;
    address public owner;

    constructor(string memory _greeting) {
        greeting = _greeting;
        owner = msg.sender;
    }

    modifier onlyOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }

    function setGreeting(string memory _greeting) public onlyOwner {
        greeting = _greeting;
    }

    function greet() public view returns (string memory) {
        return greeting;
    }
}
```

部署後，只有 `owner` 地址可呼叫 `setGreeting`；其他地址呼叫會因 `require` 失敗而回復。
</details>