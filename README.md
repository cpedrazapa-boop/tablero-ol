# Tablero OWD · Operador logístico

OWD de almacén del CD Villavicencio. Página: https://cpedrazapa-boop.github.io/tablero-ol/

**Datos.** La página lee el reporte OWD que descarga cada 15 min el repositorio `tablero-uc` y muestra solo los procesos de almacén de Villavicencio. Aquí no hay claves ni procesos automáticos. Si `tablero-uc` se pausa, cambia de nombre o se vuelve privado, este tablero deja de actualizarse.

**Metas del mes.** `asignacion/asignacion_ol.xlsx`:

- Hoja `METAS`: NOMBRE · PROCESO A CARGO · ASIGNADAS · MES · AÑO · CD (formato de "Calendarización OWD").
- Hoja `PERSONAS` (opcional): MES · AÑO · CD · LÍDER · PROCESO · PERSONA · CARGO · SEMANA.

Cada mes se agregan filas; no se borran las anteriores. El repositorio es público: nunca subir cédulas, salarios, teléfonos ni PIN.

**Cambios en `index.html`.** Subir el valor de `APP_VER` para que las pantallas abiertas se recarguen solas.
