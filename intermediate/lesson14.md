---
layout: page
title: "中階14：測試與Foundry"
---

# 中階 14：測試與 Foundry

## 為什麼要學這個

合約部署後難以修改，上線前務必透過測試驗證邏輯正確性。Foundry 是以 Solidity 撰寫測試的現代框架，支援快速編譯、本地節點與 Gas 報告，是開發者必備工具。

## 核心概念

- Foundry 工具鏈：`forge`（建置與測試）、`cast`（與鏈互動）、`anvil`（本地節點）
- Solidity 編寫測試合約，繼承 `Test`
- `setUp`：每個測試函式執行前自動呼叫，初始化合約狀態
- `vm.expectRevert`：預期交易回復並驗證錯誤
- `vm.prank` / `vm.hoax`：模擬不同帳戶呼叫合約
- `vm.roll` / `vm.warp`：操作區塊高度與時間，測試時間相關邏輯
- 變更測試（Invariant Testing / Fuzzing）：自動產生隨機輸入尋找邊界錯誤
- `forge test --gas-report`：輸出各函式 Gas 消耗

## 實作步驟

1. 初始化 Foundry 專案：`forge init`。
2. 撰寫 `VaultTest.sol`，繼承 `Test`，在 `setUp` 中部署 `Vault`。
3. 撰寫正常情境測試：存入、領取、查詢餘額。
4. 撰寫異常情境測試：餘額不足時 `vm.expectRevert(InsufficientBalance)`。
5. 用 `vm.prank` 模擬不同使用者操作，驗證權限控制。
6. 執行 `forge test -vv` 檢視測試結果，加入 `--gas-report` 查看 Gas 耗用。

## 作業清單

- [ ] 初始化 Foundry 專案並撰寫第一個測試合約。
- [ ] 實作 `setUp` 初始化測試合約。
- [ ] 撰寫正常與異常情境測試。
- [ ] 使用 `vm.expectRevert` 驗證回復條件。
- [ ] 執行 `forge test --gas-report` 並檢視報告。

## 分級提示與摺疊答案

### 提示 A（初級）：setUp 作用
<details>
<summary>點擊查看提示</summary>
每個測試函式執行前自動呼叫 `setUp`，用來部署合約與初始化狀態，避免重複程式碼。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
```solidity
function setUp() public {
    vault = new Vault();
}
```
</details>

### 提示 B（中級）：預期回復
<details>
<summary>點擊查看提示</summary>
測試錯誤情境時，用 `vm.expectRevert` 宣告交易應回復，後接要執行的呼叫。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
```solidity
vm.expectRevert(InsufficientBalance.selector);
vault.withdraw(1000);
```
</details>

### 提示 C（進階）：模擬帳戶
<details>
<summary>點擊查看提示</summary>
`vm.prank` 讓下一筆交易以指定地址身分發送，適合測試權限控制。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
```solidity
vm.prank(attacker);
vault.withdraw(10);
```
</details>