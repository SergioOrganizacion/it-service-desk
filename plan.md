# Plan de entrega

## Orden de implementación

1. Definir el esquema SQLite y el aislamiento de base de datos de pruebas mediante `TICKET_DB`.
2. Implementar US-01: creación y validación de incidencias.
3. Implementar US-02: listado y consulta por identificador.
4. Añadir pruebas verificables de US-01 y US-02 con base temporal.
5. Implementar US-03: transición de estado y auditoría transaccional.
6. Ejecutar análisis de seguridad contra SEC-01.

## Decisiones

- La API usa Pydantic para validar JSON y tipos.
- SQLite usa consultas parametrizadas.
- Los errores de validación son `422`; los recursos inexistentes son `404`.
- No se implementa autenticación porque el contrato especifica una demostración local sin autenticación.
- La API no expone PII ni secretos.
- Swagger `/docs` es la única interfaz requerida.

## Estrategia de pruebas

- Las pruebas usan bases SQLite temporales.
- Cada historia tiene casos positivos y negativos.
- Los casos negativos cubren cuerpos incompletos o inválidos, formatos de identificador y recursos inexistentes.
- US-03 debe comprobar tanto el cambio persistido como el registro único de auditoría.
- El resultado final debe incluir ejecución de pruebas y, cuando esté disponible en el proyecto, cobertura.

## Criterio de finalización

- Las historias US-01 a US-03 cumplen todos sus criterios verificables.
- Los casos negativos devuelven códigos HTTP y cuerpos sin trazas internas.
- La transición de US-03 queda aplicada o revertida de forma íntegra.
- La implementación y las pruebas respetan las restricciones SEC-01.
