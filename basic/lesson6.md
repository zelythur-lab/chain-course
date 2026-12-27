---
layout: page
title: 基礎6：交易費與Gas
---

# 基礎6：交易費與Gas

## 為什麼要學交易費與Gas

區塊鏈資源有限（區塊空間、計算、儲存），交易費用防止網路被垃圾交易淹沒，並激勵礦工/驗證者維護網路。以太坊引入「Gas」概念，將計算資源與費用分離，讓使用者依操作複雜度付費。

理解 Gas 是控制鏈上成本、避免交易失敗（Out of Gas）的關鍵。

## 核心概念講解

比特幣交易費：

- 以「聰比特每虛位元組」（sat/vByte）計算。
- 費用 = 交易大小（虛位元組） × 單位費率。
- 較複雜的交易（多輸入、SegWit）體積較大，費用較高。

以太坊 Gas（EIP-1559 後）：

- **Gas Limit**：交易願意消耗的最大 Gas 數量，視操作複雜度而定（轉帳 21,000 Gas，合約呼叫較多）。
- **Gas Price（基礎費用 baseFee + 優先費用 priorityFee）**：使用者願意支付的每單位 Gas 價格（Wei）。
- **總費用**：Gas Used × (baseFee + priorityFee)，baseFee 被銷毀，priorityFee 給礦工/驗證者。
- **Out of Gas**：若 Gas Limit 低於實際需求，交易失敗，已消耗的 Gas 不退還，Ether 仍被扣除作為礦工費。

Gas 定價邏輯：

- 各項 EVM 操作碼有固定 Gas 成本（例如 `SSTORE` 寫儲存較貴，`ADD` 加法較便宜）。
- 網路擁堵時 baseFee 上升，使用者可提高 priorityFee 加快確認。

## 實作步驟

以 Python 擬碼計算以太坊交易費用：

### 步驟1：取得網路參數

從節點查詢當前 `baseFeePerGas` 與建議的 `maxPriorityFeePerGas`。

### 步驟2：估算 Gas Limit

使用 `eth_estimateGas` 模擬交易，取得所需 Gas 數量，並加上緩衝（例如 1.2 倍）。

### 步驟3：計算總費用

`total_fee = gas_used * (base_fee + priority_fee)`，換算成 ETH（除以 10^18）。

### 步驟4：建構交易

填入 `maxFeePerGas = base_fee + priority_fee` 與 `gasLimit`，簽署後廣播。

### 步驟5：監控確認

交易進入區塊後，確認實際消耗的 Gas 與預估是否相符，未用的 Gas 會退還（EIP-1559 模式下 maxFeePerGas 中未使用部分退還）。

## 作業清單

- [ ] 查詢以太坊主網當前 baseFee 與建議 priorityFee，計算一筆標準轉帳（21,000 Gas）的預估費用（ETH）。
- [ ] 實作 `estimate_fee(gas_limit, base_fee, priority_fee)` 函式，回傳 Wei 與 ETH 金額。
- [ ] 模擬 Gas Limit 設太低導致 Out of Gas 的情境，說明費用去向。
- [ ] 比較比特幣 sat/vByte 與以太坊 Gas 費用模型的差異。
- [ ] 釐清：EIP-1559 下 baseFee 為何被銷毀而非給礦工？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：標準轉帳 Gas Limit？</summary>
以太坊簡單 ETH 轉帳固定為 21,000 Gas。
</details>

<details>
<summary>提示（中級）：Out of Gas 後錢怎麼辦？</summary>
已消耗的 Gas 仍作為礦工費扣除不退還，交易狀態為失敗，餘額不會轉帳。
</details>

<details>
<summary>摺疊答案（進階）：交易費用計算參考</summary>

```python
def estimate_fee(gas_limit, base_fee_gwei, priority_fee_gwei):
    # 單位：gwei
    total_gwei = gas_limit * (base_fee_gwei + priority_fee_gwei)
    wei = total_gwei * 10**9
    eth = wei / 10**18
    return wei, eth

# 範例：21,000 Gas，baseFee 20 gwei，priorityFee 2 gwei
wei, eth = estimate_fee(21000, 20, 2)
print(f"預估費用: {wei} Wei = {eth:.6f} ETH")
# 結果約 0.000462 ETH
```

EIP-1559 銷毀 baseFee 的目的：讓 ETH 供應與網路使用量掛鉤，當網路擁擠時更多 ETH 被銷毀，具有通縮傾向，同時避免礦工操縱基礎費用。
</details>