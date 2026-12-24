# Casos de uso — dxi-asistencia

Documento funcional y técnico de referencia sobre los escenarios reales que resuelve **dxi-asistencia**, desarrollado por **CORE-76 CONSULTING**.

> **Nota:** Este repositorio presenta únicamente arquitectura, documentación y evidencia visual. El código fuente es propietario y se mantiene en un repositorio privado.

---

## Resumen ejecutivo

| Necesidad de negocio | Mecanismo en dxi-asistencia | Resultado operativo |
|---|---|---|
| Eliminar suplantación y fotos de QR | QR dinámico TOTP + JWT `HttpOnly` + geocerca Haversine | Validación cero confianza en servidor (`403` ante suplantación) |
| Integrar sucursales con equipos distintos | ZKTeco (ADMS Push), Hikvision (Webhooks) y kiosco web | Operación centralizada sin desechar hardware existente |
| Controlar equipos presenciales, híbridos y en campo | Modalidades por empleado + GPS contra radio de sucursal | Trazabilidad uniforme sin frenar movilidad laboral |
| Respaldar inspecciones y auditorías en México | Bitácora STPS, horas extra LFT, expediente LFPDPPP y SHA-256 | Evidencia auditable con integridad verificable |
| Evitar privilegios excesivos en la operación | Matriz RBAC de 5 roles + canal Bot n8n (`137/137` pruebas) | Separación clara entre Admin, RH, Supervisión, Kiosco y Empleado |
| Alertar incidentes sin afectar el checaje | Patrón Transactional Outbox + worker Rust + n8n | Cero pérdida de alertas, deduplicación temporal y baja latencia |

---

## 1. Operación multi-sucursal con hardware heterogéneo

**Contexto:** Empresas con varias sucursales, clínicas, almacenes u oficinas donde conviven terminales biométricas de distintas marcas y sedes nuevas sin reloj checador físico.

**Cómo lo resuelve la plataforma:**
* **Integración unificada:** recibe eventos push de terminales **ZKTeco (ADMS)** y webhooks de **Hikvision** dentro del mismo flujo de dominio en Rust/Axum y PostgreSQL 17.
* **Despliegue ágil en nuevas sedes:** cualquier tablet o pantalla en recepción puede operar como kiosco mediante `kiosco.html` bajo una cuenta `KIOSCO` vinculada exclusivamente a su sucursal.
* **Supervisión de disponibilidad:** monitoreo TCP de terminales biométricas con registro del último latido para detectar equipos fuera de línea desde el panel administrativo.

**Roles participantes:** `ADMIN` (alta de terminales y diagnóstico TCP), `KIOSCO` (emisión de QR de su centro), `RH` y `SUPERVISOR` (monitoreo diario en tiempo real).

---

## 2. Prevención de suplantación ("checar por otro")

**Contexto:** Un código QR impreso o una aplicación sin verificación en servidor permiten compartir capturas por mensajería o enviar identificadores de terceros.

**Cómo lo resuelve la plataforma:**
1. La pantalla del kiosco solicita al servidor un **token TOTP rotativo** de corta duración, válido únicamente para la sucursal asignada a esa cuenta `KIOSCO`.
2. El empleado escanea desde su sesión autenticada en `app.html` respaldada por cookie **`HttpOnly`** (no expuesta en `localStorage`).
3. El backend deriva el `empleado_id` directamente del JWT verificado —nunca confía en el identificador enviado por el cliente— y rechaza intentos de suplantación con **`403`**.
4. Si la política de la sucursal lo exige, se calcula la distancia **Haversine** entre las coordenadas GPS reportadas y el radio configurado del centro de trabajo.
5. Una vez superadas todas las validaciones, la checada se almacena en PostgreSQL 17 con su sello criptográfico **SHA-256**.

**Valor para negocio:** reduce fraude de asistencia sin exigir inversiones elevadas en lectores dedicados para cada punto de entrada.

---

## 3. Personal presencial, híbrido y en campo

**Contexto:** Organizaciones que combinan personal fijo en planta u oficina con roles híbridos, técnicos de campo, visitas a clientes o trabajo remoto.

**Cómo lo resuelve la plataforma:**
* **Configuración granular por empleado:** cada registro permite definir modalidad (`PRESENCIAL`, `HIBRIDO` o `REMOTO`) y método de checaje acorde al puesto.
* **Geocerca adaptable por centro:** valida la ubicación física dentro del radio autorizado en sedes presenciales o puntos operativos.
* **Trazabilidad de rechazos:** los intentos fuera de geocerca se bloquean y disparan un evento asíncrono al Outbox para revisión oportuna de RH o supervisión.

**Valor para negocio:** mantiene reglas claras por perfil operativo dentro de un solo directorio y panel de control.

---

## 4. Cumplimiento laboral y protección de datos (STPS / LFT / LFPDPPP)

**Contexto:** Ante una inspección laboral, aclaración de nómina o solicitud de privacidad, las hojas de cálculo aisladas no ofrecen evidencia íntegra ni trazable.

**Cómo lo resuelve la plataforma:**
* **Bitácora STPS y horas extra LFT:** registros consolidados para revisión y cálculo de tiempo extraordinario conforme al marco laboral mexicano.
* **Consentimiento biométrico y expediente digital (LFPDPPP):** gestión documental por empleado con registro de consentimiento y verificación de integridad **SHA-256**.
* **Conservación histórica:** uso de **baja lógica** para preservar auditorías y registros históricos sin romper integridad referencial.
* **Verificación continua:** módulo de auditoría de sellos SHA-256 accesible para `ADMIN`, `RH` y automatizaciones autorizadas.

**Valor para negocio:** disminuye fricción operativa durante auditorías internas y externas, y ordena el tratamiento de datos sensibles del personal.

---

## 5. Operación diaria y cierre de nómina con mínimo privilegio (RBAC)

**Contexto:** Cuando varias áreas comparten un solo perfil de acceso, existe riesgo de alterar catálogos críticos, borrar evidencia o exponer datos salariales y expedientes.

**Cómo lo resuelve la plataforma:**
* **Supervisión operativa (`SUPERVISOR`):** consulta KPIs, últimos fichajes, bitácora STPS, horas extra LFT y catálogos en modo solo lectura; no exporta nómina ni modifica empleados o terminales.
* **Gestión de personal y nómina (`RH`):** administra altas, ediciones, modalidades, consentimientos, expedientes digitales, auditoría SHA-256 y exportación **CSV** para nómina; consulta configuración de empresa en solo lectura.
* **Gobierno técnico (`ADMIN`):** único rol con control sobre configuración de empresa, vinculación de cuentas y roles, terminales biométricas y diagnóstico TCP.
* **Automatización acotada (Bot `n8n`):** opera mediante `X-Dxi-Api-Key` únicamente sobre endpoints de estado en tiempo real, bitácora STPS/LFT y auditoría SHA-256, sin permisos de exportación ni modificación.

**Evidencia técnica:** la matriz de permisos está verificada con una suite automatizada en verde (**`PASS=137 · FAIL=0 · SKIP=0`**).

---

## 6. Alertas e integraciones resilientes (Transactional Outbox + n8n)

**Contexto:** Enviar notificaciones o webhooks directamente durante el checaje acopla la disponibilidad del sistema a servicios externos: si la red o el servidor de alertas falla, se pierden avisos o se retrasa la respuesta al empleado.

**Cómo lo resuelve la plataforma:**
1. El evento operativo (por ejemplo, rechazo por geocerca o alerta de integridad SHA-256) se inserta en la tabla **Outbox** dentro de la **misma transacción** de PostgreSQL 17 que la operación principal.
2. Un worker en Rust/Tokio procesa la cola de forma asíncrona con reintentos seguros, sin bloquear la API principal.
3. Antes del despacho hacia **n8n**, se aplica **deduplicación temporal** (ventanas de 5 min / 1 h según evento) para evitar saturar a RH o administración con alertas repetidas.
4. n8n orquesta las reglas de notificación y puede consultar datos de auditoría o tiempo real mediante **`X-Dxi-Api-Key`**.

**Valor técnico:** arquitectura desacoplada con garantía de persistencia ante caídas temporales y cero impacto en la experiencia del usuario final.

---

## Despliegue y arquitectura objetivo

* **Contenedores y proxy:** ejecución con **Podman** detrás de **Nginx HTTPS** unificando frontend y API bajo un mismo origen para endurecer el manejo de cookies `HttpOnly` y CORS.
* **Contacto para demos en vivo o implementaciones a medida:** **CORE-76 CONSULTING** — [core-76.com](https://core-76.com)
