---
title: "專家4：MEV研究"
---

# 專家 4：MEV 研究

## 為什麼要學 MEV 研究

可提取最大價值（MEV）不再只是交易排序副產品，正演進為獨立的經濟層與協議設計變數。研究重點包含 MEV 緩解、順序拍賣、意圖中心化（intent-centric）與基於共識的排序（based sequencing）。理解這些前沿，才能設計抗 MEV 剝削的應用與評估區塊鏈排序市場的去中心化風險。

## 核心概念講解

### MEV 市場結構

搜尋者偵測獲利機會、建構者組裝區塊並出標、驗證者選擇最高收益區塊。此三邊市場導致建構者與搜尋者集中化，可能威脅驗證者中立性與網路抗審查性。

### PBS 與 MEV-Boost

以太坊透過 MEV-Boost 實作區塊建構與提議分離（PBS），驗證者不再自行組裝區塊，而是向建構者競標。提升驗證者收益，但引入建構者中心化與單點故障風險。

### 閾值加密與私密交易排序

交易內容在傳播時加密，僅在區塊確定後解密，防止搜尋者預見並夾擊。閾值加密需 t-of-n 節點協作解密，適合私密 mempool。

### 意圖中心化（Intent-centric）

使用者不指定具體交易路徑，只宣告意圖（例如「以最佳價格交換代幣」），由第三方執行者競爭完成。可減少夾擊與滑點，但執行者可能成為新的中心化點。

### MEV 緩解方案

- **MEV Burn**：將 MEV 收益燃燒而非歸驗證者，減少重組激勵。
- **順序拍賣（Order Flow Auction）**：將排序權拍賣給出價最高者，收益歸使用者或國庫。
- **Based Rollup**：排序由 L1 驗證者承擔，減少 L2 排序者壟斷。

## 實作步驟

以 Python 擬碼示範私密交易加密與 MEV 套利偵測：

### 步驟1：建立私密 mempool

使用者將交易以閾值加密後上傳，節點僅儲存密文，無法讀取內容。

### 步驟2：區塊確定後閾值解密

t-of-n 節點協作解密該區塊內所有交易，再執行與排序。

### 步驟3：套利機會偵測

搜尋者在解密後比較多個 DEX 價格，偵測跨交易所套利空間。

### 步驟4：MEV 收益分配模擬

模擬 MEV Burn：套利獲利中按比例燃燒，剩餘歸驗證者或用戶國庫。

### 步驟5：意圖中心化執行模擬

使用者提交意圖，執行者競標完成交換，最佳執行者獲獎勵，使用者獲得保證價格。

## 作業清單

- [ ] 用 Python 實作閾值加密交易：密文儲存與 t-of-n 解密擬碼。
- [ ] 實作跨 DEX 套利偵測，找出正獲利的交易組合。
- [ ] 實作 MEV Burn 邏輯，將部分套利收益標記為燃燒。
- [ ] 模擬意圖中心化交換，多執行者競標並選出最佳報價。
- [ ] 撰寫研究筆記：PBS 建構者中心化與意圖中心化執行者中心化的風險比較。

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：MEV 的三方角色？</summary>
搜尋者發掘機會、建構者組裝區塊與出標、驗證者選擇最高收益區塊。
</details>

<details>
<summary>答案（初級）：三方角色擬碼</summary>
```python
searcher.find_opportunity()
builder.assemble_block(tx_bundle)
proposer.select(max_fee_block)
```
</details>

<details>
<summary>提示（中級）：閾值加密如何防止夾擊？</summary>
交易在上鏈前加密，搜尋者無法讀取內容；區塊確定後才由 t-of-n 節點解密執行。
</details>

<details>
<summary>答案（中級）：閾值解密擬碼</summary>
```python
shares = [node.decrypt_share(ciphertext) for node in threshold_nodes]
plaintext = combine_shares(shares[:t])
```
</details>

<details>
<summary>提示（進階）：Based Rollup 如何減少排序中心化？</summary>
排序權由 L1 驗證者承擔，不再依賴單一 L2 排序者，降低壟斷與審查風險。
</details>

<details>
<summary>答案（進階）：Based Rollup 排序擬碼</summary>
```python
# 排序由 L1 驗證者在共識中決定
l1_validator.sequence(l2_transactions)
```

</details>
