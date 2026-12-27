---
layout: page
title: "進階9：節點架構"
---

# 進階 9：節點架構

## 為什麼要學節點架構

節點是區塊鏈網路的參與單位，負責交易傳播、區塊驗證、狀態儲存與共識參與。不同類型節點（全節點、輕節點、封存節點）在資源需求、安全性與功能上差異極大。理解節點內部模組（執行客戶端、共識客戶端、P2P 網路、記憶體池）與同步機制，是自己運行驗證者、除錯鏈上問題與評估去中心化程度的基礎。

## 核心概念講解

### 節點類型

- **全節點（Full node）**：下載並驗證所有區塊與交易，維護最新狀態，可獨立驗證鏈上資訊。
- **輕節點（Light node）**：只下載區塊頭，依賴全節點提供證明，資源需求低，適合行動裝置。
- **封存節點（Archive node）**：保留歷史所有狀態快照，適合區塊鏈瀏覽器與分析工具，儲存需求極大。
- **驗證者節點（Validator node）**：參與共識、產出區塊，需質押代幣並線上簽名。

### 執行與共識客戶端分離（以太坊模型）

- **執行客戶端（Execution client）**：處理交易、狀態轉換、EVM 執行、記憶體池。
- **共識客戶端（Consensus client）**：處理共識、區塊最終性、P2P 共識訊息。
兩者透過 Engine API 通訊。

### 記憶體池（Mempool）

待處理交易暫存區，交易由 Gas 價與 nonce 排序，節點互相傳播，驗證者從中選擇交易組區塊。

### 同步機制

- **完整同步**：從創世區塊逐一驗證，最慢但最安全。
- **快速同步（Fast sync）**：下載區塊頭與最新狀態，驗證最近區塊，較快。
- **協議同步（Snap sync / state sync）**：直接下載狀態快照，極快，但依賴可信快照來源。

## 實作步驟

以 Python 擬碼示範最小節點主迴圈與區塊驗證：

### 步驟1：建立節點與區塊鏈資料結構

維護區塊清單、目前最新區塊（head）與 UTXO/帳戶狀態。

### 步驟2：P2P 網路與交易傳播

節點互相連線，接收新交易後驗證簽名與 nonce，通過則加入記憶體池並廣播給鄰居。

### 步驟3：區塊接收與驗證

收到新區塊後，驗證父區塊是否存在、交易合法性、狀態根是否正確、共識簽名是否有效。

### 步驟4：鏈選擇與重組

若新區塊所在鏈比目前主鏈更重（或更高），切換主鏈，回滾被捨棄區塊的狀態變更。

### 步驟5：狀態更新與區塊廣播

驗證通過後更新狀態，將新區塊設為 head，並廣播給網路鄰居。

## 作業清單

- [ ] 用 Python 實作最小節點：區塊鏈清單、頭指標與帳戶狀態映射。
- [ ] 實作記憶體池，支援交易加入、依 Gas 價排序與驗證。
- [ ] 實作區塊驗證：檢查父區塊、交易簽名與狀態根。
- [ ] 實作鏈選擇：選擇更高/更重鏈為主鏈並處理重組。
- [ ] 撰寫說明：全節點與輕節點在資源與安全性上的差異。

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：節點如何決定哪條鏈是主鏈？</summary>
選擇最高高度或總難度最大的合法鏈為主鏈（依共識規則而定）。
</details>

<details>
<summary>答案（初級）：鏈選擇擬碼</summary>
```python
if new_chain.height > head.height:
    head = new_chain.tip
    reorganize(new_chain)
```
</details>

<details>
<summary>提示（中級）：記憶體池如何排序交易？</summary>
依 Gas 價優先級排序，相同 Gas 價則依 nonce 與到達時間排序。
</details>

<details>
<summary>答案（中級）：mempool 排序擬碼</summary>
```python
mempool.sort(key=lambda tx: (-tx.gas_price, tx.nonce, tx.received_at))
```
</details>

<details>
<summary>提示（進階）：快速同步與完整同步差異？</summary>
完整同步從創世區塊驗證所有交易，最慢但最安全；快速同步只驗證區塊頭與最近狀態，較快但較依賴對等節點。
</details>

<details>
<summary>答案（進階）：同步模式比較擬碼</summary>
```python
full_sync: verify_all_blocks_from_genesis()
fast_sync: verify_headers() + verify_recent_state()
```
</details>

</details>
