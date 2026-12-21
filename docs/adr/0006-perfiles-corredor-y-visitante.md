# ADR 0006 — Perfiles: un corredor por instalación, identificado por configuración, y un módulo de consultas públicas para el visitante

- Estado: aceptada
- Fecha: 21/12/2026
- Relacionada: T1 y T2 (perfiles y sin autenticación), D1, D3, D8 y D20 (`docs/decisiones.md`);
  ADR 0008 (modelo de datos); HU-09, HU-10 y HU-11 (`docs/requisitos.md`); RNF-02 y RNF-06.

## Contexto

El tutor fijó dos perfiles, corredor y visitante, sin entrenador (T1), y una aplicación sin
autenticación (T2). Las historias piden, además:

- El corredor ve todos sus datos, incluidos la FC, el TRIMP, el ACWR y su perfil (HU-01, HU-02).
- El visitante ve el ranking y la ficha de los corredores que comparten, pero nunca FC, TRIMP, ACWR ni
  datos del perfil (D1; HU-10, criterio 2). Sí ve la eficiencia aeróbica, aunque se calcule con la FC
  media (D8).
- Solo aparece en el ranking quien tiene un consentimiento vigente, y retirarlo surte efecto al
  momento (D8; HU-11).
- Hay varios corredores: el autor, con datos reales, y corredores simulados para las vistas (D3).

Sin inicio de sesión quedan tres preguntas técnicas: cómo sabe la aplicación de quién es la zona
privada, cómo distingue la base de datos a ese corredor de los simulados y en qué parte del código se
garantiza que el visitante no ve lo privado.

## Decisión

1. **Un corredor por instalación.** La aplicación se ejecuta en local (RNF-06): cada corredor la
   instala en su propio ordenador e importa su exportación. La zona privada es siempre la de ese
   corredor, al que se llama *propietario*, sin elegir corredor. Los corredores simulados (D3) solo se ven desde la zona
   pública: en el ranking y en su ficha.
2. **El propietario se identifica con una constante de configuración** (`OWNER_RUNNER_ID`), en el mismo
   módulo que el resto de parámetros (RNF-01). La importación desde la aplicación (HU-05) siempre
   guarda las carreras en ese corredor. Los corredores simulados se cargan con un script, como
   corredores más (ADR 0008), y nunca son el propietario.
3. **Un módulo de consultas públicas.** Las páginas del visitante solo obtienen datos a través de un
   módulo propio. Ese módulo:
   - devuelve solo corredores con un consentimiento vigente (ADR 0008);
   - devuelve solo las métricas públicas: km por semana, ritmo medio semanal, 10 km previsto,
     eficiencia aeróbica y mejora, además de la fecha, la distancia y la duración de cada carrera
     (HU-10);
   - nunca devuelve FC, TRIMP, ACWR ni datos del perfil (D1).

   La eficiencia aeróbica se calcula dentro del módulo con la FC media, como el resto de métricas, en
   pandas (ADR 0008), y solo sale el resultado.

## Alternativas descartadas

- **Selector de corredor en la zona privada.** Permite enseñar la zona privada de cualquier corredor
  en la demo, pero sin inicio de sesión (T2) cualquiera podría ver la FC de otro. Esto contradice D1 y
  RNF-02.
- **Corredor en la dirección** (p. ej. `/corredor/3`). Tiene el mismo problema que el selector, solo
  que menos visible.
- **Columna `is_owner` en `RUNNER`.** Deja el dato en la base de datos, pero cambia el modelo E-R y
  obliga a superar parte de la ADR 0008 para guardar algo que no varía en una instalación.
- **Corredores simulados en otra base de datos.** Separa del todo los datos reales de los simulados,
  pero el ranking tendría que leer de dos bases y mezclar los corredores en el código.
- **Vistas SQL sin columnas de FC.** Protegen en la base de datos, pero la eficiencia aeróbica es
  pública y necesita la FC media. Habría que calcularla en SQL, en contra de calcular las métricas en
  pandas al consultar (ADR 0008).
- **Filtrar en cada *callback* de Dash.** Es lo más rápido de escribir, pero cada página pública tiene
  que acordarse de filtrar. Un *callback* olvidado mostraría la FC, y no hay un único punto que se
  pueda probar.

## Consecuencias

- La zona privada no necesita guardar qué corredor está activo: es siempre `OWNER_RUNNER_ID`.
- El modelo de datos de la ADR 0008 no cambia.
- El script de datos simulados no puede escribir en `OWNER_RUNNER_ID`; es una comprobación para
  pytest.
- El módulo de consultas públicas es el único punto que decide qué es público. Se prueba con pytest:
  ningún resultado contiene columnas de FC, TRIMP, ACWR ni del perfil, y un corredor sin consentimiento
  vigente no aparece.
- Las páginas del visitante no importan las funciones de la zona privada.
- La demo de la zona privada solo puede enseñar los datos del propietario. Los corredores simulados no tienen
  zona privada que enseñar.
- Si en el futuro hubiera inicio de sesión, cambiarían los puntos 1 y 2, pero no el módulo de
  consultas públicas.
