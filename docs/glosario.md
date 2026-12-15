# Glosario

Definiciones que usan las historias de usuario (HU), las métricas y el código. Si una definición
cambia, se cambia aquí, en el mismo commit que el código o la memoria que dependen de ella.
Jerarquía de fuentes: ver `AGENTS.md` («Fuente de verdad»). Las decisiones citadas (Dn, Tn) están en
`docs/decisiones.md`.

Estado: **decidido** o **pendiente** (falta respaldo; ver la decisión citada).

| Término | Definición | Usado en | Estado |
| --- | --- | --- | --- |
| Importación | El corredor deja la exportación (.zip) en la carpeta de entrada `data/raw/` y pulsa «Importar». Por dentro es la misma función que un comando, para poder probarla con pytest. Descartado: subirla desde el navegador (unos 800 MB). | HU-05 | Decidido |
| Carrera duplicada | Dos carreras son la misma si son del mismo corredor y tienen la misma fecha y hora de inicio exactas (al segundo). En la BD: `UNIQUE (corredor, inicio)`. Admite dos carreras el mismo día. | HU-05 | Decidido |
| Semana | Semana natural, de lunes a domingo, en la hora local de la carrera (zona del metadato `HKTimeZone`; D16). La semana actual se muestra como «en curso». | HU-01, HU-10 | Decidido |
| Ventana de 6 semanas | 42 días seguidos que terminan en la fecha de referencia (hoy, o la fecha de cada punto de una gráfica). No usa semanas naturales, para que no cambie de golpe cada lunes. | HU-01, HU-09 | Decidido |
| Rango de Riegel | Rango de validez de la fórmula: carreras de entre 3,5 y 230 minutos, en el que Riegel (1981) observó que la relación tiempo-distancia es lineal. No es lo mismo que el filtro de entrada del 10 km previsto (ver ese término). | HU-01 | Decidido |
| Duración | Atributo `duration` de Apple Health: tiempo de la sesión menos las pausas que registra el reloj (D15). Es la que se usa en ritmo, eficiencia y Riegel. Si el corredor no pausa el reloj, una parada cuenta en el ritmo. Se guardan también la hora de inicio y la de fin. | HU-01, HU-07 | Decidido |
| Ritmo medio semanal | Un valor por semana natural = tiempo en movimiento total de la semana / km totales de la semana (no es la media de los ritmos de cada carrera: así una tirada larga pesa más que un trote corto). Semana sin carreras = hueco en la gráfica, no cero. | HU-10 | Decidido |
| Mejora (%) | Fecha de referencia = día en que se abre el ranking. Ventana actual = 42 días hasta hoy; anterior = los 42 días previos. 10 km: (anterior − actual) / anterior × 100, con el mejor 10 km previsto de cada ventana; mínimo 1 carrera válida por ventana. Eficiencia: (actual − anterior) / anterior × 100, con la mediana de las carreras comparables de cada ventana; mínimo 2 por ventana. Positivo = mejora. Si no se llega al mínimo: «sin datos suficientes». | HU-09 | Decidido |
| Carrera comparable | Carrera con FC media por debajo del 80 % de la FC máxima del corredor (HU-02) y duración de al menos 20 min. Una carrera sin FC media no es comparable. Solo las comparables entran en la eficiencia aeróbica. | HU-01, HU-09 | Decidido |
| FC en reposo | Para una carrera: la última FC en reposo que midió el reloj (`Record` `RestingHeartRate`) antes de su inicio, con 7 días de antigüedad como máximo (D17). Si no hay ninguna, la carrera no tiene TRIMP. | HU-02 · TRIMP, ACWR | Decidido |
| Desnivel positivo | Metros subidos en una carrera, leídos del metadato `HKElevationAscended` del reloj (viene en cm). Sin dato si la carrera no lo trae (p. ej. las de interior). No se calcula desde las rutas GPX (D18). | HU-07 | Decidido |
| Eficiencia aeróbica | Para una carrera comparable: velocidad media (m/min, calculada con la duración) / FC media (lpm), según Friel. Un valor mayor indica mejor forma: más velocidad con el mismo pulso. | HU-01, HU-09, HU-10 | Decidido |
| 10 km previsto | En una fecha d: para cada carrera válida para Riegel en la ventana de 42 días hasta d, T = T1 × (10 / D1)^1,06 (Riegel). Se toma el menor tiempo. Si no hay ninguna carrera válida, no hay predicción en esa fecha. Válida = dentro del rango de Riegel y de al menos 2 km (D11). | HU-01, HU-09, HU-10 | Decidido |
| Parámetros (configurable) | Umbrales y ventanas (80 %, 20 min, 42 días, mínimos de la mejora, exponente 1,06 y los 2 km de D11) son constantes en un único módulo de configuración; solo los cambia el desarrollador y las funciones los reciben como parámetro (para probarlos con pytest). Es un RNF de mantenibilidad, no algo que el corredor configure. | HU-01, HU-09 · RNF-01 | Decidido |
| Puntos de las gráficas de evolución | Km por semana: una barra por semana natural. Ritmo medio semanal: un valor por semana natural. Eficiencia aeróbica: un punto por cada carrera comparable. 10 km previsto: un punto por cada fecha con carrera, calculado con la ventana de 42 días hasta esa fecha. | HU-01, HU-10 | Decidido |
| Carrera válida (exterior / interior) | Carrera del reloj = `Workout` de tipo Running cuyo `device` contiene «Apple Watch» (fuera las de cinta conectada, `device` = Technogym). Se marca `en_interior` con el `MetadataEntry` `HKIndoorWorkout`. Métricas de **rendimiento** (eficiencia, 10 km previsto, mejora del ranking, ritmo medio semanal, modelo predictivo): solo exterior. Métricas de **volumen y carga** (km por semana, TRIMP, ACWR): exterior + interior. Las cifras de cada grupo las da el notebook (P10). | HU-01, 02, 05, 07, 09, 10 · O3 | Decidido (D10, ADR 0007) |
