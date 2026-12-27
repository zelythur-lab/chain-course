---
layout: page
title: "中階13：Gas優化"
---

# 中階 13：Gas 優化

## 為什麼要學這個

以太坊 Gas 費直接影響使用者成本與合約可用性。理解 EVM 儲存與計算成本，能撰寫更經濟的合約，降低部署與交易費用。

## 核心概念

- 存儲（SLOAD/SSTORE）是 Gas 大戶，記憶體與堆疊較便宜
- `calldata` 比 `memory` 更省 Gas，適用於外部函式參數
- `immutable` 與 `constant` 避免重複讀取儲存
- 陣列長度與 `delete` 操作的 Gas 影響
- 使用 `unchecked` 區塊避免不必要的溢位檢查（Solidity 0.8+）
- `pack` 變數：將多個小變數組合到同一個 storage slot
- 避免在迴圈中進行儲存寫入
- `Gasprofiler` 與 Foundry `gas report` 分析耗能函式

## 實作步驟

1. 撰寫 `GasVault` 合約，儲存多個使用者餘額於 mapping。
2. 比較 `memory` 與 `calldata` 作為 `transfer` 參數的 Gas 差異。
3. 將固定地址改為 `immutable`，測試部署與呼叫 Gas。
4. 將相關小型變數（bool、uint8）組合成 `struct` 進行 storage pack。
5. 在迴圈中將讀取的儲存值先放入區域變數，避免重複 SLOAD。
6. 用 `forge test --gas-report` 產出 Gas 報告，找出高成本函式並優化。

## 作業清單

- [ ] 將外部函式參數改用 `calldata` 而非 `memory`。
- [ ] 將固定不變的地址改為 `immutable`。
- [ ] 進行 storage packing 減少 SSTORE 次數。
- [ ] 用 `unchecked` 區塊包含確定不會溢位的運算。
- [ ] 產出 Foundry Gas 報告並紀錄優化前後差異。

## 分級提示與摺疊答案

### 提示 A（初級）：calldata vs memory
<details>
<summary>點擊查看提示</summary>
`calldata` 是唯讀數據區，存取較 `memory` 便宜，適合不需修改的外部參數。
</details>

### 答案 A
<details>
<summary>點擊查看答案</summary>
```solidity
function transfer(address to, uint256 amount) external {
}
```
改為參數預設即為 calldata（external 函式），避免複製到 memory。
</details>

### 提示 B（中級）：immutable
<details>
<summary>點擊查看提示</summary>
`immutable` 變數在部署時固定，之後直接內嵌數值，不需 SLOAD。
</details>

### 答案 B
<details>
<summary>點擊查看答案</summary>
```solidity
address public immutable token;
constructor(address _token) { token = _token; }
```
</details>

### 提示 C（進階）：storage packing
<details>
<summary>點擊查看提示</summary>
將多個小型變數連續宣告，可共享同一個 32 bytes storage slot。
</details>

### 答案 C
<details>
<summary>點擊查看答案</summary>
```solidity
struct User { bool active; uint8 level; uint16 score; } // 共 2 bytes，佔 1 slot
```
</details>