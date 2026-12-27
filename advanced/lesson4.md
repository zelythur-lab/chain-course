---
layout: page
title: "進階4：zk-SNARK原理"
---

# 進階 4：zk-SNARK 原理

## 為什麼要學 zk-SNARK 原理

zk-SNARK（Zero-Knowledge Succinct Non-Interactive Argument of Knowledge）是零知識證明的核心技術，讓證明者能證明「我知道某個秘密並使陳述成立」而不洩漏秘密本身，且證明極短、驗證極快。zk-Rollup、隱私幣與 zkVM 皆建基於此，理解 R1CS、QAP 與可信建置（trusted setup）是進階密碼學與 Layer 2 開發的基礎。

## 核心概念講解

### 零知識證明三屬性

- **完整性（Completeness）**：陳述為真時，誠實證明者能讓驗證者接受。
- **健全性（Soundness）**：陳述為假時，惡意證明者無法讓驗證者接受（機率極低）。
- **零知識（Zero-Knowledge）**：驗證者除陳述成立外，不獲得任何額外資訊。

### zk-SNARK 特性

- **Succinct**：證明短（幾百位元組），驗證快（數毫秒）。
- **Non-interactive**：無需證明者與驗證者來回互動。
- **Argument of Knowledge**：證明者確實持有見證（witness）。

### R1CS 與 QAP

將程式邏輯轉為有限場上的多項式：

1. 將計算表達為約束系統（R1CS, Rank-1 Constraint System）。
2. 將 R1CS 轉為多項式除法問題（QAP, Quadratic Arithmetic Program）。
3. 證明者證明多項式可分，即計算正確。

### 可信建置（Trusted Setup）

Groth16 需要一次性產生公開參數（CRS），產生過程中的「毒藥」（toxic waste）必須銷毀，否則持有者可偽造證明。多方安全計算（MPC）儀式可分散信任。

### 卸載驗證

驗證者只需檢查配對（pairing）等式，不需重新執行完整計算，適合鏈上驗證與輕客戶端。

## 實作步驟

以 Python 擬碼示範 zk-SNARK 流程（以簡化多項式身份證明為例）：

### 步驟1：將計算轉為 R1CS

定義向量 a、b、c，約束為 a ∘ b = c（元素相乘等於輸出）。

### 步驟2：R1CS 轉 QAP

將約束系統轉為多項式 A(x)、B(x)、C(x)，證明 A(x)·B(x) - C(x) 可被 Z(x) 整除。

### 步驟3：可信建置產生參數

選取秘密 τ，計算 [τ^i]G 與 [ατ^i]G 等椭圆曲線點，構成驗證鍵與證明鍵，銷毀 τ。

### 步驟4：證明者產生證明

使用見證 w 計算多項式評估，透過椭圆曲線倍乘產生簡短證明（A、B、C 三個群元素）。

### 步驟5：驗證者驗證證明

使用雙線性配對檢查 e(A, B) = e(C, G)·e(H, G) 等式，通過則接受證明。

## 作業清單

- [ ] 用 Python 撰寫一個最小 R1CS 約束系統，包含至少三個乘法門。
- [ ] 實作多項式評估與可分性檢查（A·B-C 能否被 Z 整除）。
- [ ] 模擬可信建置：選取 τ，產生椭圆曲線參數並輸出驗證鍵。
- [ ] 實作證明者：使用見證產生簡短證明（群元素三元組）。
- [ ] 實作驗證者：以配對等式驗證證明，並嘗試用錯誤見證確認被拒絕。

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：R1CS 約束長什飿樣？</summary>
每個約束為三個向量的元素內積：(a·z)·(b·z) = (c·z)，z 為包含輸入與見證的向量。
</details>

<details>
<summary>答案（初級）：R1CS 擬碼</summary>
```python
# a, b, c 為向量，z 為見證向量
assert dot(a, z) * dot(b, z) == dot(c, z)
```
</details>

<details>
<summary>提示（中級）：QAP 何者可分？</summary>
多項式 A(x)·B(x) - C(x) 應可被目標多項式 Z(x) 整除，餘數為零。
</details>

<details>
<summary>答案（中級）：可分性檢查擬碼</summary>
```python
remainder = (A * B - C) % Z
assert remainder == zero_polynomial
```
</details>

<details>
<summary>提示（進階）：可信建置的毒藥是什飿？</summary>
產生參數時使用的秘密 τ 若外洩，持有者可偽造任意陳述的有效證明，故需銷毀。
</details>

<details>
<summary>答案（進階）：參數產生擬碼</summary>
```python
tau = random_scalar()  # 毒藥，產生後銷毀
vk = [pow(G, tau**i) for i in range(d)]  # 驗證鍵參數
```
</details>

</details>
