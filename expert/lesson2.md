---
title: "專家2：密碼學前沿"
---

# 專家 2：密碼學前沿

## 為什麼要學密碼學前沿

區塊鏈安全高度依賴密碼學原語：雜湊、數位簽名、鑑別與零知識證明。量子計算威脅、多方安全計算與同omorphic 加密等前沿技術，正重塑鏈上隱私與驗證模型。專家等級需理解後量子密碼學、閾值密碼學、VDF/VRF 與 MPC-TSS，才能評估新協議的安全假設與實作難度。

## 核心概念講解

### 後量子密碼學（PQC）

Shor 演算法可破解椭圆曲線離散對數（ECDSA）、RSA；Grover 演算法可加速雜湊碰撞搜尋。後量子候選方案多基於格（lattice）、編碼碼與多變數多項式，NIST 已標準化 CRYSTALS-Kyber（鑑別）與 Dilithium（簽名）。

### 閾值密碼學

閾值簽名與閾值解密要求 t-of-n 參與者協作才能產生簽名或解密，單一鍵外洩不會導致資金損失，適合多重簽名錢包與跨鏈橋簽名集群。

### VDF（可驗證延遲函數）

VDF 需固定時間計算但可快速驗證，不可並行加速。用於隨機數產生（RANDAO 替代方案）、領導者選舉與防止區塊鏈重組攻擊。

### VRF（可驗證隨機函數）

VRF 讓持有私鑰的參與者產生可驗證的隨機輸出，任何人可用公鑰驗證，但無法預測。被 Algorand、Ouroboros 等 PoS 協議用於驗證者抽籤與領導者選舉。

### MPC-TSS（多方安全計算門檻簽名）

將私鑰分散為份額，t-of-n 份額可共同簽名，無需重組完整私鑰。廣泛應用於機構託管錢包與跨鏈橋簽名，降低單點鍵外洩風險。

## 實作步驟

以 Python 擬碼示範 VRF 抽籤與閾值簽名概念：

### 步驟1：產生 VRF 密鑰對

產生 VRF 私鑰 sk 與公鑰 pk，pk 公開於鏈上供驗證。

### 步驟2：產生可驗證隨機輸出

驗證者使用 sk 對輸入（如區塊種子）計算輸出值與證明 π。

### 步驟3：驗證 VRF 證明

任何人使用 pk 與輸入驗證 π，確認輸出值確實由 sk 產生且未被竄改。

### 步驟4：驗證者抽籤

將 VRF 輸出值與門檻比較，低於門檻的驗證者被選為下一區塊領導者或委員會成員。

### 步驟5：閾值簽名簽集

n 個驗證者各自產生部分簽名，收集 t 個後聚合為單一有效簽名，驗證成本僅與單一簽名相同。

## 作業清單

- [ ] 用 Python 撰寫最小 VRF：產生密鑰對、對種子簽名與產生證明。
- [ ] 實作 VRF 證明驗證函式，確認偽造輸出會被拒絕。
- [ ] 根據 VRF 輸出實作驗證者抽籤，輸出低於門檻者被選中。
- [ ] 實作 t-of-n 閾值簽名：部分簽名產生與聚合驗證。
- [ ] 撰寫研究筆記：後量子簽名（如 Dilithium）與 ECDSA 在鍵大小與簽名大小上的差異。

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：VRF 與一般亂數差異？</summary>
VRF 產出可由公鑰驗證，任何人皆可確認隨機值確實由私鑰持有者產生且未被操縱。
</details>

<details>
<summary>答案（初級）：VRF 驗證擬碼</summary>
```python
output, proof = vrf_prove(sk, seed)
assert vrf_verify(pk, seed, output, proof)
```
</details>

<details>
<summary>提示（中級）：抽籤門檻如何設定？</summary>
將 VRF 輸出值正規化後與門檻比較，低於門檻比例的驗證者被選中，選中機率與質押權重成正比。
</details>

<details>
<summary>答案（中級）：抽籤擬碼</summary>
```python
if normalize(output) < stake_weight / total_stake * threshold:
    selected_validators.append(validator)
```
</details>

<details>
<summary>提示（進階）：後量子密碼學為何重要？</summary>
量子電腦若成熟可破解 ECDSA，現有錢包私鑰將外洩，故需提前遷移至後量子簽名方案。
</details>

<details>
<summary>答案（進階）：PQC 候選方案擬碼</summary>
```python
# 格基礎簽名範例（概念）
signature = dilithium_sign(sk, message)
assert dilithium_verify(pk, message, signature)
```

</details>
