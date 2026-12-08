# IMA Studio Agent Skills

[![License: MIT](https://img.shields.io/github/license/imastudio-dev/skills?style=flat&color=10B981)](./LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/imastudio-dev/skills?style=flat&color=F59E0B)](https://github.com/imastudio-dev/skills/stargazers)
[![Skills](https://img.shields.io/badge/Skills-28-6366F1?style=flat)](./manifest.json)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-0EA5E9?style=flat)](https://www.imastudio.com)
[![Clients](https://img.shields.io/badge/Clients-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Antigravity-374151?style=flat)](https://www.imastudio.com)
[![Website](https://img.shields.io/badge/Website-imastudio.com-111827?style=flat)](https://www.imastudio.com)

[English](./README.md) | [简体中文](./README.zh-CN.md) | **繁體中文** | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Español](./README.es.md)

[IMA Studio](https://www.imastudio.com) MCP 官方創作技能庫 —— 相容 Claude Code、Cursor、Codex、Antigravity 及所有支援 Agent Skills 標準的用戶端，讓你的本機 Agent 具備專業電商視覺、劇情與帶貨短片、藝術簡報、品牌設計與 AI 音樂創作能力。

## 最快上手：直接發給你的 AI 自動安裝

不需手動設定 —— 直接將下面這段話複製傳給你的 AI（Claude Code、Codex、Cursor、Antigravity、OpenClaw 等），或直接把本儲存庫連結傳給它：

```text
請幫我安裝 IMA Studio MCP 與官方創作技能（儲存庫：https://github.com/imastudio-dev/skills）：
1. 依照本 README 中對應我目前用戶端的方式設定遠端 IMA Studio MCP（https://api.imastudio.com/mcp，例如 Claude Code 需帶 --client-id claude-code-ima，Codex 需帶 --oauth-client-id codex-ima，Cursor / Antigravity / VS Code 等寫入對應 mcp 設定），並引導我在瀏覽器完成 OAuth 登入授權。
2. 列出目錄中的精選技能，詢問我想安裝哪幾個（用 `npx skills add imastudio-dev/skills --skill <技能名>` 安裝）。
```

## 第一步：安裝並連接 IMA Studio MCP

本儲存庫技能透過遠端 **IMA Studio MCP 服務**（Streamable HTTP + OAuth）執行生圖、生影片、生音訊與畫布編排：

- **遠端 MCP 位址**: `https://api.imastudio.com/mcp`（首次呼叫自動開啟瀏覽器 OAuth 登入授權）

### Claude Code

```bash
claude mcp add --transport http --client-id claude-code-ima ima https://api.imastudio.com/mcp
# 加入後在 Claude Code 中輸入 /mcp（或首次呼叫 IMA 工具）完成瀏覽器登入授權
```

### Codex

```bash
# 註冊 IMA MCP 並在瀏覽器完成登入授權
codex mcp add ima --url https://api.imastudio.com/mcp --oauth-client-id codex-ima
codex mcp login ima
```

### Cursor（`~/.cursor/mcp.json`）

```json
{
  "mcpServers": {
    "ima": {
      "url": "https://api.imastudio.com/mcp"
    }
  }
}
```

### Antigravity（`~/.gemini/config/mcp_config.json`）

```json
{
  "mcpServers": {
    "ima": {
      "url": "https://api.imastudio.com/mcp"
    }
  }
}
```

### VS Code（`.vscode/mcp.json`）

```json
{
  "servers": {
    "ima": {
      "type": "http",
      "url": "https://api.imastudio.com/mcp"
    }
  }
}
```

### 通用安裝方式（Windsurf、Claude 及任意 MCP 用戶端）

在用戶端 MCP 設定中加入遠端 Streamable HTTP 位址 `https://api.imastudio.com/mcp`（或貼上下方通用 JSON 設定）；若用戶端僅支援 stdio，可使用通用 `npx mcp-remote` 橋接指令：

```json
{
  "mcpServers": {
    "ima": {
      "type": "http",
      "url": "https://api.imastudio.com/mcp"
    }
  }
}
```

```bash
# 通用指令列橋接（適用於尚未原生支援遠端 Streamable HTTP 的用戶端）
npx -y mcp-remote https://api.imastudio.com/mcp
```

<details>
<summary>更多用戶端：OpenCode / Kimi Code / OpenClaw</summary>

```bash
# OpenCode (~/.config/opencode/opencode.json -> mcp.ima)
opencode mcp auth ima

# Kimi Code
kimi mcp add --transport http --auth oauth ima https://api.imastudio.com/mcp
kimi mcp auth ima

# OpenClaw
openclaw mcp set ima '{"url":"https://api.imastudio.com/mcp","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login ima
```

</details>

> 首次連線時會開啟 IMA Studio 瀏覽器授權頁，登入帳號並點擊 **允許** 即可連通你的畫布與點數餘額。

選用：IMA MCP 服務已內建基礎畫布與生成引導，單獨安裝任意創作技能即可直接使用；如需進階畫布整理、素材包/範本管理或本機 ffmpeg 協作，可額外安裝 [`ima-mcp`](./skills/ima-mcp/SKILL.md)：

```bash
npx skills add imastudio-dev/skills --skill ima-mcp
```

## 第二步：安裝創作技能

建議依需求安裝常用技能，保持 Agent 上下文精簡、避免無關技能搶路由。

### 方式一：通用指令（`npx skills add`）

支援 Claude Code、Cursor、Codex、Antigravity、Windsurf 等主流用戶端：

```bash
# 安裝單一技能
npx skills add imastudio-dev/skills --skill product-to-video

# 一次安裝多個技能
npx skills add imastudio-dev/skills --skill dramatic-product-ad --skill ugc-product-image --skill slide-deck

# 互動式勾選安裝
npx skills add imastudio-dev/skills
```

### 方式二：Claude Code 外掛市集

```text
/plugin marketplace add imastudio-dev/skills
/plugin install ima-studio-core@imastudio-skills   # 基礎 MCP 技能 + 8 個精選技能
/plugin install ima-studio-all@imastudio-skills    # 全部 27 個官方技能
```

### 方式三：從 GitHub 手動複製

複製儲存庫 `https://github.com/imastudio-dev/skills.git`，將需要的 `skills/<skill-name>/` 目錄直接複製到對應用戶端的 skills 目錄（如 `~/.claude/skills/`、`~/.codex/skills/`、`~/.gemini/config/skills/` 或 `.cursor/skills/`）。

## 精選推薦（8 個）

| Skill | 名稱 | 適用場景 | 隨附資料 |
|---|---|---|---:|
| [`product-to-video`](./skills/product-to-video/SKILL.md) | **商品一鍵成片** | 依據商品圖或賣點，一鍵企劃並生成 4–30 秒 Seedance 2.5 帶貨與 UGC 推廣短片。 | 30 篇 |
| [`dramatic-product-ad`](./skills/dramatic-product-ad/SKILL.md) | **劇情產品廣告** | 打造強反轉、高完播率的 30 秒劇情帶貨廣告，涵蓋開場 Hook、敘事結構與 Seedance 2.5 分鏡提示詞。 | 0 篇 |
| [`ugc-product-image`](./skills/ugc-product-image/SKILL.md) | **UGC 場景商品圖** | 嚴格鎖定商品外觀與包裝細節，生成真實手機原相機質感的日常 UGC 種草商品圖。 | 6 篇 |
| [`ecommerce-poster`](./skills/ecommerce-poster/SKILL.md) | **電商行銷海報** | 結合配色體系、版式層級與平台安全區規範，生成高轉化電商大促與活動海報。 | 23 篇 |
| [`product-scene`](./skills/product-scene/SKILL.md) | **商品場景圖** | 依商品品類與購買動機客製真實生活方式攝影場景，保持產品主體完整性。 | 22 篇 |
| [`slide-deck`](./skills/slide-deck/SKILL.md) | **AI 藝術風格簡報** | 將大綱或文章轉化為風格統一的簡報投影片，內建 17 種藝術預設與多維版式體系。 | 28 篇 |
| [`social-card-series`](./skills/social-card-series/SKILL.md) | **社群圖卡系列製作** | 生成風格與版式高度一致的多圖輪播圖卡系列，涵蓋 12 種視覺風格與 8 種版式。 | 4 篇 |
| [`suno-music-creator`](./skills/suno-music-creator/SKILL.md) | **AI 音樂創作** | 創作原創歌曲、品牌片頭曲與影片配樂，提供結構化歌詞、曲風標籤與專業音訊提示詞。 | 0 篇 |

## 全部技能目錄（27 個）

### 影片與商業廣告 (7)

| Skill | 名稱 | 簡介 | 隨附資料 |
|---|---|---|---:|
| [`product-to-video`](./skills/product-to-video/SKILL.md) | 商品一鍵成片 | 依據商品圖或賣點，一鍵企劃並生成 4–30 秒 Seedance 2.5 帶貨與 UGC 推廣短片。 | 30 篇 |
| [`dramatic-product-ad`](./skills/dramatic-product-ad/SKILL.md) | 劇情產品廣告 | 打造強反轉、高完播率的 30 秒劇情帶貨廣告，涵蓋開場 Hook、敘事結構與 Seedance 2.5 分鏡提示詞。 | 0 篇 |
| [`viral-video-replication`](./skills/viral-video-replication/SKILL.md) | 爆款影片復刻 | 拆解參考爆款影片的節奏與鏡頭語言，高保真復刻並適配至自家商品。 | 12 篇 |
| [`viral-ad-analysis`](./skills/viral-ad-analysis/SKILL.md) | 爆款廣告分析 | 從 14 個維度深度拆解爆款廣告影片，輸出可直接落地的改寫腳本與生成方案。 | 21 篇 |
| [`style-hook-video`](./skills/style-hook-video/SKILL.md) | 風格 Hook 影片 | 製作拼貼、手繪、紙藝定格、孔版套印等高辨識度視覺風格的前三秒吸睛 Hook 短片。 | 4 篇 |
| [`minimalist-product-tvc`](./skills/minimalist-product-tvc/SKILL.md) | 極簡產品廣告片 | 生成高級感棚拍極簡產品 TVC，強調精準佈光、質感特寫與克制運鏡。 | 0 篇 |
| [`collage-stop-motion-director`](./skills/collage-stop-motion-director/SKILL.md) | 拼貼定格動畫 | 企劃並生成富有手工質感與節奏感的混合媒介拼貼定格動畫短片。 | 0 篇 |

### 電商商品圖與視覺行銷 (9)

| Skill | 名稱 | 簡介 | 隨附資料 |
|---|---|---|---:|
| [`ugc-product-image`](./skills/ugc-product-image/SKILL.md) | UGC 場景商品圖 | 嚴格鎖定商品外觀與包裝細節，生成真實手機原相機質感的日常 UGC 種草商品圖。 | 6 篇 |
| [`ecommerce-poster`](./skills/ecommerce-poster/SKILL.md) | 電商行銷海報 | 結合配色體系、版式層級與平台安全區規範，生成高轉化電商大促與活動海報。 | 23 篇 |
| [`product-scene`](./skills/product-scene/SKILL.md) | 商品場景圖 | 依商品品類與購買動機客製真實生活方式攝影場景，保持產品主體完整性。 | 22 篇 |
| [`amazon-detail-image`](./skills/amazon-detail-image/SKILL.md) | Amazon A+ 詳情圖 | 遵循 Amazon 平台規範，一站式規劃並生成主圖、賣點拆解圖與 A+ 詳情頁套圖。 | 23 篇 |
| [`product-detail-page`](./skills/product-detail-page/SKILL.md) | 商品詳情頁 | 從賣點提煉到分屏排版，生成完整的電商商品詳情頁視覺套圖。 | 27 篇 |
| [`ecom-image-ads`](./skills/ecom-image-ads/SKILL.md) | 電商投放廣告圖 | 面向資訊流與社群廣告投放，生成賣點清晰、帶明確 CTA 引導的高點擊靜態廣告圖。 | 10 篇 |
| [`model-tryon`](./skills/model-tryon/SKILL.md) | AI 模特兒試穿 | 高保真還原服裝版型與布料質感，生成多角度、風格統一的 AI 模特兒試穿大片。 | 20 篇 |
| [`fixed-scene-multi-sku-lifestyle`](./skills/fixed-scene-multi-sku-lifestyle/SKILL.md) | 固定場景多 SKU 商品圖 | 在完全一致的空間與佈光環境中批次生成多 SKU / 多花色商品圖，維持店鋪視覺統一。 | 2 篇 |
| [`virtual-human-generator`](./skills/virtual-human-generator/SKILL.md) | 虛擬人像生成 | 精細控制五官、光影與產業角色設定，打造高一致性的虛擬主播、UGC 達人與品牌模特兒。 | 42 篇 |

### 內容營運、簡報與資訊圖表 (6)

| Skill | 名稱 | 簡介 | 隨附資料 |
|---|---|---|---:|
| [`slide-deck`](./skills/slide-deck/SKILL.md) | AI 藝術風格簡報 | 將大綱或文章轉化為風格統一的簡報投影片，內建 17 種藝術預設與多維版式體系。 | 28 篇 |
| [`social-card-series`](./skills/social-card-series/SKILL.md) | 社群圖卡系列製作 | 生成風格與版式高度一致的多圖輪播圖卡系列，涵蓋 12 種視覺風格與 8 種版式。 | 4 篇 |
| [`infographic-creator`](./skills/infographic-creator/SKILL.md) | 資訊圖表生成 | 將複雜流程、對比與知識要點提煉為結構清晰、嚴格遵循事實邊界的營運資訊圖表。 | 5 篇 |
| [`article-cover-creator`](./skills/article-cover-creator/SKILL.md) | 文章與專題封面 | 面向部落格、電子報與專題頁，提供 20 種命名風格卡與六維設計體系的封面生成方案。 | 4 篇 |
| [`imastudio-real-estate-social`](./skills/imastudio-real-estate-social/SKILL.md) | 房地产经纪人社媒助手 | 适用于经纪人根据房源资料和实拍素材筛选短视频开场并编写分镜、帖文和私信回复；不适用于房产估价。 | 0 篇 |
| [`tvc-ai-director-universal`](./skills/tvc-ai-director-universal/SKILL.md) | 通用广告导演 | 根据商品图或商品资料提供广告创意、带时间码的分镜和逐镜提示词，适用于广告策划和审片。普通会议文案和仅执行生成的任务适用其他流程。 | 0 篇 |

### 品牌、包裝與視覺設計 (4)

| Skill | 名稱 | 簡介 | 隨附資料 |
|---|---|---|---:|
| [`logo-design`](./skills/logo-design/SKILL.md) | Logo 設計 | 圍繞品牌定位探索簡潔、高辨識度的圖形標誌、字標與視覺識別方案。 | 0 篇 |
| [`brand-logo-mockup`](./skills/brand-logo-mockup/SKILL.md) | 品牌包裝設計 | 將品牌 Logo 與視覺元素自然延展至包裝盒、周邊與物料樣機展示圖。 | 0 篇 |
| [`interior-room-designer`](./skills/interior-room-designer/SKILL.md) | 室內空房間風格設計 | 保持原始空間結構不變，依據 14 種室內風格預設完成空房軟裝與風格改造。 | 1 篇 |
| [`tshirt-prompt-production`](./skills/tshirt-prompt-production/SKILL.md) | AI T 恤圖案設計 | 生成適合印花與 POD 電商的 T 恤圖案設計及成對上身/平鋪展示圖。 | 1 篇 |

### 音樂與音訊創作 (1)

| Skill | 名稱 | 簡介 | 隨附資料 |
|---|---|---|---:|
| [`suno-music-creator`](./skills/suno-music-creator/SKILL.md) | AI 音樂創作 | 創作原創歌曲、品牌片頭曲與影片配樂，提供結構化歌詞、曲風標籤與專業音訊提示詞。 | 0 篇 |

## 運作原理

- **單技能自包含**：每個 `skills/<name>/` 目錄皆已打包完整的 `SKILL.md` 與 `references/`（含跨技能引用的設計規範、廣告合規與提示詞規則），單裝任意技能即可開箱使用。
- **漸進載入**：Agent 僅於任務匹配時載入對應技能，先讀必讀規則，再按需查閱細分風格與範本文件。
- **畫布即時協作**：生成的圖片、影片與音訊即時落入你的 [IMA Studio](https://www.imastudio.com) 畫布，付費生成前自動報價確認。

## 相關連結

- [IMA Studio 官網](https://www.imastudio.com)
- [技能清單資料 (`manifest.json`)](./manifest.json)
