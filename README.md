# Runner Performance Dashboard

Trabajo Fin de Grado — Grado en Ingeniería Informática, Escuela Politécnica Superior de Córdoba (UCO).

**Desarrollo de un dashboard inteligente para la gestión basada en datos: aplicación al rendimiento de corredores**

- Autor: Jorge Soriano Pijuan
- Tutor: Javier Pérez Barea
- Tipo de TFG: aplicado

## Qué es

Un dashboard interactivo que integra datos de entrenamiento de corredores (ritmo, frecuencia
cardíaca, distancia) desde la exportación de Apple Health (solo los entrenos del Apple Watch, ver
[ADR 0004](docs/adr/0004-ingesta-por-adaptadores.md)), detecta patrones de evolución y estima la progresión del rendimiento con modelos de regresión y
series temporales.

## Estado del proyecto

Fase 0–1: definición cerrada (stack, convenciones, ADRs, plantilla de la memoria) y exploración
inicial de la exportación de Apple Health en `notebooks/`. Aún no hay código de aplicación: `src/` y
`tests/` están vacíos y no se reportan resultados.

Documentación del análisis:

- [Requisitos](docs/requisitos.md): historias de usuario con sus criterios de aceptación, RF y RNF.
- [Modelo de datos (E-R)](docs/adr/0008-modelo-de-datos.md): diagrama de entidades y sus restricciones.
- [Glosario](docs/glosario.md) y [decisiones](docs/decisiones.md); decisiones de arquitectura en
  [docs/adr](docs/adr).

<!-- TODO(metric): preguntar a Jorge el tamaño real del dataset (nº de actividades, rango de fechas y fuentes) cuando exista la ingesta -->

| Fase | Semanas | Contenido |
| --- | --- | --- |
| 0 | — | Definición: stack, convenciones, plantilla de la memoria |
| 1 | 1–3 | Requisitos, datasets y modelo de datos |
| 2 | 4–6 | Dashboard base e integración de fuentes |
| 3 | 7–8 | Módulo analítico y predictivo |
| 4 | 9–10 | Validación, pruebas de usuario y documentación |
| 5 | 11–12 | Memoria final y defensa |

El alcance de cada fase se revisa con el tutor antes de pasar a la siguiente.

## Stack técnico previsto

Derivado de `requirements.txt` y `requirements-dev.txt`; decisiones en
[ADR 0001](docs/adr/0001-stack-tecnico.md).

| Capa | Herramientas |
| --- | --- |
| Análisis y predicción | pandas, numpy, scikit-learn, statsmodels (regresión y series temporales) |
| Persistencia | SQLAlchemy (SQLite, migrable a PostgreSQL) |
| Ingesta | Biblioteca estándar (`xml.etree.ElementTree.iterparse`) sobre la exportación de Apple Health (ADR 0007) |
| Dashboard | Dash + Plotly |
| Pruebas y calidad | pytest, ruff |
| Exploración | Jupyter |

Python 3.12, entorno con `venv` + `pip`. Las dependencias se declaran con versiones mínimas y se
anclarán exactas (`==`) al cerrar cada fase, para que los resultados sean reproducibles.

<!-- TODO(metric): preguntar a Jorge qué métrica de evaluación del módulo predictivo se reportará en la Fase 3 (p. ej., error del ritmo estimado) -->

## Estructura del repositorio

```
memoria-latex/    Memoria del TFG en LaTeX (plantilla EPSC)
src/              Código de la aplicación (paquete Python) — aún vacío
tests/            Pruebas automáticas (pytest) — aún vacío
notebooks/        Exploración y prototipos (Jupyter): exploración de Apple Health
data/             Datos personales locales — NO se versionan
docs/adr/         Registro de decisiones de arquitectura
docs/             Requisitos (HU, RF, RNF), glosario y decisiones de alcance
.claude/skills/   Skills de agente (Claude Code y opencode)
AGENTS.md         Convenciones del proyecto para agentes y personas
```

## Puesta en marcha

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
```

## Convenciones de trabajo

- Trabajo paso a paso: no se adelantan fases y el alcance se valida con el tutor en cada revisión.
- Código en inglés; comentarios, documentación, commits y memoria en español.
- Toda decisión técnica con alternativas reales se registra como ADR en `docs/adr/`.
- Nada de `data/` entra en git; no se publican datos ni resultados que no existan.

Detalles completos en [AGENTS.md](AGENTS.md).
