---
layout: page
title: 基礎14：DeFi概念
---

# 基礎14：DeFi概念

## 為什麼要學 DeFi

DeFi（去中心化金融）是建立在公鏈上的金融應用生態，無需銀行或經紀商等中介，透過智慧合約實現借貸、交易、資產管理與保險。理解 DeFi 概念是參與鏈上金融與評估協議風險的基礎。

DeFi 的核心特點：

- **無需許可**：任何人都可連接錢包參與，無需開戶審核。
- **程式可組合**：協議如同「錢樂高」，彼此呼叫，可疊加出複雜金融商品。
- **透明可審計**：所有程式碼與交易紀錄公開在區塊鏈上。
- **非託管**：用戶自行持有私鑰，資產由智慧合約托管而非中央機構。

## 核心概念講解

常見 DeFi 原始構件：

1. **去中心化交易所（DEX）**：如 Uniswap，透過恆定產品公式（`x * y = k`）自動做市，用戶直接從流動性池交易。
2. **借貸協議**：如 Aave、Compound，用戶存入資產獲利息，或質押資產借取其他資產，需超額抵押。
3. **穩定幣**：與法幣掛鉤的代幣（見穩定幣課），是 DeFi 計價與避險基礎。
4. **收益農場（Yield Farming）**：流動性提供者存入資產獲取協議代幣獎勵。
5. **質押（Staking）**：鎖定代幣參與網路共識或協議治理，獲取獎勵。

風險面：

- **智慧合約漏洞**：程式碼錯誤可能導致資產被盜，且無法撤回。
- **永久性損失（Impermanent Loss）**：流動性提供者因價格變動導致資產價值低於單純持有。
- **清算風險**：借貸抵押品價格下跌過低，倉位被強制清算。
- ** Oracle 風險**：依賴的價格資訊來源若遭操縱，協議可能錯誤執行。

## 實作步驟

以 Remix 與簡單 DEX 模擬理解自動做市商（AMM）：

### 步驟1：建立流動性池

建立兩種代幣（如 ETH 与 USDT）的儲存池，紀錄各自儲備量。

### 步驟2：計算交易價格

使用恆定產品公式：用戶輸入 `x` 量代幣 A，計算可取得的代幣 B 數量 `y`，使 `(reserveA + x) * (reserveB - y) = reserveA * reserveB`。

### 步驟3：執行交換

更新池子儲備量，向用戶發送代幣 B，收取少量交易費加入池子。

### 步驟4：提供流動性

用戶按比例存入兩種代幣，獲得流動性憑證（LP Token），代表池子份額。

### 步驟5：移除流動性

燒毀 LP Token，按比例取回兩種代幣（含累積交易費）。

## 作業清單

- [ ] 在瀏覽器連接以太坊測試網錢包（如 Sepolia），測試 Uniswap 或其他 DEX 兌換少量測試幣。
- [ ] 計算一個恆定產品池的交換價格，輸入不同數量觀察滑價變化。
- [ ] 閱讀一個借貸協議文件，列出其抵押率與清算門檻。
- [ ] 用 Remix 部署簡單 AMM 合約，測試 `addLiquidity` 與 `swap`。
- [ ] 釐清：為什麼 DeFi 借貸通常要求超額抵押？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：DeFi 與傳統金融最大差異？</summary>
DeFi 無中心化中介，用戶持有私鑰，邏輯由智慧合約自動執行，24/7 開放且無需許可。
</details>

<details>
<summary>提示（中級）：永久性損失發生條件？</summary>
流動性提供者存入池子後，兩種資產相對價格發生變動，且價格偏離越大損失越高；若價格回復則損失可減少，故稱為「永久性」僅在提流動性時確定。
</details>

<details>
<summary>摺疊答案（進階）：AMM 交換計算參考</summary>

```solidity
// 簡化恆定產品公式 x * y = k
function calculateOutput(uint256 inputAmount, uint256 reserveIn, uint256 reserveOut) public pure returns (uint256) {
    uint256 inputAmountWithFee = inputAmount * 997; // 0.3% 費用
    uint256 numerator = inputAmountWithFee * reserveOut;
    uint256 denominator = reserveIn * 1000 + inputAmountWithFee;
    return numerator / denominator;
}
```

輸入越多相對於池子儲備，滑價越大，單位價格越差。大額交易建議拆分或尋找深度較大的池子。
</details>