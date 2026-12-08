# IMA Studio Agent Skills

[![License: MIT](https://img.shields.io/github/license/imastudio-dev/skills?style=flat&color=10B981)](./LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/imastudio-dev/skills?style=flat&color=F59E0B)](https://github.com/imastudio-dev/skills/stargazers)
[![Skills](https://img.shields.io/badge/Skills-28-6366F1?style=flat)](./manifest.json)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-0EA5E9?style=flat)](https://www.imastudio.com)
[![Clients](https://img.shields.io/badge/Clients-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Antigravity-374151?style=flat)](https://www.imastudio.com)
[![Website](https://img.shields.io/badge/Website-imastudio.com-111827?style=flat)](https://www.imastudio.com)

[English](./README.md) | **简体中文** | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Español](./README.es.md)

[IMA Studio](https://www.imastudio.com) MCP 官方创作技能库 —— 兼容 Claude Code、Cursor、Codex、Antigravity 及所有支持 Agent Skills 标准的客户端，让你的本地 Agent 具备专业电商视觉、剧情与带货短视频、艺术幻灯片、品牌设计与 AI 音乐创作能力。

## 最快上手：直接发给你的 AI 自动安装

不用手动折腾配置 —— 直接把下面这段话复制发给你的 AI（Claude Code、Codex、Cursor、Antigravity、OpenClaw 等），或者把本仓库链接发给它让它照着装：

```text
请帮我安装 IMA Studio MCP 和官方创作技能（仓库：https://github.com/imastudio-dev/skills）：
1. 按本 README 里对应我当前客户端的方式配置远程 IMA Studio MCP（https://api.imastudio.com/mcp，例如 Claude Code 需带 --client-id claude-code-ima，Codex 需带 --oauth-client-id codex-ima，Cursor / Antigravity / VS Code 等写入对应 mcp 配置），并引导我在浏览器完成 OAuth 登录授权。
2. 列出目录里的精选技能，问我想安装哪几个（用 `npx skills add imastudio-dev/skills --skill <技能名>` 安装）。
```

## 第一步：安装并连接 IMA Studio MCP

本仓库技能通过远程 **IMA Studio MCP 服务**（Streamable HTTP + OAuth）执行生图、生视频、生音频与画布编排：

- **远程 MCP 地址**: `https://api.imastudio.com/mcp`（首次调用自动跳转浏览器 OAuth 登录授权）

### Claude Code

```bash
claude mcp add --transport http --client-id claude-code-ima ima https://api.imastudio.com/mcp
# 添加后在 Claude Code 中输入 /mcp（或首次调用 IMA 工具）完成浏览器登录授权
```

### Codex

```bash
# 注册 IMA MCP 并在浏览器完成登录授权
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

### 通用安装方式（Windsurf、Claude 及任意 MCP 客户端）

在客户端 MCP 设置中添加远程 Streamable HTTP 地址 `https://api.imastudio.com/mcp`（或粘贴下方通用 JSON 配置）；如果客户端仅支持 stdio，可用通用 `npx mcp-remote` 桥接命令：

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
# 通用命令行桥接（适用于暂不支持远程 Streamable HTTP 的客户端）
npx -y mcp-remote https://api.imastudio.com/mcp
```

<details>
<summary>更多客户端：OpenCode / Kimi Code / OpenClaw</summary>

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

> 首次连接时会自动打开 IMA Studio 浏览器授权页，登录账号并点击 **允许** 即可连通你的画布与积分余额。

可选：IMA MCP 服务已内置基础画布与生成引导，单独安装任意创作技能即可直接使用；如需复杂画布整理、素材包/模板管理或本地 ffmpeg 联动，可额外安装进阶技能 [`ima-mcp`](./skills/ima-mcp/SKILL.md)：

```bash
npx skills add imastudio-dev/skills --skill ima-mcp
```

## 第二步：安装创作技能

建议按需安装常用技能，保持 Agent 上下文轻量、避免无关技能抢路由。

### 方式一：通用命令（`npx skills add`）

支持 Claude Code、Cursor、Codex、Antigravity、Windsurf 等主流客户端：

```bash
# 安装单个技能
npx skills add imastudio-dev/skills --skill product-to-video

# 一次安装多个技能
npx skills add imastudio-dev/skills --skill dramatic-product-ad --skill ugc-product-image --skill slide-deck

# 交互式勾选安装
npx skills add imastudio-dev/skills
```

### 方式二：Claude Code 插件市场

```text
/plugin marketplace add imastudio-dev/skills
/plugin install ima-studio-core@imastudio-skills   # 基础 MCP 技能 + 8 个精选技能
/plugin install ima-studio-all@imastudio-skills    # 全部 27 个官方技能
```

### 方式三：从 GitHub 手动复制

克隆仓库 `https://github.com/imastudio-dev/skills.git`，将需要的 `skills/<skill-name>/` 目录直接复制到对应客户端的 skills 目录（如 `~/.claude/skills/`、`~/.codex/skills/`、`~/.gemini/config/skills/` 或 `.cursor/skills/`）。

## 精选推荐（8 个）

| Skill | 名称 | 适用场景 | 附带资料 |
|---|---|---|---:|
| [`product-to-video`](./skills/product-to-video/SKILL.md) | **商品一键成片** | 基于商品图或卖点，一键策划并生成 4–30 秒 Seedance 2.5 带货与 UGC 推广短视频。 | 30 篇 |
| [`dramatic-product-ad`](./skills/dramatic-product-ad/SKILL.md) | **剧情产品广告** | 打造强反转、高完播的 30 秒剧情带货广告，覆盖开场 Hook、叙事结构与 Seedance 2.5 分镜提示词。 | 0 篇 |
| [`ugc-product-image`](./skills/ugc-product-image/SKILL.md) | **UGC 场景商品图** | 严格锁定商品外观与包装细节，生成真实手机原相机质感的日常 UGC 种草商品图。 | 6 篇 |
| [`ecommerce-poster`](./skills/ecommerce-poster/SKILL.md) | **电商营销海报** | 结合配色体系、版式层级与平台安全区规范，生成高转化电商大促与活动海报。 | 23 篇 |
| [`product-scene`](./skills/product-scene/SKILL.md) | **商品场景图** | 按商品品类与购买动机定制真实生活方式摄影场景，保持产品主体完整性。 | 22 篇 |
| [`slide-deck`](./skills/slide-deck/SKILL.md) | **AI 艺术风格幻灯片** | 将大纲或文章转化为风格统一的演示幻灯片，内置 17 种艺术预设与多维版式体系。 | 28 篇 |
| [`social-card-series`](./skills/social-card-series/SKILL.md) | **小红书图卡系列** | 生成风格与版式高度一致的多图轮播图卡系列，覆盖 12 种视觉风格与 8 种版式。 | 4 篇 |
| [`suno-music-creator`](./skills/suno-music-creator/SKILL.md) | **AI 音乐创作** | 创作原创歌曲、品牌片头曲与视频配乐，提供结构化歌词、曲风标签与专业音频提示词。 | 0 篇 |

## 全部技能目录（27 个）

### 视频与商业广告 (7)

| Skill | 名称 | 简介 | 附带资料 |
|---|---|---|---:|
| [`product-to-video`](./skills/product-to-video/SKILL.md) | 商品一键成片 | 基于商品图或卖点，一键策划并生成 4–30 秒 Seedance 2.5 带货与 UGC 推广短视频。 | 30 篇 |
| [`dramatic-product-ad`](./skills/dramatic-product-ad/SKILL.md) | 剧情产品广告 | 打造强反转、高完播的 30 秒剧情带货广告，覆盖开场 Hook、叙事结构与 Seedance 2.5 分镜提示词。 | 0 篇 |
| [`viral-video-replication`](./skills/viral-video-replication/SKILL.md) | 爆款视频复刻 | 拆解参考爆款视频的节奏与镜头语言，高保真复刻并适配到自家商品。 | 12 篇 |
| [`viral-ad-analysis`](./skills/viral-ad-analysis/SKILL.md) | 爆款广告分析 | 从 14 个维度深度拆解爆款广告视频，输出可直接落地的改写脚本与生成方案。 | 21 篇 |
| [`style-hook-video`](./skills/style-hook-video/SKILL.md) | 风格 Hook 视频 | 制作拼贴、手绘、纸艺定格、孔版套印等高辨识度视觉风格的前三秒吸睛 Hook 短片。 | 4 篇 |
| [`minimalist-product-tvc`](./skills/minimalist-product-tvc/SKILL.md) | 极简产品广告片 | 生成高级感棚拍极简产品 TVC，强调精准布光、质感特写与克制运镜。 | 0 篇 |
| [`collage-stop-motion-director`](./skills/collage-stop-motion-director/SKILL.md) | 拼贴定格动画 | 策划并生成富有手工质感与节奏感的混合媒介拼贴定格动画短片。 | 0 篇 |

### 电商商品图与视觉营销 (9)

| Skill | 名称 | 简介 | 附带资料 |
|---|---|---|---:|
| [`ugc-product-image`](./skills/ugc-product-image/SKILL.md) | UGC 场景商品图 | 严格锁定商品外观与包装细节，生成真实手机原相机质感的日常 UGC 种草商品图。 | 6 篇 |
| [`ecommerce-poster`](./skills/ecommerce-poster/SKILL.md) | 电商营销海报 | 结合配色体系、版式层级与平台安全区规范，生成高转化电商大促与活动海报。 | 23 篇 |
| [`product-scene`](./skills/product-scene/SKILL.md) | 商品场景图 | 按商品品类与购买动机定制真实生活方式摄影场景，保持产品主体完整性。 | 22 篇 |
| [`amazon-detail-image`](./skills/amazon-detail-image/SKILL.md) | 亚马逊详情图 | 遵循亚马逊平台规范，一站式规划并生成主图、卖点拆解图与 A+ 详情页套图。 | 23 篇 |
| [`product-detail-page`](./skills/product-detail-page/SKILL.md) | 商品详情页 | 从卖点提炼到分屏排版，生成完整的电商商品详情页视觉套图。 | 27 篇 |
| [`ecom-image-ads`](./skills/ecom-image-ads/SKILL.md) | 电商投放广告图 | 面向信息流与社交广告投放，生成卖点清晰、带明确 CTA 引导的高点击静态广告图。 | 10 篇 |
| [`model-tryon`](./skills/model-tryon/SKILL.md) | 模特试衣 | 高保真还原服装版型与面料质感，生成多角度、风格统一的 AI 模特试衣大片。 | 20 篇 |
| [`fixed-scene-multi-sku-lifestyle`](./skills/fixed-scene-multi-sku-lifestyle/SKILL.md) | 固定场景多 SKU 商品图 | 在完全一致的空间与布光环境中批量生成多 SKU / 多花色商品图，保持店铺视觉统一。 | 2 篇 |
| [`virtual-human-generator`](./skills/virtual-human-generator/SKILL.md) | 虚拟人像生成 | 精细控制五官、光影与行业角色设定，打造高一致性的虚拟主播、UGC 达人与品牌模特。 | 42 篇 |

### 内容运营、幻灯片与信息图 (6)

| Skill | 名称 | 简介 | 附带资料 |
|---|---|---|---:|
| [`slide-deck`](./skills/slide-deck/SKILL.md) | AI 艺术风格幻灯片 | 将大纲或文章转化为风格统一的演示幻灯片，内置 17 种艺术预设与多维版式体系。 | 28 篇 |
| [`social-card-series`](./skills/social-card-series/SKILL.md) | 小红书图卡系列 | 生成风格与版式高度一致的多图轮播图卡系列，覆盖 12 种视觉风格与 8 种版式。 | 4 篇 |
| [`infographic-creator`](./skills/infographic-creator/SKILL.md) | 信息图生成 | 将复杂流程、对比与知识要点提炼为结构清晰、严格遵循事实边界的运营信息图。 | 5 篇 |
| [`article-cover-creator`](./skills/article-cover-creator/SKILL.md) | 文章与专题封面 | 面向公众号、博客与专题页，提供 20 种命名风格卡与六维设计体系的封面生成方案。 | 4 篇 |
| [`imastudio-real-estate-social`](./skills/imastudio-real-estate-social/SKILL.md) | 房地产经纪人社媒助手 | 适用于经纪人根据房源资料和实拍素材筛选短视频开场并编写分镜、帖文和私信回复；不适用于房产估价。 | 0 篇 |
| [`tvc-ai-director-universal`](./skills/tvc-ai-director-universal/SKILL.md) | 通用广告导演 | 根据商品图或商品资料提供广告创意、带时间码的分镜和逐镜提示词，适用于广告策划和审片。普通会议文案和仅执行生成的任务适用其他流程。 | 0 篇 |

### 品牌、包装与视觉设计 (4)

| Skill | 名称 | 简介 | 附带资料 |
|---|---|---|---:|
| [`logo-design`](./skills/logo-design/SKILL.md) | Logo 设计 | 围绕品牌定位探索简洁、高辨识度的图形标志、字标与视觉识别方案。 | 0 篇 |
| [`brand-logo-mockup`](./skills/brand-logo-mockup/SKILL.md) | 品牌包装设计 | 将品牌 Logo 与视觉元素自然延展至包装盒、周边与物料样机展示图。 | 0 篇 |
| [`interior-room-designer`](./skills/interior-room-designer/SKILL.md) | 室内空房间风格设计 | 保持原始空间结构不变，基于 14 种室内风格预设完成毛坯/空房软装与风格改造。 | 1 篇 |
| [`tshirt-prompt-production`](./skills/tshirt-prompt-production/SKILL.md) | AI T 恤图案设计 | 生成适合印花与 POD 电商的 T 恤图案设计及成对上身/平铺展示图。 | 1 篇 |

### 音乐与音频创作 (1)

| Skill | 名称 | 简介 | 附带资料 |
|---|---|---|---:|
| [`suno-music-creator`](./skills/suno-music-creator/SKILL.md) | AI 音乐创作 | 创作原创歌曲、品牌片头曲与视频配乐，提供结构化歌词、曲风标签与专业音频提示词。 | 0 篇 |

## 工作原理

- **单技能自包含**：每个 `skills/<name>/` 目录均已打包完整的 `SKILL.md` 与 `references/`（含跨技能引用的设计规范、广告合规与提示词规则），单装任意技能即可开箱使用。
- **渐进加载**：Agent 仅在任务匹配时加载对应技能，先读必读规则，再按需查阅细分风格与模板文档。
- **画布实时协作**：生成的图片、视频与音频实时落入你的 [IMA Studio](https://www.imastudio.com) 画布，付费生成前自动报价确认。

## 相关链接

- [IMA Studio 官网](https://www.imastudio.com)
- [技能清单数据 (`manifest.json`)](./manifest.json)
