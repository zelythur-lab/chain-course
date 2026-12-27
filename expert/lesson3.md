---
title: "專家3：zk研究"
---

# 專家 3：zk 研究

## 為什麼要學 zk 研究

零知識證明從 zk-SNARK 擴展至 zk-STARK，並進一步演進為遞迴證明、摺疊方案（folding schemes）與 zkVM。研究重點在證明生成效率、可疊加性（可將多個證明合併為一）、不需可信建置與後量子安全。理解這些前沿技術，才能評估 zk-Rollup、zkVM 與跨鏈輕客戶端的設計權衡。

## 核心概念講解

### 遞迴 SNARK（Recursive SNARK）

遞迴證明可驗證另一個 SNARK 證明本身，將多個證明疊加為單一證明。適用於區塊鏈輕客戶端（驗證歷史區塊鏈）與長時間計算的分段驗證。

### 摺疊方案（Folding Schemes）

Nova、ProtoStar 等方案將兩個 R1CS 實例「摺疊」為一個，僅需單一多項式承諾，避免每步都產生完整 SNARK。顯著降低遞迴證明的開銷，適用於 zkVM 逐步驗證執行軌跡。

### PLONK 與 Marlin

PLONK 是通用預處理 SNARK，支援同一個驗證鍵驗證多個電路，適合可程式化區塊鏈。Marlin 則是無可信建置的通用 zk-SNARK，基於透明公共參數。

### Halo 與 Halo 2

Halo 透過遞迴內積參數去除可信建置，Halo 2 由 Zcash 開發，廣泛用於 zk-Rollup 與 zkVM，模組化電路設計。

### zkVM 與 zkEVM

zkVM 用證明驗證虛擬機執行結果，讓任意程式語言編寫的計算可生成零知識證明；zkEVM 則相容以太坊 EVM，讓既有 Solidity 合約可在 Rollup 上運行並產生有效性證明。

## 實作步驟

以 Python 擬碼示範遞迴證明與摺疊概念：

### 步驟1：建立基礎證明電路

撰寫最小算術電路，代表單一計算步驟（如加法與乘法約束）。

### 步驟2：產生初始 SNARK 證明

對第一個電路實例產生證明，包含承諾與驗證資訊。

### 步驟3：遞迴驗證步驟

下一個證明的電路內嵌先前證明的驗證邏輯，證明「先前證明有效且本次計算正確」。

### 步驟4：摺疊兩個實例

使用 Nova 風格摺疊，將兩個 R1CS 實例合併為一個，僅保留單一承諾，降低後續驗證成本。

### 步驟5：輕客戶端驗證鏈頭

輕客戶端只需驗證最新遞迴證明，即可確認整條鏈的所有狀態轉換均正確，無需下載完整區塊。

## 作業清單

- [ ] 用 Python 撰寫最小算術電路（乘法門與加法門約束）。
- [ ] 實作基礎 SNARK 證明產生與驗證擬碼。
- [ ] 實作遞迴證明：電路內驗證上一個證明的邏輯。
- [ ] 實作兩個 R1CS 實例的摺疊合併擬碼。
- [ ] 撰寫研究筆記：遞迴 SNARK 與摺疊方案在證明生成成本上的差異。

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：遞迴 SNARK 可驗證什麼？</summary>
可驗證另一個 SNARK 證明本身是否有效，從而將多個證明疊加成單一證明。
</details>

<details>
<summary>答案（初級）：遞迴驗證擬碼</summary>
```python
proof_n = recursive_snark_verify(previous_proof, current_step_circuit)
assert verify(proof_n, verification_key)
```
</details>

<details>
<summary>提示（中級）：摺疊方案與遞迴 SNARK 差異？</summary>
摺疊僅合併兩個實例並保留單一承諾，避免每步產生完整 SNARK，開銷更低。
</details>

<details>
<summary>答案（中級）：摺疊擬碼</summary>
```python
folded_instance, folded_commitment = nova_fold(instance1, instance2)
assert verify_folded(folded_instance, folded_commitment)
```
</details>

<details>
<summary>提示（進階）：zkEVM 與 zkVM 差異？</summary>
zkEVM 相容以太坊 EVM，讓既有 Solidity 合約可直接上 Rollup；zkVM 通用虛擬機支援更多語言但不一定相容 EVM。
</details>

<details>
<summary>答案（進階）：比較擬碼</summary>
```python
zkevm: executes EVM bytecode, Ethereum-compatible
zkvm: executes custom VM, language-agnostic
```

</details>
