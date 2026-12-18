# business-workflow-automation

business-workflow-automation

Proyecto de demostración de automatización de negocios mediantes de software e inteligencia artificial, por ahora solo será una prueba.

## Resumen

Demo de automatización de captación de leads: un formulario recibe datos, una API los valida y guarda, se sincronizan con un CRM o webhook externo, se envía una notificación y un panel mínimo permite ver el estado del flujo.

**No es un producto comercial completo.** Es una prueba reproducible de que puedo conectar un proceso de negocio de extremo a extremo.

## Objetivo

Demostrar que puedo automatizar un proceso comercial completo con Node.js, TypeScript, PostgreSQL e integraciones, incluyendo manejo de errores y documentación.

## Problema empresarial

Una pequeña empresa recibe leads por un formulario, pero alguien tiene que copiarlos a una hoja de cálculo o al CRM y avisar al equipo. El proceso se retrasa, se duplican datos y algunos leads se pierden.

**Resultado esperado:** el lead se registra una sola vez, se sincroniza automáticamente y el equipo recibe una notificación; si algo falla, queda un registro visible para reintentar.

## Cliente al que podría interesarle

- Pequeña empresa digital que recibe consultas por formulario.
- Agencia que gestiona leads de varios clientes.
- Negocio de servicios que necesita respuesta rápida a solicitudes.
- Startup pequeña que aún no tiene un equipo backend.

## Funcionalidades

- Formulario público de captación.
- Validación de datos en el servidor.
- Persistencia en PostgreSQL.
- Prevención o tratamiento de duplicados.
- Sincronización con un CRM o endpoint externo.
- Notificación interna por correo o mensajería.
- Registro de eventos y errores de integración.
- Reintento manual de una sincronización fallida.
- Panel administrativo mínimo: lista de leads y estado.
- Documentación de instalación y uso.

## Stack

| Capa | Tecnología | Uso |
|---|---|---|
| Lenguaje | TypeScript | Tipado del backend. |
| Runtime | Node.js | Servicio HTTP. |
| Framework | Fastify | API y formulario/panel simple. |
| Base de datos | PostgreSQL | Leads, eventos y estados. |
| Acceso a datos | Drizzle ORM | Esquema y consultas. |
| Validación | JSON Schema de Fastify | Validar entradas. |
| Integración | Webhook/API externa | CRM o endpoint de prueba. |
| Notificaciones | Proveedor de correo transaccional | Aviso al equipo. |
| Pruebas | Vitest | Caminos críticos. |
| Despliegue | Railway u otro proveedor simple | Demo pública. |
| Frontend | HTML/JS simple o React mínimo | Panel administrativo. |

## Arquitectura propuesta

```text
Formulario web
     |
     v
Fastify API  --->  PostgreSQL
     |                 |
     |                 +--> leads
     |                 +--> integration_events
     |                 +--> notifications
     |
     +--> Adaptador CRM / webhook externo
     |
     +--> Adaptador de correo
     |
     v
Panel administrativo (consulta y reintento)
```

### Componentes

| Componente | Responsabilidad |
|---|---|
| Formulario | Capturar datos mínimos y enviar al API. |
| API | Validar, guardar y coordinar el flujo. |
| Base de datos | Guardar lead, estado de sincronización y eventos. |
| Adaptador CRM | Enviar el lead al sistema externo. |
| Adaptador de notificación | Avisar al equipo. |
| Panel | Mostrar leads y permitir reintentar fallos. |
| Worker o tarea interna | Procesar sincronizaciones y reintentos. |

### Flujo principal

1. El usuario envía el formulario.
1. La API valida el payload.
1. Se guarda el lead con estado `pending`.
1. Se intenta sincronizar con el CRM/webhook.
1. Si funciona, el estado pasa a `synced` y se registra el evento.
1. Si falla, el estado pasa a `failed`, se registra el error y se permite reintento.
1. Se envía la notificación interna.
1. El panel muestra el resultado.

## Pasos de implementación

1. Definir el escenario y los datos del formulario.
1. Crear el repositorio y la estructura del proyecto.
1. Configurar TypeScript, Fastify y variables de entorno.
1. Diseñar el esquema de base de datos y las migraciones.
1. Implementar el endpoint de creación de leads con validación.
1. Implementar la consulta y el panel mínimo.
1. Crear el adaptador de CRM/webhook con timeout y manejo de errores.
1. Crear el adaptador de notificaciones.
1. Implementar reintento y registro de eventos.
1. Escribir pruebas de los caminos críticos.
1. Documentar instalación, variables y flujo.
1. Desplegar una demo con datos ficticios.
1. Grabar un video de 2–4 minutos.
1. Publicar el README en inglés.

## Criterios de aceptación

- [ ] Un formulario válido crea un lead en PostgreSQL.
- [ ] Un formulario inválido devuelve un error claro y no guarda datos.
- [ ] Un lead duplicado se detecta o se trata según una regla documentada.
- [ ] La sincronización exitosa se registra y actualiza el estado.
- [ ] Una falla de integración no pierde el lead y queda registrada.
- [ ] El reintento manual funciona o está claramente documentado.
- [ ] La notificación se envía cuando el flujo termina.
- [ ] El panel muestra leads y estados.
- [ ] Existen pruebas para creación, validación y fallo de integración.
- [ ] El README explica cómo ejecutar el proyecto.
- [ ] La demo usa datos ficticios.
- [ ] El video muestra el flujo completo.

## Qué demuestra a un cliente potencial

- Que puedo diseñar un flujo de negocio, no solo escribir endpoints.
- Que entiendo validación, persistencia, integraciones y errores.
- Que puedo entregar una solución documentada y reproducible.
- Que puedo explicar el antes y el después en lenguaje de negocio.

## Posibles mejoras futuras

- Autenticación para el panel.
- Múltiples formularios o clientes.
- Reintentos automáticos con backoff.
- Cola de trabajos para integraciones lentas.
- Panel con filtros y búsqueda.
- Métricas de conversión de leads.
- Integración con un CRM real.
- Alertas de fallos recurrentes.
- Docker para reproducibilidad.

No implementar estas mejoras antes de usar la demo para vender.

## Estado del proyecto

**Estado:** `not-started`.

No hay repositorio, demo ni código todavía. Actualizar esta sección solo cuando exista evidencia.

## Checklist de tareas

### Definición

- [ ] Elegir el escenario de negocio y el cliente tipo.
- [ ] Definir los campos del formulario.
- [ ] Definir la regla de duplicados.
- [ ] Definir el contrato del CRM/webhook.

### Construcción

- [ ] Crear repositorio y README inicial.
- [ ] Configurar TypeScript y Fastify.
- [ ] Configurar PostgreSQL y Drizzle.
- [ ] Crear migraciones.
- [ ] Implementar endpoint de leads.
- [ ] Implementar panel mínimo.
- [ ] Implementar integración externa.
- [ ] Implementar notificaciones.
- [ ] Implementar registro de eventos y reintento.

### Calidad

- [ ] Escribir pruebas con Vitest.
- [ ] Revisar manejo de errores.
- [ ] Revisar secretos y variables de entorno.
- [ ] Verificar criterios de aceptación.
