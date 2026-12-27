---
layout: page
title: "中階2：合約安全重入攻擊"
---

# 中階 2：合約安全－重入攻擊

## 為什麼要學這個

重入攻擊（Reentrancy）是區塊鏈合約最經典的漏洞，DAO 被駭事件即由此引發。理解呼叫順序與狀態更新時機，是寫安全轉帳合約的前提。

## 核心概念

- 外部呼叫（external call）會轉移執行控制權到目標合約
- 重入：目標合約在外部呼叫執行期間，再次呼叫原合約函式
- 攻擊順序：發送 Ether → 觸發 fallback/receive → 重入 withdraw → 多次領款
- Checks-Effects-Interactions 模式：先檢查、再更新狀態、最後與外部互動
- `nonReentrant` 修飾子（OpenZeppelin ReentrancyGuard）
- `pull` 而非 `push` 付款模式，降低被重入風險

## 實作步驟

1. 撰寫易受攻擊的 `VulnerableVault`，`withdraw` 中先 `call` 轉帳再更新餘額。
2. 撰寫攻擊合約 `Attacker`，其 `receive` 函式在被轉帳時再次呼叫 `withdraw`。
3. 在本地 Anvil 部署兩份合約，模擬重入領出超過餘額的 Ether。
4. 重構為 `SecureVault`：先檢查餘額、再扣除餘額、最後才 `call` 轉帳。
5. 加入 OpenZeppelin `ReentrancyGuard`，以 `nonReentrant` 保護 `withdraw`。
6. 用 Foundry 撰寫測試，驗證攻擊合約對 `SecureVault` 無法重複領款。

## 作業清單

- [ ] 重現重入攻擊，紀錄被多次領款的金額。
- [ ] 依 Checks-Effects-Interactions 順序重構合約。
- [ ] 加入 `nonReentrant` 修飾子並測試。
- [ ] 改用 `pull` 付款（使用者自行領取）重構。
- [ ] 撰寫 Foundry 測試覆蓋攻擊與防禦情境。

## 分級提示與摺疊答案

### 提示 A（初級）：為何會重入
<details>
<summary>點擊查看提示</summary>
因為外部呼叫轉移控制權後，對方合約可在餘額尚未扣除前再次進入 withdraw。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
攻擊合約 `receive()` 偵測到 Ether 時，立即呼叫原合約 `withdraw()`，造成餘額未更新就再度領款。
</details>

### 提示 B（中級）：Checks-Effects-Interactions
<details>
<summary>點擊查看提示</summary>
順序為：檢查條件 → 修改狀態變數 → 與外部合約互動（轉帧）。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
```solidity
require(balances[msg.sender] >= amount);
balances[msg.sender] -= amount;
(bool success, ) = msg.sender.call{value: amount}("");
require(success);
```
</details>

### 提示 C（進階）：nonReentrant
<details>
<summary>點擊查看提示</summary>
用一個布林旗標 `status`，進入函式時設為 `true`，離開時恢復，避免重入。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
```solidity
using ReentrancyGuard for ReentrancyGuard;
function withdraw(uint256 amount) public nonReentrant { ... }
```
</details>