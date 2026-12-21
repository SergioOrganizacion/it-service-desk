# Especificación funcional y técnica

## Alcance

La API permite registrar, consultar y resolver incidencias ficticias de Contoso IT sin interfaz HTML.
Las prioridades válidas son `low`, `medium` y `high`.
La aplicación es una demostración local sin autenticación ni datos personales.

## Restricciones aplicables

- Validar todas las entradas antes de persistirlas.
- Usar SQLite y consultas parametrizadas.
- No almacenar PII ni secretos.
- No publicar puertos públicos.
- Devolver errores estructurados sin trazas internas.
- Exponer la interfaz interactiva en `/docs`.
- Registrar toda transición de estado en una tabla de auditoría.

## Modelo de datos

### Ticket

- `id`: identificador entero generado por SQLite.
- `title`: texto obligatorio de 1 a 120 caracteres, después de eliminar blancos al inicio y al final.
- `description`: texto obligatorio de 1 a 1000 caracteres, después de eliminar blancos al inicio y al final.
- `priority`: uno de `low`, `medium` o `high`.
- `status`: uno de `open`, `in_progress` o `resolved`.

`title` y `description` no deben contener solamente blancos.

### Audit

Cada cambio de estado debe almacenar al menos:

- `ticket_id`: identificador del ticket modificado.
- `old_status`: estado anterior.
- `new_status`: estado nuevo.
- `created_at`: fecha y hora de la transición.

## US-01 — Registrar una incidencia

**Como** miembro del equipo de TI,
**quiero** crear una incidencia,
**para** registrar un problema que debe resolverse.

### Contrato

- Método y ruta: `POST /tickets`.
- Cuerpo JSON:

```json
{
  "title": "Incidencia de ejemplo",
  "description": "Descripción de la incidencia",
  "priority": "medium"
}
```

- El estado inicial es siempre `open`.
- Respuesta exitosa: `201` con el registro completo creado.
- El registro devuelto contiene `id`, `title`, `description`, `priority` y `status`.

### Criterios de aceptación verificables

1. Dado un cuerpo válido, el servicio devuelve `201` y persiste un registro con `status: "open"`.
2. La respuesta contiene un `id` entero y los valores enviados normalizados por recorte de blancos.
3. Dado un `title` con menos de 1 carácter o más de 120 caracteres, el servicio devuelve `422`.
4. Dado un `title` compuesto solo por blancos, el servicio devuelve `422`.
5. Dada una `description` con menos de 1 carácter o más de 1000 caracteres, el servicio devuelve `422`.
6. Dada una `description` compuesta solo por blancos, el servicio devuelve `422`.
7. Dada una `priority` distinta de `low`, `medium` o `high`, el servicio devuelve `422`.
8. Dado un cuerpo JSON ausente, incompleto o con tipos incorrectos, el servicio devuelve `422`.
9. La validación rechazada no crea ningún registro persistido.

## US-02 — Consultar incidencias

**Como** miembro del equipo de TI,
**quiero** consultar todas las incidencias o una incidencia concreta,
**para** conocer el estado actual de los registros.

### Contrato

- Método y ruta: `GET /tickets`.
- Respuesta exitosa: `200` con una lista de registros completos.
- Método y ruta: `GET /tickets/{id}`.
- Respuesta existente: `200` con el registro solicitado.
- Respuesta inexistente: `404`.

### Criterios de aceptación verificables

1. Sin tickets, `GET /tickets` devuelve `200` y una lista vacía.
2. Con tickets persistidos, `GET /tickets` devuelve `200` y contiene exactamente los registros disponibles.
3. Cada elemento devuelto por `GET /tickets` contiene `id`, `title`, `description`, `priority` y `status`.
4. Dado un `id` existente, `GET /tickets/{id}` devuelve `200` y el registro correspondiente.
5. Dado un `id` inexistente, `GET /tickets/{id}` devuelve `404` sin exponer trazas.
6. Dado un `id` con formato no entero, el servicio devuelve `422`.

## US-03 — Cambiar el estado de una incidencia

**Como** miembro del equipo de TI,
**quiero** cambiar el estado de una incidencia,
**para** reflejar su avance hasta su resolución.

### Contrato

- Método y ruta: `PATCH /tickets/{id}/status`.
- Cuerpo JSON:

```json
{
  "status": "in_progress"
}
```

- Estados válidos: `open`, `in_progress` y `resolved`.
- Respuesta exitosa: `200` con el registro actualizado.
- Respuesta inexistente: `404`.

### Criterios de aceptación verificables

1. Dado un ticket existente y un estado válido, el servicio devuelve `200` y persiste el estado nuevo.
2. El cambio de estado registra exactamente una transición con `ticket_id`, `old_status`, `new_status` y `created_at`.
3. La actualización del ticket y su auditoría se realizan como una sola transacción.
4. Dado un `id` inexistente, el servicio devuelve `404` y no crea una entrada de auditoría.
5. Dado un estado distinto de `open`, `in_progress` o `resolved`, el servicio devuelve `422`.
6. Dado un cuerpo ausente, incompleto o con tipos incorrectos, el servicio devuelve `422`.
7. Dado un `id` con formato no entero, el servicio devuelve `422`.
8. Si falla la auditoría o la persistencia, ninguna parte del cambio queda aplicada.

## Fuera de alcance

- Interfaz HTML propia.
- Autenticación y autorización.
- Comentarios o adjuntos.
- Borrado de incidencias.
- Uso de datos personales.
- Despliegue público.


aprobada para el laboratorio 