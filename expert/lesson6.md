---
title: "專家6：隱私研究"
---

# 專家 6：隱私研究

## 為什麼要學隱私研究

區塊鏈預設透明，所有交易與餘額公開，使用者財務隱私與商業機密暴露於鏈上。隱私研究涵蓋混合幣、私密交易、隱私虛擬機與合規性（如視鑰與審計追蹤）。專家等級需理解隱私技術的加密基礎與監管張力，才能設計既保護隱私又符合規範的應用。

## 核心概念講解

### 混合幣與 CoinJoin

多個使用者將代幣集合後重新分配至新地址，切斷輸入與輸出的關聯。Tornado Cash 等以 zk-SNARK 實作，使用者存入並以承諾與零知識證明領出，斷開鏈上連結。

### 私密交易（Confidential Transaction）

交易金額以 Pedersen 承諾隱藏，驗證者可確認總輸入等於總輸出而不知實際金額。Monero 與部分 Layer 2 採用此技術。

### 隱私虛擬機（Private VM）

Aztec 等構建私密執行環境，合約狀態與交易內容加密，僅相關方可解密，零知識證明確保計算正確。

### 視鑰（View Key）與選擇性揭露

使用者可提供視鑰給稽核人或監管機構，允許其檢視特定交易而不擁有花費權限，實現隱私與合規平衡。

### 隱私與監管的張力

隱私協議可被濫用於洗錢與違規資金移動，各國監管對混合幣與匿名交易越發嚴格。專家需評估合規設計（如 KYC 閘道、視鑰稽核）與去中心化隱私的取捨。

## 實作步驟

以 Python 擬碼示範 Pedersen 承諾與 zk 混合幣的存入／領出概念：

### 步驟1：建立 Pedersen 承諾

對金額與隨機盲因計算承諾 C = v·G + r·H，隱藏金額 v，且承諾可加總驗證。

### 步驟2：存入隱私池

使用者計算承諾與零知識證明，將承諾存入 Merkle 樹，隱藏金額與來源。

### 步驟3：產生零知識證明

證明使用者持有對應承諾的開鑰（金額與盲因），且承諾確實在樹中，不洩露哪一個承諾。

### 步驟4：領出與空零（Nullifier）

使用者以空零標記已使用的承諾，防止重複領出，並將代幣發放至新地址。

### 步驟5：視鑰稽核

持有視鑰的稽核人可解密特定交易金額與對手方，但無法修改或花費。

## 作業清單

- [ ] 用 Python 實作 Pedersen 承諾 C = v·G + r·H，並驗證承諾加總性質。
- [ ] 實作 Merkle 樹存入承諾與成員證明。
- [ ] 實作零知識證明擬碼：證明持有承諾開鑰且承諾在樹中。
- [ ] 實作空零（nullifier）機制，防止同一承諾重複領出。
- [ ] 撰寫研究筆記：隱私交易與監管合規的設計取捨（視鑰、KYC 閘道）。

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：Pedersen 承諾隱藏什麼？</summary>
承諾以盲因隨機化金額，驗證者無法從承諾反推金額，但可驗證輸入與輸出總量平衡。
</details>

<details>
<summary>答案（初級）：承諾擬碼</summary>
```python
commitment = v * G + r * H  # v 金額，r 盲因
assert sum(inputs_commitments) == sum(outputs_commitments)
```
</details>

<details>
<summary>提示（中級）：空零（nullifier）用途？</summary>
標記已領出的承諾，同一空零不得再次使用，防止重複領取（雙重花費）。
</details>

<details>
<summary>答案（中級）：空零檢查擬碼</summary>
```python
if nullifier in used_nullifiers:
    reject()  # 防止重複領出
used_nullifiers.add(nullifier)
```
</details>

<details>
<summary>提示（進階）：視鑰如何平衡隱私與合規？</summary>
視鑰僅允許檢視指定交易，不給予花費權限，讓稽核人能驗證合規而使用者保留隱私。
</details>

<details>
<summary>答案（進階）：視鑰稽核擬碼</summary>
```python
auditor_view = decrypt_with_view_key(view_key, ciphertext)
assert auditor_view.amount == expected_amount
```

</details>
