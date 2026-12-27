---
title: "專家10：安全審計"
---

# 專家 10：安全審計

## 為什麼要學安全審計

區塊鏈智能合約一旦部署通常無法修改，漏洞可直接導致資金被盜且難以挽回。安全審計是上線前的必要程序，結合靜態分析、模糊測試與形式化驗證，發現重入、訪問控制缺失、Oracle 操縱與邏輯錯誤。專家等級需能執行審計流程、解讀掃描工具結果，並設計修補與監控方案。

## 核心概念講解

### 常見漏洞類型

- **重入攻擊（Reentrancy）**：合約在外部呼叫前未更新狀態，攻擊者合約重入並重複提領。
- **訪問控制缺失**：關鍵函式缺少權限檢查，任意人可呼叫管理員功能。
- **Oracle 操縱**：依賴單一價格來源，攻擊者操縱現貨價格導致清算或套利。
- **整數溢位與下溢**：算術運算超出範圍導致錯誤餘額（Solidity 0.8 後已內建檢查）。
- **前置運算（Front-running）**：觀察待處理交易並搶先提交，獲取 MEV。

### 審計工具

- **Slither**：靜態分析，偵測常見 Solidity 漏洞與不良實作。
- **Mythril**：符號執行與污染分析，探索合約攻擊路徑。
- **Echidna**：屬性模糊測試，隨機輸入尋找不變式違反。
- **Foundry**：測試與模糊測試框架，支援疊合測試（fork testing）。
- **Certora / K Framework**：形式化驗證工具，證明合約符合規格。

### 審計流程

1. 理解合約架構與規格。
2. 自動化掃描（Slither、Mythril）。
3. 人工審查關鍵邏輯（權限、資金流、外部呼叫）。
4. 模糊測試與疊合測試（Echidna、Foundry）。
5. 撰寫審計報告，分級風險（高／中／低）並給出修補建議。

### 審計後續

部署後仍需監控鏈上異常、建立緩急暫停（circuit breaker）與漏洞賞金計畫（bug bounty），快速應對新發現的攻擊。

## 實作步驟

以 Python 擬碼與 Solidity 概念示範重入防護與屬性模糊測試：

### 步驟1：識別重入風險

檢查合約是否在向外部地址轉帳前更新餘額狀態，使用 checks-effects-interactions 模式。

### 步驟2：實作非重入鎖（Reentrancy Guard）

使用 `nonReentrant` 修飾子，關鍵函式在執行期間鎖定，防止重複進入。

### 步驟3：訪問控制檢查

關鍵函式加上 `onlyOwner` 或角色檢查，確保僅授權地址可呼叫。

### 步驟4：屬性模糊測試

隨機產生交易序列（轉帳、提領、授權），每步後檢查不變式（餘額總和不變、無負餘額）。

### 步驟5：疊合測試（Fork Testing）

在本地 Fork 主網狀態下測試合約與既有 DeFi 協定互動，發現跨協定漏洞。

## 作業清單

- [ ] 用 Slither 對範例 Solidity 合約靜態掃描，列出發現的風險。
- [ ] 用 Echidna 撰寫屬性測試，驗證餘額總和不變與無負餘額。
- [ ] 用 Foundry 實作 Fork Testing，模擬與主網 DeFi 協定互動。
- [ ] 實作非重入鎖與訪問控制修飾子，修補範例合約漏洞。
- [ ] 撰寫簡短審計報告：風險分級（高／中／低）與修補建議。

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：重入攻擊如何發生？</summary>
合約在向外部呼叫轉帳前未更新餘額，攻擊者合約在回調中重複呼叫提領函式。
</details>

<details>
<summary>答案（初級）：非重入鎖 Solidity 擬碼</summary>
```solidity
modifier nonReentrant() {
    require(!locked, "Reentrancy");
    locked = true;
    _;
    locked = false;
}
```
</details>

<details>
<summary>提示（中級）：屬性模糊測試檢查什麼？</summary>
隨機交易序列後，檢查不變式是否仍成立（如總供應量不變、餘額非負）。
</details>

<details>
<summary>答案（中級）：Echidna 屬性測試擬碼</summary>
```solidity
function invariant_totalSupply() public view returns (bool) {
    return totalSupply() == expectedTotalSupply;
}
```
</details>

<details>
<summary>提示（進階）：Fork Testing 的優勢？</summary>
在本地複製主網狀態測試合約，可發現與既有 DeFi 協定互動時的跨協定漏洞，無需部署至主網。
</details>

<details>
<summary>答案（進階）：Foundry Fork Testing 擬碼</summary>
```solidity
// 配置 fork_url 指向主網，測試合約與 Uniswap 等協定互動
vm.fork(fork_url);
```

</details>
