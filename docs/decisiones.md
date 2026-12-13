# Decisiones

Registro corto de decisiones de alcance y de producto: una línea por decisión, con su fecha. Las
decisiones técnicas con alternativas reales tienen además su ADR en `docs/adr/`, que manda sobre este
fichero (ver `AGENTS.md`, «Fuente de verdad»). Los términos están en `docs/glosario.md`.

- **T*n***: preguntas resueltas por el tutor.
- **D*n***: decisiones tomadas por el autor.
- **Pendiente de respaldo**: la decisión está propuesta pero le falta un dato, una fuente o la
  respuesta del tutor. No se construye encima hasta cerrarla.

## Vigentes

| ID | Fecha | Decisión |
| --- | --- | --- |
| T1 | 19/11/2026 | Perfiles corredor y visitante, sin entrenador: HU-03 y HU-04 descartadas; se escriben historias del visitante. |
| T2 | 19/11/2026 | Sin autenticación ni Docker (ADR 0006, pendiente de redactar). |
| T3 | 19/11/2026 | Partir de las carreras reales y comprobar si bastan para el predictivo; datos simulados para el resto (encaja con D3). Falta definir el criterio de «suficiente». |
| T4 | 19/11/2026 | Alertas y recomendaciones sencillas, sin generar planes completos; entra en la historia de avisos (O2). |
| D1 | 17/11/2026 | El visitante solo ve rendimiento, sin FC; compartir es opcional y revocable. |
| D2 | 17/11/2026 | Importar la exportación completa sin duplicados (Must); sincronización automática (Could). |
| D3 | 17/11/2026 | Datos simulados solo para vistas y demo; O3 se valida solo con datos reales. |
| D4 | 17/11/2026 | HU-01: eficiencia aeróbica (solo carreras con FC media < 80 % de la FC máx. y ≥ 20 min), km por semana y 10 km previsto (Riegel, mejor de las últimas 6 semanas). |
| D5 | 17/11/2026 | ACWR solo como indicador descriptivo de picos de carga, no de lesión. |
| D6 | 17/11/2026 | Sin grupos ni especialidades de entrenador; sin FC por km (no hay datos). |
| D7 | 25/11/2026 | Dos rankings del visitante: nivel actual (10 km previsto) y mejora (10 km y eficiencia aeróbica), con ventanas móviles de 6 semanas frente a las 6 anteriores. |
| D8 | 25/11/2026 | Compartir = consentimiento explícito (RGPD art. 9): interruptor apagado por defecto, casilla sin marcar, se guarda fecha y versión del texto; retirar es igual de fácil. La eficiencia (derivada de FC) sí es pública. |
| D9 | 25/11/2026 | Sin rutas GPS: fuera el desnivel (HU-07) y la gráfica por km (HU-08, trabajo futuro). El adaptador no lee GPX. **Contradice el punto 3 de la ADR 0004 (rutas con gpxpy): hasta que la ADR 0007 la supere, manda la ADR 0004.** |

## Pendientes de respaldo

| ID | Fecha | Decisión propuesta | Qué falta |
| --- | --- | --- | --- |
| D10 | 27/11/2026 | Cinta conectada (Technogym) fuera. Rendimiento solo con carreras de exterior; volumen y carga (km/semana, TRIMP, ACWR) con exterior e interior. El 13/12 se planteó descartar también las de interior; no se adopta porque son unas 27 de 67 y, según el autor, están repartidas en el tiempo: quitarlas crearía picos de carga falsos. | Reproducir en el notebook (P10) las cifras de cada grupo y el reparto mensual de las de interior. Va a la ADR 0007. |
| D11 | 30/11/2026 | Se importan todas las carreras y cada métrica aplica su filtro. Filtro de entrada del 10 km previsto: carreras de al menos 5 km. El autor duda de este umbral, porque muchas de sus carreras rondan los 5 km sin llegar. | Investigación bibliográfica (¿qué distancia mínima o qué proporción entre la distancia de origen y la de destino usan quienes aplican Riegel?) y, en el notebook (P10), cuántas carreras de exterior caen entre 4 y 5 km y en cuántas fechas la ventana se queda sin predicción con el filtro y sin él. |
| D12 | 13/12/2026 | Retirar `fitparse` y `gpxpy`: la exportación no contiene ningún `.fit`, y las rutas `.gpx` quedan fuera por D9. | El recuento de ficheros por extensión en el notebook (§5) y la ADR 0007, que supera la ingesta de la ADR 0001 y el punto 3 de la ADR 0004. |
| D13 | 13/12/2026 | Fuente única: carreras del Apple Watch; las de adidas Running y otras apps se descartan. La ADR 0004 ya está aceptada; lo que falta es su respaldo reproducible (sección «Pendiente» de la ADR). | Reproducir en el notebook el inventario de la ADR 0004 (128 carreras, 42 de adidas, 17 solapes) y comparar, en las salidas registradas a la vez, la distancia, la duración y la FC de cada app (P11). |
