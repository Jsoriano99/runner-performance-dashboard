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
| T1 | 19/11/2026 | Perfiles corredor y visitante, sin entrenador: HU-03 y HU-04 descartadas; se escriben historias del visitante. **Cómo se implementan los perfiles sin autenticación (T2): ADR 0006.** |
| T2 | 19/11/2026 | Sin autenticación ni Docker (sin ADR: lo decidió el tutor y no hay alternativas técnicas que comparar). |
| T3 | 19/11/2026 | Partir de las carreras reales y comprobar si bastan para el predictivo; datos simulados para el resto (encaja con D3). Falta definir el criterio de «suficiente». **Cerrada (15/12/2026, según el autor):** el tutor da por suficientes las ~70 carreras del reloj. Con la exportación de 15/12/2026: 42 de exterior (rendimiento y predictivo) y 27 de interior (volumen y carga), más las que se registren hasta el cierre. |
| T4 | 19/11/2026 | Alertas y recomendaciones sencillas, sin generar planes completos; entra en la historia de avisos (O2). |
| T6 | 15/12/2026 | Plazo: el trabajo debe estar terminado en febrero de 2027; la defensa, posiblemente en junio de 2027. Sin fecha oficial cerrada. |
| D1 | 17/11/2026 | El visitante solo ve rendimiento, sin FC; compartir es opcional y revocable. |
| D2 | 17/11/2026 | Importar la exportación completa sin duplicados (Must); sincronización automática (Could). |
| D3 | 17/11/2026 | Datos simulados solo para vistas y demo; O3 se valida solo con datos reales. |
| D4 | 17/11/2026 | HU-01: eficiencia aeróbica (solo carreras con FC media < 80 % de la FC máx. y ≥ 20 min), km por semana y 10 km previsto (Riegel, mejor de las últimas 6 semanas). |
| D5 | 17/11/2026 | ACWR solo como indicador descriptivo de picos de carga, no de lesión. |
| D6 | 17/11/2026 | Sin grupos ni especialidades de entrenador; sin FC por km (no hay datos). |
| D7 | 25/11/2026 | Dos rankings del visitante: nivel actual (10 km previsto) y mejora (10 km y eficiencia aeróbica), con ventanas móviles de 6 semanas frente a las 6 anteriores. |
| D8 | 25/11/2026 | Compartir = consentimiento explícito (RGPD art. 9): interruptor apagado por defecto, casilla sin marcar, se guarda fecha y versión del texto; retirar es igual de fácil. La eficiencia (derivada de FC) sí es pública. |
| D9 | 25/11/2026 | Sin rutas GPS: fuera el desnivel (HU-07) y la gráfica por km (HU-08, trabajo futuro). El adaptador no lee GPX. **La ADR 0007 supera el punto 3 de la ADR 0004 (rutas con gpxpy).** **El desnivel lo supera D18.** |
| D10 | 27/11/2026 | Cinta conectada (Technogym) fuera. Rendimiento solo con carreras de exterior; volumen y carga (km/semana, TRIMP, ACWR) con exterior e interior. El 13/12 se planteó descartar también las de interior; no se adopta. Respaldo (notebook §7.2, P10, exportación de 15/12/2026): 42 de exterior y 27 de interior; las de interior aparecen en 14 de los 29 meses con carreras, y en 5 no hay ninguna de exterior. **ADR 0007.** |
| D11 | 15/12/2026 | Se importan todas las carreras y cada métrica aplica su filtro. Filtro de entrada del 10 km previsto: carreras de al menos **2 km** (además del rango de Riegel). Se descarta la propuesta inicial de 5 km (30/11/2026). Respaldo (notebook §7.2, P10, exportación de 15/12/2026): de 42 carreras de exterior, 9 tienen menos de 2 km y 29 menos de 5 km; de 38 fechas con carrera de exterior, quedan sin 10 km previsto 6 con 2 km y 17 con 5 km. Limitación para la memoria: desde una carrera corta, Riegel extrapola más lejos y la predicción es menos fiable. |
| D12 | 13/12/2026 | Retirar `fitparse` y `gpxpy`: la exportación no contiene ningún `.fit`, y las rutas `.gpx` no se leen (D9; el desnivel sale de un metadato, D18). Respaldo (notebook §5, P0; exportaciones de 11/2026 y 15/12/2026): solo `.xml`, `.gpx` y `.csv`. **ADR 0007.** |
| D13 | 15/12/2026 | Fuente única: carreras del Apple Watch (ADR 0004); las de adidas Running y otras apps se descartan, porque miden con otros sensores y algoritmos y no traen FC. Respaldo (notebook §7.1–7.2, P2 y P11, exportación de 15/12/2026): 133 carreras, 73 del reloj (4 de cinta Technogym) y 45 de adidas; en los 19 solapes ninguna otra app trae FC y adidas difiere un 2,3 % de mediana en distancia (hasta un 508 % en algún caso). Se pierden a sabiendas 42 carreras registradas solo con otras apps (salidas solo con el móvil); se recoge como limitación en la memoria. |
| D14 | 15/12/2026 | No se excluye ninguna sesión al importar (D2): los filtros de cada métrica ya dejan fuera de las de rendimiento las sesiones muy cortas o de paseo (10 km previsto: ≥ 2 km y ≥ 3,5 min, D11; eficiencia: ≥ 20 min y solo exterior, D4 y D10). No se fija un ritmo máximo. Respaldo (notebook §7.5, exportación de 15/12/2026): el ritmo baja de forma gradual, sin un corte entre correr y andar; las sesiones lentas y largas de exterior tienen FC máx. de carrera (hasta 187 lpm) y, según el autor, son salidas reales con tramos andando, que deben contar. Las de paseo (p. ej. 0,2 km en 2,5 min, FC media 89 lpm) apenas suman volumen. |
| D15 | 15/12/2026 | La duración es el atributo `duration` de Apple Health tal cual; las pausas no se reconstruyen a partir de los `WorkoutEvent`. Respaldo (notebook §7.4, P7, exportación de 15/12/2026): en 61 de 69 carreras válidas `duration` = fin − inicio; en 8 es menor (de 0,3 a 22,7 min, mediana 1,7), y en ninguna mayor: Apple descuenta las pausas que registra el reloj. |
| D16 | 15/12/2026 | Las fechas se guardan en UTC y la semana natural se calcula en la hora local de cada carrera (metadato `HKTimeZone`). El desfase de las fechas del XML no sirve: es el del iPhone al exportar (todas las carreras salen con +0100, también las de verano). Respaldo (notebook §6 y §7.4, P9, exportación de 15/12/2026): las 69 carreras válidas traen `HKTimeZone` (`Europe/Madrid`); hoy ninguna cambia de día ni de semana, pero lo haría una carrera cerca de la medianoche de un domingo. |
| D17 | 15/12/2026 | HU-02 (2): la carga del ACWR se calcula con TRIMP de Banister, no con km. FC en reposo = la última medición del reloj (`RestingHeartRate`) anterior a la carrera, con 7 días de antigüedad como máximo. Las carreras sin TRIMP (sin FC media o sin FC en reposo válida) no suman carga y el dashboard avisa de cuántas son. Respaldo (notebook §8, P6, exportación de 15/12/2026): 795 mediciones (02/2023–12/2026, mediana 58 lpm); de 69 carreras válidas, 62 tienen FC en reposo de menos de 1 día y 68 de 7 días o menos; con TRIMP quedan 67 (1 sin FC media y 1 con la FC en reposo más antigua). |
| D18 | 15/12/2026 | Supera a D9 en el desnivel: HU-07 vuelve a mostrar el desnivel positivo de cada carrera, leído del metadato `HKElevationAscended` (texto «N cm», se guarda en metros), sin leer las rutas GPX. Si falta, «sin dato». La gráfica por km (HU-08) sigue fuera. Respaldo (exportación de 15/12/2026): lo traen 38 de 42 carreras de exterior, una sola vez por carrera y siempre en cm; las de interior no lo traen. |
| D19 | 15/12/2026 | HU-01 muestra también el ritmo medio semanal (solo exterior, como en HU-10): el corredor ve al menos lo mismo que un visitante de su ficha. Respaldo: revisión de las HU frente a las decisiones del notebook (antes solo lo veía el visitante). |
| D20 | 15/12/2026 | El nombre con el que el corredor aparece en el ranking (`display_name`, ADR 0008) lo escribe él al activar «Compartir» (HU-11); sin nombre no se puede compartir. Respaldo: la ADR 0008 lo guarda pero ninguna HU decía dónde se elige; elegirlo al compartir encaja con el consentimiento (D8). |

## Pendientes de respaldo

| ID | Fecha | Decisión propuesta | Qué falta |
| --- | --- | --- | --- |
| T5 | 15/12/2026 (registro) | Enfoque del módulo predictivo (O3): qué se predice, con qué modelo y con qué horizonte. De él dependen la historia de predicción y PA-4. | Investigarlo y enviar la pregunta al tutor (aún no enviada). |
