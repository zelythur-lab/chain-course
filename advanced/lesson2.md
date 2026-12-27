---
layout: page
title: "進階2：BFT"
---

# 進階 2：BFT（拜占庭容錯）

## 為什麼要學 BFT

拜占庭容錯（Byzantine Fault Tolerance, BFT）是分散式系統在節點可能惡意行為、發錯訊息或離線時，仍能達成一致的機制。區塊鏈驗證者網路本質上就是一個拜占庭將軍問題，理解 BFT 的 3f+1 假設、三階段投票與領導者輪替，才能判斷一條公鏈在惡意攻擊下的安全邊界。

經典 BFT（PBFT）的核心假設是：總節點數 n 必須大於 3f（n > 3f），其中 f 為最多可容錯的惡意節點數，也就是惡意節點不得超過 1/3。若惡意節點超過 1/3，安全性或活性將無法同時保證。

## 核心概念講解

### 拜占庭將軍問題

多位將軍圍攻敵城，需一致決定進攻或撤退，但部分將軍為叛徒會發送矛盾訊息。忠誠將軍必須在叛徒存在時仍達成相同決策，這正是分散式共識的本質。

### PBFT 三階段協議

PBFT 在每個視圖（view）中經歷三個階段：

1. **pre-prepare**：主節點（primary）廣播提案。
2. **prepare**：節點收到有效提案後廣播 prepare 訊息，收到 2f+1 個 prepare 進入 prepared 狀態。
3. **commit**：節點廣播 commit，收到 2f+1 個 commit 進入 committed 狀態，執行請求。

### 視圖變更（View Change）

若主節點惡意或離線，節點透過逾時機制發起視圖變更，切換到新主節點，保證活性（liveness）。

### Tendermint 與 HotStuff

- **Tendermint**：採預投票／預承諾／提交三輪投票，提供即時最終性，適合聯盟鏈與 Cosmos 區塊鏈。
- **HotStuff**：採線性通訊複雜度的領導者輪替，以太坊 Gasper 的最終性器受其啟發。

## 實作步驟

以 Python 擬碼實作最小 PBFT 風格共識，聚焦 prepare 與 commit 計數：

### 步驟1：建立節點與視圖

維護節點清單、總數 n 與容錯閾值 f = (n-1)//3，指定主節點（primary）。

### 步驟2：主節點廣播 pre-prepare

主節點對客戶端請求建立提案，標記視圖號與序號，廣播 pre-prepare 給所有節點。

### 步驟3：節點廣播 prepare

收到有效 pre-prepare 後，節點驗證簽名並廣播 prepare 訊息，紀錄來自不同節點的 prepare 計數。

### 步驟4：節點廣播 commit

當節點收到 2f+1 個 prepare 後進入 prepared，廣播 commit；收到 2f+1 個 commit 後進入 committed，執行並回應客戶端。

### 步驟5：實作視圖變更

當節點逾時未收到足夠訊息，增加視圖號並切換主節點，重新啟動共識輪次。

## 作業清單

- [ ] 設定 n=4 個節點，計算可容錯的惡意節點數 f 與 2f+1 門檻。
- [ ] 實作 pre-prepare、prepare、commit 三階段訊息結構與簽名驗證。
- [ ] 統計各節點收到的 prepare 與 commit 數，達到 2f+1 則標記 committed。
- [ ] 模擬主節點離線，觸發視圖變更並切換到新主節點繼續共識。
- [ ] 撰寫說明：為什麼 BFT 需要 n > 3f，惡意節點超過 1/3 會發生什麼？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：如何計算 f 與 2f+1？</summary>
n=4 時 f=(4-1)//3=1，2f+1=3，即需要 3 個節點同意才能推進。
</details>

<details>
<summary>答案（初級）：門檻計算擬碼</summary>
```python
n = 4
f = (n - 1) // 3      # 1
threshold = 2 * f + 1  # 3
```
</details>

<details>
<summary>提示（中級）：prepare 達到 2f+1 後做什麼？</summary>
節點進入 prepared 狀態，並廣播 commit 訊息給所有節點。
</details>

<details>
<summary>答案（中級）：prepared 到 committed 擬碼</summary>
```python
if prepare_count[seq] >= threshold:
    state = "prepared"
    broadcast_commit(seq)
if commit_count[seq] >= threshold:
    state = "committed"
    execute(request)
```
</details>

<details>
<summary>提示（進階）：視圖變更的觸發條件？</summary>
節點設定逾時計時器，超時尚未收到足夠 prepare/commit 則發起視圖變更，視圖號加一。
</details>

<details>
<summary>答案（進階）：視圖變更擬碼</summary>
```python
if time.now() - last_progress > timeout:
    current_view += 1
    primary = validators[current_view % n]
    reset_timer()
```
</details>

</details>
