# Estado del Proyecto para la Exposición · Proyecto Final (1ª Parte)

Documento oficial de control para la **Exposición del Proyecto Final (1ª Parte)**, detallando los 6 hallazgos de seguridad mitigados frente a la versión original (`v0`), las pruebas de regresión automatizadas y la **deuda técnica formalmente declarada** para la siguiente etapa.

---

## 1. Los Seis Hallazgos Cerrados (Antes en v0 vs Después)

Todos cuentan con pruebas automatizadas en `server/tests/` que pasan en verde en la suite de CI/CD:

| ID | Vulnerabilidad / Debilidad | Estado | Comportamiento en v0 (Antes) | Comportamiento Protegido (Después) | Prueba de Regresión |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **SEC-01** | Contraseñas almacenadas en texto plano *(CWE-256)* | **Cerrado** (`00121ae`) | Contraseñas legibles en base de datos (`Admin123`) y en respuestas de la API | Hasheadas con Argon2id con salt único (19 MiB RAM, 2 pasadas) y eliminadas del JSON | [`regresion-sec01.test.js`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/server/tests/regresion-sec01.test.js) |
| **SEC-02** | Token de sesión falsificable en Base64 *(CWE-565 / CWE-613)* | **Cerrado** (`04b2d3d`) | Token `1:admin` en Base64 aceptado sin verificación y sin caducidad en logout | Token firmado con HMAC-SHA256 (`timingSafeEqual`) e invalidado en servidor con `token_version` | [`sec02.test.js`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/server/tests/sec02.test.js), [`regresion-sec02.test.js`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/server/tests/regresion-sec02.test.js) |
| **SEC-12** | Manejo de errores y fuga de información *(CWE-209)* | **Cerrado** (`1aac7e6`) | HTTP 500 exponiendo `err.stack`, rutas de disco y consulta SQL interna | HTTP 500 respondiendo únicamente `{"error": "Error interno"}` sin stack | [`regresion-sec12.test.js`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/server/tests/regresion-sec12.test.js) |
| **SEC-06** | Control de pertenencia en tareas (IDOR) *(CWE-639)* | **Parcial** (`1aac7e6`) | Un alumno borraba, editaba o leía tareas ajenas (`200` / `204`) | `PATCH` y `DELETE` validan autoría (`403`), pero **falta proteger `GET /api/tasks/:id`** | [`sec06.test.js`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/server/tests/sec06.test.js) |
| **SEC-04** | Alumno administrando usuarios (RBAC) *(CWE-285)* | **Cerrado** (`367bab3`) | Un alumno común listaba o creaba usuarios con `GET /api/users` (`200 OK`) | Middleware `requireRole('ADMIN')` restringe el router y responde `403 No autorizado` | [`sec04.test.js`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/server/tests/sec04.test.js) |
| **SEC-07** | Inyección SQL en búsqueda de tareas *(CWE-89)* | **Cerrado** (`c5b4d85`) | Inyección con `q=' OR '1'='1` devolvía todas las tareas confidenciales | Consulta parametrizada con marcadores `?`, buscando texto literal (0 filas) | [`sec07.test.js`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/server/tests/sec07.test.js) |
| **SEC-11** | Path Traversal en descarga de archivos *(CWE-22)* | **Cerrado** (`50e1846`) | Petición `GET /api/files/raw?name=../src/config.js` devolvía código fuente (`200 OK`) | Normalización con `path.resolve` y verificación `startsWith`; responde `404 Not Found` | [`regresion-sec11.test.js`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/server/tests/regresion-sec11.test.js) |
| **SEC-14** | Secretos escritos en el código *(CWE-798)* | **Cerrado** (`814596b`) | Contraseñas escritas en `config.js` y `.env` commiteado al repositorio | Secretos desacoplados a `process.env`, `.env` excluido y plantilla `.env.example` | [`regresion-sec14.test.js`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/server/tests/regresion-sec14.test.js) |
| **SEC-15** | Ausencia de registros y auditoría *(CWE-778)* | **Cerrado** (`0adfecc`) | Sin bitácora de eventos de seguridad ni redacción de secretos | Logger `pino` con `redact` (`[Redacted]`) y middleware `auditoria` hacia `logs/auditoria.log` | [`regresion-sec15-paso1.test.js`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/server/tests/regresion-sec15-paso1.test.js), [`regresion-sec15-paso2.test.js`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/server/tests/regresion-sec15-paso2.test.js), [`regresion-sec15-paso3.test.js`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/server/tests/regresion-sec15-paso3.test.js) |
| **SEC-17** | Transporte y almacenamiento de sesión *(CWE-319 / CWE-1004)* | **Parcial** (`04b2d3d`) | Token almacenado en `localStorage` legible por scripts sobre HTTP | Cookie `HttpOnly; Secure; SameSite=Strict` sin `localStorage`; **falta HTTPS real en producción** | [`regresion-sec02.test.js`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/server/tests/regresion-sec02.test.js) |

---

## 2. Deuda Técnica Declarada (Abiertos a Propósito)

Siguiendo el principio de **honestidad técnica y transparencia**, los siguientes elementos permanecen abiertos y planificados como deuda técnica para las Unidades subsiguientes:

### SEC-09 · Inyección XSS en comentarios *(CWE-79 / LFD121 Sending Output)*
* **Estado:** Demostrado en vivo / Abierto como deuda.
* **Diagnóstico:** En [`client/src/App.jsx:63`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/client/src/App.jsx#L63) los comentarios se renderizan utilizando `<div dangerouslySetInnerHTML={{ __html: c.body }} />`. Al enviar un comentario con `<img src=x onerror=alert(1)>`, el navegador del usuario víctima ejecuta el script.
* **Qué falta para cerrarlo:** 
  1. En el frontend: Eliminar `dangerouslySetInnerHTML` y permitir que React renderice de forma segura como texto plano (`<div>{c.body}</div>`).
  2. Si se requiere formato enriquecido: Integrar una librería de sanitización estricta como `DOMPurify` en el renderizado.

### SEC-10 · Subida de archivos sin validación de contenido *(CWE-434 / LFD121 Input Validation)*
* **Estado:** Demostrado en vivo / Abierto como deuda.
* **Diagnóstico:** En [`server/src/routes/files.routes.js`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/server/src/routes/files.routes.js), `multer` se instanció sin `fileFilter` ni `limits.fileSize`. Permite subir cualquier archivo (ej. un `.html` renombrado a `.png` o archivos de tamaño desmedido).
* **Qué falta para cerrarlo:**
  1. Validar el tipo real mediante inspección de *Magic Bytes* (con librerías como `file-type`), rechazando archivos donde la cabecera binaria no coincida con la lista blanca.
  2. Configurar límites de tamaño estrictos en Multer (ej. máximo 5 MB por archivo).
  3. Renombrar los archivos guardados con identificadores aleatorios (UUID) sin conservar el nombre original del cliente en disco.

### El Secreto en el Historial de Git *(Deuda de Configuración / Git History)*
* **Estado:** Declarado como deuda.
* **Diagnóstico:** Aunque en el árbol de trabajo actual se eliminó `.env` y se sacaron los valores por defecto de `config.js` (SEC-14), los commits anteriores del repositorio (como `83aa671`) aún conservan las contraseñas en el historial.
* **Qué falta para atenderlo:**
  1. No se recomienda reescribir la historia de Git en repositorios colaborativos.
  2. En entornos reales de producción, la mitigación obligatoria es **rotar los secretos comprometidos** (invalidar la contraseña de correo en el servidor SMTP y generar una nueva clave criptográfica para `APP_SECRET`).

### Hallazgos pendientes / parciales:
* **SEC-06 (Parcial):** `PATCH` y `DELETE` en `/api/tasks/:id` ya validan propiedad, pero **falta** aplicar `requireOwnership(cargarTarea)` en `GET /api/tasks/:id` para evitar la lectura de tareas ajenas.
* **SEC-05:** Elevación vertical de privilegios (asignación masiva de rol en perfil).
* **SEC-03:** Rate limiting contra ataques de fuerza bruta en login.
* **SEC-08:** Validación y sanitización estricta de esquemas de entrada (Zod / Joi).
* **SEC-13:** Configuración estricta de política de orígenes cruzados (CORS).
* **SEC-16:** Actualización de dependencias desactualizadas reportadas por `npm audit`.
* **SEC-17 (Parcial):** La sesión ya viaja en cookie `HttpOnly; Secure; SameSite=Strict` fuera de `localStorage`; **falta** habilitar HTTPS real en producción (certificado CA y HSTS).

---

## 5. Deuda Técnica Declarada en la Actividad #10 (Sesión 8)

1. **Hashes preexistentes en producción (*OWASP Password Storage Cheat Sheet*):**  
   Los usuarios en una base de datos real no pueden migrarse de golpe sin conocer sus contraseñas en claro. Se requiere implementar una **migración perezosa en el login (*Lazy Migration*)**: en cada autenticación exitosa, el servidor recalcula el hash con Argon2id y actualiza la fila en SQLite de forma transparente.
2. **Límite de intentos de login (*SEC-03 / LFD121 Parte II*):**  
   Argon2id encarece los ataques de fuerza bruta, pero no sustituye un limitador de tasa (*Rate Limiting*). Queda pendiente añadir `express-rate-limit` en `/api/auth/login`.
3. **Complejidad y longitud de contraseñas (*NIST SP 800-63B*):**  
   El sistema aún no valida una longitud mínima ni rechaza contraseñas débiles o comúnmente filtradas en diccionarios públicos.
4. **Seguridad del transporte y sesión (*SEC-02 y SEC-17 / LFD121*):**  
   En la Sesión 8 el token viajaba en Base64 plano sobre HTTP y en `localStorage`. *(Actualización Sesión 9: **SEC-02 cerrado** con HMAC-SHA256 + `token_version`, y **SEC-17 en Parcial** con cookie `HttpOnly; Secure; SameSite=Strict`; solo resta habilitar HTTPS real en producción).*

---

## 6. Declaración de Uso de Inteligencia Artificial (IA)

* **Herramienta utilizada:** Antigravity (asistente de IA basado en LLM).
* **Alcance del uso:** Asistencia en la elaboración de pruebas automatizadas con Vitest/Supertest (`regresion-sec01.test.js`), script de benchmark de parámetros Argon2id (`costo.mjs`), verificación de consultas SQL seguras en `users.routes.js` y documentación de la deuda técnica.
* **Validación humana:** Todo el código fue inspeccionado, ejecutado localmente, medido (con tiempos reales de hardware) y verificado con las 13 pruebas automatizadas pasando al 100% en verde por el alumno Joel.

---

## 3. Diagrama de Flujo de Datos (DFD) Actualizado

El flujo de datos del sistema en [`DFD.md`](file:///c:/Users/joeld/Downloads/CodigoSeguro/dss-proyecto-base/DFD.md) ya incluye las fronteras de subida y descarga de archivos físicos:

```mermaid
flowchart LR
  U[Usuario y su navegador]
  API((API Express))
  DB[(SQLite)]
  UP[(uploads/)]

  %% F1: Frontera Navegador <-> API
  U -- "F1 · usuario y contraseña" --> API
  API -- "F1 · token de sesión" --> U
  U -- "F1 · crear/editar tarea (JSON)" --> API
  U -- "F1 · parámetro de búsqueda q" --> API
  API -- "F1 · lista de tareas (JSON)" --> U
  U -- "F1 · subir archivo" --> API
  API -- "F1 · descargar archivo" --> U

  %% F2: Frontera API <-> SQLite
  API -- "F2 · INSERT / UPDATE tareas" --> DB
  API -- "F2 · SELECT con parámetros ?" --> DB
  DB -- "F2 · filas de tareas y usuarios" --> API

  %% F3: Frontera API <-> uploads/
  API -- "F3 · guardar archivo físico" --> UP
  UP -- "F3 · leer flujo del archivo" --> API
```

---

## 4. Verificación de la Suite de Pruebas
Todas las pruebas de regresión se encuentran en verde:
- `regresion-sec11.test.js` - Aprobada (Path Traversal prevenido)
- `regresion-sec14.test.js` - Aprobada (Secretos fuera del código)
- `regresion-sec12.test.js` - Aprobada (Manejo de errores 500)
- `sec07.test.js` - Aprobada (Inyección SQL prevenida)
- `sec06.test.js` - Aprobada (Control de pertenencia / Ownership)
- `sec04.test.js` - Aprobada (Control de acceso por roles / RBAC)
