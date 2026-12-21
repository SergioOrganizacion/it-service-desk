# Tareas

## US-01 — Crear incidencias

- [ ] T-01. Definir el esquema SQLite de `tickets`.
- [ ] T-02. Configurar `TICKET_DB` para que las pruebas puedan aislar su base temporal.
- [ ] T-03. Implementar `POST /tickets`.
- [ ] T-04. Validar `title` entre 1 y 120 caracteres y rechazar blancos solos.
- [ ] T-05. Validar `description` entre 1 y 1000 caracteres y rechazar blancos solos.
- [ ] T-06. Validar `priority` entre `low`, `medium` y `high`.
- [ ] T-07. Verificar respuesta `201`, identificador generado y estado inicial `open`.
- [ ] T-08. Verificar que entradas inválidas devuelven `422` sin crear registros.

## US-02 — Consultar incidencias

- [ ] T-09. Implementar `GET /tickets`.
- [ ] T-10. Verificar la respuesta vacía `200` cuando no existen tickets.
- [ ] T-11. Verificar que el listado contiene exactamente los registros persistidos.
- [ ] T-12. Implementar `GET /tickets/{id}`.
- [ ] T-13. Verificar respuesta `200` para un identificador existente.
- [ ] T-14. Verificar respuesta `404` para un identificador inexistente.
- [ ] T-15. Verificar respuesta `422` para un identificador no entero.

## US-03 — Cambiar estado y auditar

- [ ] T-16. Definir el esquema SQLite de auditoría de estados.
- [ ] T-17. Implementar `PATCH /tickets/{id}/status`.
- [ ] T-18. Validar `status` entre `open`, `in_progress` y `resolved`.
- [ ] T-19. Verificar respuesta `200` y persistencia del estado nuevo.
- [ ] T-20. Verificar una única entrada de auditoría por cambio válido.
- [ ] T-21. Verificar respuesta `404` sin auditoría para tickets inexistentes.
- [ ] T-22. Verificar respuesta `422` para estados o cuerpos inválidos.
- [ ] T-23. Verificar atomicidad entre actualización de ticket y auditoría.

## Pruebas y seguridad

- [ ] T-24. Crear pruebas positivas y negativas de US-01 con base temporal.
- [ ] T-25. Crear pruebas positivas y negativas de US-02 con base temporal.
- [ ] T-26. Crear pruebas positivas y negativas de US-03 con base temporal.
- [ ] T-27. Ejecutar las pruebas existentes y comprobar la cobertura disponible.
- [ ] T-28. Revisar la aplicación contra SEC-01: validación, SQL parametrizado, secretos, PII, puertos y trazas.
