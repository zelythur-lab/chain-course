---
layout: page
title: 基礎5：地址生成
---

# 基礎5：地址生成

## 為什麼要學地址生成

區塊鏈地址是用戶收發資產的識別符，本質上是公開鑰經過雜湊與編碼後的短字串。比特幣與以太坊的地址生成流程不同，理解差異有助於避免跨鏈錯誤轉帳（例如將比特幣送到以太坊地址）。

地址生成的設計目標：

1. **單向性**：從地址無法推導出公開鑰或私鑰。
2. **簡短易抄**：比原始公開鑰短，降低抄寫錯誤。
3. **內建校驗**：部分地址格式包含校驗碼，偵測輸入錯誤。

## 核心概念講解

比特幣地址生成流程（以 P2PKH 為例）：

1. 私鑰 -> 公開鑰（secp256k1 點乘，取壓縮或未壓縮公鑰 bytes）。
2. 公開鑰 -> SHA-256 雜湊。
3. SHA-256 結果 -> RIPEMD-160 雜湊，得到 20 位元組的「公開鑰雜湊」。
4. 加上版本位元組（主網位 `0x00`），得到 21 位元組。
5. 對 21 位元組進行雙重 SHA-256，取前 4 位元組作為校驗碼。
6. 21 位元組 + 4 位元組校驗碼 = 25 位元組。
7. Base58Check 編碼，得到地址字串（如 `1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa`）。

以太坊地址生成流程：

1. 私鑰 -> 公開鑰（secp256k1 未壓縮點，64 位元組，去掉前綴 `0x04`）。
2. 公開鑰 64 位元組 -> Keccak-256 雜湊（32 位元組）。
3. 取雜湊最後 20 位元組，加上 `0x` 前綴，即為地址（如 `0xDe...`）。
4. 可選：EIP-55 校驗和編碼，根據雜湊決定字母大小寫，偵測輸入錯誤。

地址類型比較：

| 鏈 | 演算法 | 編碼 | 長度 | 前綴範例 |
|----|--------|------|------|----------|
| 比特幣 P2PKH | SHA-256 + RIPEMD-160 | Base58Check | 26-35 字元 | `1`、`3` |
| 比特幣 Bech32 | SHA-256 + RIPEMD-160 | Bech32 | 42 字元 | `bc1` |
| 以太坊 | Keccak-256 | 十六進制 + 0x | 42 字元 | `0x` |

## 實作步驟

以 Python 擬碼示範以太坊地址生成（實務上直接使用 `eth-keys`、`eth-utils`）：

### 步驟1：產生私鑰

隨機產生 32 位元組私鑰，確保在 secp256k1 有效範圍內。

### 步驟2：導出公開鑰

使用 secp256k1 點乘，取得未壓縮公開鑰（65 位元組，含 `0x04` 前綴）。

### 步驟3：Keccak-256 雜湊

對去掉 `0x04` 前綴後的 64 位元組公開鑰進行 Keccak-256 雜湊。

### 步驟4：取地址

取雜湊最後 20 位元組，轉為十六進制並加上 `0x` 前綴。

### 步驟5：EIP-55 校驗和（可選）

對地址雜湊進行 Keccak-256，根據雜湊位決定每個十六進制字母的大小寫，產生校驗和地址。

## 作業清單

- [ ] 用 `eth-keys` 或 `ecdsa` 函式庫產生隨機以太坊私鑰與對應地址。
- [ ] 印出私鑰（十六進制）、公開鑰（十六進制）、地址（0x 開頭）。
- [ ] 實作 EIP-55 校驗和地址生成，並驗證大小寫變動會被偵測。
- [ ] 比較比特幣與以太坊地址格式差異，列出三點不同。
- [ ] 釐清：為什麼不能直接用公開鑰當地址，而要經過雜湊？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：以太坊用什麼雜湊演算法？</summary>
以太坊地址生成使用 Keccak-256（與標準 SHA3-256 不完全相同，務必使用 Keccak 變體）。
</details>

<details>
<summary>提示（中級）：EIP-55 校驗和作用？</summary>
根據地址雜湊決定字母大小寫，若使用者誤輸入一個字元大小寫，校驗和驗證會失敗，降低錯誤轉帳風險。
</details>

<details>
<summary>摺疊答案（進階）：以太坊地址生成參考實作</summary>

```python
import os
from eth_keys import keys
from eth_utils import keccak, to_checksum_address, to_hex

# 1. 私鑰
private_key = keys.PrivateKey(os.urandom(32))

# 2. 公開鑰（未壓縮，64 bytes，不含 0x04）
public_key = private_key.public_key
pub_bytes = public_key.to_bytes()  # 64 bytes

# 3. Keccak-256
address_bytes = keccak(pub_bytes)[-20:]

# 4. 地址
address = to_checksum_address(address_bytes)
print("私鑰:", to_hex(private_key.to_bytes()))
print("公開鑰:", to_hex(pub_bytes))
print("地址:", address)

# 驗證 EIP-55
assert address == to_checksum_address(address.lower())
```

</details>