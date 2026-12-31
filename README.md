# Tablero OWD · Operador logístico

OWD de almacén del CD Villavicencio. Página: https://cpedrazapa-boop.github.io/tablero-ol/

**Datos.** `.github/workflows/arvolution.yml` descarga el reporte OWD de Arvolution cada 15 min (5:00 a. m. a 10:00 p. m.) y guarda solo los procesos de almacén de Villavicencio en `data/`. Necesita los secretos `ARVOLUTION_EMAIL` y `ARVOLUTION_PASSWORD`. No editar `data/` a mano.

**Metas del mes.** `asignacion/asignacion_ol.xlsx`:

- Hoja `METAS`: NOMBRE · PROCESO A CARGO · ASIGNADAS · MES · AÑO · CD (formato de "Calendarización OWD").
- Hoja `PERSONAS` (opcional): MES · AÑO · CD · LÍDER · PROCESO · PERSONA · CARGO.

Cada mes se agregan filas; no se borran las anteriores. El repositorio es público: nunca subir cédulas, salarios, teléfonos ni PIN.

**Cambios en `index.html`.** Subir el valor de `APP_VER` para que las pantallas abiertas se recarguen solas.
