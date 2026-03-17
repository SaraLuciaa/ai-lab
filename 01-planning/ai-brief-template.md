# Technical Brief Template

---

## 1. Título del proyecto

**Descripción:** Nombre claro del proyecto que identifica la iniciativa o el producto a construir. Debe reflejar el alcance global (sistema, plataforma o producto), no una funcionalidad aislada.

**Ejemplos:**

- *Portal de pedidos B2B para distribuidores*
- *Sistema de gestión de reportes y analytics en tiempo real*
- *Plataforma de notificaciones multicanal (email, SMS, push)*
- *API pública de consulta de estado de envíos*

---

## 2. Contexto

**Descripción:** Se define **qué hay que construir** (alcance del proyecto), **en qué punto está el proyecto hoy** y **cuál es su objetivo**. Incluye el problema o la oportunidad de negocio, el estado actual de sistemas o procesos y el resultado esperado al cerrar el proyecto.

**Ejemplos:**

| Campo             | Ejemplo                                                                                                                                                  |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Qué hacer**     | Construir un portal donde los distribuidores consulten catálogo, hagan pedidos y sigan el estado de sus envíos, reemplazando el proceso actual por email. |
| **Dónde estamos** | Hoy los pedidos se reciben por correo y Excel; no hay visibilidad en tiempo real. Existe una API interna de inventario que podemos consumir.              |
| **Objetivo**      | Reducir errores de pedido, dar autoservicio a distribuidores y sentar la base para futuras integraciones (facturación, CRM).                             |

---

## 3. Requerimientos técnicos

**Descripción:** Especificaciones de tecnología, arquitectura, modelo de datos e integraciones que aplican a **todo el proyecto**. Define el stack, la estructura del sistema, las convenciones de diseño y las dependencias externas que el proyecto utilizará de forma consistente.

**Ejemplos:**

| Categoría                | Ejemplo                                                                                                                                                    |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Lenguaje / runtime**   | Backend: Python 3.11+. Frontend: TypeScript con React 18. Runtime en Node 20 LTS para servicios auxiliares.                                                |
| **Framework / stack**    | FastAPI para APIs; React + Vite para el portal. Cola de jobs con Celery + Redis.                                                                           |
| **Arquitectura**         | Backend por capas (API → aplicación → dominio → infraestructura). Frontend por feature modules. Comunicación entre servicios vía REST y eventos (Redis).  |
| **Modelo de datos**      | PostgreSQL como BD principal. Entidades core: `Organization`, `User`, `Order`, `OrderLine`, `Shipment`. Esquema versionado con migraciones (Alembic).      |
| **APIs / integraciones** | Integración con API de inventario existente (read-only). Envío de emails con servicio SMTP corporativo. Almacenamiento de archivos en S3 (bucket por env). |
| **Convenciones**         | API REST con OpenAPI 3.0. Formato de respuesta estándar `{ data, error, meta }`. Autenticación JWT; refresh tokens almacenados con rotación.               |

---

## 4. Restricciones

**Descripción:** Límites y reglas que aplican a **todo el proyecto**: principios de diseño (p. ej. SOLID), librerías permitidas o prohibidas, tratamiento de casos de borde y excepciones, y requisitos de seguridad o cumplimiento. Cualquier entrega del proyecto debe respetar estas restricciones.

**Ejemplos:**

| Tipo                       | Ejemplo                                                                                                                                                          |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Principios**             | SOLID y clean architecture: capas bien delimitadas, inyección de dependencias, sin lógica de negocio en controladores ni en scripts de infraestructura.         |
| **Librerías**              | Backend: dependencias aprobadas en el manifest del proyecto (FastAPI, SQLAlchemy, Pydantic, Celery, etc.). Evitar dependencias no mantenidas o con licencias no compatibles. |
| **Casos de borde**         | Recursos inexistentes → 404 con código de error estándar. Sin permisos → 403. Validación de entrada → 400 con mensajes claros. Rate limiting en endpoints públicos. |
| **Excepciones**            | Servicios externos: reintentos con backoff; fallos críticos registrados y no expuestos al cliente. Errores 5xx con mensaje genérico; detalle solo en logs.       |
| **Seguridad / compliance** | No loguear datos personales ni credenciales. HTTPS en todos los entornos. Secretos en variables de entorno o gestor de secretos; nunca en código. Cumplir política de retención de datos. |

---

## 5. Definition of Done (del proyecto)

**Descripción:** Criterios que definen cuándo el **proyecto** se considera cumplido y cerrable. Incluye alcance funcional (MVP o fases acordadas), calidad, documentación, despliegue y entrega. Cada ítem debe ser comprobable (entregables, revisión, aceptación).

**Ejemplos:**

- [ ] Alcance acordado (MVP / fases) implementado y aceptado por producto o negocio.
- [ ] Documentación del proyecto completa (README, arquitectura, despliegue, operación).
- [ ] Sistema desplegado en el ambiente objetivo y flujo end-to-end de aceptación ejecutado.
- [ ] Pruebas de aceptación ejecutadas (cobertura acordada, pipeline de CI en verde).

---