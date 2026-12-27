---
layout: page
title: "進階5：zk-STARK"
---

# 進階 5：zk-STARK

## 為什麼要學 zk-STARK

zk-STARK（Zero-Knowledge Scalable Transparent Argument of Knowledge）與 zk-SNARK 相比，最大優勢是「無需可信建置」（transparent）並且對量子計算更具抗性。證明生成與驗證隨計算規模呈對數級增長，適合大型計算卸載。Starknet、Polygon Miden 等 zkVM 皆採用 STARK 技術，理解 FRI 多項式承諾與代數中間表示（AIR）是學習下一代零知識證明的關鍵。

## 核心概念講解

### STARK 特性

- **Scalable**：證明生成與驗證複雜度接近 O(n log n)，遠優於 SNARK 的線性證明生成。
- **Transparent**：無需可信建置，公開隨機性透過 Fiat-Shamir 轉換產生，無毒藥風險。
- **Argument of Knowledge**：證明者確實知道見證。
- **後量子安全**：建構於雜湊函數與有限場運算，不依賴椭圆曲線離散對數，對 Shor 演算法具備抗性。

### 代數中間表示（AIR）

將計算表達為執行軌跡（execution trace）表格，每列為一步計算，每欄為一個暫存器。約束分為：

- **位移約束（boundary constraints）**：輸入與輸出初/末值。
- **遷移約束（transition constraints）**：相鄰兩列間的計算關係。

### FRI（Fast Reed-Solomon Interactive Oracle Proof of Proximity）

證明一個函數「接近」某個低次多項式，而非嚴格等於。透過反复折半（folding）與隨機查詢，以極少查詢數確認多項式次數低於界限。

### Fiat-Shamir 轉換

將互動式證明中的驗證者隨機挑戰，替換為對既有訊息的雜湊，將互動證明轉為非互動證明。

### SNARK vs STARK 對比

| 特性 | zk-SNARK | zk-STARK |
|------|----------|----------|
| 可信建置 | 需要（Groth16） | 不需要 |
| 證明大小 | 極小（~200 位元組） | 較大（數十 KB） |
| 驗證成本 | 極低 | 較高但仍快 |
| 後量子安全 | 否（椭圆曲線） | 是（雜湊為基礎） |
| 擴展性 | 線性證明生成 | 接近對數級 |

## 實作步驟

以 Python 擬碼示範 STARK 執行軌跡與約束檢查（簡化版）：

### 步驟1：建立執行軌跡表格

每列代表計算一步，欄位包含程式計數器、暫存器、堆疊等狀態。

### 步驟2：定義位移約束與遷移約束

位移約束規定第一列與最後列的初/終值；遷移約束規定列 i 與列 i+1 的計算關係。

### 步驟3：以消除碼擴展軌跡

將執行軌跡多項式評估擴展至較大的網域，以便後續 FRI 查詢。

### 步驟4：Fiat-Shamir 產生挑戰

對已承諾的軌跡與承諾雜湊，產生驗證者會用的隨機挑戰點 z。

### 步驟5：FRI 降次與查詢驗證

證明者透過 FRI 證明軌跡多項式次數低於界限，驗證者抽樣查詢幾個點確認一致性。

## 作業清單

- [ ] 用 Python 建立最小執行軌跡表格，模擬幾步加法運算的列與欄。
- [ ] 定義位移約束（首列輸入）與遷移約束（列 i 到 i+1 的加法關係）。
- [ ] 實作多項式插值，將軌跡欄位轉換為有限場多項式。
- [ ] 實作 Fiat-Shamir 雜湊挑戰，從承諾產生隨機評估點。
- [ ] 撰寫說明：STARK 為什麼不需要可信建置，與 SNARK 的證明大小差異在哪？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：執行軌跡表格每列代表什飿？</summary>
每列代表計算的一步，紀錄該步驟的所有暫存器與程式狀態。
</details>

<details>
<summary>答案（初級）：執行軌跡擬碼</summary>
```python
trace = [
    {"pc": 0, "r1": 3, "r2": 5, "out": 0},
    {"pc": 1, "r1": 3, "r2": 5, "out": 8},  # 3+5
]
```
</details>

<details>
<summary>提示（中級）：遷移約束檢查什飿？</summary>
檢查相鄰兩列間是否滿足計算規則，例如 out[i+1] = r1[i] + r2[i]。
</details>

<details>
<summary>答案（中級）：遷移約束擬碼</summary>
```python
for i in range(len(trace)-1):
    assert trace[i+1]["out"] == trace[i]["r1"] + trace[i]["r2"]
```
</details>

<details>
<summary>提示（進階）：Fiat-Shamir 如何消除互動？</summary>
驗證者原本會隨機發出挑戰，現在改為對證明者已發訊息做雜湊，得出同樣的隨機點。
</details>

<details>
<summary>答案（進階）：Fiat-Shamir 擬碼</summary>
```python
challenge = hash(commitment + previous_transcript)  # 取代驗證者隨機挑戰
```
</details>

</details>
