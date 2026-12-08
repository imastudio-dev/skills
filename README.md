# IMA Studio Agent Skills

[![License: MIT](https://img.shields.io/github/license/imastudio-dev/skills?style=flat&color=10B981)](./LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/imastudio-dev/skills?style=flat&color=F59E0B)](https://github.com/imastudio-dev/skills/stargazers)
[![Skills](https://img.shields.io/badge/Skills-28-6366F1?style=flat)](./manifest.json)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-0EA5E9?style=flat)](https://www.imastudio.com)
[![Clients](https://img.shields.io/badge/Clients-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Antigravity-374151?style=flat)](https://www.imastudio.com)
[![Website](https://img.shields.io/badge/Website-imastudio.com-111827?style=flat)](https://www.imastudio.com)

**English** | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Español](./README.es.md)

Official creative skills for [IMA Studio](https://www.imastudio.com) MCP — turning Claude Code, Cursor, Codex, Antigravity, and any Agent Skills-compatible client into a production creative studio for e-commerce visuals, commercial video ads, slide decks, brand design, and music.

## Quick Start: Let Your AI Install It

No manual setup needed — copy and paste the prompt below to your AI agent (Claude Code, Codex, Cursor, Antigravity, OpenClaw, etc.), or simply send it this repo URL:

```text
Please set up IMA Studio MCP and Agent Skills from https://github.com/imastudio-dev/skills:
1. Configure the remote IMA Studio MCP server (https://api.imastudio.com/mcp) for my current client using the exact client instructions in this README (e.g. --client-id claude-code-ima for Claude Code, --oauth-client-id codex-ima for Codex, or mcpServers JSON for Cursor / Antigravity / VS Code / others), then guide me to complete OAuth login in the browser.
2. Show me the featured skills from the catalog and ask which ones I want to install (using `npx skills add imastudio-dev/skills --skill <name>`).
```

## Step 1: Connect IMA Studio MCP Server

These skills execute image, video, audio, and canvas operations through the remote **IMA Studio MCP Server** (Streamable HTTP + OAuth):

- **Remote MCP URL**: `https://api.imastudio.com/mcp` (OAuth login in browser on first use)

### Claude Code

```bash
claude mcp add --transport http --client-id claude-code-ima ima https://api.imastudio.com/mcp
# Run /mcp inside Claude Code (or trigger any IMA tool) to sign in via browser
```

### Codex

```bash
# Register IMA MCP and sign in via browser
codex mcp add ima --url https://api.imastudio.com/mcp --oauth-client-id codex-ima
codex mcp login ima
```

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "ima": {
      "url": "https://api.imastudio.com/mcp"
    }
  }
}
```

### Antigravity (`~/.gemini/config/mcp_config.json`)

```json
{
  "mcpServers": {
    "ima": {
      "url": "https://api.imastudio.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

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

### Universal Setup (Windsurf, Claude, or Any MCP Client)

Add `https://api.imastudio.com/mcp` as a remote Streamable HTTP MCP server (or paste the universal JSON config below). For stdio-only MCP clients, use the universal `npx mcp-remote` bridge:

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
# Universal stdio bridge for any MCP client without native remote HTTP support
npx -y mcp-remote https://api.imastudio.com/mcp
```

<details>
<summary>More clients: OpenCode / Kimi Code / OpenClaw</summary>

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

> First time connecting? Your browser will open the IMA Studio OAuth page — sign in and click **Allow** to connect your canvas and points balance.

Optional: the IMA MCP server already includes built-in canvas & generation guidance, so any creative skill works standalone. If you also want advanced canvas layout, asset pack, template, or local ffmpeg workflows, install [`ima-mcp`](./skills/ima-mcp/SKILL.md):

```bash
npx skills add imastudio-dev/skills --skill ima-mcp
```

## Step 2: Install Skills

Install only the skills you need to keep your agent context fast and focused.

### Option 1: Universal CLI (`npx skills add`)

Works with Claude Code, Cursor, Codex, Antigravity, Windsurf, and more:

```bash
# Install a single skill
npx skills add imastudio-dev/skills --skill product-to-video

# Install multiple skills at once
npx skills add imastudio-dev/skills --skill dramatic-product-ad --skill ugc-product-image --skill slide-deck

# Browse and select interactively
npx skills add imastudio-dev/skills
```

### Option 2: Claude Code Plugin Marketplace

```text
/plugin marketplace add imastudio-dev/skills
/plugin install ima-studio-core@imastudio-skills   # Base MCP skill + 8 featured skills
/plugin install ima-studio-all@imastudio-skills    # All 27 official skills
```

### Option 3: Manual Install from GitHub

Clone `https://github.com/imastudio-dev/skills.git` and copy any `skills/<skill-name>/` folder directly into your agent skills directory (e.g. `~/.claude/skills/`, `~/.codex/skills/`, `~/.gemini/config/skills/`, or `.cursor/skills/`).

## Featured Skills (8)

| Skill | Name | What It Does | Refs |
|---|---|---|---:|
| [`product-to-video`](./skills/product-to-video/SKILL.md) | **Product to UGC Video** | Turn product images or links into conversion-focused 4–30s UGC and e-commerce promotional videos with Seedance 2.5. | 30 |
| [`dramatic-product-ad`](./skills/dramatic-product-ad/SKILL.md) | **Dramatic Story Product Ad** | Direct high-retention 30s story-driven product commercials with hooks, plot twists, and cinematic Seedance 2.5 prompts. | 0 |
| [`ugc-product-image`](./skills/ugc-product-image/SKILL.md) | **UGC Product Scene Images** | Generate authentic phone-camera UGC product photos in real-life settings while locking product truth and packaging. | 6 |
| [`ecommerce-poster`](./skills/ecommerce-poster/SKILL.md) | **E-Commerce Promotional Posters** | Design high-converting e-commerce campaign posters with structured typography, color systems, and platform safe zones. | 23 |
| [`product-scene`](./skills/product-scene/SKILL.md) | **Product Lifestyle Scenes** | Place your product into tailored lifestyle photography scenes matched to category aesthetics and buyer intent. | 22 |
| [`slide-deck`](./skills/slide-deck/SKILL.md) | **AI Art-Directed Slide Deck** | Turn outlines or articles into visually cohesive slide decks across 17 curated art styles and layout systems. | 28 |
| [`social-card-series`](./skills/social-card-series/SKILL.md) | **Social Card Series Creator** | Generate cohesive multi-card carousel graphics for social media with consistent typography, palettes, and layout grids. | 4 |
| [`suno-music-creator`](./skills/suno-music-creator/SKILL.md) | **AI Music Creator** | Compose original songs, brand jingles, and background tracks with structured lyrics, genre tags, and Suno prompts. | 0 |

## Full Skill Catalog (27)

### Video & Commercial Ads (7)

| Skill | Name | Description | Refs |
|---|---|---|---:|
| [`product-to-video`](./skills/product-to-video/SKILL.md) | Product to UGC Video | Turn product images or links into conversion-focused 4–30s UGC and e-commerce promotional videos with Seedance 2.5. | 30 |
| [`dramatic-product-ad`](./skills/dramatic-product-ad/SKILL.md) | Dramatic Story Product Ad | Direct high-retention 30s story-driven product commercials with hooks, plot twists, and cinematic Seedance 2.5 prompts. | 0 |
| [`viral-video-replication`](./skills/viral-video-replication/SKILL.md) | Viral Video Replication | Deconstruct a reference viral video and recreate it for your own product while preserving pacing and visual structure. | 12 |
| [`viral-ad-analysis`](./skills/viral-ad-analysis/SKILL.md) | Viral Ad Analysis | Analyze winning ad creatives across 14 dimensions and translate insights into actionable remake scripts and videos. | 21 |
| [`style-hook-video`](./skills/style-hook-video/SKILL.md) | Style Hook Video | Create scroll-stopping stylized opening hooks in collage, hand-drawn, papercraft, and risograph aesthetics. | 4 |
| [`minimalist-product-tvc`](./skills/minimalist-product-tvc/SKILL.md) | Minimalist Product TVC | Produce clean, luxury studio-grade minimalist product commercials with controlled lighting and camera motion. | 0 |
| [`collage-stop-motion-director`](./skills/collage-stop-motion-director/SKILL.md) | Collage Stop-Motion Director | Direct playful mixed-media collage and stop-motion product animations with tactile rhythm. | 0 |

### E-Commerce Visuals & Merchandising (9)

| Skill | Name | Description | Refs |
|---|---|---|---:|
| [`ugc-product-image`](./skills/ugc-product-image/SKILL.md) | UGC Product Scene Images | Generate authentic phone-camera UGC product photos in real-life settings while locking product truth and packaging. | 6 |
| [`ecommerce-poster`](./skills/ecommerce-poster/SKILL.md) | E-Commerce Promotional Posters | Design high-converting e-commerce campaign posters with structured typography, color systems, and platform safe zones. | 23 |
| [`product-scene`](./skills/product-scene/SKILL.md) | Product Lifestyle Scenes | Place your product into tailored lifestyle photography scenes matched to category aesthetics and buyer intent. | 22 |
| [`amazon-detail-image`](./skills/amazon-detail-image/SKILL.md) | Amazon A+ Product Detail | Build compliant Amazon listing sets and A+ detail modules covering hero shots, callouts, and comparison visuals. | 23 |
| [`product-detail-page`](./skills/product-detail-page/SKILL.md) | Product Detail Page Visuals | Plan and generate complete multi-module e-commerce detail page visual sets from product analysis to final renders. | 27 |
| [`ecom-image-ads`](./skills/ecom-image-ads/SKILL.md) | E-Commerce Static Image Ads | Produce performance-driven static ad creatives for Meta, TikTok, and display feeds with clear value props and CTAs. | 10 |
| [`model-tryon`](./skills/model-tryon/SKILL.md) | AI Model Try-On | Generate realistic apparel try-on lookbooks with consistent garment fit, fabric texture, and multi-angle shot coverage. | 20 |
| [`fixed-scene-multi-sku-lifestyle`](./skills/fixed-scene-multi-sku-lifestyle/SKILL.md) | Fixed-Scene Multi-SKU Images | Render multiple SKUs or colorways inside the exact same room or studio setup for cohesive storefront catalogs. | 2 |
| [`virtual-human-generator`](./skills/virtual-human-generator/SKILL.md) | Virtual Human & Digital Identity | Design consistent virtual spokespeople, UGC creators, and brand models with fine-grained facial and styling control. | 42 |

### Content, Slides & Infographics (6)

| Skill | Name | Description | Refs |
|---|---|---|---:|
| [`slide-deck`](./skills/slide-deck/SKILL.md) | AI Art-Directed Slide Deck | Turn outlines or articles into visually cohesive slide decks across 17 curated art styles and layout systems. | 28 |
| [`social-card-series`](./skills/social-card-series/SKILL.md) | Social Card Series Creator | Generate cohesive multi-card carousel graphics for social media with consistent typography, palettes, and layout grids. | 4 |
| [`infographic-creator`](./skills/infographic-creator/SKILL.md) | Content Operations Infographic | Distill complex workflows, comparisons, and data into clean, fact-checked editorial infographics. | 5 |
| [`article-cover-creator`](./skills/article-cover-creator/SKILL.md) | Article & Feature Cover Creator | Design editorial covers for blogs, newsletters, and feature articles across 20 named visual style cards. | 4 |
| [`imastudio-real-estate-social`](./skills/imastudio-real-estate-social/SKILL.md) | Realtor Social Media Assistant | Turn listing details and real photos into short-video hooks, shot lists, posts, and DM replies. Not built for property valuation. | 0 |
| [`tvc-ai-director-universal`](./skills/tvc-ai-director-universal/SKILL.md) | General Ad Director | Turns product photos or briefs into ad concepts, timecoded storyboards, and per-shot prompts for planning and review; meeting copy and pure generation use other flows. | 0 |

### Brand, Packaging & Visual Design (4)

| Skill | Name | Description | Refs |
|---|---|---|---:|
| [`logo-design`](./skills/logo-design/SKILL.md) | Logo Design | Explore clean, memorable brand marks, wordmarks, and icon concepts with clear visual identity direction. | 0 |
| [`brand-logo-mockup`](./skills/brand-logo-mockup/SKILL.md) | Brand Packaging & Mockups | Apply brand logos and visual identities onto realistic packaging, stationery, and merchandise mockups. | 0 |
| [`interior-room-designer`](./skills/interior-room-designer/SKILL.md) | Interior Room Designer | Stage empty rooms or restyle interiors across 14 architectural and decor presets while preserving room geometry. | 1 |
| [`tshirt-prompt-production`](./skills/tshirt-prompt-production/SKILL.md) | AI T-Shirt Design Maker | Create print-ready graphic tee artwork and paired apparel mockup visuals for POD and streetwear brands. | 1 |

### Music & Audio (1)

| Skill | Name | Description | Refs |
|---|---|---|---:|
| [`suno-music-creator`](./skills/suno-music-creator/SKILL.md) | AI Music Creator | Compose original songs, brand jingles, and background tracks with structured lyrics, genre tags, and Suno prompts. | 0 |

## How It Works

- **Self-Contained Packages**: Every skill under `skills/<name>/` bundles its own `SKILL.md` and `references/` (including shared design, ad-compliance, and prompt-writing guides), so installing a single skill works out of the box.
- **Progressive Disclosure**: Your agent only loads a skill when relevant, reads required rules first, and opens detailed style/reference files on demand.
- **Live Canvas Execution**: Generated images, videos, and audio appear live on your [IMA Studio](https://www.imastudio.com) canvas with transparent point quotes before any paid generation starts.

## Links

- [IMA Studio](https://www.imastudio.com)
- [Skill Manifest (`manifest.json`)](./manifest.json)
