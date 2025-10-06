
## 🧠 **1. Comunicación entre microservicios**

### 🔄 **Sincronía**

Para consultas simples (como mostrar libros o usuarios):

* API Gateway → microservicio correspondiente (REST).

### 🕓 **Asincronía**

Para eventos automáticos:

* RabbitMQ / Kafka para publicar eventos como:

  * `book.loaned`, `book.returned`, `loan.expiring`, `book.available`
* Cada microservicio se suscribe a los eventos que necesita.

---

## 🔐 **2. Seguridad y Acceso**

* **API Gateway** maneja:

  * Autenticación JWT
  * Autorización por rol
  * Rate limiting
  * Logging centralizado

**Roles:**

* `bibliotecario`: acceso completo (libros, usuarios, reportes, préstamos)
* `estudiante`: acceso limitado (búsqueda, reservas, historial personal)

---

## 🐳 **3. Despliegue y Orquestación**

* **Docker**: cada servicio con su propio contenedor.
* **Docker Compose** (en desarrollo) o **Kubernetes** (en producción).
* **MongoDB/PostgreSQL** por microservicio (no compartir DB).
* **Traefik / Nginx** como reverse proxy + API Gateway.

---