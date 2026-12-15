---
name: datos-actividades
description: Leer, limpiar, transformar o guardar datos de actividades de carrera (FIT, GPX, exportaciones de Strava/Garmin) en el TFG. Usar al tocar código de ingesta, el modelo de datos o cualquier fichero de data/.
---

# Datos de actividades

## Privacidad (no negociable)

- `data/` nunca se versiona. Comprobar `git status` antes de cada commit.
- Las coordenadas GPS identifican domicilios: no aparecen en notebooks commiteados, capturas de la
  memoria ni tests. Para tests, datos sintéticos en `tests/fixtures/`.
- En la memoria, los datos reales se muestran agregados o anonimizados.

## Fuentes y formatos

Arquitectura (ADR 0004): un adaptador por fuente en `src/`, función pura ruta → DataFrames con el
esquema canónico de abajo. Solo el adaptador conoce el formato de origen; el resto del sistema nunca
lee ficheros de una fuente concreta.

| Fuente | Formato | Notas |
| --- | --- | --- |
| **Exportación de Apple Health (fuente actual)** | `export.zip` → solo `export.xml` (~1 GB); las rutas `workout-routes/*.gpx` no se leen (ADR 0007) | Solo `<Workout>` de carrera con origen Apple Watch (ADR 0004). Leer con `iterparse`, nunca entero. FC por muestra agregada: usar la FC media de `<WorkoutStatistics>`. Contiene registros clínicos y ECG: nunca fuera de `data/raw/` |
| Exportación de adidas Running | zip con `Sport-sessions/*.json` | Descartada como fuente (ADR 0004); API cerrada desde el 30/06/2025 |
| Exportación masiva Strava | `activities.csv` + `activities/*.fit.gz`, `*.gpx.gz`, `*.tcx.gz` | Formato según cómo se subió la actividad |
| Exportación Garmin Connect | `.fit` (dentro de zips) | Fuente más completa: FC, cadencia, potencia, dinámica de carrera |
| Descarga suelta | `.fit` / `.gpx` | Para pruebas rápidas |

Prioridad: FIT > TCX > GPX (FIT trae más campos y muestreo más regular).

## Esquema canónico (nivel de carrera)

La exportación de Apple Health solo trae un resumen por sesión, no muestras segundo a segundo
(notebook §6–§7; ADR 0007). Por eso el adaptador devuelve dos DataFrames con estas columnas. Un valor
que falta queda vacío (`NaN`/`NaT`), nunca a cero, y la fila no se descarta (D14).

**`runs`**: una fila por carrera válida (glosario, «Carrera válida»).

| Columna | Tipo / unidad | Origen en `export.xml` | Decisión |
| --- | --- | --- | --- |
| `start_utc`, `end_utc` | datetime UTC | `startDate`, `endDate`; el desfase del texto es el de la exportación, no el de la carrera | D16 |
| `timezone` | texto IANA | metadato `HKTimeZone` | D16 |
| `duration_s` | s | `duration` (min) × 60 | D15 |
| `distance_m` | m | `WorkoutStatistics` de distancia (km) × 1000 | — |
| `hr_avg_bpm`, `hr_max_bpm` | lpm, admite vacío | `WorkoutStatistics` de FC | D4, D17 |
| `indoor` | bool | metadato `HKIndoorWorkout` | D10 |
| `elevation_gain_m` | m, admite vacío | metadato `HKElevationAscended` («N cm») ÷ 100 | D18 |
| `source` | texto (`apple_watch`) | fijo en cada adaptador; trazabilidad (O5) | ADR 0004 |

**`resting_hr`**: una fila por medición de FC en reposo.

| Columna | Tipo / unidad | Origen en `export.xml` | Decisión |
| --- | --- | --- | --- |
| `measured_utc` | datetime UTC | `startDate` del `Record` `HKQuantityTypeIdentifierRestingHeartRate` | D17 |
| `resting_hr_bpm` | lpm | `value` | D17 |

Fuera del esquema, a propósito:

- El corredor: el adaptador no sabe de quién es el fichero; se asigna al guardar en la base de datos.
- Lo derivado (ritmo, semana natural, TRIMP, eficiencia, 10 km previsto): se calcula a partir de estas
  columnas, nunca en el adaptador.

Unidades SI en el código; ritmo (min/km) y hora local solo en la capa de presentación.

## Calidad de datos

Detectar y documentar, no ocultar:

- Pausas (huecos de tiempo grandes) y auto-pausa.
- Saltos de GPS (velocidades imposibles, p. ej. > 10 m/s corriendo).
- FC a 0 o fuera de rango fisiológico (< 30 o > 230 ppm).
- Actividades que no son carrera (filtrar por deporte).

Cada regla de limpieza: función con test y mención en la memoria (capítulo de análisis/requisitos).

## Código

- Ingesta en `src/` con funciones puras: ruta → DataFrame. Sin efectos secundarios ocultos.
- Lo exploratorio en `notebooks/`; cuando funciona, se pasa a `src/` con tests.
