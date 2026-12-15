# ADR 0007 — Lectura de la exportación de Apple Health: solo `export.xml`, carreras de exterior e interior y desnivel desde un metadato

- Estado: aceptada
- Fecha: 15/12/2026
- Supera: el punto 3 de la ADR 0004 (rutas con `gpxpy`) y su consecuencia sobre `gpxpy` y `fitparse`;
  la fila «Ingesta» de la ADR 0001 (`fitparse`, `gpxpy`).
- Cierra: D10 y D12 (`docs/decisiones.md`); recoge D9 y D18.

## Contexto

La ADR 0004 fijó la fuente (solo los entrenos del Apple Watch) y la previsión de leer las rutas
`workout-routes/*.gpx` con `gpxpy`. La ADR 0001 incluía `fitparse` y `gpxpy` porque entonces se
esperaban ficheros FIT y GPX de Strava o Garmin. El notebook `01_exploracion_apple-health`, con las
exportaciones de 11/2026 y del 15/12/2026, ha comprobado qué trae de verdad la exportación:

| Dato | Evidencia (exportación del 15/12/2026) | Sección del notebook |
| --- | --- | --- |
| Ficheros de la exportación | Solo `.xml`, `.gpx` y `.csv`; **ningún `.fit`** | §5, P0 |
| Rutas `.gpx` | 151, de todos los deportes; 47 de carrera | §5, P0 |
| Carreras del reloj | 73: 69 con `device` Apple Watch y 4 con `device` Technogym (cinta conectada) | §7.1, P2 |
| Exterior e interior | 42 de exterior y 27 de interior (metadato `HKIndoorWorkout`) | §7.2, P10 |
| Reparto del interior | En 14 de los 29 meses con carreras; en 5 de ellos no hay ninguna de exterior | §7.2, P10 |
| Desnivel positivo | Metadato `HKElevationAscended` («N cm») en 38 de 42 carreras de exterior, una vez por carrera; ninguna de interior | §9, D18 |

Las decisiones de producto ya habían sacado del alcance lo que necesitaba las rutas: la gráfica por
km (HU-08) es trabajo futuro (D9). El desnivel de HU-07, que D9 también dejaba fuera, se puede leer
sin las rutas (D18).

## Decisión

1. **La ingesta lee solo `export.xml`**, en streaming con `xml.etree.ElementTree.iterparse` (sin cambios
   respecto a la ADR 0004). No se leen las rutas `.gpx` ni se esperan ficheros `.fit`.
2. **Se retiran `fitparse` y `gpxpy`** de `requirements.txt` y del stack (D12).
3. **Carrera válida**: `Workout` de tipo `HKWorkoutActivityTypeRunning` cuyo `device` contiene
   «Apple Watch». Las sesiones con `device` Technogym quedan fuera: los datos los mide la máquina, no
   el reloj, y la ADR 0004 exige un único sensor (D10).
4. **Exterior e interior** (D10). Cada carrera válida se marca `en_interior` con el metadato
   `HKIndoorWorkout`.
   - Métricas de **rendimiento** (eficiencia aeróbica, 10 km previsto, mejora del ranking, ritmo medio
     semanal y modelo predictivo): solo carreras de exterior.
   - Métricas de **volumen y carga** (km por semana, TRIMP, ACWR): exterior e interior.
5. **Desnivel positivo** desde el metadato `HKElevationAscended`, convertido de cm a metros. Si la
   carrera no lo trae, queda sin dato (D18).

Metadatos que lee el adaptador, además de los atributos del `Workout` y sus `WorkoutStatistics`:

| Metadato | Para qué | Decisión |
| --- | --- | --- |
| `HKIndoorWorkout` | Separar exterior e interior | D10 |
| `HKTimeZone` | Hora local de la carrera y semana natural | D16 |
| `HKElevationAscended` | Desnivel positivo (HU-07) | D18 |

## Alternativas descartadas

- **Leer las rutas GPX con `gpxpy`** para el desnivel y la gráfica por km. Solo 47 de las 151 rutas
  son de carrera, y el desnivel ya viene como metadato. La gráfica por km sigue fuera del alcance (D9),
  así que leerlas añadiría una dependencia y un formato más sin ninguna historia de usuario que los
  necesite.
- **Mantener `fitparse`** para una fuente futura. No hay ningún `.fit` en la exportación. Si un día se
  añade un reloj que exporte FIT, su adaptador traerá su dependencia (ADR 0004, punto 5).
- **Descartar también las carreras de interior.** Están en 14 de los 29 meses y son las únicas en 5 de
  ellos: quitarlas del volumen y de la carga dejaría semanas vacías y picos de carga falsos en el ACWR.
- **Usar las de interior también en el rendimiento.** Sin GPS, el reloj estima la distancia en lugar de
  medirla, y en cinta no hay viento ni desnivel: su ritmo no es comparable con el de una carrera en la
  calle. Mezclarlas falsearía la eficiencia aeróbica y el 10 km previsto.
- **Incluir las sesiones de cinta conectada (Technogym).** Mezclaría los datos de otro sensor con los
  del reloj, que es justo lo que la ADR 0004 quiere evitar; además son solo 4.

## Consecuencias

- La ingesta depende solo de la librería estándar y de pandas. El stack queda más corto que en la
  ADR 0001.
- Las métricas de rendimiento cuentan con 42 carreras de exterior (más las que se registren hasta el
  cierre, T3); de ellas, 18 son comparables para la eficiencia aeróbica.
- El esquema canónico incluye `en_interior` y el desnivel positivo (en metros, admite vacío).
- El desnivel de 4 carreras de exterior queda sin dato, y el de todas las de interior.
- HU-08 (gráfica por km) sigue como trabajo futuro: si se recupera, habrá que leer las rutas GPX y
  esta ADR se superará con otra.

## Pendiente

- Fuente verificable de cómo estima el Apple Watch la distancia sin GPS, para citarla en la memoria
  (capítulo 5). Hasta tenerla, la memoria no afirma el mecanismo.
