---
title: "專家7：擴容研究"
---

# 專家 7：擴容研究

## 為什麼要學擴容研究

區塊鏈擴容是維持去中心化與安全性前提下提升吞吐量的核心挑戰。研究方向從 Layer 2 Rollup 擴展至數據可用性層、疊加 Rollup（based rollup、Rollup stacking）、預確認（preconfirmation）與狀態層分離。專家等級需評估各擴容架構的安全模型、最終性延遲與 DA 成本，才能為應用選擇正確擴容路徑。

## 核心概念講解

### Rollup 類型

- **樂觀 Rollup（Optimistic Rollup）**：預設交易正確，設有挑戰期，任何人可提交欺詐證明反駁。最終性較慢（需挑戰期）。
- **ZK Rollup**：以零知識有效性證明驗證狀態轉換，最終性快，但證明生成成本高。
- **Validium**：數據不發布至 L1，僅提交證明，DA 成本低但依賴外部數據可用性假設。

### 數據可用性層（DA Layer）

Celestia、Avail 與以太坊 EIP-4844 blob 專門提供數據發布與取樣服務，讓 Rollup 將計算與數據分離，降低 L1 壓力。

### Based Rollup

排序權由 L1 驗證者承擔，不依賴單一 L2 排序者，降低中心化風險，但受限於 L1 區塊時間。

### 預確認（Preconfirmation）

驗證者或排序者在區塊正式確定前即提供交易確認預告，降低使用者等待時間，提升體驗。

### Rollup Stacking 與狀態層分離

多層 Rollup 堆疊或將執行、結算與數據可用性分離至不同模組，進一步提升擴展性與彈性。

## 實作步驟

以 Python 擬碼示範 Rollup 狀態根更新與欺詐證明概念：

### 步驟1：建立 L2 狀態與交易批次

排序者收集 L2 交易，計算新狀態根（state root）與批次雜湊。

### 步驟2：提交狀態根至 L1

將新狀態根與批次數據發布至 L1 合約，成為 L2 狀態的承諾。

### 步驟3：欺詐證明（樂觀 Rollup）

若觀察者發現狀態轉換不正確，可在挑戰期內提交欺詐證明，L1 合約驗證後回滾並懲罰排序者。

### 步驟4：有效性證明（ZK Rollup）

排序者產生 zk-SNARK/STARK 證明，證明新狀態根是由正確執行批次交易所得，L1 驗證後即確定。

### 步驟5：數據發布至 DA 層

將批次交易數據發布至 Celestia 或以太坊 blob，輕節點透過 DAS 驗證數據可用性。

## 作業清單

- [ ] 用 Python 實作最小 L2 狀態映射與狀態根計算（Merkle 根）。
- [ ] 實作批次提交至 L1 合約擬碼（狀態根與批次雜湊）。
- [ ] 實作欺詐證明驗證：檢查交易執行是否導致聲稱的狀態根。
- [ ] 實作 ZK Rollup 有效性證明驗證擬碼。
- [ ] 撰寫研究筆記：樂觀 Rollup 與 ZK Rollup 在最終性延遲與 DA 成本上的差異。

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：Rollup 為什麼能擴容？</summary>
計算在 L2 鏈下執行，L1 僅儲存狀態根與必要數據，大幅減少 L1 執行與儲存負擔。
</details>

<details>
<summary>答案（初級）：狀態根提交擬碼</summary>
```python
new_state_root = compute_state_root(batch_transactions)
l1_contract.update_state_root(new_state_root)
```
</details>

<details>
<summary>提示（中級）：欺詐證明與有效性證明差異？</summary>
欺詐證明事後反駁錯誤狀態（需挑戰期）；有效性證明事前證明狀態正確（最終性快）。
</details>

<details>
<summary>答案（中級）：兩種證明比較擬碼</summary>
```python
optimistic: challenge_period() then finalize
zk_rollup: verify_validity_proof(proof) then finalize_immediately
```
</details>

<details>
<summary>提示（進階）：Based Rollup 如何排序？</summary>
排序權由 L1 驗證者在共識中決定，不依賴單一 L2 排序者，降低中心化與審查風險。
</details>

<details>
<summary>答案（進階）：Based Rollup 排序擬碼</summary>
```python
l1_validator.sequence(l2_transactions)  # L1 驗證者決定 L2 交易順序
```

</details>
