---
title: "專家11：量子威脅"
---

# 專家 11：量子威脅

## 為什麼要學量子威脅

量子電腦若發展至足夠規模，將破解區塊鏈廣泛使用的椭圆曲線簽名（ECDSA）與離散對數型密碼學，使錢包私鑰外洩、資金遭竊。理解 Shor 與 Grover 演算法的威脅模型、後量子密碼學候選方案及鏈上遷移路徑，是專家等級評估長期區塊鏈安全的必要能力。

## 核心概念講解

### Shor 演算法

量子演算法可多項式時間解決整數分解與離散對數問題，破解 RSA 與椭圆曲線離散對數（ECDSA、EdDSA）。若量子電腦足夠強大，持有公開鑰的錢包私鑰可被推導，資金不再安全。

### Grover 演算法

量子搜尋演算法可將雜湊碰撞與前像搜尋的複雜度降為平方根（如 SHA-256 從 2^256 降至 2^128）。可透過增加雜湊輸出長度（如 SHA-384/512）抵消此威脅。

### 對稱式與非對稱式密碼學差異

對稱式密碼學（AES、雜湊）受 Grover 影響較小，加長金鑰即可抵禦；非對稱式密碼學（ECDSA、RSA）受 Shor 嚴重威脅，需更換為後量子密碼學方案。

### 後量子候選方案

NIST 已標準化多種後量子密碼學：
- **鑑別（KEM）**：CRYSTALS-Kyber，基於格問題。
- **簽名**：CRYSTALS-Dilithium、FALCON、SPHINCS+（雜湊基礎，不依賴結構性假設）。

### 鏈上遷移路徑

現有區塊鏈需協調升級簽名方案，支援多種簽名類型（ECDSA 與後量子簽名並存），並讓使用者遷移至新地址。遷移期間需處理舊地址資金與重放保護。

## 實作步驟

以 Python 擬碼示範後量子簽名驗證與錢包遷移概念：

### 步驟1：產生後量子密鑰對

使用 Dilithium 或 SPHINCS+ 產生後量子公鑰與私鑰，公鑰較傳統 ECDSA 大。

### 步驟2：簽署交易

使用後量子私鑰對交易雜湊簽名，產生後量子簽名。

### 步驟3：驗證簽名

使用後量子公鑰驗證簽名有效性，確認交易由私鑰持有者發起。

### 步驟4：多簽名類型並存

區塊鏈帳戶同時儲存 ECDSA 公鑰與後量子公鑰，交易可指定使用哪一種簽名驗證。

### 步驟5：錢包遷移流程

使用者從 ECDSA 地址將資金轉移至後量子地址，期間舊地址仍保持可用，避免資金鎖定。

## 作業清單

- [ ] 用 Python 撰寫最小後量子簽名驗證擬碼（以 Dilithium 為例）。
- [ ] 實作 ECDSA 與後量子公鑰並存的帳戶結構。
- [ ] 實作多簽名類型驗證路徑：依交易指示選擇驗證方式。
- [ ] 模擬錢包遷移：從 ECDSA 地址轉移資產至後量子地址。
- [ ] 撰寫研究筆記：Shor 與 Grover 演算法對 ECDSA 與 SHA-256 的具體影響。

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：Shor 演算法威脅什麼？</summary>
可多項式時間破解椭圆曲線離散對數，導出 ECDSA 私鑰，危及現有區塊鏈錢包安全。
</details>

<details>
<summary>答案（初級）：威脅總結擬碼</summary>
```text
Shor: breaks ECDSA / RSA -> private key exposure
Grover: weakens hash -> mitigate with longer hashes
```
</details>

<details>
<summary>提示（中級）：後量子簽名與 ECDSA 差異？</summary>
後量子簽名（如 Dilithium）公鑰與簽名較大，且基於格問題而非離散對數，對量子攻擊具抗性。
</details>

<details>
<summary>答案（中級）：簽名比較擬碼</summary>
```python
ecdsa: small keys, vulnerable to Shor
dilithium: larger keys, quantum-resistant
```
</details>

<details>
<summary>提示（進階）：鏈上如何遷移至後量子簽名？</summary>
支援多種簽名類型並存，讓使用者逐步將資金從 ECDSA 地址轉移至後量子地址，期間舊地址仍可用。
</details>

<details>
<summary>答案（進階）：遷移擬碼</summary>
```python
account = {
    "ecdsa_pubkey": ...,
    "pq_pubkey": ...,
    "active_scheme": "pq"  # 或 "ecdsa"
}
```

</details>
