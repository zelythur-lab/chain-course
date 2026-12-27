---
layout: page
title: "進階8：形式化驗證"
---

# 進階 8：形式化驗證

## 為什麼要學形式化驗證

區塊鏈智能合約一旦部署通常無法修改，漏洞可導致資金直接被盜且難以挽回。傳統測試只能覆蓋預想情境，無法證明「不存在錯誤」。形式化驗證使用數學方法證明程式行為符合規格，廣泛應用於關鍵合約、跨鏈橋與共識客戶端。了解模型檢查、定理證明與不變式，是進階安全開發的必備能力。

## 核心概念講解

### 規格（Specification）

規格是對合約預期行為的精確描述，例如「只有 owner 能呼叫 withdraw」、「總供應量不變」、「任何時候餘額總和等於總發行量」。規格需可形式化表達，才能被工具自動驗證。

### 模型檢查（Model Checking）

透過列舉所有可能狀態（或經過抽象後的狀態空間），自動檢查是否違反安全屬性。適合有限狀態系統，如協議狀態機，工具包括 TLA+、SPIN。

### 定理證明（Theorem Proving）

使用邏輯推導證明程式符合規格，適用於無限狀態與複雜數學性質，工具包括 Coq、Isabelle、Lean。證明過程需人工引導，嚴謹度高。

### 不變式（Invariant）

無論執行多少步都應成立的性質，例如「餘額不為負」、「總鎖定值不超過總供應量」。違反不變式即表示存在錯誤。

### 常見形式化驗證工具

- **Certora**：針對 Solidity 做規則式形式化驗證。
- **K Framework**：語言獨立形式化語意框架，用於以太坊 EVM 與多個虛擬機。
- **Foundry / Echidna**：屬性測試（fuzzing），非完全形式化但可發現邊界案例。
- **TLA+**：分散式系統協議模型檢查，適用於共識與橋樑協議。

## 實作步驟

以 Python 擬碼示範不變式檢查與屬性模糊測試：

### 步驟1：定義合約不變式

列出應始終成立的性質，例如餘額總和等於總供應量、餘額不為負。

### 步驟2：建立狀態快照

每次交易後記錄合約狀態（餘額映射、總供應量），供不變式檢查使用。

### 步驟3：實作不變式檢查函式

遍歷所有帳戶餘額，加總後與總供應量比較；檢查無負餘額。

### 步驟4：屬性模糊測試（Property-based fuzzing）

隨機產生交易序列（轉帳、鑄造、燒燬），每步後執行不變式檢查，找出違反情境。

### 步驟5：修復與回歸測試

發現違反不變式的交易序列後，修正合約邏輯並加入該情境為回歸測試案例。

## 作業清單

- [ ] 用 Python 實作最小代幣合約狀態（餘額映射與總供應量）。
- [ ] 定義兩個不變式：餘額總和等於總供應量，且所有餘額不為負。
- [ ] 實作不變式檢查函式，在每筆交易後執行。
- [ ] 實作隨機交易產生器（模糊測試），連續執行數千步並檢查不變式。
- [ ] 撰寫說明：形式化驗證與一般單元測試的差異在哪？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：不變式檢查每步驗什麼？</summary>
驗證所有帳戶餘額加總是否等於總供應量，且無帳戶餘額為負。
</details>

<details>
<summary>答案（初級）：不變式檢查擬碼</summary>
```python
total = sum(balances.values())
assert total == total_supply
assert all(bal >= 0 for bal in balances.values())
```
</details>

<details>
<summary>提示（中級）：模糊測試如何產生交易？</summary>
隨機選擇發送者、接收者與金額，確保金額不超過發送者餘額，避免無效交易。
</details>

<details>
<summary>答案（中級）：隨機交易擬碼</summary>
```python
sender = random.choice(accounts)
amount = random.randint(0, balances[sender])
transfer(sender, recipient, amount)
check_invariants()
```
</details>

<details>
<summary>提示（進階）：形式化驗證 vs 測試差異？</summary>
測試只能發現已知輸入的錯誤，形式化驗證嘗試證明所有可能輸入皆滿足規格。
</details>

<details>
<summary>答案（進階）：差異說明擬碼</summary>
```python
# 測試：檢查特定案例
assert transfer(a, b, 10) == success
# 形式化：對所有 a, b, amount 證明不變式不變
forall a, b, amount: invariant_after(transfer(a, b, amount))
```
</details>

</details>
