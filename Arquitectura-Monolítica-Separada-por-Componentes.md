
## ⚙️ **1. Componentes y Responsabilidades**

### 🧍‍♂️ **1. User Service (Gestión de Usuarios)**

**Responsabilidad:** Autenticación, registro, roles y permisos.

**Endpoints:**

* `POST /users` → crear usuario
* `POST /auth/login` → iniciar sesión
* `POST /auth/recover` → recuperación por correo
* `GET /users/:id` → obtener usuario
* `GET /users` → listar usuarios (solo bibliotecario)


### 📚 **2. Book Service (Gestión de Libros)**

**Responsabilidad:** CRUD de libros, disponibilidad, búsqueda y filtrado.

**Endpoints:**

* `POST /books` → crear libro
* `PUT /books/:id` → editar libro
* `DELETE /books/:id` → eliminar libro
* `GET /books` → listar con filtros (`?titulo=&autor=&categoria=&isbn=...`)
* `GET /books/:id` → ver detalle y disponibilidad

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

**Eventos:**

* Publica eventos `book.loaned`, `book.returned` → para actualizar disponibilidad en Book Service.
* Publica `loan.expiring` → Notification Service.

---

### 🔔 **4. Notification Service (Alertas y Correos)**

**Responsabilidad:** Enviar notificaciones automáticas (correo, push, etc.)

**Eventos consumidos:**

* `loan.expiring` → enviar recordatorio de vencimiento
* `book.available` → notificar reservas disponibles

---

### 📊 **5. Report Service (Reportes y Análisis)**

**Responsabilidad:** Generar reportes PDF/Excel, estadísticas de uso.

**Endpoints:**

* `GET /reports/inventory` → inventario actual
* `GET /reports/loans` → historial de préstamos
* `GET /reports/popular` → libros más solicitados

---

