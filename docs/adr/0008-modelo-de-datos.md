# ADR 0008 — Modelo de datos: cinco entidades, métricas calculadas al consultar y consentimiento como historial

- Estado: aceptada
- Fecha: 15/12/2026
- Relacionada: ADR 0001 (SQLite + SQLAlchemy), ADR 0004 y 0007 (lo que entrega la importación).
  Apoyo visual: frame «8 · Modelo de datos (E-R)» del tablero de Miro.

## Contexto

La importación entrega dos conjuntos con el esquema canónico de la skill `datos-actividades`: las
carreras (`runs`, una fila por carrera) y las mediciones de FC en reposo (`resting_hr`). Las historias
de usuario piden, además:

- HU-02: FC máxima y sexo del corredor, que pueden faltar; si cambian, se recalcula todo el histórico.
- HU-05: importar sin duplicados, todo o nada, y decir cuántas carreras se han añadido.
- HU-09, HU-10 y HU-11: varios corredores, un ranking con los que comparten y un consentimiento con su
  fecha y la versión del texto, que se puede retirar (D8).
- El visitante no inicia sesión (T2).

## Decisión

Cinco entidades. Nombres en inglés, como en el código:

```mermaid
erDiagram
    RUNNER {
        int id PK
        string display_name "nombre en el ranking"
        int hr_max_bpm "lpm, admite vacío (HU-02)"
        string sex "hombre o mujer, admite vacío (HU-02)"
    }
    DATA_IMPORT {
        int id PK
        int runner_id FK
        datetime imported_utc
        string file_name
        int runs_added "HU-05"
    }
    RUN {
        int id PK
        int runner_id FK "único con start_utc"
        int import_id FK
        datetime start_utc "UTC (D16)"
        datetime end_utc "UTC"
        string timezone "IANA, HKTimeZone (D16)"
        float duration_s "s (D15)"
        float distance_m "m"
        float hr_avg_bpm "lpm, admite vacío"
        float hr_max_bpm "lpm, admite vacío"
        bool indoor "HKIndoorWorkout (D10)"
        float elevation_gain_m "m, admite vacío (D18)"
        string source "apple_watch"
    }
    RESTING_HR {
        int id PK
        int runner_id FK "único con measured_utc"
        int import_id FK
        datetime measured_utc "UTC"
        float resting_hr_bpm "lpm (D17)"
    }
    CONSENT {
        int id PK
        int runner_id FK
        datetime granted_utc "UTC"
        string text_version "versión del texto (D8)"
        datetime revoked_utc "vacío = vigente"
    }

    RUNNER ||--o{ DATA_IMPORT : "realiza"
    RUNNER ||--o{ RUN : "registra"
    RUNNER ||--o{ RESTING_HR : "mide"
    RUNNER ||--o{ CONSENT : "da o retira"
    DATA_IMPORT ||--o{ RUN : "añade"
    DATA_IMPORT ||--o{ RESTING_HR : "añade"
```

Restricciones:

- `RUN`: único (`runner_id`, `start_utc`); es la definición de carrera duplicada del glosario.
- `RESTING_HR`: único (`runner_id`, `measured_utc`).
- `CONSENT`: como mucho un consentimiento vigente (`revoked_utc` vacío) por corredor. Un corredor
  comparte si tiene uno vigente.
- Una importación se guarda en una sola transacción: entera o nada (HU-05).
- Un dato que falta queda vacío (`NULL`), nunca a cero (D14).

Y tres decisiones de diseño:

1. **Las métricas no se guardan: se calculan al consultar** (ritmo, semana natural, TRIMP, ACWR,
   eficiencia aeróbica, 10 km previsto, mejora).
2. **El consentimiento es un historial**: una fila cada vez que se da, que se cierra con la fecha en
   que se retira.
3. **Cada importación queda registrada**, y cada carrera y cada FC en reposo apuntan a la suya.

## Alternativas descartadas

- **Guardar las métricas calculadas en tablas** (o columnas de `RUN`). Ahorra cálculo, pero HU-02
  obliga a recalcular todo el histórico cuando cambian la FC máxima o el sexo, y los parámetros pueden
  cambiar (RNF-01). Habría que invalidar y regenerar lo guardado, con el riesgo de mostrar valores
  desfasados. Con unas 70 carreras por corredor, calcularlas al momento con pandas es inmediato. Si el
  volumen creciera, se añadiría una caché sin tocar el modelo.
- **Consentimiento como un sí/no en `RUNNER`.** Más simple, pero al retirarlo se pierde cuándo y con
  qué texto se aceptó. El RGPD (art. 7.1) exige que el responsable pueda demostrar el consentimiento,
  y D8 pide guardar fecha y versión.
- **Sin registro de importaciones.** Una tabla menos, pero no se sabría de qué exportación viene cada
  dato. La trazabilidad es parte de O5, y HU-05 necesita contar lo añadido en cada importación.
- **Tabla de visitantes.** El visitante no inicia sesión (T2) ni aporta datos: no hay nada que guardar.
- **Tabla de parámetros** (80 %, 42 días…). RNF-01 los fija como constantes del código, que cambia
  solo el desarrollador.

## Consecuencias

- El esquema relacional (tablas SQLAlchemy) se deriva directamente de este diagrama.
- El cálculo de métricas son funciones puras sobre DataFrames, fáciles de probar con pytest.
- Si cambian la FC máxima, el sexo o un parámetro, no hay que migrar ni regenerar datos.
- La ficha pública y el ranking filtran por consentimiento vigente; retirarlo surte efecto al momento
  (HU-11, criterio 3).
- Los datos simulados de otros corredores (D3) se cargan como corredores más, con su propia
  importación.
