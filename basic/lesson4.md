---
layout: page
title: 基礎4：ECDSA簽章
---

# 基礎4：ECDSA簽章

## 為什麼要學 ECDSA 簽章

ECDSA（橢圓曲線數位簽章演算法）是比特幣與以太坊的簽章標準。它用來證明交易發起人擁有私鑰，且不會洩漏私鑰。沒有 ECDSA，任何人都可以偽造交易轉走他人資產。

ECDSA 的安全性建立在「離散對數問題」的困難度上：已知公開鑰很難推導出私鑰。比特幣與以太坊使用 `secp256k1` 曲線。

## 核心概念講解

ECDSA 包含三個階段：

1. **金鑰生成**：隨機選擇私鑰 `d`（1 到 n-1 之間的整數），計算公開鑰 `Q = d * G`（G 為曲線生成元點）。
2. **簽章**：對訊息雜湊 `z` 簽章，產生 `(r, s)` 二元組：
   - 隨機選擇 `k`（1 到 n-1）
   - 計算點 `P = k * G`，令 `r = P.x mod n`
   - 計算 `s = k^{-1} * (z + r * d) mod n`
   - 若 `r = 0` 或 `s = 0`，重新選擇 `k`
3. **驗證**：使用公開鑰 `Q`、訊息雜湊 `z` 與簽章 `(r, s)` 驗證：
   - `w = s^{-1} mod n`
   - `u1 = z * w mod n`, `u2 = r * w mod n`
   - 計算點 `P = u1 * G + u2 * Q`
   - 驗證 `P.x mod n == r`

重要注意事項：

- **簽章決定性**：為避免隨機數 `k` 重複導致私鑰洩漏，比特幣與以太坊常使用 RFC 6979 決定性 ECDSA，`k` 由私鑰與訊息雜湊決定性推導。
- **可復原公開鑰**：以太坊交易簽章包含 `v, r, s`，可從簽章與訊息復原簽署者的公開鑰（及地址），無需交易中直接附帶公開鑰。
- **重放攻擊防護**：以太坊透過 `nonce` 與鏈 ID（chain ID，EIP-155）防止交易跨鏈重放。

## 實作步驟

以 Python 擬碼示範 ECDSA 簽章與驗證（使用 `secp256k1` 參數，實務上建議直接呼叫成熟密碼函式庫）：

### 步驟1：載入 secp256k1 參數

曲線參數包括質數 `p`、係數 `a`、`b`、生成元 `G`、階 `n`。

### 步驟2：金鑰生成

隨機產生私鑰 `d`，計算公開鑰點 `Q = d * G`。

### 步驟3：簽章

對訊息雜湊 `z` 與私鑰 `d` 產生 `(r, s)`，並可選擇決定性 `k`。

### 步驟4：驗證

使用公開鑰 `Q` 驗證簽章 `(r, s)` 是否正確。

### 步驟5：地址推導（以太坊）

對公開鑰進行 Keccak-256 雜湊，取最後 20 位元組，加上 `0x` 前綴即為以太坊地址。

## 作業清單

- [ ] 使用成熟密碼函式庫（如 Python `ecdsa` 或 `eth-keys`）產生 secp256k1 私鑰與公開鑰。
- [ ] 對一段訊息簽章，並用對應公開鑰驗證簽章正確。
- [ ] 篡改訊息內容後再次驗證，確認驗證失敗。
- [ ] 實作以太坊風格地址生成：公開鑰 -> Keccak-256 -> 取後 20 bytes -> 加前綴。
- [ ] 釐清：為什麼簽章中的隨機數 `k` 不可重複？重複會怎麼樣？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：驗證失敗的常見原因？</summary>
訊息被篡改、簽章與公開鑰不對應、或 `r`/`s` 編碼錯誤（例如未模 n）都會導致驗證失敗。
</details>

<details>
<summary>提示（中級）：決定性簽章的好處？</summary>
每次簽署同一訊息會產生相同簽章，避免隨機數 `k` 重複洩漏私鑰，也方便測試與審計。
</details>

<details>
<summary>摺疊答案（進階）：ECDSA參考實作（以 eth-keys 風格擬碼）</summary>

```python
from eth_keys import keys
from eth_utils import keccak, to_checksum_address

# 產生私鑰與公開鑰
private_key = keys.PrivateKey(os.urandom(32))
public_key = private_key.public_key

# 簽章訊息
message = b"Hello blockchain"
msg_hash = keccak(message)
signature = private_key.sign_msg_hash(msg_hash)
# signature 包含 v, r, s

# 驗證
recovered_pub = signature.recover_public_key_from_msg_hash(msg_hash)
assert recovered_pub == public_key

# 以太坊地址
pub_bytes = public_key.to_bytes()
address_bytes = keccak(pub_bytes)[-20:]
address = to_checksum_address(address_bytes)
print(address)
```

注意：實務上永遠不要自行實作橢圓曲線數學，應使用經過審核的密碼函式庫。
</details>