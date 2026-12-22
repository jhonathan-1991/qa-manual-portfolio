# Casos de Prueba Manuales

| ID | Módulo | Escenario | Precondición | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|---|---|
| TC-01 | Consulta | Listar todas las facturas | API en ejecución con datos de prueba | Enviar petición GET al endpoint de facturas | Responde código 200 y devuelve la lista en formato JSON | Pendiente |
| TC-02 | Filtros | Filtrar por estado (ej. pagada/pendiente) | Existen facturas pagadas y pendientes | Enviar petición GET con parámetro de filtro por estado | Solo se muestran las facturas que coinciden con el estado | Pendiente |
| TC-03 | Paginación | Limitar resultados por página | Existen más de 5 facturas registradas | Enviar petición GET con límite y desplazamiento (page/limit) | Devuelve únicamente la cantidad de registros solicitada | Pendiente |
| TC-04 | Ordenamiento | Ordenar facturas por fecha o monto | Existen varias facturas con fechas/montos distintos | Enviar petición GET con parámetro de ordenamiento | Los registros llegan ordenados según el criterio elegido | Pendiente |
| TC-05 | Validación | Consultar factura inexistente | API en ejecución | Enviar petición GET con un ID que no existe | Responde código 404 con mensaje de error claro | Pendiente |