# AGENTS.md — Runner Performance Dashboard (TFG)

Convenciones del proyecto. Las leen Claude Code (vía `CLAUDE.md`), opencode y cualquier persona que
colabore. Si algo aquí contradice a una skill, manda este fichero.

## Contexto

TFG aplicado del Grado en Ingeniería Informática (EPS Córdoba, UCO). Autor: Jorge Soriano Pijuan.
Tutor: Javier Pérez Barea. Objetivo: dashboard que integra datos de entrenamiento de corredores,
detecta patrones y predice la progresión del rendimiento.

**Forma de trabajar: paso a paso.** El alcance se ajusta con el tutor en cada revisión. No se adelanta
trabajo de fases futuras ni se añaden funcionalidades no pedidas. Ante la duda, preguntar.

## Estructura

| Ruta | Contenido |
| --- | --- |
| `memoria-latex/` | Memoria del TFG en LaTeX (plantilla EPSC). Se escribe a la vez que el código |
| `src/` | Paquete Python de la aplicación |
| `tests/` | Pruebas con pytest; datos de prueba sintéticos en `tests/fixtures/` |
| `notebooks/` | Exploración. Lo que funciona se pasa a `src/` con tests |
| `data/` | Datos personales. **Nunca** se versionan |
| `docs/adr/` | Decisiones de arquitectura (una por fichero, numeradas) |
| `docs/requisitos.md` | Historias de usuario con sus criterios de aceptación, RF y RNF |
| `docs/glosario.md` | Definiciones de términos y métricas que usan las HU y el código |
| `docs/decisiones.md` | Decisiones de alcance (Dn) y respuestas del tutor (Tn), con fecha |
| `.claude/skills/` | Skills de agente |

## Fuente de verdad

El repositorio es la única fuente de verdad. Si dos fuentes se contradicen, manda la de más rango:

1. ADR (`docs/adr/`).
2. `docs/requisitos.md`, `docs/glosario.md` y `docs/decisiones.md`.
3. Este fichero (`AGENTS.md`), y por debajo las skills.
4. Miro y Obsidian: apoyo visual y notas. Si contradicen al repositorio, se corrigen ellos.

Una ADR aceptada no se reescribe: se supera con otra nueva que lo diga. Una decisión sin dato, fuente
o respuesta del tutor que la respalde va a «Pendientes de respaldo» en `docs/decisiones.md`.

## Stack (ver `docs/adr/0001-stack-tecnico.md`)

Python 3.12 · pip + venv · pandas · SQLite + SQLAlchemy · scikit-learn ·
statsmodels · Dash + Plotly · pytest · ruff · LaTeX (latexmk).

Ingesta (ver `docs/adr/0004-ingesta-por-adaptadores.md`): un adaptador por fuente que devuelve el
esquema canónico de la skill `datos-actividades`. Solo el adaptador conoce el formato de origen.
Fuente actual: exportación de Apple Health, **solo los entrenos registrados por el Apple Watch**
(solo `export.xml`, con `iterparse`; sin rutas GPX ni ficheros FIT, ver `docs/adr/0007-lectura-exportacion-apple-health.md`).
Las sesiones de otras apps se descartan.

## Comandos

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
ruff check . && ruff format --check .
pytest
cd memoria-latex && latexmk          # genera __memoria.pdf (config en latexmkrc)
```

## Reglas

1. **Idioma:** código (nombres, funciones) en inglés; comentarios, docstrings, commits, documentación y
   memoria en español.
2. **Datos personales:** nada de `data/` entra en git, ni en notebooks con salidas que muestren
   coordenadas GPS reales. Limpiar salidas antes de commitear.
3. **Memoria viva:** cada avance relevante se refleja en `memoria-latex/` en la misma sesión
   (skill `memoria-latex`) y se anota en el diario de desarrollo (skill `diario-sesion`).
4. **Decisiones:** toda decisión técnica con alternativas reales se registra como ADR en `docs/adr/`.
5. **Git:** commits convencionales en español, una rama por tarea, PR a `main` (skill `git-flujo`).
6. **Calidad:** no se fusiona código sin tests que pasen y sin `ruff` limpio.
7. **Honestidad académica:** no inventar referencias, datos ni resultados. Cada cita de la memoria debe
   existir en el `.bib` y ser verificable.

## Skills disponibles

| Skill | Cuándo usarla |
| --- | --- |
| `memoria-latex` | Al escribir o modificar cualquier parte de la memoria |
| `diario-sesion` | Al cerrar una sesión de trabajo |
| `git-flujo` | Al crear ramas, commits o PR |
| `datos-actividades` | Al leer, transformar o guardar datos de actividades |
| `analisis-modelos` | Al calcular métricas o entrenar/evaluar modelos |
