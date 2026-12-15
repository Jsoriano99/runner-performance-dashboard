# Requisitos

Historias de usuario (HU), requisitos funcionales (RF) y no funcionales (RNF) del sistema. Los
términos están definidos en `docs/glosario.md` y las decisiones citadas (Dn, Tn), en
`docs/decisiones.md`. El modelo de datos que los soporta es el de la ADR 0008
(`docs/adr/0008-modelo-de-datos.md`). El tablero de Miro es su apoyo visual: si no coinciden, manda
este fichero (ver `AGENTS.md`, «Fuente de verdad»).

- Formato de una HU: «Como [actor] quiero [qué] para [para qué]».
- Criterios de aceptación: «Dado…, cuando…, entonces…». Cada uno se podrá convertir en una prueba.
- Actores: **corredor** (importa sus carreras, ve sus métricas y decide si comparte) y **visitante**
  (sin cuenta; ve el ranking y la ficha de quien comparte, no aporta datos). Sin entrenador (T1).
- Prioridad MoSCoW. Todas las HU y los requisitos vigentes son **Must**.

## Historias de usuario

### HU-01 · Evolución del corredor (O2, O3)

Como corredor quiero ver la evolución de mi eficiencia aeróbica, mis km por semana, mi ritmo medio
semanal y mi 10 km previsto para saber si estoy mejorando.

1. Dadas mis carreras importadas, cuando abro la vista de evolución, entonces veo cuatro gráficas en el
   tiempo: eficiencia aeróbica, km por semana, ritmo medio semanal y 10 km previsto (glosario: puntos de
   las gráficas de evolución; D19).
2. La eficiencia, el ritmo medio semanal y el 10 km previsto solo usan carreras de exterior; los km por
   semana, exterior e interior (glosario: carrera válida; D10).
3. La eficiencia solo usa carreras comparables (glosario); una carrera no comparable no aparece en la
   eficiencia, pero sí cuenta en los km por semana.
4. En una fecha sin ninguna carrera válida para Riegel en su ventana de 42 días, no se muestra 10 km
   previsto (glosario: 10 km previsto).
5. Si no tengo FC máxima registrada, la gráfica de eficiencia indica que falta ese dato, con acceso a
   completarlo (HU-02).

### HU-02 · Perfil y FC en reposo (O2)

Como corredor quiero tener registrados mi FC máxima y mi sexo, y que mi FC en reposo se tome de mis
datos, para que mi carga (TRIMP) y mi eficiencia se calculen con mis valores reales.

1. Dado mi perfil, cuando lo abro, entonces puedo indicar mi FC máxima y mi sexo (hombre / mujer); se
   sugiere la FC máxima más alta registrada en mis carreras (P3), que puedo confirmar o cambiar.
2. La FC en reposo no se escribe a mano: llega con la importación (HU-05), y cada carrera usa la última
   medición anterior a su inicio, con 7 días de antigüedad como máximo (glosario: FC en reposo; D17).
3. Cuando cambio la FC máxima o el sexo, el TRIMP, el ACWR y las carreras comparables de HU-01 cambian
   para todo el histórico, porque se calculan al consultar (ADR 0008).
4. Si falta la FC máxima, no se calculan ni la eficiencia ni el TRIMP; si falta el sexo, no se calcula
   el TRIMP. En ambos casos se muestra un aviso con acceso a completar el dato.
5. La carga se mide con TRIMP, no con km (D17). Una carrera sin FC media o sin FC en reposo válida no
   suma carga, y donde se muestre la carga se indica cuántas son.

### HU-05 · Importar la exportación de Apple Health (O1)

Como corredor quiero importar la exportación de Apple Health para tener mis carreras en el dashboard sin
introducirlas a mano.

1. Dado que he dejado la exportación (.zip) en la carpeta de entrada (glosario: importación), cuando
   pulso «Importar», entonces se añaden mis carreras válidas y mis mediciones de FC en reposo, y se
   muestra cuántas carreras se han añadido.
2. Solo son válidas las carreras del Apple Watch (glosario: carrera válida): las de otras apps y las de
   cinta conectada se ignoran (D13, D10). Las válidas entran todas, también las cortas: cada métrica
   aplica su propio filtro (D14).
3. Dado que ya importé antes, cuando importo una exportación posterior, entonces solo se añaden las
   carreras y mediciones nuevas (glosario: carrera duplicada).
4. Dado un archivo que no es una exportación válida, o la carpeta vacía, cuando pulso «Importar»,
   entonces se muestra un error y no se modifica ningún dato.
5. Si la importación falla a mitad, no se guarda nada: todo o nada.

### HU-07 · Mis carreras y su resumen (O1)

Como corredor quiero ver mis carreras y el resumen de cada una (distancia, duración, ritmo medio, FC
media y desnivel positivo) para saber cómo fue de un vistazo.

1. Dadas mis carreras importadas, cuando abro «Mis carreras», entonces veo la lista, de la más reciente a
   la más antigua, con fecha (hora local, D16), distancia, duración y si fue de exterior o de interior.
2. Cuando abro una, veo su distancia, su duración (glosario), su ritmo medio (duración / distancia), su
   FC media y su desnivel positivo (glosario).
3. Un dato que la carrera no trae (la FC media, o el desnivel, p. ej. en las de interior) indica «sin
   dato» y el resto se muestra igual (D18, RNF-03).

### HU-09 · Ranking (O2, O5)

Como visitante quiero ver un ranking de los corredores que comparten sus datos, por nivel actual y por
mejora reciente, para comparar quién rinde más y quién está progresando más.

1. Dado que hay corredores que comparten (HU-11), cuando abro el ranking, entonces veo solo a esos
   corredores, con su nombre en el ranking, su 10 km previsto actual, la mejora del 10 km y la mejora
   de la eficiencia aeróbica (glosario: mejora %), ordenados de entrada por 10 km previsto, del más
   rápido al más lento.
2. Cuando pulso una columna, el ranking se ordena por ella.
3. Si un corredor no tiene 10 km previsto actual (ninguna carrera válida en los últimos 42 días) o no
   llega al mínimo de carreras de una ventana (glosario: mejora %), esa celda indica «sin datos
   suficientes» y el corredor queda al final al ordenar por ella.
4. Si ningún corredor comparte, se muestra un mensaje que lo indica en lugar de una tabla vacía.

### HU-10 · Ficha pública de un corredor (O1, O5)

Como visitante quiero entrar en un corredor del ranking y ver su progreso para entender cómo ha
evolucionado.

1. Dado un corredor que comparte sus datos, cuando lo abro desde el ranking, entonces veo la evolución de
   sus km por semana, su ritmo medio semanal, su 10 km previsto y su eficiencia aeróbica, con los mismos
   filtros y puntos que HU-01, y sus carreras con fecha, distancia y duración.
2. No veo FC, TRIMP/ACWR ni datos del perfil (D1).
3. Si intento abrir un corredor que no comparte sus datos, no se muestra nada suyo.

### HU-11 · Compartir mi progreso (O5)

Como corredor quiero decidir si comparto públicamente mi progreso para aparecer en el ranking solo si
quiero.

1. Por defecto no comparto: el interruptor «Compartir mi progreso» de mi perfil está apagado (D8).
2. Dado que no comparto, cuando activo el interruptor, entonces se abre una ventana que dice qué se
   comparte (incluida la eficiencia aeróbica, derivada de la FC), qué no, quién lo ve y cómo retirarlo,
   con un campo para el nombre con el que apareceré y una casilla sin marcar (D20).
3. El botón «Compartir» solo se activa con el nombre escrito y la casilla marcada; al confirmar, se
   guarda el consentimiento con su fecha y la versión del texto, y aparezco en el ranking (D8).
4. Cuando apago el interruptor, dejo de aparecer en el ranking y en la ficha pública al momento, sin más
   pasos, y se guarda la fecha de retirada (ADR 0008).

### Pendientes de la respuesta del tutor

- **HU de avisos de carga** (O2, PA-3): alertas y recomendaciones sencillas (T4). Falta fijar el
  umbral del ACWR.
- **HU de predicción** (O3, PA-4): depende del enfoque del módulo predictivo (T5, en «Pendientes de
  respaldo»).

### Fuera del alcance

| HU | Qué era | Motivo |
| --- | --- | --- |
| HU-03, HU-04 | Vistas del entrenador (grupos y avisos) | Descartadas: sin perfil de entrenador (T1) |
| HU-06 | Sincronización automática de cada carrera nueva | Trabajo futuro (D2: Could); sería un adaptador nuevo (ADR 0004) |
| HU-08 | Gráfica por km con selector de métrica | Trabajo futuro: necesita las rutas GPS (D9) |

## Requisitos funcionales

Lo que hace el sistema. Cada RF nace de al menos una HU, cuyos criterios lo detallan.

| ID | Descripción | HU | Objetivo |
| --- | --- | --- | --- |
| RF-01 | Importar la exportación de Apple Health: carreras válidas y mediciones de FC en reposo, sin duplicados y todo o nada (D2, D13, ADR 0007) | HU-05, HU-02 | O1, O5 |
| RF-02 | Guardar el perfil del corredor: FC máxima (con la más alta registrada como sugerencia) y sexo | HU-02 | O2 |
| RF-03 | Calcular al consultar las métricas del glosario: eficiencia aeróbica, km por semana, ritmo medio semanal, 10 km previsto, TRIMP, ACWR y mejora % (ADR 0008) | HU-01, HU-02, HU-09, HU-10 | O2, O3 |
| RF-04 | Mostrar la evolución del corredor en cuatro gráficas (D4, D19) | HU-01 | O1, O2 |
| RF-05 | Listar las carreras del corredor y mostrar el resumen de una (D18) | HU-07 | O1 |
| RF-06 | Mostrar el ranking de los corredores que comparten, ordenable por nivel actual y por mejora (D7) | HU-09 | O5 |
| RF-07 | Mostrar la ficha pública de un corredor que comparte (D1) | HU-10 | O1, O5 |
| RF-08 | Dar y retirar el consentimiento para compartir, con su historial y el nombre en el ranking (D8, D20) | HU-11 | O5 |

## Requisitos no funcionales

Cómo lo hace. Cada RNF cita la decisión que lo respalda.

| ID | Descripción | HU | Objetivo |
| --- | --- | --- | --- |
| RNF-01 | Mantenibilidad: todos los umbrales y ventanas de cálculo se definen en un único módulo de configuración y las funciones los reciben como parámetro, para probarlos con pytest (glosario: parámetros) | HU-01, HU-02, HU-09 | O2, O3 |
| RNF-02 | Privacidad: los datos de salud no salen del equipo; el visitante nunca ve FC, TRIMP, ACWR ni el perfil; solo se comparte con un consentimiento vigente (D1, D8; RGPD art. 9) | HU-10, HU-11 | O5 |
| RNF-03 | Integridad: un dato que falta se guarda vacío y se muestra como «sin dato», nunca como 0 (D14, ADR 0008) | HU-01, HU-02, HU-05, HU-07, HU-09 | O5 |
| RNF-04 | Usabilidad: cada métrica lleva una explicación breve en lenguaje sencillo, para un usuario con poca soltura con los datos (fichas persona de Miro) | HU-01, HU-07, HU-09, HU-10 | O4 |
| RNF-05 | Rendimiento: la exportación (~1 GB) se lee en streaming, sin cargarla entera en memoria (ADR 0004, ADR 0007) | HU-05 | O1 |
| RNF-06 | Despliegue: aplicación local, sin autenticación ni Docker; el visitante entra sin cuenta (T2) | HU-09, HU-10, HU-11 | O1 |
