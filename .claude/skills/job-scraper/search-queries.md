# Search Queries for Job Scraper — Chile 🇨🇱

<!-- SETUP: Customize these queries based on your skills, target roles, and location in Chile -->

## Search Sites

### Portales chilenos (principales)
- **linkedin.com/jobs** — LinkedIn Jobs Chile (el más activo para tech)
- **freehire.dev** — Aggregador tech multi-mercado (incluye Chile)
- **getonbrd.com** — Startups y tech companies (Chile, remoto LATAM)
- **laborum.cl** — Portal general de empleos en Chile
- **trabajando.cl** — Portal general de empleos en Chile
- **chiletrabajos.cl** — Portal general de empleos en Chile

### Portales adicionales (con /add-portal)
- **indeed.cl** — Indeed Chile
- **computrabajo.cl** — Computrabajo Chile
- **pegaformal.cl** — Pega Formal (startups chilenas)
- **startupchile.org/jobs** — Startup Chile community jobs

## Query Categories

### Priority 1: Ingeniería de IA / Machine Learning

```
site:linkedin.com/jobs "machine learning" OR "inteligencia artificial" Chile
site:getonbrd.com "machine learning" OR "IA" OR "data science"
site:freehire.dev "machine learning" OR "AI engineer" --country CL
site:laborum.cl "inteligencia artificial" OR "machine learning"
site:trabajando.cl "ciencia de datos" OR "machine learning"
```

### Priority 2: Full Stack / Desarrollo Web

```
site:linkedin.com/jobs "full stack" OR "fullstack" developer Chile
site:getonbrd.com "full stack" OR "fullstack" OR "frontend" OR "backend"
site:freehire.dev "full stack" OR "frontend" OR "backend" --country CL --remote
site:laborum.cl "desarrollador full stack" OR "programador"
site:trabajando.cl "full stack" OR "desarrollo web"
site:chiletrabajos.cl "programador" OR "desarrollador"
```

### Priority 3: Junior / Entry Level (100% Remoto)

```
site:linkedin.com/jobs "junior" OR "trainee" developer "remoto" Chile
site:getonbrd.com "junior" OR "trainee" developer
site:freehire.dev junior developer --remote
site:laborum.cl "junior" OR "practicante" OR "sin experiencia" programador
site:trabajando.cl "junior" OR "trainee" tecnología
```

### Priority 4: SEO / Marketing Digital

```
site:linkedin.com/jobs "SEO" OR "marketing digital" Chile
site:getonbrd.com "SEO" OR "growth" OR "marketing digital"
site:laborum.cl "SEO" OR "posicionamiento web" OR "analista digital"
```

### Priority 5: Búsqueda amplia (tech general)

```
site:linkedin.com/jobs "software engineer" OR "desarrollador" Chile REMOTO
site:getonbrd.com developer OR engineer
site:freehire.dev developer --country CL --remote
site:laborum.cl "tecnología" OR "informática" OR "sistemas"
```

## Location Filter (Chile)

Cuando evalúes resultados, prioriza según ubicación:
- **Ideal (remoto):** Cualquier oferta 100% remota — sin restricción geográfica
- **Ideal (presencial):** Santiago (Providencia, Las Condes, Ñuñoa, Santiago Centro)
- **Aceptable:** Viña del Mar, Valparaíso, Concepción (con reubicación)
- **Remoto LATAM:** México, Colombia, Argentina, Perú (mismo huso horario)
- **Remoto USA/UE:** Evaluar según diferencia horaria (≥4hrs puede ser duro)

## Date Filter

Solo incluir ofertas publicadas en los últimos 14 días o con fecha límite vigente. Si la fecha no está disponible, incluir marcando "fecha desconocida".

## Adaptación de queries

Si el usuario especifica un foco:
- `/scrape ia` → Prioridad 1 + queries custom de ML/AI
- `/scrape fullstack` → Prioridad 2 + 3 + queries custom de desarrollo
- `/scrape junior` → Prioridad 3 + filtrar seniority en todas las categorías
- `/scrape remoto` → Agregar flag `--remote` / `"remoto"` a todas las queries
- `/scrape broad` → Todas las categorías
