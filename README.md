# Skills de contenido viral en tendencia

Selección de skills para Claude Code que ayudan a investigar, escribir y producir contenido viral. Datos de GitHub del **28 de diciembre de 2026**.

> Este repositorio es un catálogo: enlaza a los proyectos originales y no incluye su código. La información sale de la documentación de cada uno; las skills no se han probado aquí.

## En tendencia

Ordenadas por estrellas al día desde su creación. Es una media de toda la vida del repo, no el crecimiento de esta semana, y mide popularidad, no calidad.

| Skill | ⭐ | ⭐/día | Creada | Para qué sirve | Qué necesita |
|---|---:|---:|---|---|---|
| [explainer-video](https://github.com/doorlessai/explainer-video) | 7.395 | 332 | 2026-12-06 | Videos explicativos animados con 132 plantillas inspiradas en canales virales | Node; sin API de video de pago |
| [last30days](https://github.com/mvanhorn/last30days-skill) | 88.408 | 261 | 2026-01-23 | Qué se ha dicho de un tema en los últimos 30 días en Reddit, X, YouTube, TikTok y más | Reddit sin configurar; otras redes, con un asistente |
| [claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) | 7.958 | 138 | 2026-11-01 | Shorts animados con historia: personajes 2D en un mundo 3D | Remotion, Node, Python 3, ffmpeg |
| [instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) | 14.702 | 138 | 2026-09-13 | 13 skills: hooks de Reels, búsqueda de virales, captions, carruseles, plan semanal | Sin API key; navegador para buscar virales |
| [youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) | 12.236 | 119 | 2026-09-16 | 11 skills para YouTube: guiones, títulos y miniaturas | Ver su README |
| [GPT-code-video-skills](https://github.com/zhenbai123/GPT-code-video-skills) | 1.818 | 111 | 2026-12-12 | Analizar un video de referencia y recrear su estilo con código | Python 3, ffmpeg |
| [stickman-video-director](https://github.com/doorlessai/stickman-video-director) | 15.178 | 103 | 2026-08-03 | Convertir un guion en video de monigotes, sin salir en cámara | Ver su README |
| [viral-hook-launch](https://github.com/atharvamhaske/viral-hook-launch) | 392 | 75 | 2026-12-23 | De un enlace web a un video de lanzamiento de 7 segundos con tu logo y colores | Node 22.18+; Remotion, de pago para empresas grandes |
| [claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) | 4.294 | 74 | 2026-11-01 | 16 skills de animación vertical: PS2, Sims, Roblox, Vox, low-poly y otras | macOS o Linux, ffmpeg, Node 18+, Python 3.9+ |
| [social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills) | 10.309 | 50 | 2026-06-06 | Posts muy por encima de lo normal, comentarios y competencia | API key de ScrapeCreators |
| [viral-topic-distill](https://github.com/lonely-dance-lab/viral-topic-distill) | 811 | 45 | 2026-12-10 | Sacar 10 ideas de tema a partir de videos virales de YouTube, TikTok y Reddit | API key de Monid; documentación en chino |
| [youtube-research-skills](https://github.com/TubeLabHQ/youtube-research-skills) | 1.858 | 34 | 2026-11-04 | Nichos, videos que destacan, títulos e ideas para YouTube | TubeLab; algunas skills rinden mejor con plan de pago |
| [shorts-studio-skills](https://github.com/fahniazz/shorts-studio-skills) | 1.231 | 30 | 2026-11-18 | Shorts 3D, historias de Minecraft y subtítulos sincronizados | Node 20+, Remotion, Python 3, ffmpeg |
| [openshorts](https://github.com/mutonby/openshorts) | 10.934 | 29 | 2025-12-19 | Convertir videos largos en clips 9:16 | Docker y API key de Gemini |

Todas declaran licencia MIT en GitHub.

### También útiles

- [shorts-animados-claude](https://github.com/luispablovillasenor-afk/shorts-animados-claude) (115 ⭐): shorts animados 3D, **documentada en español** y pensada para principiantes.
- [claude-shorts](https://github.com/AgriciDaniel/claude-shorts) (1.026 ⭐): saca clips con subtítulos animados de tus videos largos.

## Por dónde empezar

1. **Encontrar el tema:** last30days.
2. **Escribir hook, guion y caption:** instagram-agent-skill.
3. **Producir el video:** claude-shorts si ya grabas videos largos; explainer-video si no quieres salir en cámara.

## Instalación

Son los comandos que indica cada proyecto. Los que empiezan por `/plugin` se escriben dentro de Claude Code; el resto, en la terminal.

**last30days**

```
/plugin marketplace add mvanhorn/last30days-skill
/plugin install last30days
```

**instagram-agent-skill**

```
/plugin marketplace add Jakeschincariol/instagram-agent-skill
/plugin install instagram-agent
```

**explainer-video**

```bash
npx skills add doorlessai/explainer-video
```

**claude-shorts**

```bash
git clone https://github.com/AgriciDaniel/claude-shorts.git
cd claude-shorts
bash install.sh
```

**claude-animation-skills**

```
/plugin marketplace add artemnovitckii/claude-animation-skills
/plugin install animation-skills@claude-animation-skills
```

Para las demás, sigue el README enlazado.

## Antes de instalar

- Una skill puede ejecutar código en tu equipo. Revisa su `SKILL.md` y sus scripts.
- No subas API keys a este repositorio: es público.
- explainer-video ofrece voces de pago de OpenSpeaker con un enlace de afiliado; su opción de voz por defecto es gratuita.
- Copia la fórmula de un video viral, no el video: ni su guion ni su material.
