# IMA Studio Agent Skills

[![License: MIT](https://img.shields.io/github/license/imastudio-dev/skills?style=flat&color=10B981)](./LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/imastudio-dev/skills?style=flat&color=F59E0B)](https://github.com/imastudio-dev/skills/stargazers)
[![Skills](https://img.shields.io/badge/Skills-28-6366F1?style=flat)](./manifest.json)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-0EA5E9?style=flat)](https://www.imastudio.com)
[![Clients](https://img.shields.io/badge/Clients-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Antigravity-374151?style=flat)](https://www.imastudio.com)
[![Website](https://img.shields.io/badge/Website-imastudio.com-111827?style=flat)](https://www.imastudio.com)

[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | **日本語** | [한국어](./README.ko.md) | [Español](./README.es.md)

[IMA Studio](https://www.imastudio.com) MCP 公式クリエイティブスキル集 —— Claude Code、Cursor、Codex、Antigravity など Agent Skills 対応クライアントで、EC 商品画像、ストーリー広告動画、スライド資料、ブランドデザイン、音楽制作をプロ品質で実行できます。

## クイックスタート：AI に任せて自動セットアップ

手動設定は不要です。以下のプロンプトをそのままお使いの AI（Claude Code、Codex、Cursor、Antigravity、OpenClaw など）に貼り付けるか、このリポジトリ URL を渡してください：

```text
https://github.com/imastudio-dev/skills から IMA Studio MCP と Agent Skills をセットアップしてください：
1. この README のクライアント別手順に従い、現在使っているクライアント向けにリモート IMA Studio MCP（https://api.imastudio.com/mcp）を設定してください（Claude Code は --client-id claude-code-ima、Codex は --oauth-client-id codex-ima、Cursor / Antigravity / VS Code 等は各 mcp 設定ファイル）。その後、ブラウザでの OAuth ログインを案内してください。
2. おすすめスキル一覧を提示して、どれをインストールするか聞いてください（`npx skills add imastudio-dev/skills --skill <name>` で導入）。
```

## ステップ 1：IMA Studio MCP サーバーを接続

これらのスキルはリモートの **IMA Studio MCP サーバー**（Streamable HTTP + OAuth）を通じて画像・動画・音声生成およびキャンバス操作を行います：

- **リモート MCP URL**: `https://api.imastudio.com/mcp`（初回利用時にブラウザで OAuth 認証）

### Claude Code

```bash
claude mcp add --transport http --client-id claude-code-ima ima https://api.imastudio.com/mcp
# 追加後、Claude Code 内で /mcp を実行（または初回ツール呼び出し）してブラウザでログイン
```

### Codex

```bash
# IMA MCP を登録し、ブラウザで OAuth ログインを実行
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

### 汎用セットアップ（Windsurf、Claude、その他の MCP クライアント）

クライアントの MCP 設定に Streamable HTTP URL `https://api.imastudio.com/mcp` を追加（または下記 JSON を貼り付け）してください。stdio 専用クライアントでは汎用の `npx mcp-remote` ブリッジを利用できます：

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
# リモート HTTP 非対応の stdio 専用クライアント向け汎用ブリッジコマンド
npx -y mcp-remote https://api.imastudio.com/mcp
```

<details>
<summary>その他のクライアント：OpenCode / Kimi Code / OpenClaw</summary>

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

> 初回接続時に IMA Studio の OAuth 承認ページが開きます。ログインして **許可** をクリックするとキャンバスとポイント残高が連携されます。

任意：IMA MCP サーバー自体に基本的なキャンバス操作・生成ガイドが組み込まれているため、各スキル単体ですぐ使えます。高度なキャンバス整理、アセットパック・テンプレート運用、ローカル ffmpeg 連携を使いたい場合は [`ima-mcp`](./skills/ima-mcp/SKILL.md) も導入できます：

```bash
npx skills add imastudio-dev/skills --skill ima-mcp
```

## ステップ 2：スキルをインストール

エージェントのコンテキストを軽く保つため、必要なスキルだけを選んで導入するのがおすすめです。

### 方法 1：ユニバーサル CLI（`npx skills add`）

Claude Code、Cursor、Codex、Antigravity、Windsurf などに対応：

```bash
# 単一スキルをインストール
npx skills add imastudio-dev/skills --skill product-to-video

# 複数スキルをまとめてインストール
npx skills add imastudio-dev/skills --skill dramatic-product-ad --skill ugc-product-image --skill slide-deck

# 対話形式で一覧から選択
npx skills add imastudio-dev/skills
```

### 方法 2：Claude Code プラグインマーケットプレイス

```text
/plugin marketplace add imastudio-dev/skills
/plugin install ima-studio-core@imastudio-skills   # ベース MCP スキル + 厳選 8 スキル
/plugin install ima-studio-all@imastudio-skills    # 公式 27 スキルすべて
```

### 方法 3：GitHub から手動コピー

`https://github.com/imastudio-dev/skills.git` をクローンし、必要な `skills/<skill-name>/` フォルダを各クライアントの skills ディレクトリ（`~/.claude/skills/`、`~/.codex/skills/`、`~/.gemini/config/skills/`、`.cursor/skills/` など）へコピーしてください。

## おすすめスキル（8）

| Skill | 名称 | できること | 参照資料 |
|---|---|---|---:|
| [`product-to-video`](./skills/product-to-video/SKILL.md) | **商品画像から UGC 動画生成** | 商品画像や訴求ポイントから、Seedance 2.5 で 4〜30 秒のコンバージョン重視 UGC・EC 販促動画を企画・生成します。 | 30 件 |
| [`dramatic-product-ad`](./skills/dramatic-product-ad/SKILL.md) | **ストーリー型商品コマーシャル** | 冒頭フックやどんでん返しを備えた高視聴維持率の 30 秒ストーリー広告を、Seedance 2.5 向けシネマティック設計で制作します。 | 0 件 |
| [`ugc-product-image`](./skills/ugc-product-image/SKILL.md) | **UGC リアル生活シーン商品画像** | 商品の外観・パッケージ表記を厳密に保持しながら、スマホ撮影風のリアルな日常 UGC 商品写真を生成します。 | 6 件 |
| [`ecommerce-poster`](./skills/ecommerce-poster/SKILL.md) | **EC 販促キャンペーンポスター** | 配色設計・タイポグラフィ階層・各プラットフォームのセーフゾーンを踏まえた高転換 EC キャンペーンポスターを作成します。 | 23 件 |
| [`product-scene`](./skills/product-scene/SKILL.md) | **商品ライフスタイルシーン撮影** | 商品カテゴリと購買動機に合わせた自然なライフスタイル撮影シーンへ商品を配置し、形状の忠実度を保ちます。 | 22 件 |
| [`slide-deck`](./skills/slide-deck/SKILL.md) | **AI アートディレクション・スライド制作** | アウトラインや記事から、17 種の厳選アートスタイルとレイアウト体系で統一感あるプレゼン資料を生成します。 | 28 件 |
| [`social-card-series`](./skills/social-card-series/SKILL.md) | **SNS カルーセル図解カードシリーズ** | 12 種のスタイルと 8 種のレイアウトで、配色や書体が統一された SNS 向け複数枚カルーセル図解カードを生成します。 | 4 件 |
| [`suno-music-creator`](./skills/suno-music-creator/SKILL.md) | **AI 音楽・BGM 制作** | 構造化された歌詞・ジャンルタグ・Suno 向けプロンプトで、オリジナル楽曲・ブランドジングル・動画 BGM を制作します。 | 0 件 |

## 全スキル一覧（27）

### 動画・コマーシャル広告 (7)

| Skill | 名称 | 概要 | 参照資料 |
|---|---|---|---:|
| [`product-to-video`](./skills/product-to-video/SKILL.md) | 商品画像から UGC 動画生成 | 商品画像や訴求ポイントから、Seedance 2.5 で 4〜30 秒のコンバージョン重視 UGC・EC 販促動画を企画・生成します。 | 30 件 |
| [`dramatic-product-ad`](./skills/dramatic-product-ad/SKILL.md) | ストーリー型商品コマーシャル | 冒頭フックやどんでん返しを備えた高視聴維持率の 30 秒ストーリー広告を、Seedance 2.5 向けシネマティック設計で制作します。 | 0 件 |
| [`viral-video-replication`](./skills/viral-video-replication/SKILL.md) | バズ動画の忠実リメイク | 参考となるバズ動画のテンポやカメラワークを分解し、構成を保ったまま自社商品向けに忠実にリメイクします。 | 12 件 |
| [`viral-ad-analysis`](./skills/viral-ad-analysis/SKILL.md) | ヒット広告の 14 軸分解・分析 | 勝ちパターン広告を 14 の観点から徹底分析し、すぐに制作へ活かせるリメイク台本と動画生成案に変換します。 | 21 件 |
| [`style-hook-video`](./skills/style-hook-video/SKILL.md) | スタイル特化フック動画 | コラージュ、手描き、ペーパークラフト、リソグラフなど目を引く独自スタイルで冒頭フック短尺動画を制作します。 | 4 件 |
| [`minimalist-product-tvc`](./skills/minimalist-product-tvc/SKILL.md) | ミニマル商品 TVC | 洗練されたライティングと繊細なカメラワークで、ラグジュアリーなスタジオ品質のミニマル商品 CM を制作します。 | 0 件 |
| [`collage-stop-motion-director`](./skills/collage-stop-motion-director/SKILL.md) | コラージュ・ストップモーション監督 | クラフト感あふれるミクストメディア・コラージュと軽快なリズムのストップモーション商品アニメを演出します。 | 0 件 |

### EC 商品画像・ビジュアル制作 (9)

| Skill | 名称 | 概要 | 参照資料 |
|---|---|---|---:|
| [`ugc-product-image`](./skills/ugc-product-image/SKILL.md) | UGC リアル生活シーン商品画像 | 商品の外観・パッケージ表記を厳密に保持しながら、スマホ撮影風のリアルな日常 UGC 商品写真を生成します。 | 6 件 |
| [`ecommerce-poster`](./skills/ecommerce-poster/SKILL.md) | EC 販促キャンペーンポスター | 配色設計・タイポグラフィ階層・各プラットフォームのセーフゾーンを踏まえた高転換 EC キャンペーンポスターを作成します。 | 23 件 |
| [`product-scene`](./skills/product-scene/SKILL.md) | 商品ライフスタイルシーン撮影 | 商品カテゴリと購買動機に合わせた自然なライフスタイル撮影シーンへ商品を配置し、形状の忠実度を保ちます。 | 22 件 |
| [`amazon-detail-image`](./skills/amazon-detail-image/SKILL.md) | Amazon 商品画像・A+ コンテンツ | Amazon 規約に準拠したメイン画像・訴求コールアウト・比較モジュールなどの A+ 商品画像セットを一貫制作します。 | 23 件 |
| [`product-detail-page`](./skills/product-detail-page/SKILL.md) | EC 商品詳細ページ（LP）ビジュアル | 商品分析・訴求設計から複数モジュールのレイアウト・書き出しまで、EC 詳細ページ一式を計画・生成します。 | 27 件 |
| [`ecom-image-ads`](./skills/ecom-image-ads/SKILL.md) | EC 運用型静止画バナー広告 | Meta・TikTok・ディスプレイ広告向けに、明確な価値訴求と CTA を備えた成果重視の静止画クリエイティブを制作します。 | 10 件 |
| [`model-tryon`](./skills/model-tryon/SKILL.md) | AI モデル着せ替え・試着ルック | シルエットや生地の質感を忠実に再現し、マルチアングルで統一感のあるアパレル試着ルックブックを生成します。 | 20 件 |
| [`fixed-scene-multi-sku-lifestyle`](./skills/fixed-scene-multi-sku-lifestyle/SKILL.md) | 同一シーン多 SKU 一括商品画像 | まったく同じ空間・ライティング条件で複数 SKU やカラバリを展開し、統一感のあるストアカタログを作成します。 | 2 件 |
| [`virtual-human-generator`](./skills/virtual-human-generator/SKILL.md) | バーチャルヒューマン・デジタル人物生成 | 顔立ち・光影・業界ロールを細かく制御し、一貫性の高いバーチャルアンバサダーや UGC クリエイターを設計します。 | 42 件 |

### コンテンツ・スライド・インフォグラフィック (6)

| Skill | 名称 | 概要 | 参照資料 |
|---|---|---|---:|
| [`slide-deck`](./skills/slide-deck/SKILL.md) | AI アートディレクション・スライド制作 | アウトラインや記事から、17 種の厳選アートスタイルとレイアウト体系で統一感あるプレゼン資料を生成します。 | 28 件 |
| [`social-card-series`](./skills/social-card-series/SKILL.md) | SNS カルーセル図解カードシリーズ | 12 種のスタイルと 8 種のレイアウトで、配色や書体が統一された SNS 向け複数枚カルーセル図解カードを生成します。 | 4 件 |
| [`infographic-creator`](./skills/infographic-creator/SKILL.md) | コンテンツ運用インフォグラフィック | 複雑な手順・比較・データ要点を、事実整合性を守った見やすいエディトリアル・インフォグラフィックに整理します。 | 5 件 |
| [`article-cover-creator`](./skills/article-cover-creator/SKILL.md) | 記事・特集カバー画像制作 | ブログ・ニュースレター・特集記事向けに、20 種のスタイルカードと 6 軸設計で洗練されたカバー画像を制作します。 | 4 件 |
| [`imastudio-real-estate-social`](./skills/imastudio-real-estate-social/SKILL.md) | Realtor Social Media Assistant | Turn listing details and real photos into short-video hooks, shot lists, posts, and DM replies. Not built for property valuation. | 0 件 |
| [`tvc-ai-director-universal`](./skills/tvc-ai-director-universal/SKILL.md) | General Ad Director | Turns product photos or briefs into ad concepts, timecoded storyboards, and per-shot prompts for planning and review; meeting copy and pure generation use other flows. | 0 件 |

### ブランド・パッケージ・ビジュアルデザイン (4)

| Skill | 名称 | 概要 | 参照資料 |
|---|---|---|---:|
| [`logo-design`](./skills/logo-design/SKILL.md) | ロゴデザイン | ブランド方針に沿って、シンプルで記憶に残るシンボルマーク・ワードマーク・アイコン案を提案・生成します。 | 0 件 |
| [`brand-logo-mockup`](./skills/brand-logo-mockup/SKILL.md) | ブランドパッケージ・モックアップ | ブランドロゴや VI をパッケージ箱・ステーショナリー・グッズのリアルなモックアップへ自然に展開します。 | 0 件 |
| [`interior-room-designer`](./skills/interior-room-designer/SKILL.md) | インテリア・空室ホームステージング | 元の間取りや構造を維持したまま、14 種の建築・インテリアプリセットで空室ステージングや模様替えを行います。 | 1 件 |
| [`tshirt-prompt-production`](./skills/tshirt-prompt-production/SKILL.md) | AI T シャツグラフィック制作 | POD・ストリートブランド向けに、印刷対応の T シャツグラフィックと着用・平置きモックアップをペア生成します。 | 1 件 |

### 音楽・オーディオ制作 (1)

| Skill | 名称 | 概要 | 参照資料 |
|---|---|---|---:|
| [`suno-music-creator`](./skills/suno-music-creator/SKILL.md) | AI 音楽・BGM 制作 | 構造化された歌詞・ジャンルタグ・Suno 向けプロンプトで、オリジナル楽曲・ブランドジングル・動画 BGM を制作します。 | 0 件 |

## 仕組み

- **単体で完結するパッケージ**：`skills/<name>/` 内に `SKILL.md` と `references/`（共通デザイン規約・広告コンプライアンス・プロンプト指針を含む）を同梱しているため、1 つだけ導入してもそのまま動作します。
- **段階的ロード（Progressive Disclosure）**：必要なタスクの時だけスキルを読み込み、必須ルールを先に確認したうえで詳細リファレンスをオンデマンドで参照します。
- **ライブキャンバス連携**：生成した画像・動画・音声は [IMA Studio](https://www.imastudio.com) キャンバスにリアルタイム反映され、有料生成前にはポイント見積もりを必ず確認します。

## リンク

- [IMA Studio 公式サイト](https://www.imastudio.com)
- [スキル一覧マニフェスト (`manifest.json`)](./manifest.json)
