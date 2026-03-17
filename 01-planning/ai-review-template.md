# Review Template 

---

## 1. Uso de librerías reales vs alucinaciones

Verificar que todas las dependencias, APIs y paquetes referenciados existen y se usan correctamente.

[ ] Cada librería o paquete mencionado en código/docs **existe** (nombre correcto en el ecosistema oficial: npm, PyPI, etc.).
[ ] **Versiones** indicadas son reales y compatibles con el stack del proyecto.
[ ]**APIs o métodos** usados (nombres de funciones, parámetros) coinciden con la documentación oficial actual.
[ ] No hay imports, tipos o módulos **inventados** (ej. paquetes que suenan reales pero no existen).
[ ] Dependencias están en el **manifest del proyecto** (package.json, requirements.txt, etc.) y son las aprobadas en el brief/restricciones.
[ ] Licencias de dependencias son **compatibles** con el proyecto.

---

## 2. Lógica de negocio validada en todos los escenarios

Comprobar que la lógica de negocio es correcta no solo en el camino feliz, sino en alternativas, errores y bordes.

[ ] **Camino feliz**: flujos principales se comportan según el brief y las reglas de negocio.
[ ] **Casos de error**: recursos inexistentes (404), sin permisos (403), validación fallida (400), servicios externos caídos (timeout, 5xx) manejados según restricciones del brief.
[ ] **Casos límite**: valores vacíos, nulos, listas vacías, strings muy largos, números negativos o cero donde aplique; fechas límite y zonas horarias.
[ ] **Transacciones y consistencia**: operaciones que modifican más de un recurso son atómicas o tienen rollback/compensación definida cuando aplica.
[ ] **Reglas de negocio críticas** (cálculos, permisos, validaciones) están implementadas y probadas; no hay lógica contradictoria con el brief.
[ ] Comportamiento en **concurrencia** (si aplica) considerado: doble submit, race conditions, locks o estrategia definida.

---

## 3. Riesgos de seguridad

Identificar vulnerabilidades y malas prácticas antes de desplegar.

[ ] **Entrada de usuario**: validación y sanitización; no confiar en datos del cliente (inyección SQL, XSS, comandos en shell, path traversal).
[ ] **Autenticación y autorización**: flujos de login/sesión seguros; permisos comprobados en cada operación sensible; no hay bypass por URL o parámetros manipulables.
[ ] **Secretos y credenciales**: no hay claves, tokens ni contraseñas en código ni en repositorio; uso de variables de entorno o gestor de secretos según brief.
[ ] **Logs y datos sensibles**: no se registran datos personales, credenciales ni información que viole la política de seguridad/compliance del brief.
[ ] **Comunicación**: HTTPS en todos los entornos; no exponer detalles internos en mensajes de error al cliente (solo genéricos; detalle en logs).
[ ] **Dependencias**: sin dependencias conocidas con vulnerabilidades críticas (revisar avisos de seguridad del ecosistema).
[ ] **Rate limiting y abuso**: endpoints públicos o sensibles protegidos según restricciones del proyecto.

---

## 4. Seguimiento fiel del brief, del plan y del protocolo según el stack

Confirmar que la entrega respeta alcance, restricciones y convenciones definidos.

[ ] **Alcance**: solo se ha construido lo acordado en el brief (ni menos ni más sin acuerdo); no hay features “extra” que desvíen el objetivo.
[ ] **Requerimientos técnicos**: lenguaje, runtime, framework y arquitectura coinciden con el brief (capas, patrones, convenciones de nombres y estructura).
[ ] **Stack**: librerías y herramientas son las del brief; no se introducen alternativas no aprobadas (ej. otro ORM, otro framework de front).
[ ] **Convenciones**: formato de API (REST, OpenAPI), formato de respuesta, manejo de errores y autenticación siguen lo definido en el brief.
[ ] **Restricciones**: principios (SOLID, clean architecture), tratamiento de excepciones, casos de borde y seguridad cumplen lo indicado en el brief.
[ ] **Plan / protocolo**: si había fases, tareas o Definition of Done, cada ítem relevante está cumplido o documentado como pendiente con justificación.
[ ] **Documentación**: README, arquitectura, despliegue y operación actualizados si el brief lo exige.

---

## 5. Resumen de la auditoría


| Aspecto                          | Estado (OK / Revisar / Bloqueante) | Comentarios |
| -------------------------------- | ---------------------------------- | ----------- |
| Librerías reales / alucinaciones |                                    |             |
| Lógica de negocio / escenarios   |                                    |             |
| Riesgos de seguridad             |                                    |             |
| Brief, plan y stack              |                                    |             |

---