<p align="center">
  <img src="assets/mascot/pip_flight_loop.gif" alt="Pip, the courier bird" width="200">
</p>

# AI Job Search — Chile 🇨🇱

*Búsqueda de trabajo en Chile que corre en tu máquina.*

[![CI](https://github.com/Xamppy/ai-job-search-chile/actions/workflows/ci.yml/badge.svg)](https://github.com/Xamppy/ai-job-search-chile/actions/workflows/ci.yml)

Un framework de búsqueda de trabajo potenciado por IA, construido sobre [Claude Code](https://claude.com/claude-code). **Forkeado y adaptado para el mercado chileno.** Forkea, llena tu perfil, y deja que Claude evalúe ofertas, adapte tu CV, escriba cover letters y te prepare para entrevistas.

> **Origen:** Este repositorio es un fork de [MadsLorentzen/ai-job-search](https://github.com/MadsLorentzen/ai-job-search), adaptado para Chile con portales locales, queries en español, y enfoque en roles tech (IA, full stack, desarrollo web).

## ¿Qué busca?

Este fork está optimizado para:
- 🤖 **Ingeniería de IA / Machine Learning** — roles de AI engineer, ML engineer, data scientist
- 💻 **Full Stack Developer** — React, Next.js, Node.js, TypeScript
- 🚀 **Junior 100% Remoto** — roles entry-level sin restricción geográfica
- 📈 **SEO / Marketing Digital** — roles de growth, SEO técnico, analista digital
- 🌎 **Remoto LATAM** — ofertas de toda Latinoamérica con huso horario compatible

## ¿Funciona?

El repo original fue creado por un geofísico sin background tech. Con este framework: **69 postulaciones → 20 entrevistas → 1 contrato firmado** como AI engineer. El framework es country-agnostic; este fork lo aterriza en Chile.

## Quick start

### 1. Fork y clona

```bash
gh repo fork Xamppy/ai-job-search-chile --clone
cd ai-job-search-chile
```

### 2. Instala herramientas de búsqueda

```bash
# Solo necesitas instalar los portales que uses
for tool in linkedin-search freehire-search; do
  cd .agents/skills/$tool/cli && bun install && cd ../../../..
done
```

### 3. Configura tu perfil

```bash
claude
# Dentro de Claude Code:
/setup
```

### 4. Busca trabajos

```bash
/scrape          # Búsqueda general según tu perfil
/scrape ia       # Solo roles de ML/AI
/scrape fullstack # Solo desarrollo web
/scrape junior   # Enfocado en entry-level
/scrape remoto   # Solo ofertas 100% remotas
```

### 5. Postula

```bash
/apply https://getonbrd.com/jobs/...
# O si el portal bloquea el fetch:
/apply <pega la descripción completa>
```

## Portales chilenos incluidos

| Portal | Tipo | Cobertura |
|--------|------|-----------|
| **LinkedIn** | General, tech-heavy | Chile + remoto global |
| **freehire.dev** | Tech (software, data, DevOps) | Multi-mercado (CL incluido) |

**Portales adicionales** (agrégalos con `/add-portal`):
- **Get on Board** — Startups y tech LATAM
- **Laborum** — General Chile
- **Trabajando.cl** — General Chile
- **Chiletrabajos** — General Chile
- **Indeed Chile** — General

## Diferencias con el repo original

- ❌ **Sin portales daneses** (Jobindex, Jobbank, Jobdanmark, Jobnet no existen en Chile)
- ✅ **Queries pre-configuradas para Chile** — roles, ciudades, portales locales
- ✅ **Foco en tech bilingüe** — busca ofertas en español e inglés
- ✅ **Prioridad remoto LATAM** — configurado para capturar ofertas de toda la región
- ✅ **CVs en inglés, cover letters en español** — adaptado al mercado chileno (CV técnico en inglés, carta en español)

## Comandos

| Comando | Qué hace |
|---------|----------|
| `/setup` | Configura tu perfil profesional |
| `/scrape` | Busca ofertas en portales chilenos |
| `/apply <url>` | Evalúa fit + CV + cover letter |
| `/rank` | Rankea ofertas por fit score |
| `/interview` | Prepara entrevista con STAR examples |
| `/upskill` | Analiza gaps de skills vs. mercado |
| `/expand` | Enriquece tu perfil desde GitHub/portafolio |
| `/outcome` | Registra resultado de postulación |
| `/add-portal` | Agrega un portal de empleo chileno nuevo |
| `/add-template` | Registra tu propio template LaTeX de CV |

## Prerequisitos

- [Claude Code](https://claude.com/claude-code) (CLI)
- Python 3.10+
- [Bun](https://bun.sh) (para CLIs de búsqueda)
- LaTeX: [TeX Live](https://tug.org/texlive/) (CV compila con `lualatex`, cover letter con `xelatex`)
- Opcional: `pdftotext` (poppler) para verificación ATS

## Licencia

MIT — basado en [MadsLorentzen/ai-job-search](https://github.com/MadsLorentzen/ai-job-search)
