---
layout: page
title: 基礎13：NFT與ERC721
---

# 基礎13：NFT與ERC721

## 為什麼要學 NFT 與 ERC721

NFT（非同質化代幣）代表獨一無二的數位資產，如藝術品、收藏品、遊戲道具與域名。ERC721 是以太坊 NFT 的標準介面，讓每個代幣擁有獨立的 `tokenId` 與擁有者，與 ERC20 的同質化代幣不同。

理解 ERC721 是開發 NFT 市場、遊戲與身份應用的基礎。

## 核心概念講解

ERC721（EIP-721）規定的關鍵概念：

- `tokenId`：`uint256`，每個 NFT 的唯一識別碼。
- `ownerOf(uint256 tokenId) view returns (address)`：查詢特定 NFT 的擁有者。
- `balanceOf(address owner) view returns (uint256)`：查詢地址持有的 NFT 數量。
- `tokenURI(uint256 tokenId) view returns (string memory)`：回傳該 NFT 的中繼資料連結（通常為 IPFS 上的 JSON，包含名稱、描述、圖片）。

核心函式：

- `safeTransferFrom(address from, address to, uint256 tokenId, bytes data)`：安全轉移，會檢查接收者是否支援 ERC721 接收（合約地址需實作 `onERC721Received`）。
- `transferFrom(address from, address to, uint256 tokenId)`：一般轉移。
- `approve(address to, uint256 tokenId)`：批准地址轉移特定 NFT。
- `setApprovalForAll(address operator, bool approved)`：批准或撤銷地址管理所有 NFT。

事件：

- `Transfer(address indexed from, address indexed to, uint256 indexed tokenId)`：所有權變更。
- `Approval(address indexed owner, address indexed approved, uint256 indexed tokenId)`：單幣授權。
- `ApprovalForAll(address indexed owner, address indexed operator, bool approved)`：全權授權。

ERC721 與 ERC20 差異：

| 項目 | ERC20 | ERC721 |
|------|-------|--------|
| 同質性 | 同質化，可互換 | 非同質化，獨一無二 |
| 識別 | 無 tokenId | 每幣有 tokenId |
| 可分割 | 可分割 | 不可分割（通常） |
| 中繼資料 | 代幣層級 name/symbol | 每幣有 tokenURI |

## 實作步驟

以 OpenZeppelin 建立 ERC721 NFT 合約：

### 步驟1：繼承 ERC721

繼承 `ERC721("MyNFT", "MNFT")`，並在建構子中設定。

### 步驟2：實作鑄造函式

編寫 `mint(address to, uint256 tokenId)` 僅限擁有者呼叫，使用 `_safeMint(to, tokenId)` 建立 NFT。

### 步驟3：設定中繼資料

實作 `tokenURI` 回傳 IPFS 或儲存服務上的 JSON 連結，JSON 內容包含 `name`、`description`、`image`。

### 步驟4：部署與鑄造

部署合約，以部署者身分鑄造幾個 NFT 給不同地址，查詢 `ownerOf` 與 `tokenURI`。

### 步驟5：轉移與授權

測試 `transferFrom` 轉移 NFT，以及 `approve` / `setApprovalForAll` 授權機制。

## 作業清單

- [ ] 部署 ERC721 合約，名稱「我的收藏」、代號「MC」。
- [ ] 鑄造 3 個 NFT，tokenId 分別為 1、2、3，分別給三個測試地址。
- [ ] 查詢每個 `tokenId` 的 `ownerOf` 並確認正確。
- [ ] 實作 `tokenURI` 回傳一個 JSON 連結，並用瀏覽器開啟確認內容。
- [ ] 以 NFT 擁有者身分呼叫 `transferFrom` 轉移一個 NFT，確認所有權變更。
- [ ] 釐清：NFT 能否分割成小片段轉移？

## 分級提示與摺疊答案

<details>
<summary>提示（初級）：ERC721 與 ERC20 最主要差異？</summary>
ERC721 每個代幣有唯一 tokenId，不可互換；ERC20 代幣同質化、可互相替換。
</details>

<details>
<summary>提示（中級）：safeTransferFrom 為何較安全？</summary>
它會確認接收者合約實作 `onERC721Received`，避免 NFT 意外送到無法處理的合約而被永久鎖定。
</details>

<details>
<summary>摺疊答案（進階）：ERC721 合約參考（OpenZeppelin 風格）</summary>

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;
import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract MyNFT is ERC721, Ownable {
    uint256 private _nextTokenId;

    constructor() ERC721("MyNFT", "MNFT") Ownable(msg.sender) {}

    function mint(address to, string memory uri) public onlyOwner {
        uint256 tokenId = _nextTokenId++;
        _safeMint(to, tokenId);
        _setTokenURI(tokenId, uri);
    }

    function tokenURI(uint256 tokenId) public view override(ERC721) returns (string memory) {
        return super.tokenURI(tokenId);
    }
}
```

NFT 本身不可分割，欲實作分散所有權需額外設計（如 NFT 分碼協議），非 ERC721 原生功能。
</details>