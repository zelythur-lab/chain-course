---
layout: page
title: "中階1：Solidity進階"
---

# 中階 1：Solidity 進階

## 為什麼要學這個

基礎課只教合約怎麼編譯、部署與呼叫，但實際上線的合約需要處理權限控制、升級、錯誤處理與氣體成本。這課把 Solidity 進階特性串起來，讓你寫出可維護、可安全部署的生產等級合約。

## 核心概念

- 修飾子 `modifier` 與權限控制（onlyOwner、角色）
- 自定義錯誤 `Error` 與 `require`/`revert`/`assert` 差別
- 繼承、抽象合約、介面 `interface`
- 函式可見性：`external`、`public`、`internal`、`private`
- `view` 與 `pure` 函式，狀態變數不可變 `immutable` 與常數 `constant`
- 事件 `event` 與 indexed 主題，日誌索引
- 結構體 `struct` 與映射 `mapping` 組合資料模型

## 實作步驟

1. 建立 `AccessControl.sol`，定義 `onlyOwner` 修飾子與 `owner` 狀態變數。
2. 撰寫 `Vault` 合約，繼承 `Ownable`，實作 `deposit` 與 `withdraw`，僅 owner 可提領。
3. 定義自定義錯誤 `InsufficientBalance()`，在 `withdraw` 中用 `revert` 拋出。
4. 加入 `Deposit` 事件，參數以 `indexed` 標記使用者與金額。
5. 用 `immutable` 儲存合約部署時固定的代幣地址，減少 SLOAD 氣費。
6. 編譯：`forge build`，檢查無誤後部署到 Sepolia 測試網。

## 作業清單

- [ ] 撰寫具有 `Owner` 與 `Admin` 兩種角色的權限合約。
- [ ] 實作自定義錯誤取代字串訊息的 `revert`。
- [ ] 為至少三個事件參數加上 `indexed`。
- [ ] 將固定地址改為 `immutable` 並比較氣體消耗。
- [ ] 在 Sepolia 部署並於 Etherscan 驗證合約原始碼。

## 分級提示與摺疊答案

### 提示 A（初級）：修飾子怎麼寫
<details>
<summary>點擊查看提示</summary>
使用 `modifier onlyOwner() { require(msg.sender == owner, "Not owner"); _; }`，`_;` 代表繼續執行函式主體。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
```solidity
modifier onlyOwner() {
    require(msg.sender == owner, "Only owner");
    _;
}
```
</details>

### 提示 B（中級）：自定義錯誤 vs require
<details>
<summary>點擊查看提示</summary>
自定義錯誤不會將訊息字串存進資料，氣費較低，適合頻繁失敗路徑。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
```solidity
error InsufficientBalance(uint256 balance, uint256 needed);
if (balance < needed) revert InsufficientBalance(balance, needed);
```
</details>

### 提示 C（進階）：immutable 位置
<details>
<summary>點擊查看提示</summary>
`immutable` 變數只能在宣告或建構子中賦值，部署後固定不變。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
```solidity
address public immutable token;
constructor(address _token) { token = _token; }
```
</details>