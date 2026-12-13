# Datos

Esta carpeta no se versiona (salvo este README): contiene datos personales de entrenamiento.

- `raw/apple_health/`: exportación de Apple Health descomprimida (`export.xml`, `export_cda.xml`, rutas `.gpx` y otros ficheros).
  Contiene datos de salud ajenos al TFG: nunca sale de esta carpeta (ADR 0004).
- `processed/`: datos limpios generados por el código.

Los datos de ejemplo para tests van en `tests/fixtures/`, anonimizados o sintéticos.
