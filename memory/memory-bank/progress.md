# Progreso del proyecto

## Skills aplicadas

- **Accessibility** (`addyosmani/web-quality-skills@accessibility`): mejoras de navegación por teclado, anuncios de estado, estructura semántica y alternativas accesibles para gráficos. Commit: `308058c`.
- **Vercel React Best Practices** (`vercel-labs/agent-skills`): carga diferida de los gráficos para reducir el bundle inicial. Commit: `8c1465c`.
- **SEO** (`addyosmani/web-quality-skills@seo`): elegida porque sus recomendaciones cubren títulos y descripciones, que ayudan a describir mejor el dashboard en resultados de búsqueda y vistas previas. Se mejoraron el título y la descripción en español, se agregaron metadatos Open Graph/Twitter y `robots.txt`. El objetivo es mejorar la presentación y descubribilidad; estos cambios no garantizan una mejora de ranking. Commit: `f09a71a`.
- **Skill interna del repositorio** (`.skills/financial-dashboard-data-pipeline/SKILL.md`): creada para guiar cambios en el flujo de datos de `GET /api/metrics` a los KPIs y gráficos, con contratos, fórmulas, fechas, validación y criterios de aceptación. Se enlazó desde `AGENTS.md` y se probó revisando el comportamiento de fechas date-only en zona horaria occidental. Commit: `98e4ef7`.

## Cambios y verificaciones

- Accesibilidad: implementada y documentada en el frontend; se corrigió una regresión de expectativa de locale y las pruebas de utilidades pasaron en el flujo de trabajo correspondiente.
- Rendimiento frontend: build de producción completado; los gráficos se separaron en chunks bajo demanda y el bundle inicial bajó de aproximadamente 586 kB a 189 kB.
- SEO: `npm run build`, `npm test` (5 pruebas) y `npm run lint` pasaron. Se verificó que Vite publique `robots.txt` en `dist/robots.txt`.
- Skill interna: `TZ=America/Los_Angeles npx vitest run src/lib/financial-utils.test.ts` pasó (5 pruebas). Una comprobación directa confirmó que `new Date("2024-02-01")` puede interpretarse como 31 de enero en esa zona y, con acceso a getters locales, agruparse en el mes incorrecto. El hallazgo quedó documentado en la skill; no se cambió la lógica de producción durante esa prueba.

## Pendientes / contexto

- No hay un dominio público de despliegue verificado en el repositorio. Por ello no se añadieron canonical ni sitemap con URLs inventadas.
- La validación de indexación y cualquier efecto en posicionamiento requieren un despliegue público y evidencia de herramientas como Search Console; no se deducen del build local.
