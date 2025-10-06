
## ⚙️ **1. Microservicios y Responsabilidades**

### 🧍‍♂️ **1. User Service (Gestión de Usuarios)**

**Responsabilidad:** Autenticación, registro, roles y permisos.

**Endpoints:**

* `POST /users` → crear usuario
* `POST /auth/login` → iniciar sesión
* `POST /auth/recover` → recuperación por correo
* `GET /users/:id` → obtener usuario
* `GET /users` → listar usuarios (solo bibliotecario)

**Base de datos:** `users`
Campos: `id`, `nombre`, `correo`, `hash_password`, `rol`, `fecha_creacion`

**Stack recomendado:**

* Node.js + Express / Fastify
* JWT para autenticación
* bcrypt para hash de contraseñas
* MongoDB o PostgreSQL

---

### 📚 **2. Book Service (Gestión de Libros)**

**Responsabilidad:** CRUD de libros, disponibilidad, búsqueda y filtrado.

**Endpoints:**

* `POST /books` → crear libro
* `PUT /books/:id` → editar libro
* `DELETE /books/:id` → eliminar libro
* `GET /books` → listar con filtros (`?titulo=&autor=&categoria=&isbn=...`)
* `GET /books/:id` → ver detalle y disponibilidad

**Base de datos:** `books`
Campos: `id`, `titulo`, `autor`, `isbn`, `categoria`, `editorial`, `anio`, `ejemplares`, `disponibles`

**Integraciones:**

* Envía eventos a `Loan Service` cuando cambia la disponibilidad.

---

### 📖 **3. Loan Service (Préstamos y Devoluciones)**

**Responsabilidad:** Registrar préstamos, devoluciones, reservas, control de disponibilidad.

**Endpoints:**

* `POST /loans` → crear préstamo
* `PUT /loans/:id/return` → registrar devolución
* `POST /reservations` → reservar libro
* `GET /loans/history` → historial de préstamos
* `GET /loans/popular-books` → libros más solicitados

**Base de datos:** `loans`, `reservations`

* loans: `id`, `id_libro`, `id_usuario`, `fecha_prestamo`, `fecha_devolucion_estimada`, `fecha_devolucion_real`, `estado`
* reservations: `id`, `id_libro`, `id_usuario`, `fecha_reserva`, `estado`

**Eventos:**

* Publica eventos `book.loaned`, `book.returned` → para actualizar disponibilidad en Book Service.
* Publica `loan.expiring` → Notification Service.

---

### 🔔 **4. Notification Service (Alertas y Correos)**

**Responsabilidad:** Enviar notificaciones automáticas (correo, push, etc.)

**Eventos consumidos:**

* `loan.expiring` → enviar recordatorio de vencimiento
* `book.available` → notificar reservas disponibles

**Stack recomendado:**

* Node.js + BullMQ o Agenda (para jobs programados)
* Redis para colas
* Nodemailer o SendGrid API

---

### 📊 **5. Report Service (Reportes y Análisis)**

**Responsabilidad:** Generar reportes PDF/Excel, estadísticas de uso.

**Endpoints:**

* `GET /reports/inventory` → inventario actual
* `GET /reports/loans` → historial de préstamos
* `GET /reports/popular` → libros más solicitados

**Stack recomendado:**

* Node.js + Express
* jsPDF o pdfkit para PDFs
* ExcelJS para exportar XLSX
* Puede consultar datos agregados desde los otros servicios vía API o eventos.

---

## 🧠 **2. Comunicación entre microservicios**

### 🔄 **Sincronía**

Para consultas simples (como mostrar libros o usuarios):

* API Gateway → microservicio correspondiente (REST).

### 🕓 **Asincronía**

Para eventos automáticos:

* RabbitMQ / Kafka para publicar eventos como:

  * `book.loaned`, `book.returned`, `loan.expiring`, `book.available`
* Cada microservicio se suscribe a los eventos que necesita.

---

## 🔐 **3. Seguridad y Acceso**

* **API Gateway** maneja:

  * Autenticación JWT
  * Autorización por rol
  * Rate limiting
  * Logging centralizado

**Roles:**

* `bibliotecario`: acceso completo (libros, usuarios, reportes, préstamos)
* `estudiante`: acceso limitado (búsqueda, reservas, historial personal)

---

## 🐳 **4. Despliegue y Orquestación**

* **Docker**: cada servicio con su propio contenedor.
* **Docker Compose** (en desarrollo) o **Kubernetes** (en producción).
* **MongoDB/PostgreSQL** por microservicio (no compartir DB).
* **Traefik / Nginx** como reverse proxy + API Gateway.

---
