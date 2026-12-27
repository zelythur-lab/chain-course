---
layout: page
title: 基礎16：跨鏈橋概念
---

# 基礎16：跨鏈橋概念

## 為什麼要學跨鏈橋

公鏈之間原生無法直接互相讀取狀態（以太坊無法直接讀比特幣區塊，Solana 也無法直接讀以太坊）。跨鏈橋（Blockchain Bridge）讓資產與訊息在不同鏈之間移動，打造互連的多鏈生態。

跨鏈橋是目前 DeFi 跨鏈套利、多鏈錢包與 Layer2 提領的重要基礎，也是攻擊頻發的高風險區域。

## 核心概念講解

跨鏈資產移動的基本模型：鎖定與鑄造（Lock & Mint）。

1. 使用者在源鏈（Chain A）將資產鎖入橋合約。
2. 橋驗證者（或驗證節點）確認鎖定交易已上鏈。
3. 目標鏈（Chain B）鑄造等量「包裝資產」（wrapped asset），例如 WBTC 是以太坊上的比特幣包裝版。
4. 使用者欲返回時，在 Chain B 銷毀包裝資產，橋在 Chain A 解鎖原資產釋放給使用者。

常見跨鏈橋類型：

- **受信橋（Trusted / Custodial Bridge）**：由中心化實體或多重簽名委員會驗證與執行跨鏈，速度快但需信任管理者。
- **無信任橋（Trustless / Minimally-trusted Bridge）**：依賴區塊鏈驗證（如 SPV、Merkle 證明、預言機網路），代碼執行，較去中心化但複雜度高。

跨鏈訊息傳遞：

除資產轉移，橋也可傳遞任意資料（如合約呼叫、治理投票），實現跨鏈 DApp（如跨鏈 DEX 聚合、多鏈 NFT）。

風險：

- **橋合約漏洞**：智慧合約程式錯誤可被盜走鎖定的資產（歷史上多次數億級被攻擊）。
- **驗證者共謢**：受信橋的驗證者若共謢可偽造證明鑄造資產。
- **流動性風險**：目標鏈橋端若無足夠流動性，使用者難以將包裝資產兌換回原生資產。

## 實作步驟

以簡單 Lock & Mint 橋邏輯示範：

### 步驟1：源鏈鎖定

建立源鏈橋合約，使用者呼叫 `deposit` 將資產轉入合約，並記錄接收者與目標鏈資訊。

### 步驟2：跨鏈驗證

驗證者監聽源鏈事件，收集足夠簽章或 Merkle 證明，證明資產確實被鎖定。

### 步驟3：目標鏈鑄造

目標鏈橋合約驗證證明後，呼叫 `mint` 向接收者鑄造等量包裝代幣。

### 步驟4：反向銷毀與解鎖

使用者在目標鏈呼叫 `burn` 銷毀包裝代幣，源鏈驗證後解鎖並發還原資產。

### 步驟5：費用與費率

橋通常收取跨鏈手續費，支付給驗證者或流動性提供者。

## 作業清單

- [ ] 繪製一個 Lock & Mint 跨鏈流程圖，標註源鏈、目標鏈、橋驗證者與使用者角色。
- [ ] 比較受信橋與無信任橋的優缺點，各列三點。
- [ ] 查詢一個主流跨鏈橋（如 Arbitrum Bridge、Polygon Bridge）的文件，記錄其驗證機制與手續費。
- [ ] 閱讀過去一年一個跨鏈橋被攻擊事件，分析攻擊向量與損失金額。
- [ ] 釐清：WBTC 是什麼？誰負責在比特幣鏈鎖定 BTC？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：跨鏈橋最基本動作？</summary>
在源鏈鎖定資產，在目標鏈鑄造等量代表資產；返回時反向操作。
</details>

<details>
<summary>提示（中級）：為何跨鏈橋常被攻擊？</summary>
橋合約通常持有大量鎖定資產，成為高價值目標；驗證邏輯複雜，程式漏洞或驗證者共謢即可能導致資產被盜。
</details>

<details>
<summary>摺疊答案（進階）：Lock & Mint 參考邏輯擬碼</summary>

```
// 源鏈橋合約
function deposit(address receiver, uint256 amount, uint16 destChain) public payable {
    require(msg.value == amount, "金額不匹配");
    locked[msg.sender] += amount;
    emit Deposited(msg.sender, receiver, amount, destChain);
}

// 驗證後在目標鏈執行
function mintOnDest(address receiver, uint256 amount, bytes calldata proof) public {
    require(verifyProof(proof), "證明無效");
    wrappedToken.mint(receiver, amount);
    emit Minted(receiver, amount);
}

// 反向：目標鏈銷毀，源鏈解鎖
function burn(uint256 amount) public {
    wrappedToken.burn(msg.sender, amount);
    emit Burned(msg.sender, amount);
    // 源鏈驗證後 unlock
}
```

WBTC 由 BitGo 等受託人保管比特幣，在以太坊上鑄造等量 ERC20 代幣 WBTC，使用者需信任託管人不會私自動用抵押的 BTC。
</details>