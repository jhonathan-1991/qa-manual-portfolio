# Reportes de Defectos (Bug Reports)

## Plantilla
- **ID:** BUG-XX
- **Título:** Resumen corto del fallo
- **Severidad:** Baja / Media / Alta / Crítica
- **Precondición:** Estado previo necesario
- **Pasos para reproducir:**
  1. Paso 1
  2. Paso 2
- **Resultado actual:** Qué ocurrió realmente
- **Resultado esperado:** Qué debió ocurrir
- **Evidencia:** Captura o log

## Ejemplo
- **ID:** BUG-01
- **Título:** Paginación permite valores negativos en el parámetro `limit`
- **Severidad:** Media
- **Precondición:** API en ejecución en entorno local
- **Pasos para reproducir:**
  1. Enviar petición GET al listado de facturas con `limit=-1`.
- **Resultado actual:** La API devuelve error 500 o lista sin filtrar.
- **Resultado esperado:** Debe responder código 400 o 422 indicando que el límite debe ser mayor a 0.