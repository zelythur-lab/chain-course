---
title: "專家1：共識研究前沿"
---

# 專家 1：共識研究前沿

## 為什麼要學共識研究前沿

共識是區塊鏈的安全基礎，但現有方案仍在快速演進。領導者中心化、通訊複雜度、最終性延遲與後量子安全，都是活躍研究領域。專家等級不只使用既有共識，需理解 DAG-based 共識、領導者輪替優化、閾值簽名與快速最終性裝置，才能評估或設計下一代共識協議。

## 核心概念講解

### 領導者中心化問題

傳統 BFT 依賴領導者提案區塊，領導者可能審查交易或成為單點效能瓶頸。研究方向包括領導者輪替頻率、多領導者並行與無領導者（leaderless）共識。

### DAG-based 共識

將交易組織為有向無環圖（DAG）而非線性區塊，交易先並行傳播與排序，再由單獨共識層決定順序。代表作 Narwhal 與 Bullshark 將數據傳播與共識解耦，顯著提升吞吐量。

### Jigsaw 與 HotStuff 優化

Jigsaw 在 DAG 基礎上加入錯誤修正與多領導者機制；HotStuff 採線性通訊複雜度的領導者輪替。後續研究著眼於快速熱補丁（fast hotstuff）與視圖變更優化。

### 閾值簽名與 BLS

閾值簽名讓 n 個參與者中任意 t 個共同產生單一簽名，壓縮投票訊息大小。BLS 簽名支援簽名聚合，是現代 PoS 最終性器（如以太坊）的關鍵元件。

### 最終性裝置（Finality Gadget）

Casper FFG 等最終性裝置在 Nakamoto 風格鏈之上額外提供確定性最終性，研究重點是減少最終性延遲與降低通訊開銷。

## 實作步驟

以 Python 擬碼示範閾值簽名聚合與 DAG 交易排序概念：

### 步驟1：建立驗證者集合與閾值

設定 n 個驗證者與閾值 t，只有 ≥t 個簽名才能構成有效閾值簽名。

### 步驟2：產生部分簽名

每個驗證者對區塊雜湊產生部分簽名（share），廣播至網路。

### 步驟3：聚合閾值簽名

收集 ≥t 個部分簽名後，透過插值或聚合演算法合併為單一閾值簽名，附加於區塊。

### 步驟4：DAG 交易節點與邊

將每筆交易視為 DAG 節點，交易引用前序交易雜湊形成邊，代表相依性與因果順序。

### 步驟5：拓撲排序與共識排序

對 DAG 進行拓撲排序取得候選順序，再經共識層（如 HotStuff）確定最終順序。

## 作業清單

- [ ] 用 Python 實作閾值簽名：部分簽名產生與 ≥t 聚合驗證。
- [ ] 實作最小 DAG 結構，交易節點引用前序交易並建立邊。
- [ ] 實作拓撲排序，從 DAG 取得交易候選順序。
- [ ] 模擬領導者輪替，多輪共識中更換提案領導者。
- [ ] 撰寫研究筆記：DAG-based 共識與傳統 BFT 在吞吐量與領導者中心化上的差異。

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：閾值簽名的閾值 t 意義？</summary>
n 個參與者中需至少 t 個部分簽名才能合併為有效簽名，t 通常設為 n-f 或 2n/3。
</details>

<details>
<summary>答案（初級）：閾值驗證擬碼</summary>
```python
if len(partial_signatures) >= t:
    aggregated = aggregate(partial_signatures[:t])
    assert verify(aggregated, message, public_key)
```
</details>

<details>
<summary>提示（中級）：DAG 邊代表什麼？</summary>
邊代表交易間的因果與依賴關係，拓撲排序後可得到不違反依賴的候選順序。
</details>

<details>
<summary>答案（中級）：DAG 拓撲排序擬碼</summary>
```python
order = topological_sort(dag_nodes)  # 尊重所有邊的依賴
consensus_order = hotstuff_finalize(order)
```
</details>

<details>
<summary>提示（進階）：領導者輪替如何減少中心化？</summary>
不同區塊由不同驗證者擔任領導者，避免單一節點長期控制交易排序與審查權。
</details>

<details>
<summary>答案（進階）：領導者輪替擬碼</summary>
```python
leader = validators[current_view % len(validators)]
current_view += 1
```

</details>
