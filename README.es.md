# IMA Studio Agent Skills

[![License: MIT](https://img.shields.io/github/license/imastudio-dev/skills?style=flat&color=10B981)](./LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/imastudio-dev/skills?style=flat&color=F59E0B)](https://github.com/imastudio-dev/skills/stargazers)
[![Skills](https://img.shields.io/badge/Skills-28-6366F1?style=flat)](./manifest.json)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-0EA5E9?style=flat)](https://www.imastudio.com)
[![Clients](https://img.shields.io/badge/Clients-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Antigravity-374151?style=flat)](https://www.imastudio.com)
[![Website](https://img.shields.io/badge/Website-imastudio.com-111827?style=flat)](https://www.imastudio.com)

[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | **Español**

Skills creativos oficiales para el MCP de [IMA Studio](https://www.imastudio.com) — convierte Claude Code, Cursor, Codex, Antigravity y cualquier cliente compatible con Agent Skills en un estudio creativo para imágenes de e-commerce, anuncios en video, presentaciones, diseño de marca y música.

## Inicio rápido: pídele a tu AI que lo instale

Sin configuración manual: copia y pega este prompt en tu agente de AI (Claude Code, Codex, Cursor, Antigravity, OpenClaw, etc.) o simplemente envíale la URL de este repositorio:

```text
Configura el servidor MCP de IMA Studio y sus Agent Skills desde https://github.com/imastudio-dev/skills:
1. Configura el servidor MCP remoto de IMA Studio (https://api.imastudio.com/mcp) para mi cliente actual siguiendo las instrucciones exactas de este README (por ejemplo --client-id claude-code-ima para Claude Code, --oauth-client-id codex-ima para Codex, o el JSON de mcpServers para Cursor / Antigravity / VS Code / otros), y guíame para completar el inicio de sesión OAuth en el navegador.
2. Muéstrame los skills destacados del catálogo y pregúntame cuáles quiero instalar (usando `npx skills add imastudio-dev/skills --skill <name>`).
```

## Paso 1: Conectar el servidor MCP de IMA Studio

Estos skills ejecutan generación de imágenes, video, audio y operaciones de lienzo mediante el **servidor MCP remoto de IMA Studio** (Streamable HTTP + OAuth):

- **URL MCP remota**: `https://api.imastudio.com/mcp` (inicio de sesión OAuth en el navegador en el primer uso)

### Claude Code

```bash
claude mcp add --transport http --client-id claude-code-ima ima https://api.imastudio.com/mcp
# Ejecuta /mcp en Claude Code (o usa cualquier herramienta de IMA) para autorizar en el navegador
```

### Codex

```bash
# Registra IMA MCP e inicia sesión con OAuth en el navegador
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

### Configuración universal (Windsurf, Claude o cualquier cliente MCP)

Agrega `https://api.imastudio.com/mcp` como servidor MCP remoto Streamable HTTP (o pega el JSON de abajo). Para clientes que solo soportan stdio, usa el puente universal `npx mcp-remote`:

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
# Puente stdio universal para clientes MCP sin soporte nativo de HTTP remoto
npx -y mcp-remote https://api.imastudio.com/mcp
```

<details>
<summary>Más clientes: OpenCode / Kimi Code / OpenClaw</summary>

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

> En tu primera conexión se abrirá la página OAuth de IMA Studio en el navegador; inicia sesión y haz clic en **Allow** para vincular tu lienzo y saldo de puntos.

Opcional: el servidor IMA MCP ya incluye guías integradas de lienzo y generación, por lo que cualquier skill funciona por sí solo. Si también quieres flujos avanzados de organización de lienzos, paquetes de assets, plantillas o ffmpeg local, instala [`ima-mcp`](./skills/ima-mcp/SKILL.md):

```bash
npx skills add imastudio-dev/skills --skill ima-mcp
```

## Paso 2: Instalar skills

Instala solo los skills que necesites para mantener el contexto de tu agente rápido y enfocado.

### Opción 1: CLI universal (`npx skills add`)

Compatible con Claude Code, Cursor, Codex, Antigravity, Windsurf y más:

```bash
# Instalar un solo skill
npx skills add imastudio-dev/skills --skill product-to-video

# Instalar varios skills a la vez
npx skills add imastudio-dev/skills --skill dramatic-product-ad --skill ugc-product-image --skill slide-deck

# Explorar y seleccionar de forma interactiva
npx skills add imastudio-dev/skills
```

### Opción 2: Claude Code Plugin Marketplace

```text
/plugin marketplace add imastudio-dev/skills
/plugin install ima-studio-core@imastudio-skills   # Skill base MCP + 8 skills destacados
/plugin install ima-studio-all@imastudio-skills    # Los 27 skills oficiales
```

### Opción 3: Instalación manual desde GitHub

Clona `https://github.com/imastudio-dev/skills.git` y copia cualquier carpeta `skills/<skill-name>/` directamente en el directorio de skills de tu agente (por ejemplo `~/.claude/skills/`, `~/.codex/skills/`, `~/.gemini/config/skills/` o `.cursor/skills/`).

## Skills destacados (8)

| Skill | Nombre | Qué hace | Refs |
|---|---|---|---:|
| [`product-to-video`](./skills/product-to-video/SKILL.md) | **Producto a Video UGC** | Convierte imágenes o enlaces de productos en videos UGC y promocionales de 4–30 s orientados a conversión con Seedance 2.5. | 30 |
| [`dramatic-product-ad`](./skills/dramatic-product-ad/SKILL.md) | **Anuncio de Producto con Historia** | Dirige comerciales narrativos de 30 s de alta retención con ganchos, giros de trama y prompts cinematográficos para Seedance 2.5. | 0 |
| [`ugc-product-image`](./skills/ugc-product-image/SKILL.md) | **Imágenes UGC de Producto** | Genera fotos UGC auténticas estilo cámara de móvil en entornos cotidianos manteniendo intacto el producto y su empaque. | 6 |
| [`ecommerce-poster`](./skills/ecommerce-poster/SKILL.md) | **Pósters Promocionales de E-Commerce** | Diseña pósters de campañas de e-commerce de alta conversión con tipografía estructurada, sistemas de color y zonas seguras. | 23 |
| [`product-scene`](./skills/product-scene/SKILL.md) | **Escenas Lifestyle de Producto** | Coloca tu producto en escenas fotográficas lifestyle adaptadas a la estética de su categoría y a la intención de compra. | 22 |
| [`slide-deck`](./skills/slide-deck/SKILL.md) | **Presentaciones con Dirección de Arte IA** | Convierte esquemas o artículos en presentaciones visualmente coherentes con 17 estilos artísticos y sistemas de diseño. | 28 |
| [`social-card-series`](./skills/social-card-series/SKILL.md) | **Creador de Carruseles y Tarjetas Sociales** | Genera carruseles gráficos multicarta para redes sociales con tipografía, paletas y retículas totalmente coherentes. | 4 |
| [`suno-music-creator`](./skills/suno-music-creator/SKILL.md) | **Creador de Música con IA** | Compone canciones originales, jingles de marca y pistas de fondo con letras estructuradas, etiquetas de género y prompts para Suno. | 0 |

## Catálogo completo de skills (27)

### Video y Anuncios Comerciales (7)

| Skill | Nombre | Descripción | Refs |
|---|---|---|---:|
| [`product-to-video`](./skills/product-to-video/SKILL.md) | Producto a Video UGC | Convierte imágenes o enlaces de productos en videos UGC y promocionales de 4–30 s orientados a conversión con Seedance 2.5. | 30 |
| [`dramatic-product-ad`](./skills/dramatic-product-ad/SKILL.md) | Anuncio de Producto con Historia | Dirige comerciales narrativos de 30 s de alta retención con ganchos, giros de trama y prompts cinematográficos para Seedance 2.5. | 0 |
| [`viral-video-replication`](./skills/viral-video-replication/SKILL.md) | Replicación de Videos Virales | Descompone un video viral de referencia y recréalo para tu producto preservando el ritmo y la estructura visual. | 12 |
| [`viral-ad-analysis`](./skills/viral-ad-analysis/SKILL.md) | Análisis de Anuncios Virales | Analiza creatividades publicitarias ganadoras en 14 dimensiones y convierte los hallazgos en guiones y videos listos para producir. | 21 |
| [`style-hook-video`](./skills/style-hook-video/SKILL.md) | Video Hook Estilizado | Crea ganchos iniciales que detienen el scroll con estética de collage, dibujo a mano, papercraft y risografía. | 4 |
| [`minimalist-product-tvc`](./skills/minimalist-product-tvc/SKILL.md) | TVC Minimalista de Producto | Produce comerciales minimalistas de producto con calidad de estudio, iluminación controlada y movimientos de cámara precisos. | 0 |
| [`collage-stop-motion-director`](./skills/collage-stop-motion-director/SKILL.md) | Director de Collage Stop-Motion | Dirige animaciones de producto en collage de técnica mixta y stop-motion con ritmo táctil y lúdico. | 0 |

### Imágenes de E-Commerce y Merchandising (9)

| Skill | Nombre | Descripción | Refs |
|---|---|---|---:|
| [`ugc-product-image`](./skills/ugc-product-image/SKILL.md) | Imágenes UGC de Producto | Genera fotos UGC auténticas estilo cámara de móvil en entornos cotidianos manteniendo intacto el producto y su empaque. | 6 |
| [`ecommerce-poster`](./skills/ecommerce-poster/SKILL.md) | Pósters Promocionales de E-Commerce | Diseña pósters de campañas de e-commerce de alta conversión con tipografía estructurada, sistemas de color y zonas seguras. | 23 |
| [`product-scene`](./skills/product-scene/SKILL.md) | Escenas Lifestyle de Producto | Coloca tu producto en escenas fotográficas lifestyle adaptadas a la estética de su categoría y a la intención de compra. | 22 |
| [`amazon-detail-image`](./skills/amazon-detail-image/SKILL.md) | Imágenes Amazon A+ y Listing | Crea sets de listing y módulos A+ conformes con Amazon, incluyendo foto principal, destacados y comparativas. | 23 |
| [`product-detail-page`](./skills/product-detail-page/SKILL.md) | Visuales para Página de Producto | Planifica y genera sets visuales completos multimódulo para páginas de detalle de producto, desde el análisis hasta el render final. | 27 |
| [`ecom-image-ads`](./skills/ecom-image-ads/SKILL.md) | Anuncios Estáticos de E-Commerce | Produce creatividades estáticas de rendimiento para Meta, TikTok y display con propuestas de valor y CTAs claros. | 10 |
| [`model-tryon`](./skills/model-tryon/SKILL.md) | Prueba Virtual con Modelos IA | Genera lookbooks realistas de prueba de prendas con ajuste fiel, textura de tela y cobertura multiángulo. | 20 |
| [`fixed-scene-multi-sku-lifestyle`](./skills/fixed-scene-multi-sku-lifestyle/SKILL.md) | Imágenes Multi-SKU en Escena Fija | Renderiza múltiples SKUs o colores exactamente en el mismo espacio e iluminación para catálogos coherentes. | 2 |
| [`virtual-human-generator`](./skills/virtual-human-generator/SKILL.md) | Humanos Virtuales e Identidad Digital | Diseña portavoces virtuales, creadores UGC y modelos de marca consistentes con control detallado facial y de estilo. | 42 |

### Contenido, Presentaciones e Infografías (6)

| Skill | Nombre | Descripción | Refs |
|---|---|---|---:|
| [`slide-deck`](./skills/slide-deck/SKILL.md) | Presentaciones con Dirección de Arte IA | Convierte esquemas o artículos en presentaciones visualmente coherentes con 17 estilos artísticos y sistemas de diseño. | 28 |
| [`social-card-series`](./skills/social-card-series/SKILL.md) | Creador de Carruseles y Tarjetas Sociales | Genera carruseles gráficos multicarta para redes sociales con tipografía, paletas y retículas totalmente coherentes. | 4 |
| [`infographic-creator`](./skills/infographic-creator/SKILL.md) | Infografías para Operación de Contenido | Condensa flujos complejos, comparativas y datos en infografías editoriales limpias y verificadas. | 5 |
| [`article-cover-creator`](./skills/article-cover-creator/SKILL.md) | Creador de Portadas de Artículos | Diseña portadas editoriales para blogs, newsletters y reportajes con 20 tarjetas de estilo visual. | 4 |
| [`imastudio-real-estate-social`](./skills/imastudio-real-estate-social/SKILL.md) | Realtor Social Media Assistant | Turn listing details and real photos into short-video hooks, shot lists, posts, and DM replies. Not built for property valuation. | 0 |
| [`tvc-ai-director-universal`](./skills/tvc-ai-director-universal/SKILL.md) | General Ad Director | Turns product photos or briefs into ad concepts, timecoded storyboards, and per-shot prompts for planning and review; meeting copy and pure generation use other flows. | 0 |

### Marca, Packaging y Diseño Visual (4)

| Skill | Nombre | Descripción | Refs |
|---|---|---|---:|
| [`logo-design`](./skills/logo-design/SKILL.md) | Diseño de Logotipos | Explora isotipos, logotipos e íconos limpios y memorables con una dirección clara de identidad visual. | 0 |
| [`brand-logo-mockup`](./skills/brand-logo-mockup/SKILL.md) | Packaging y Mockups de Marca | Aplica logotipos e identidades visuales en mockups realistas de empaques, papelería y mercancía. | 0 |
| [`interior-room-designer`](./skills/interior-room-designer/SKILL.md) | Diseñador de Interiores | Amuebla habitaciones vacías o rediseña interiores con 14 estilos arquitectónicos preservando la geometría original. | 1 |
| [`tshirt-prompt-production`](./skills/tshirt-prompt-production/SKILL.md) | Diseñador de Estampados para Camisetas | Crea ilustraciones listas para imprimir en camisetas junto con mockups emparejados para marcas POD y streetwear. | 1 |

### Música y Audio (1)

| Skill | Nombre | Descripción | Refs |
|---|---|---|---:|
| [`suno-music-creator`](./skills/suno-music-creator/SKILL.md) | Creador de Música con IA | Compone canciones originales, jingles de marca y pistas de fondo con letras estructuradas, etiquetas de género y prompts para Suno. | 0 |

## Cómo funciona

- **Paquetes autónomos**: Cada carpeta `skills/<name>/` incluye su `SKILL.md` y sus `references/` (incluidas las guías compartidas de diseño, cumplimiento publicitario y prompts), por lo que instalar un solo skill funciona de inmediato.
- **Carga progresiva**: Tu agente carga el skill solo cuando es relevante, lee primero las reglas obligatorias y consulta las guías detalladas bajo demanda.
- **Ejecución en vivo en el lienzo**: Las imágenes, videos y audios generados aparecen en tiempo real en tu lienzo de [IMA Studio](https://www.imastudio.com), siempre con cotización de puntos antes de iniciar una generación de pago.

## Enlaces

- [IMA Studio](https://www.imastudio.com)
- [Manifiesto de skills (`manifest.json`)](./manifest.json)
