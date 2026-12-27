---
title: "專家8：經濟模型"
---

# 專家 8：經濟模型

## 為什麼要學經濟模型

區塊鏈的代幣經濟（tokenomics）直接決定網路的安全性、使用者行為與長期永續性。發行曲線、質押獎勵、手續費市場與 MEV 重新分配皆影響驗證者參與與通膨壓力。專家等級需能設計與分析經濟模型，評估通膨／通縮動態、攻擊成本與激勵相容性。

## 核心概念講解

### 代幣供應與發行曲線

固定供應（比特幣 2100 萬）、漸進式發行（以太坊）或通縮機制（手續費燃燒）影響長期價值與通膨預期。發行過快可能稀釋持有者，過慢則不足以激勵早期參與者。

### 質押獎勵與 slashing

驗證者透過質押獲得區塊獎勵與手續費，惡意行為則被 slashing 削減質押。獎勵率需平衡：過低無法吸引足夠驗證者，過高則通膨壓力大。

### 手續費市場（EIP-1559）

基礎手續費（base fee）依區塊擁塞動態調整並燃燒，優先費（priority fee）給礦工／驗證者。使手續費更可預測，並引入通縮壓力。

### MEV 重新分配

MEV 收益若全部歸驗證者，可能導致重組激励與中心化。MEV Burn 或順序拍賣可將部分收益歸用戶或國庫，改善激勵相容性。

### 攻擊成本與經濟安全

攻擊成本應高於潛在收益。PoS 攻擊需取得超過閾值質押，其成本與質押總值及代幣流動性相關。

## 實作步驟

以 Python 擬碼示範質押獎勵計算與 EIP-1559 基礎手續費調整：

### 步驟1：計算質押獎勵

依驗證者質押比例與總發行量計算年化獎勵，分配給參與共識的驗證者。

### 步驟2：模擬 slashing

對雙重簽名或長時間離線驗證者削減質押比例，並移除或暫停其驗證資格。

### 步驟3：EIP-1559 基礎手續費調整

依上一區塊 Gas 使用量與目標 Gas 量調整 base fee，區塊滿時上調，未滿時下調，base fee 燃燒。

### 步驟4：優先費與 MEV 分配

優先費歸打包區塊的驗證者；模擬 MEV Burn 將部分 MEV 燃燒而非全數歸驗證者。

### 步驟5：通膨動態模擬

模擬發行量、燃燒量與質押獎勵隨時間變化，觀察代幣總供應與通膨率趨勢。

## 作業清單

- [ ] 用 Python 實作質押獎勵計算，依質押比例分配年化獎勵。
- [ ] 實作 slashing：對違規驗證者削減質押並更新總質押量。
- [ ] 實作 EIP-1559 base fee 動態調整與燃燒邏輯。
- [ ] 模擬優先費歸驗證者，並加入 MEV Burn 比例。
- [ ] 撰寫研究筆記：固定供應與漸進式發行對驗證者激勵與長期通膨的影響。

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：質押獎勵如何與質押量關聯？</summary>
驗證者獎勵通常與其質押佔總質押量的比例成正比，質押越多獲分配獎勵越多。
</details>

<details>
<summary>答案（初級）：獎勵分配擬碼</summary>
```python
reward = total_issuance * (validator_stake / total_stake)
validator_balance += reward
```
</details>

<details>
<summary>提示（中級）：EIP-1559 base fee 如何調整？</summary>
區塊 Gas 使用超過目標時上調 base fee，低於目標時下調，base fee 燃燒而不給礦工。
</details>

<details>
<summary>答案（中級）：base fee 調整擬碼</summary>
```python
if gas_used > target_gas:
    base_fee *= (1 + adjustment_rate)
else:
    base_fee *= (1 - adjustment_rate)
burn(base_fee)
```
</details>

<details>
<summary>提示（進階）：MEV Burn 的目的？</summary>
將部分 MEV 收益燃燒，減少驗證者因重組而竊取 MEV 的激勵，改善網路經濟安全。
</details>

<details>
<summary>答案（進階）：MEV Burn 擬碼</summary>
```python
mev_to_proposer = mev * (1 - burn_ratio)
burn(mev * burn_ratio)
proposer_reward += mev_to_proposer
```

</details>
