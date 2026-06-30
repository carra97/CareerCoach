# Career Coach Kit — Claude (Cowork) como Reclutador Sr. & Coach de Carrera

🌐 **Español** · [English](README.en.md)

> Kit reutilizable para Claude (Cowork): convierte al asistente en **reclutador senior y coach de carrera** — optimiza CV, LinkedIn y GitHub (ATS-friendly), hace diagnósticos críticos y **asiste la búsqueda de ofertas** con una tarea programada *(requiere navegador con LinkedIn logueado)*. Adaptable a cualquier profesión.
>
> *Reusable Claude (Cowork) kit that turns the assistant into a senior recruiter & career coach: audits and optimizes your CV, LinkedIn and GitHub (ATS-safe), runs critical diagnostics, and **assists your job search** via a scheduled task (requires a browser signed in to LinkedIn). Adaptable to any profession.*

![License: MIT](https://img.shields.io/badge/License-MIT-1F3864?style=flat) ![Cowork](https://img.shields.io/badge/Claude-Cowork-8A2BE2?style=flat) ![Template](https://img.shields.io/badge/type-template%20%2F%20prompt%20kit-4FB0C6?style=flat)

---

## ¿Qué es esto? (y qué NO es)
Es un **kit de prompts + configuración** (un *template*) para Claude Cowork. **No** es un MCP, ni una "tool", ni una app:
- **No es un MCP** (servidor que corre y expone herramientas). El kit **usa** MCPs (filesystem, sequential-thinking, firecrawl), no los implementa.
- **No es una tool/función** que el modelo invoca. **Orquesta** tools (navegador, archivos, tareas programadas) mediante prompts.
- **Sí es** un conjunto de instrucciones de proyecto + memoria (`CLAUDE.md`) + preferencias + configuración de MCPs + tarea programada + plantillas.

## Estructura del repo (lo que SÍ se versiona)
| Archivo | Para qué sirve |
|---|---|
| **PLAYBOOK-replicar-coach-carrera.md** | El paso a paso completo (7 capas, checklist, tarea programada). **Empezá acá.** |
| **plantillas-prompts-mejoradas.md** | Los 5 textos para pegar (A Instrucciones · B CLAUDE.md · C Preferencias · D config MCP · E Tarea), con cuadros `[ ... ]`. |
| **.gitignore** | Excluye secretos (`.mcp.json`, `.env`) y todo lo generado/personal. |
| **LICENSE** | MIT. |

> El kit **no incluye** archivos de ofertas ni tus datos: el archivo de empleos **se genera solo** en la primera corrida y queda fuera del repo (en `entregables/`, ignorado por git).

## Carpetas en tu proyecto (no en el repo — separan entrada, salida e histórico)
```
<proyecto>/
├── CLAUDE.md  ·  .mcp.json  ·  .claude/   # memoria + config (URLs de LinkedIn/GitHub van en CLAUDE.md)
├── master-cv.md       # inventario acumulativo (se genera solo; fuente de detalle)
├── materiales/        # INPUT: CV fuente, certificados, export/capturas de LinkedIn y GitHub
├── entregables/       # OUTPUT: todo lo que genera el sistema
│   ├── cv/            #   CVs nuevos (ES/EN, variantes paralelas vigentes)
│   ├── linkedin/      #   mejoras-linkedin.md, README-github.md
│   └── empleos/       #   ofertas-linkedin.md  (se crea solo)
└── cvs-historico/     # versiones viejas de cada variante (las relocaliza el sistema; respaldo)
```
Mantener lo generado en `entregables/` evita que se mezcle con el contexto/historial.

### Master CV — contexto acumulativo (cero pérdida)
`master-cv.md` es el **superset de todo** lo que pasó por tus CVs: cada logro/bullet (con métrica, rol, versión de origen y estado *vigente/deprecado*), variantes de redacción, skills, etc. Es texto plano → Claude lo lee primero en cualquier trabajo de CV/perfil (barato y completo, sin parsear binarios). Ciclo de vida automático:

1. **1ª corrida:** si no existe, se genera consolidando los CVs de `materiales/`.
2. **Cada iteración:** agrega lo nuevo; lo que se saca de un CV se marca *deprecado* (fecha + motivo), **no se borra**.
3. **CV nuevo:** la versión vieja de **esa misma variante** se **relocaliza** a `cvs-historico/` (nunca se borra); las variantes paralelas vigentes quedan en `entregables/cv/`.

Así siempre trabajás con info actualizada y nada se pierde. Jerarquía de verdad: `CLAUDE.md` (CANDIDATE FACTS = lo vigente) › `master-cv.md` (detalle/histórico) › CVs generados (vistas).

**¿Dónde le paso LinkedIn / GitHub / portfolio?** Las **URLs** van en `CLAUDE.md` (CANDIDATE FACTS → *Profiles*). Si querés que trabaje sobre el contenido exacto, dejá un **export o capturas** en `materiales/`. La Plantilla B le indica leer `master-cv.md` (primario) + `materiales/` antes de trabajar.

## Cómo replicarlo (resumen — detalle en el PLAYBOOK)
1. Creá la **carpeta** con la estructura de arriba y un **proyecto** en Cowork; conectá la carpeta.
2. **Instrucciones del Proyecto** → pegá la **Plantilla A** y completá los `[ ... ]`.
3. **`CLAUDE.md`** en la carpeta → **Plantilla B** (incluye la regla de carpeta de salida).
4. **Preferencias** → **Plantilla C** (Cowork → Ajustes → Preferencias).
5. **MCP / config** → `.mcp.json` + `.claude/settings.local.json` (**Plantilla D**). ⚠️ API key en variable de entorno, nunca texto plano.
6. **Materiales y perfiles** → CV(s) y certificados en `materiales/`; **URLs de LinkedIn/GitHub en `CLAUDE.md`** (CANDIDATE FACTS → *Profiles*).
7. **Master CV (automático)** → la 1ª vez que trabajes el CV/perfil se genera `master-cv.md` desde `materiales/`; después agrega solo y relocaliza los CVs viejos a `cvs-historico/`.
8. **Tarea programada** → creá la tarea (Plantilla E) y apretá "Run now" una vez. El archivo de empleos se genera solo en `entregables/empleos/` (marca *Para postular* y *Ya postulé*, detectando lo aplicado en LinkedIn).

## MCPs que usa (y por qué)
- **filesystem** → leer tu CV/materiales y escribir entregables.
- **sequential-thinking** → razonamiento paso a paso para auditorías/decisiones.
- **firecrawl** *(opcional)* → scraping/búsqueda web. Requiere cuenta gratis en **firecrawl.dev** → Dashboard → API Keys → key `fc-...` en la variable de entorno `FIRECRAWL_API_KEY`. Si no lo usás, no lo habilites.

## Adaptable a otras profesiones
El foco por defecto es **software/programadores**, pero sirve para cualquier área. **No se toca:** panel de roles, método *diagnóstico → ejecución*, reglas anti-inflado y estándares ATS/LinkedIn 2026. **Cambiás:** el panel por el equivalente del rubro, `# TECHNICAL STACK` → "Herramientas y competencias", el diferencial, las queries de búsqueda y las métricas (siempre reales). *(Tabla detallada en `plantillas-prompts-mejoradas.md`.)*

## Reglas que hacen que funcione bien
- No inflar la experiencia (usá el número documentado). Honestidad con tu nivel real de mercado.
- **Diagnóstico antes que ejecución**: que audite y apruebes antes de reescribir.
- **ATS**: una columna, keywords del aviso al frente, cuantificar, **nunca texto oculto**.
- Consistencia **CV ↔ LinkedIn ↔ GitHub**. Público vs privado: cifras internas solo en el CV.
- **Seguridad**: API keys en variables de entorno; `.mcp.json` en `.gitignore`.

## Licencia
[MIT](LICENSE) — usalo, modificalo y compartilo libremente.
