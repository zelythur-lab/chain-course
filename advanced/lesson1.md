---
layout: page
title: "進階1：共識演算法深入"
---

# 進階 1：共識演算法深入

## 為什麼要學共識演算法深入

共識是區塊鏈的核心，決定了交易何時確定、誰有權產出區塊、以及網路在惡意節點存在時仍能維持一致的機制。基礎課只介紹「工作量證明」與「權益證明」的概念，進階課需要拆解共識的安全邊界、確定性（finality）與分叉選擇規則，才能評估一條公鏈或 Layer 2 是否夠安全。

區塊鏈共識需要解決兩個問題：

1. **誰產出下一個區塊**：PoW 靠計算競爭，PoS 靠權益抽籤，BFT 靠多輪簽名。
2. **什麼時候交易不可逆**：確定性區塊（finality）決定等待幾個區塊才算安全。

共識設計的核心權衡是「安全性、活性（liveness）、效率」三者不能同時極大化（CAP 與 FLP 不可逆結果）。

## 核心概念講解

### 工作量證明（PoW）

礦工透過計算雜湊競爭，找到滿足難度目標的區塊。比特幣使用 Nakamoto 共識，無絕對確定性，採「最長鏈（最重鏈）」分叉選擇，交易需等待多個確認（通常 6 個）才視為安全。

### 權益證明（PoS）

驗證者（validator）質押代幣獲得產出區塊與驗證權。以太坊使用 Gasper（LMD-Ghost 分叉選擇 + Casper FFG 最終性），提供塊內確認與最終性區塊。

### BFT 共識（Tendermint / HotStuff）

拜占庭容錯共識在 1/3 惡意節點以內仍能達成一致與最終性。Tendermint 採預投票／預承諾／提交多階段投票；HotStuff 則透過線性通訊複雜度的領導者輪替，降低訊息開銷。

### 最終性與分叉選擇

- **確定性（finality）**：區塊一旦被最終化，除非毀滅性攻擊，否則不會被回滾。
- **分叉選擇規則**：節點在多條鏈時如何選正確鏈（最長鏈、最重鏈、LMD-Ghost）。
- **Slashing**：惡意行為（雙重簽名、離線）會被削減質押。

## 實作步驟

這裡以 Python 擬碼實作最小 PoS 最終性器，示範預投票與最終化邏輯：

### 步驟1：建立驗證者集合與權重

維護每個驗證者的質押金額，總權重為所有驗證者質押之和，兩倍多數（>2/3）即可最終化。

### 步驟2：產生區塊提案

領導者（leader）依輪替順序提交新區塊候選，標記區塊高度與父區塊雜湊。

### 步驟3：預投票（Pre-vote）

驗證者對看到的第一個合法區塊投預投票，將投票簽名後廣播。

### 步驟4：預承諾（Pre-commit）

當區塊收到 >2/3 預投票後，驗證者投預承諾；收到 >2/3 預承諾則區塊最終化。

### 步驟5：驗證最終性與分叉

若兩個相同高度的區塊都收到 >2/3 預承諾，判定為雙重簽名，觸發 slashing。

## 作業清單

- [ ] 用 Python 實作最小驗證者集合，支援質押、註冊與權重查詢。
- [ ] 實作預投票／預承諾兩輪投票，統計 >2/3 門檻並標記最終化區塊。
- [ ] 實作分叉選擇：選擇最終化高度最高的合法鏈為正確鏈。
- [ ] 模擬惡意驗證者對同高度兩個區塊同時簽名，觸發 slashing 並削減質押。
- [ ] 撰寫簡短說明：為什麼 PoW 沒有絕對最終性，而 BFT 共識有？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：如何判斷超過 2/3 權重？</summary>
將所有投贊成票的驗證者質押金額加總，除以總質押量，若結果嚴格大於 2/3 則門檻達成。
</details>

<details>
<summary>答案（初級）：門檻判斷擬碼</summary>
```python
total_stake = sum(v.stake for v in validators)
vote_stake = sum(v.stake for v in validators if v.voted_for(block))
return vote_stake / total_stake > 2 / 3
```
</details>

<details>
<summary>提示（中級）：預承諾與最終化關係？</summary>
只有當一個區塊同時收到 >2/3 預投票與 >2/3 預承諾時，才能標記為最終化；兩者缺一不可。
</details>

<details>
<summary>答案（中級）：最終化條件擬碼</summary>
```python
if prevotes[block] > 2/3 and precommits[block] > 2/3:
    finalized_height = block.height
```
</details>

<details>
<summary>提示（進階）：雙重簽名如何偵測？</summary>
紀錄每個驗證者在每個高度已簽名的區塊雜湊，若同一高度出現兩個不同雜湊，即為違規。
</details>

<details>
<summary>答案（進階）：雙重簽名偵測擬碼</summary>
```python
signatures[validator][height].add(block_hash)
if len(signatures[validator][height]) > 1:
    slash(validator)  # 削減質押並移除驗證資格
```
</details>

</details>
