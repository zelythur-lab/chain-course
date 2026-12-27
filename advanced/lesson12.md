---
layout: page
title: "進階12：進階總複習"
---

# 進階 12：進階總複習

## 為什麼要學進階總複習

進階課程涵蓋共識演算法、BFT、數據可用性、zk-SNARK/STARK、MEV、跨鏈安全、形式化驗證、節點架構、驗證者操作與發鏈概念。本課將這些主題串聯，幫助你建立完整的進階區塊鏈知識地圖，並檢視各概念間的關聯，為進入專家等級的研究導向學習做準備。

## 核心概念講解

### 共識與最終性

PoW 依賴最長鏈與機率最終性；PoS 與 BFT（Tendermint、HotStuff）提供確定性最終性。安全邊界在於惡意權益不得超過 1/3（BFT）或 1/2（長程攻擊與重組）。

### 零知識與擴容

zk-SNARK 需可信建置且證明極短；zk-STARK 無可信建置、後量子安全，但證明較大。Rollup 將計算鏈下執行、數據發布至 DA 層（Celestia、EIP-4844 blob），透過欺詐證明或有效性證明確保安全。

### MEV 與跨鏈

MEV 價值鏈包含搜尋者、建構者與提議者，PBS 分離區塊建構與提議。跨鏈橋採光客戶端、驗證者橋或 zk 光客戶端，安全性取決於驗證者集合與最終性假設。

### 節點與操作

全節點獨立驗證、輕節點依賴證明、封存節點保留歷史狀態。驗證者需面對 slashing、鍵管理與 24/7 運維。形式化驗證透過不變式與模型檢查證明合約正確性。

### 主題關聯圖

- 共識決定區塊誰能產出與何時確定。
- DA 決定輕節點能否驗證區塊內容。
- zk 證明讓鏈下計算可鏈上驗證。
- MEV 影響交易排序與區塊收益。
- 跨鏈橋連接不同鏈，安全是最大風險。
- 節點與驗證者是上述所有機制的執行主體。

## 實作步驟

本課以綜合練習串聯進階主題：

### 步驟1：繪製主題關聯圖

列出進階 11 課的主題，以箭頭標示依賴關係（例如共識 → 最終性 → 跨鏈橋安全）。

### 步驟2：評估一條公鏈架構

選擇一條公鏈（如以太坊、Cosmos、Avalanche），拆解其共識、DA、節點類型與跨鏈機制。

### 步驟3：設計應用方案

針對特定應用（去中心化交易所、支付、遊戲），選擇 L1/L2、是否使用 Rollup、是否需跨鏈橋，並說明理由。

### 步驟4：風險清查

列出所選架構的潛在攻擊面（slashing、MEV 夾擊、橋樑被攻陷、數據隱藏），並給出緩和措施。

### 步驟5：撰寫學習路徑

規劃從進階到專家等級的學習計畫，標示想深入的研究主題（如共識前沿、zk 研究、MEV 研究等）。

## 作業清單

- [ ] 繪製進階 11 課主題關聯圖，標示至少五組依賴關係。
- [ ] 選擇一條公鏈，撰寫其架構拆解報告（共識、DA、節點、跨鏈）。
- [ ] 設計一個應用方案，說明 L1/L2、Rollup 與跨鏈選擇理由。
- [ ] 列出該方案的四項潛在風險與緩和措施。
- [ ] 撰寫個人專家等級學習路徑，列出三個想深入的研究主題。

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：共識與 DA 的關係？</summary>
共識決定區塊順序與最終性，DA 決定區塊內容是否可供輕節點下載驗證，兩者缺一不可。
</details>

<details>
<summary>答案（初級）：關係說明擬碼</summary>
```text
consensus: 決定哪個區塊被接納
data_availability: 確認區塊內容可下載與驗證
```
</details>

<details>
<summary>提示（中級）：zk-SNARK 與 zk-STARK 何者適合鏈上驗證？</summary>
zk-SNARK 證明極小、驗證極快，更適合鏈上驗證成本敏感的場景；zk-STARK 證明較大但無可信建置。
</details>

<details>
<summary>答案（中級）：選擇建議擬碼</summary>
```python
if on_chain_verification_cost_sensitive:
    choose("zk-SNARK")
elif no_trusted_setup_required:
    choose("zk-STARK")
```
</details>

<details>
<summary>提示（進階）：跨鏈橋最大風險是什麼？</summary>
驗證者集合被攻陷或串謀，導致惡意跨鏈訊息被接受並盜取鎖定資產。
</details>

<details>
<summary>答案（進階）：風險緩和擬碼</summary>
```python
bridge_risk = "validator_compromise"
mitigation = ["increase_validator_set", "slashing", "zk_light_client", "challenge_period"]
```
</details>

</details>
