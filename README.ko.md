# IMA Studio Agent Skills

[![License: MIT](https://img.shields.io/github/license/imastudio-dev/skills?style=flat&color=10B981)](./LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/imastudio-dev/skills?style=flat&color=F59E0B)](https://github.com/imastudio-dev/skills/stargazers)
[![Skills](https://img.shields.io/badge/Skills-28-6366F1?style=flat)](./manifest.json)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-0EA5E9?style=flat)](https://www.imastudio.com)
[![Clients](https://img.shields.io/badge/Clients-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Antigravity-374151?style=flat)](https://www.imastudio.com)
[![Website](https://img.shields.io/badge/Website-imastudio.com-111827?style=flat)](https://www.imastudio.com)

[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | **한국어** | [Español](./README.es.md)

[IMA Studio](https://www.imastudio.com) MCP 공식 크리에이티브 스킬 모음 — Claude Code, Cursor, Codex, Antigravity 등 Agent Skills 호환 클라이언트에서 이커머스 상품 이미지, 스토리 광고 영상, 슬라이드 덱, 브랜드 디자인, 음악 제작을 프로 수준으로 실행할 수 있습니다.

## 빠른 시작: AI에게 맡겨 자동 설치하기

직접 설정할 필요 없이 아래 프롬프트를 사용 중인 AI(Claude Code, Codex, Cursor, Antigravity, OpenClaw 등)에 복사해 보내거나, 이 저장소 URL을 그대로 전달하세요:

```text
https://github.com/imastudio-dev/skills 에서 IMA Studio MCP와 Agent Skills를 설치해 주세요:
1. 이 README의 클라이언트별 안내에 따라 현재 사용 중인 클라이언트에 원격 IMA Studio MCP(https://api.imastudio.com/mcp)를 설정해 주세요(Claude Code는 --client-id claude-code-ima, Codex는 --oauth-client-id codex-ima, Cursor / Antigravity / VS Code 등은 각 mcp 설정 파일). 그다음 브라우저 OAuth 로그인을 안내해 주세요.
2. 추천 스킬 목록을 보여주고 어떤 스킬을 설치할지 물어봐 주세요(`npx skills add imastudio-dev/skills --skill <name>`로 설치).
```

## 1단계: IMA Studio MCP 서버 연결

이 스킬들은 원격 **IMA Studio MCP 서버**(Streamable HTTP + OAuth)를 통해 이미지·비디오·오디오 생성 및 캔버스 작업을 수행합니다:

- **원격 MCP URL**: `https://api.imastudio.com/mcp` (최초 사용 시 브라우저 OAuth 로그인)

### Claude Code

```bash
claude mcp add --transport http --client-id claude-code-ima ima https://api.imastudio.com/mcp
# 추가 후 Claude Code에서 /mcp를 실행(또는 첫 도구 호출)해 브라우저 로그인을 완료하세요
```

### Codex

```bash
# IMA MCP를 등록하고 브라우저에서 OAuth 로그인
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

### 범용 설정 (Windsurf, Claude 및 기타 모든 MCP 클라이언트)

클라이언트 MCP 설정에 원격 Streamable HTTP URL `https://api.imastudio.com/mcp`를 추가(또는 아래 JSON 붙여넣기)하세요. stdio 전용 클라이언트에서는 범용 `npx mcp-remote` 브리지를 사용할 수 있습니다:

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
# 원격 HTTP를 지원하지 않는 stdio 전용 클라이언트용 범용 브리지 명령
npx -y mcp-remote https://api.imastudio.com/mcp
```

<details>
<summary>추가 클라이언트: OpenCode / Kimi Code / OpenClaw</summary>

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

> 처음 연결하면 브라우저에 IMA Studio OAuth 페이지가 열립니다. 로그인 후 **허용**을 누르면 캔버스와 포인트가 연동됩니다.

선택 사항: IMA MCP 서버 자체에 기본 캔버스·생성 가이드가 내장되어 있어 원하는 크리에이티브 스킬만 단독 설치해도 바로 동작합니다. 고급 캔버스 정리, 에셋 팩·템플릿 관리, 로컬 ffmpeg 연동이 필요하다면 [`ima-mcp`](./skills/ima-mcp/SKILL.md)도 설치할 수 있습니다:

```bash
npx skills add imastudio-dev/skills --skill ima-mcp
```

## 2단계: 스킬 설치

에이전트 컨텍스트를 가볍고 정확하게 유지하려면 필요한 스킬만 선택해 설치하세요.

### 방법 1: 범용 CLI (`npx skills add`)

Claude Code, Cursor, Codex, Antigravity, Windsurf 등을 지원합니다:

```bash
# 단일 스킬 설치
npx skills add imastudio-dev/skills --skill product-to-video

# 여러 스킬 한 번에 설치
npx skills add imastudio-dev/skills --skill dramatic-product-ad --skill ugc-product-image --skill slide-deck

# 대화형으로 선택 설치
npx skills add imastudio-dev/skills
```

### 방법 2: Claude Code 플러그인 마켓플레이스

```text
/plugin marketplace add imastudio-dev/skills
/plugin install ima-studio-core@imastudio-skills   # 기본 MCP 스킬 + 추천 8개 스킬
/plugin install ima-studio-all@imastudio-skills    # 전체 27개 공식 스킬
```

### 방법 3: GitHub에서 수동 복사

`https://github.com/imastudio-dev/skills.git` 저장소를 클론한 뒤 원하는 `skills/<skill-name>/` 폴더를 각 클라이언트의 skills 폴더(`~/.claude/skills/`, `~/.codex/skills/`, `~/.gemini/config/skills/`, `.cursor/skills/` 등)에 복사하세요.

## 추천 스킬 (8)

| Skill | 이름 | 주요 기능 | 참고 자료 |
|---|---|---|---:|
| [`product-to-video`](./skills/product-to-video/SKILL.md) | **상품 이미지 UGC 영상 제작** | 상품 이미지와 셀링 포인트를 바탕으로 Seedance 2.5 기반 4~30초 전환 중심 UGC·이커머스 홍보 영상을 제작합니다. | 30개 |
| [`dramatic-product-ad`](./skills/dramatic-product-ad/SKILL.md) | **스토리텔링 제품 광고** | 강력한 오프닝 훅과 반전을 갖춘 30초 스토리형 제품 광고를 Seedance 2.5 시네마틱 프롬프트로 연출합니다. | 0개 |
| [`ugc-product-image`](./skills/ugc-product-image/SKILL.md) | **UGC 라이프스타일 상품 이미지** | 상품 외형과 패키지를 정확히 유지하면서 실제 스마트폰으로 촬영한 듯한 자연스러운 UGC 상품 사진을 생성합니다. | 6개 |
| [`ecommerce-poster`](./skills/ecommerce-poster/SKILL.md) | **이커머스 프로모션 포스터** | 배색 시스템, 타이포그래피 위계, 플랫폼 안전 영역을 반영한 고전환 이커머스 프로모션 포스터를 디자인합니다. | 23개 |
| [`product-scene`](./skills/product-scene/SKILL.md) | **상품 라이프스타일 씬 이미지** | 상품 카테고리와 구매 동기에 맞춘 라이프스타일 촬영 장면에 제품을 자연스럽게 배치합니다. | 22개 |
| [`slide-deck`](./skills/slide-deck/SKILL.md) | **AI 아트 디렉션 슬라이드 덱** | 개요나 아티클을 17가지 엄선된 아트 스타일과 레이아웃 시스템으로 통일감 있는 슬라이드 덱으로 변환합니다. | 28개 |
| [`social-card-series`](./skills/social-card-series/SKILL.md) | **소셜 카드뉴스 시리즈 제작** | 12가지 비주얼 스타일과 8가지 레이아웃으로 타이포그래피와 배색이 통일된 멀티 카드뉴스 시리즈를 생성합니다. | 4개 |
| [`suno-music-creator`](./skills/suno-music-creator/SKILL.md) | **AI 음악 및 사운드트랙 제작** | 구조화된 가사, 장르 태그, Suno 프롬프트를 활용해 오리지널 곡, 브랜드 징글, 영상 BGM을 작곡합니다. | 0개 |

## 전체 스킬 카탈로그 (27)

### 비디오 및 커머셜 광고 (7)

| Skill | 이름 | 설명 | 참고 자료 |
|---|---|---|---:|
| [`product-to-video`](./skills/product-to-video/SKILL.md) | 상품 이미지 UGC 영상 제작 | 상품 이미지와 셀링 포인트를 바탕으로 Seedance 2.5 기반 4~30초 전환 중심 UGC·이커머스 홍보 영상을 제작합니다. | 30개 |
| [`dramatic-product-ad`](./skills/dramatic-product-ad/SKILL.md) | 스토리텔링 제품 광고 | 강력한 오프닝 훅과 반전을 갖춘 30초 스토리형 제품 광고를 Seedance 2.5 시네마틱 프롬프트로 연출합니다. | 0개 |
| [`viral-video-replication`](./skills/viral-video-replication/SKILL.md) | 바이럴 영상 리메이크 | 레퍼런스 바이럴 영상의 리듬과 컷 구성을 분해해 원래 구조를 유지하면서 내 상품에 맞게 리메이크합니다. | 12개 |
| [`viral-ad-analysis`](./skills/viral-ad-analysis/SKILL.md) | 바이럴 광고 14차원 분석 | 성공한 광고 크리에이티브를 14가지 차원으로 심층 분석하고 바로 실행 가능한 리메이크 스크립트와 영상으로 전환합니다. | 21개 |
| [`style-hook-video`](./skills/style-hook-video/SKILL.md) | 스타일 훅 비디오 | 콜라주, 핸드드로잉, 페이퍼크래프트, 리소그래프 스타일로 스크롤을 멈추는 초반 3초 훅 영상을 제작합니다. | 4개 |
| [`minimalist-product-tvc`](./skills/minimalist-product-tvc/SKILL.md) | 미니멀 제품 TVC | 정교한 조명과 절제된 카메라 무빙으로 럭셔리 스튜디오급 미니멀 제품 광고 영상을 제작합니다. | 0개 |
| [`collage-stop-motion-director`](./skills/collage-stop-motion-director/SKILL.md) | 콜라주 스톱모션 디렉터 | 수공예 질감과 경쾌한 리듬이 살아있는 믹스드미디어 콜라주 스톱모션 상품 애니메이션을 연출합니다. | 0개 |

### 이커머스 상품 이미지 및 비주얼 (9)

| Skill | 이름 | 설명 | 참고 자료 |
|---|---|---|---:|
| [`ugc-product-image`](./skills/ugc-product-image/SKILL.md) | UGC 라이프스타일 상품 이미지 | 상품 외형과 패키지를 정확히 유지하면서 실제 스마트폰으로 촬영한 듯한 자연스러운 UGC 상품 사진을 생성합니다. | 6개 |
| [`ecommerce-poster`](./skills/ecommerce-poster/SKILL.md) | 이커머스 프로모션 포스터 | 배색 시스템, 타이포그래피 위계, 플랫폼 안전 영역을 반영한 고전환 이커머스 프로모션 포스터를 디자인합니다. | 23개 |
| [`product-scene`](./skills/product-scene/SKILL.md) | 상품 라이프스타일 씬 이미지 | 상품 카테고리와 구매 동기에 맞춘 라이프스타일 촬영 장면에 제품을 자연스럽게 배치합니다. | 22개 |
| [`amazon-detail-image`](./skills/amazon-detail-image/SKILL.md) | 아마존 A+ 상세페이지 이미지 | 아마존 가이드라인에 맞춘 메인 컷, 특장점 콜아웃, 비교 모듈 등 리스팅 및 A+ 상세 이미지 세트를 제작합니다. | 23개 |
| [`product-detail-page`](./skills/product-detail-page/SKILL.md) | 상품 상세페이지 비주얼 세트 | 상품 분석부터 모듈별 구성과 최종 렌더링까지 완성도 높은 이커머스 상세페이지 비주얼 세트를 생성합니다. | 27개 |
| [`ecom-image-ads`](./skills/ecom-image-ads/SKILL.md) | 이커머스 퍼포먼스 배너 광고 | Meta·TikTok·디스플레이 피드용으로 명확한 가치 제안과 CTA를 담은 고효율 정적 광고 소재를 제작합니다. | 10개 |
| [`model-tryon`](./skills/model-tryon/SKILL.md) | AI 모델 가상 피팅 | 의류 핏과 원단 질감을 사실적으로 유지하면서 다양한 각도의 일관된 AI 모델 피팅 룩북을 생성합니다. | 20개 |
| [`fixed-scene-multi-sku-lifestyle`](./skills/fixed-scene-multi-sku-lifestyle/SKILL.md) | 고정 씬 멀티 SKU 상품 이미지 | 동일한 공간과 조명 세팅 안에서 여러 SKU·컬러 옵션을 일관되게 렌더링해 통일감 있는 카탈로그를 구축합니다. | 2개 |
| [`virtual-human-generator`](./skills/virtual-human-generator/SKILL.md) | 버추얼 휴먼 및 디지털 인물 생성 | 이목구비, 조명, 업종별 페르소나를 정교하게 제어해 일관된 가상 모델·UGC 크리에이터를 제작합니다. | 42개 |

### 콘텐츠·슬라이드·인포그래픽 (6)

| Skill | 이름 | 설명 | 참고 자료 |
|---|---|---|---:|
| [`slide-deck`](./skills/slide-deck/SKILL.md) | AI 아트 디렉션 슬라이드 덱 | 개요나 아티클을 17가지 엄선된 아트 스타일과 레이아웃 시스템으로 통일감 있는 슬라이드 덱으로 변환합니다. | 28개 |
| [`social-card-series`](./skills/social-card-series/SKILL.md) | 소셜 카드뉴스 시리즈 제작 | 12가지 비주얼 스타일과 8가지 레이아웃으로 타이포그래피와 배색이 통일된 멀티 카드뉴스 시리즈를 생성합니다. | 4개 |
| [`infographic-creator`](./skills/infographic-creator/SKILL.md) | 콘텐츠 운영 인포그래픽 | 복잡한 워크플로우, 비교표, 핵심 데이터를 사실 검증된 깔끔한 에디토리얼 인포그래픽으로 시각화합니다. | 5개 |
| [`article-cover-creator`](./skills/article-cover-creator/SKILL.md) | 아티클 및 피처 커버 제작 | 블로그, 뉴스레터, 특집 기사를 위해 20가지 네임드 스타일 카드로 세련된 에디토리얼 커버를 디자인합니다. | 4개 |
| [`imastudio-real-estate-social`](./skills/imastudio-real-estate-social/SKILL.md) | Realtor Social Media Assistant | Turn listing details and real photos into short-video hooks, shot lists, posts, and DM replies. Not built for property valuation. | 0개 |
| [`tvc-ai-director-universal`](./skills/tvc-ai-director-universal/SKILL.md) | General Ad Director | Turns product photos or briefs into ad concepts, timecoded storyboards, and per-shot prompts for planning and review; meeting copy and pure generation use other flows. | 0개 |

### 브랜드·패키징·비주얼 디자인 (4)

| Skill | 이름 | 설명 | 참고 자료 |
|---|---|---|---:|
| [`logo-design`](./skills/logo-design/SKILL.md) | 로고 디자인 | 브랜드 아이덴티티 방향에 맞춰 간결하고 기억에 남는 심볼, 워드마크, 아이콘 콘셉트를 설계합니다. | 0개 |
| [`brand-logo-mockup`](./skills/brand-logo-mockup/SKILL.md) | 브랜드 패키징 및 목업 디자인 | 브랜드 로고와 비주얼 아이덴티티를 패키지 박스, 스테이셔너리, 굿즈 목업에 자연스럽게 적용합니다. | 0개 |
| [`interior-room-designer`](./skills/interior-room-designer/SKILL.md) | 인테리어 룸 스타일링 디자이너 | 원래 공간 구조를 그대로 유지하면서 14가지 인테리어 프리셋으로 공실 스타일링과 리모델링 시안을 생성합니다. | 1개 |
| [`tshirt-prompt-production`](./skills/tshirt-prompt-production/SKILL.md) | AI 티셔츠 그래픽 디자인 | POD 및 스트리트 브랜드를 위한 프린트용 티셔츠 아트워크와 착용·플랫레이 목업을 세트로 제작합니다. | 1개 |

### 음악 및 오디오 제작 (1)

| Skill | 이름 | 설명 | 참고 자료 |
|---|---|---|---:|
| [`suno-music-creator`](./skills/suno-music-creator/SKILL.md) | AI 음악 및 사운드트랙 제작 | 구조화된 가사, 장르 태그, Suno 프롬프트를 활용해 오리지널 곡, 브랜드 징글, 영상 BGM을 작곡합니다. | 0개 |

## 작동 방식

- **독립 패키지 구성**: 모든 `skills/<name>/` 폴더에 `SKILL.md`와 `references/`(공통 디자인·광고 컴플라이언스·프롬프트 가이드 포함)가 함께 묶여 있어 단일 스킬만 설치해도 바로 작동합니다.
- **점진적 로딩(Progressive Disclosure)**: 관련 작업일 때만 스킬을 불러오고, 필수 규칙을 먼저 읽은 뒤 세부 스타일·템플릿 문서를 필요할 때만 조회합니다.
- **실시간 캔버스 연동**: 생성된 이미지·영상·오디오는 [IMA Studio](https://www.imastudio.com) 캔버스에 실시간 반영되며, 유료 생성 전 포인트 견적을 투명하게 확인합니다.

## 링크

- [IMA Studio 공식 사이트](https://www.imastudio.com)
- [스킬 매니페스트 (`manifest.json`)](./manifest.json)
