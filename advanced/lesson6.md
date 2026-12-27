---
layout: page
title: "進階6：MEV深入"
---

# 進階 6：MEV 深入

## 為什麼要學 MEV 深入

可提取最大價值（Maximal Extractable Value, MEV）是區塊鏈排序權所能帶來的額外利潤，來源於交易排序、插入或刪除。MEV 動機了套利、清算與夾擊攻擊，也影響網路安全（區塊鏈重組激勵）與使用者體驗。理解 MEV 價值鏈（搜尋者、建構者、提議者）與 PBS（區塊建構與提議分離），是進階開發者與節點操作者必備知識。

## 核心概念講解

### MEV 定義與來源

MEV 是區塊生產者透過決定交易順序而可額外提取的價值，來源包括：

- **去中心化交易所套利**：跨交易所價格差異。
- **清算（Liquidation）**：借貸協議中健康係數不足的部位被強制平倉。
- **夾擊攻擊（Sandwich）**：在目標交易前後插入買入與賣出，壓榨滑點。
- **優先交易（Front-running）**：搶先提交交易利用預知資訊。

### MEV 價值鏈

- **搜尋者（Searcher）**：偵測 MEV 機會，構建獲利交易組合。
- **建構者（Builder）**：將搜尋者交易組合成區塊，出售給提議者。
- **提議者（Proposer/驗證者）**：選擇收益最高的區塊並提交共識。

### PBS（區塊建構與提議分離）

以太坊 MEV-Boost 採用 PBS，驗證者不再自行建構區塊，而是向建構者競標，選擇支付最高手續費的區塊。此舉提升驗證者收益，但也引入建構者中心化風險。

### MEV 的正面與負面影響

正面：提升驗證者收入、幫助協議清算維持償付能力。負面：使用者遭夾擊、Gas 費飆升、區塊鏈重組風險（時間帶博弈）。

## 實作步驟

以 Python 擬碼示範簡單去中心化交易所套利 MEV 偵測與模擬：

### 步驟1：建立 mempool 交易池

維護待處理交易清單，每筆交易包含發送者、交易對、方向、金額與 Gas 價。

### 步驟2：偵測跨交易所價格差

比較兩個 DEX 對同一交易對的價格，若差額大於 Gas 成本則存在套利機會。

### 步驟3：構建套利交易組合

在低價交易所買入、在高價交易所賣出，組成原子交易（或閃電貸）以鎖定獲利。

### 步驟4：模擬 Gas 與淨獲利

計算執行所需 Gas 費用，扣除後得出淨 MEV，僅正淨獲利才提交。

### 步驟5：模擬提議者選區塊

提議者比較多個建構者出標，選擇支付最高優先費的區塊。

## 作業清單

- [ ] 用 Python 實作 mempool，支援加入與查詢待處理交易。
- [ ] 實作跨 DEX 價格差偵測，找出可套利的交易對與方向。
- [ ] 實作原子套利交易組合（買低賣高），計算毛獲利。
- [ ] 扣除 Gas 費後判斷淨 MEV 是否為正，僅正獲利才送出。
- [ ] 撰寫說明：夾擊攻擊與一般套利的差異，以及對使用者的影響。

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：什麼情況下存在套利機會？</summary>
同一交易對在兩個 DEX 的價格差異大於執行交易的 Gas 成本與滑點。
</details>

<details>
<summary>答案（初級）：套利條件擬碼</summary>
```python
if price_dex_a < price_dex_b:
    profit = (price_dex_b - price_dex_a) * amount - gas_cost
    return profit > 0
```
</details>

<details>
<summary>提示（中級）：夾擊攻擊如何進行？</summary>
在受害者交易前插入買入（推高價格），受害者以高價買入後，攻擊者隨即賣出獲利。
</details>

<details>
<summary>答案（中級）：夾擊交易順序擬碼</summary>
```python
block = [attacker_buy, victim_swap, attacker_sell]
```
</details>

<details>
<summary>提示（進階）：PBS 如何改變提議者角色？</summary>
提議者不再自行組裝交易，而是選擇建構者出標最高的預先組裝區塊。
</details>

<details>
<summary>答案（進階）：PBS 出標擬碼</summary>
```python
best_block = max(builder_blocks, key=lambda b: b.fee_to_proposer)
propose(best_block)
```
</details>

</details>
