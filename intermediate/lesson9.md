---
layout: page
title: "中階9：zk入門"
---

# 中階 9：zk 入門

## 為什麼要學這個

零知識證明（Zero-Knowledge Proof）能證明某項陳述為真，而不洩漏任何額外資訊。在區塊鏈上應用於隱私交易、身分驗證與 ZK Rollup 擴容。

## 核心概念

- 零知識證明的三個特性：完整性、健全性、零知識
- 協辦人（Prover）與驗證者（Verifier）
- 電路（Circuit）：用算術約束描述要證明的條件
- SNARK / STARK：簡潔非互動式知識引證
- 可信設定（Trusted Setup）：產生參與證名與驗證金鑰
- Circom 與 SnarkJS：撰寫電路與產生證明的工具鏈
- 應用：隱私轉帳、ZK Rollup、身分匿名驗證

## 實作步驟

1. 安裝 Circom 與 snarkjs，建立專案目錄。
2. 撰寫簡單電路 `circomtemplate.circom`，證明 `a * b = c` 且 `c` 為公開輸出。
3. 編譯電路產生 `.r1cs` 與 `.wasm` 檔。
4. 執行可信設定產生驗證金鑰 `verification_key.json`。
5. 產生見證（witness）並生成 SNARK 證明 `.proof.json`。
6. 撰寫 Solidity 驗證合約，在鏈上驗證證明是否有效。

## 作業清單

- [ ] 安裝 Circom 與 snarkjs 工具鏈。
- [ ] 撰寫並編譯第一個 zk 電路。
- [ ] 產生可信設定與驗證金鑰。
- [ ] 生成 SNARK 證明檔案。
- [ ] 撰寫 Solidity 驗證合約並測試證明驗證。

## 分級提示與摺疊答案

### 提示 A（初級）：zk 是什麼
<details>
<summary>點擊查看提示</summary>
讓證明者證明他知道某個秘密，而驗證者不需要知道秘密內容。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
例如證明「我知道密碼」但不揭露密碼本身。
</details>

### 提示 B（中級）：電路與約束
<details>
<summary>點擊查看提示</summary>
Circom 電路用信號與約束描述計算，類似邏輯電路而非一般程式。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
```circom
template Multiplication() {
   signal input a;
   signal input b;
   signal output c;
   c <== a * b;
}
```
</details>

### 提示 C（進階）：Solidity 驗證
<details>
<summary>點擊查看提示</summary>
使用 snarkjs 產生 Solidity 驗證器，鏈上呼叫 `verifyProof` 檢查證明。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
```solidity
bool isValid = verifier.verifyProof(proof, publicInputs);
require(isValid, "Invalid proof");
```
</details>