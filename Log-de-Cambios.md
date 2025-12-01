# 1. Definir esquemas y modelos de la BD

Issue: https://github.com/AleH14/biblioteca-arrupe-backend/issues/4

## 🚀 Nueva Arquitectura Implementada

### 1. Estructura del Proyecto
Se definió una arquitectura escalable y organizada para el backend:

```
biblioteca-arrupe-backend/
│
├── src/
│   ├── config/          # Configuración (DB, variables de entorno)
│   ├── controllers/     # Lógica de negocio de las rutas
│   ├── middlewares/    # Middlewares personalizados
│   ├── models/         # Modelos de datos y esquemas de BD
│   ├── routes/         # Definición de endpoints
│   ├── utils/          # Funciones auxiliares y helpers
│   ├── app.js          # Configuración principal de la aplicación
│   └── server.js       # Punto de entrada del servidor
│
├── tests/              # Pruebas unitarias y de integración
├── .env                # Variables de entorno (ignorado en Git)
├── .env.example        # Template de variables de entorno
├── .gitignore          # Excluye node_modules, .env, etc.
├── package.json
└── README.md
```

### 2. Configuración de Base de Datos
- ✅ **Conexión a BD**: Implementada cadena de conexión configurable
- ✅ **Variables de entorno**: Actualizado `env.example` con template para configuración de base de datos

### 3. Modelos de Datos
Se crearon y configuraron los siguientes modelos con sus respectivos esquemas:

| Modelo | Descripción |
|--------|-------------|
| **Libros** | Gestión del catálogo bibliográfico |
| **Préstamos** | Control de circulación de materiales |
| **Usuarios** | Administración de usuarios del sistema |

### 4. Configuración de Testing
- ✅ **Jest**: Instalado y configurado como framework de testing
- ✅ **Setup**: Archivos de configuración agregados a `package.json`
- ✅ **Entorno de pruebas**: Configuración específica para ambiente de testing

### 5. Pruebas Unitarias Implementadas
Se desarrollaron 6 pruebas unitarias para verificar:

- ✅ **Conexión a base de datos**: Validación de conectividad
- ✅ **Modelos**: Verificación de funcionalidad de cada modelo
- ✅ **Esquemas**: Comprobación de estructura de datos

---

**Estado**: ✅ Implementado - Arquitectura base del backend establecida y testeada

---

# 2. Crear EndPoints de Login

Issue: https://github.com/AleH14/biblioteca-arrupe-backend/issues/5

### Objetivo
Implementar el endpoint de **Login** que permite autenticar usuarios por email y contraseña, devolviendo un JWT válido.

---

### Cambios realizados
- Se agregó endpoint `POST /api/auth/login`.
- Validación de usuario y contraseña con `bcrypt`.
- Generación de token JWT con `jsonwebtoken`.
- Creación de archivo `.env.example` con variables necesarias (`JWT_SECRET`, `DB_URI`).
- Actualización de `package.json` y `package-lock.json` con dependencias de autenticación.
- Implementación de pruebas unitarias y de integración (`jest` + `supertest`).
- Actualización de documentación en `README.md` sobre uso del login.

---

### Flujo del endpoint
1. Buscar al usuario en la base de datos por `email`.
2. Verificar que la contraseña proporcionada sea válida.
3. Si es válido → generar un **JWT** con `jsonwebtoken`.
4. Retornar el token y, opcionalmente, información básica del usuario.
5. Manejar errores de credenciales inválidas o usuario inexistente.

---

### Dependencias utilizadas
- [bcrypt](https://www.npmjs.com/package/bcrypt) → para encriptar y comparar contraseñas.
- [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken) → para generar y verificar tokens JWT.
- [dotenv](https://www.npmjs.com/package/dotenv) → para gestionar variables de entorno.
- [supertest](https://www.npmjs.com/package/supertest) → para pruebas de integración de la API.
- [jest](https://www.npmjs.com/package/jest) → framework de pruebas unitarias.

---

### Checklist
- [x] Endpoint `/api/auth/login` implementado.
- [x] Validación de credenciales con `bcrypt`.
- [x] Generación y retorno de token JWT.
- [x] Dependencias necesarias agregadas al `package.json`.
- [x] Pruebas unitarias y de integración agregadas.
- [x] Documentación en `README.md` actualizada.
- [x] Integración con base de datos en contenedor.


---


# 3. Nueva estructura: **Monolito por componentes**

Issue: https://github.com/AleH14/biblioteca-arrupe-backend/issues/11

El cambio clave es **agrupar por funcionalidad** (por dominio), no por tipo de archivo.

Así quedaría tu estructura reorganizada:

```
biblioteca-arrupe-backend/
│
├── src/
│   ├── modules/                      # <--- Contenedor principal de componentes
│   │   
│   ├── auth/
│   │   ├── auth.controller.js
│   │   ├── auth.routes.js
│   │   ├── auth.service.js
│   │   ├── auth.repository.js   # opcional, si guardas tokens, sesiones, etc.
│   │   ├── auth.middleware.js   # verificación de JWT, etc.
│   │   └── index.js
│   │   
│   ├── usuarios/
│   │   │   ├── usuario.model.js
│   │   │   ├── usuario.controller.js
│   │   │   ├── usuario.routes.js
│   │   │   ├── usuario.service.js
│   │   │   ├── usuario.repository.js
│   │   │   └── index.js              # Exporta las interfaces públicas del módulo
│   │   │
│   │   ├── libros/
│   │   │   ├── libro.model.js
│   │   │   ├── libro.controller.js
│   │   │   ├── libro.routes.js
│   │   │   ├── libro.service.js
│   │   │   ├── libro.repository.js
│   │   │   └── index.js
│   │   │
│   │   ├── prestamos/
│   │   │   ├── prestamo.model.js
│   │   │   ├── prestamo.controller.js
│   │   │   ├── prestamo.routes.js
│   │   │   ├── prestamo.service.js
│   │   │   ├── prestamo.repository.js
│   │   │   └── index.js
│   │
│   ├── core/                         # <--- Módulo base: helpers, middleware comunes
│   │   ├── middlewares/
│   │   ├── utils/
│   │   ├── errors/
│   │   └── logger.js
│   │
│   ├── config/                       # <--- Configuración global (DB, dotenv, etc.)
│   ├── app.js
│   └── server.js
│
├── tests/
│   ├── usuarios/
│   ├── libros/
│   └── prestamos/
│
├── .env
├── package.json
└── README.md
```

---

# 4. Endpoints del Módulo de Libros

Issue: https://github.com/AleH14/biblioteca-arrupe-backend/issues/5

## 🔐 **Autenticación**
- **Todas las rutas requieren token de autenticación, implementado mediante middleware centralizado**

## 📖 **Libros**
- `GET /api/libros` - Listar todos los libros (con filtros opcionales)
- `GET /api/libros/:id` - Obtener libro por ID
- `POST /api/libros` - Crear nuevo libro
- `PUT /api/libros/:id` - Actualizar libro existente
- `DELETE /api/libros/:id` - Eliminar libro

## 📚 **Ejemplares**
- `POST /api/libros/:libroId/ejemplares` - Agregar ejemplar a un libro
- `DELETE /api/libros/:libroId/ejemplares/:ejemplarId` - Eliminar ejemplar de un libro

## 🏷️ **Categorías**
- `GET /api/libros/categorias` - Listar todas las categorías
- `GET /api/libros/categorias/:id` - Obtener categoría por ID
- `POST /api/libros/categorias` - Crear nueva categoría
- `PUT /api/libros/categorias/:id` - Actualizar categoría existente
- `DELETE /api/libros/categorias/:id` - Eliminar categoría

---

**Total: 12 endpoints protegidos por autenticación**

---

# 5. Sistema de Logging

### **📝 Log Automático de Requests**
- Registra **todas las peticiones HTTP** automáticamente
- Información capturada: `Método URL Status - TiempoRespuesta IP`
- Ejemplo: `POST /api/libros 201 - 45.2 ms 192.168.1.100`

### **📊 Niveles de Log**
- **`error`** - Errores críticos del sistema
- **`warn`** - Advertencias y situaciones inusuales
- **`info`** - Información general (requests, operaciones)
- **`debug`** - Información detallada para desarrollo

### **💾 Almacenamiento Dual**
- **Consola** - Logs colorizados para desarrollo
- **Archivo** - Logs persistentes en `logs/app.log`
- **Rotación automática** - Límite de 5MB por archivo, máximo 5 archivos

### **🔄 Formato de Logs**
```
[2024-01-15 14:30:25] INFO: POST /api/libros 201 - 45.2 ms 192.168.1.100
[2024-01-15 14:31:10] ERROR: Error en base de datos - Connection timeout
```

### **🚨 Manejo de Errores**
- **Log automático** de errores no capturados
- **Stack traces** incluidos en logs de errores
- **Middleware global** que captura y registra excepciones

---

# 6. Fix: Catálogo y Préstamos

## 📚 Modificaciones en Endpoints de Libros y Ejemplares

- Se incorpora funcionalidad para identificar cada ejemplar como **donado** o **comprado**.
- Se mantiene el campo preexistente **precio** sin cambios funcionales.
- Se añade el campo **edificio** al modelo de ejemplares y a sus respectivos endpoints.

---

## 🔄 Modificaciones en Endpoints de Préstamos

- Se agrega la clasificación de **tipos de usuario** (estudiante, docente, otro) al proceso de creación de préstamos.
- Se implementa un nuevo endpoint que permite **actualizar la fecha de devolución** de un préstamo abierto o en estado de atraso.

---

## ✔ Consideraciones adicionales

- Se incluyen **pruebas unitarias** para todas las nuevas funcionalidades incorporadas.
- Se ajustan controladores, DTOs y servicios relacionados para soportar los nuevos campos y la lógica ampliada.
- Se actualiza la documentación técnica asociada a los endpoints modificados.


---

# 7. Endpoints de pantalla de Alumnos

## POST /api/prestamos/:id/reservar-libro

**Descripción**: Crear una reserva para un libro específico (genera internamente un `prestamo` en estado `reserva`).

**Autenticación**: requerida
**Validaciones**: `validarCreacionPrestamoConBusqueda` + `validarId` en `:id`

**Parámetros**:

* `:id` — id del recurso (`prestamoId` / `libroId` según implementación)

**Body** (`datosReserva`):

```json
{
  "libroId": "<ObjectId>",
  "usuarioId": "<ObjectId>",
  "fechaExpiracion": "2025-12-31T23:59:59Z",
  "tipoPrestamo": "estudiante"
}
```

**Lógica de negocio**:

1. Valida fechaExpiracion.
2. Verifica existencia de libro y ejemplares disponibles.
3. Selecciona un ejemplar y verifica usuario activo.
4. Verifica que no exista préstamo activo para ese ejemplar.
5. Crea el préstamo en estado `reserva`.
6. Actualiza ejemplar a `reservado`.
7. Devuelve `id`, `fechaReserva` y `fechaExpiracion`.

---

## POST /api/prestamos/:id/activar-reserva

**Descripción**: Convierte una reserva existente en préstamo activo (`estado: 'activo'`).

**Autenticación**: requerida
**Validaciones**: `validarId` en `:id`

**Parámetros**:

* `:id` — `prestamoId` de la reserva a activar

**Body**: ninguno

**Lógica de negocio**:

1. Carga el préstamo por id.
2. Verifica que esté en estado `reserva` y no haya expirado.
3. Verifica disponibilidad de ejemplar y usuario activo.
4. Actualiza préstamo a `activo` y ajusta fechas.
5. Cambia ejemplar a `prestado`.
6. Retorna detalles completos del préstamo activado.

---

## POST /api/prestamos/:id/cancelar-reserva

**Descripción**: Cancela una reserva y libera el ejemplar.

**Autenticación**: requerida
**Validaciones**: `validarId` en `:id`

**Lógica de negocio**:

1. Verifica que el préstamo exista y esté en estado `reserva`.
2. Actualiza estado del préstamo a `cerrado`/`cancelado`.
3. Cambia ejemplar a `disponible`.
4. Retorna `{ id, estado, mensaje }`.

---

## GET /api/prestamos/reservas/vigentes

**Descripción**: Lista reservas cuya `fechaExpiracion` no ha ocurrido aún.

**Autenticación**: requerida

**Lógica**: Filtra reservas `estado: 'reserva'` y `reserva.fechaExpiracion >= ahora`.

**Respuesta**: array de reservas con usuario y libro poblados.

---

## GET /api/prestamos/reservas/expiradas

**Descripción**: Lista reservas cuya `fechaExpiracion` ya fue alcanzada.

**Lógica**: Filtra reservas `estado: 'reserva'` y `reserva.fechaExpiracion < ahora`.

**Respuesta**: array de reservas expiradas.

---

## GET /api/prestamos/reservas/usuario/:usuarioId

**Descripción**: Lista reservas de un usuario específico.

**Parámetros**: `usuarioId` (path)

**Lógica**: Filtra `{ usuarioId, estado: 'reserva', reserva: { $ne: null } }` y hace populate de usuario y libro.

**Respuesta**: array de objetos con reserva, usuario y libro.

---

## GET /api/prestamos/reserva/:id

**Descripción**: Detalle de una reserva concreta por id.

**Parámetros**: `id` (prestamoId)

**Lógica**: Obtiene préstamo y adapta datos a `{ id, usuario, libro, ejemplar, reserva }`.

**Respuesta**: objeto con detalles completos o `404` si no existe.

---

## GET /api/prestamos/reservas

**Descripción**: Devuelve **todas las reservas**, incluyendo usuario, libro y datos de ejemplar.

**Autenticación**: requerida

**Lógica**:

1. Obtiene todas las reservas mediante `PrestamoRepository.obtenerTodasLasReservas()`.
2. Para cada reserva, obtiene el ejemplar asociado.
3. Devuelve objeto adaptado con:

```json
{
  "id": "<prestamoId>",
  "usuario": { "id": "<usuarioId>", "nombre": "...", "email": "..." },
  "libro": { "id": "<libroId>", "titulo": "...", "autor": "...", "isbn": "..." },
  "ejemplar": { "id": "<ejemplarId>", "cdu": "...", "ubicacionFisica": "...", "estado": "..." },
  "reserva": { "fechaReserva": "...", "fechaExpiracion": "..." }
}
```

---


## POST /api/prestamos/ — crearPrestamo

**Descripción**: Crear un préstamo directo.

**Body**:

```json
{
  "libroId": "<ObjectId>",
  "usuarioId": "<ObjectId>",
  "tipoPrestamo": "estudiante|docente|otro",
  "fechaDevolucionEstimada": "ISODate? (opcional)"
}
```

**Lógica**:

1. Verifica campos obligatorios y existencia de libro y ejemplares.
2. Selecciona primer ejemplar disponible y verifica usuario activo.
3. Calcula fechaDevolucionEstimada si no se proporciona.
4. Crea préstamo en `estado: 'activo'`.
5. Actualiza ejemplar a `prestado`.
6. Devuelve detalles completos del préstamo.

---

## POST /api/prestamos/crear — crearPrestamoConBusqueda

**Descripción**: Crear préstamo usando `ejemplarId` directamente, con validaciones adicionales.

**Body**:

```json
{
  "ejemplarId": "<ObjectId>",
  "usuarioId": "<ObjectId>",
  "fechaPrestamo": "ISODate (opcional)",
  "fechaDevolucionEstimada": "ISODate (opcional)",
  "tipoPrestamo": "estudiante"
}
```

**Lógica**:

1. Busca libro que contiene el ejemplar.
2. Verifica ejemplar disponible y usuario activo.
3. Verifica que no exista préstamo activo para el ejemplar.
4. Calcula fechas y crea préstamo.
5. Actualiza ejemplar a `prestado`.
6. Devuelve detalles completos del préstamo.

**Diferencia clave**: `crearPrestamo` busca un ejemplar disponible por libro; `crearPrestamoConBusqueda` asume que se conoce el `ejemplarId`.

---

# 8. Endpoints de usuarios


## POST /api/usuarios/ — crearUsuario

**Descripción**: Crear un usuario nuevo.

**Body**:

```json
{
  "nombre": "string",
  "email": "string",
  "password": "string",
  "rol": "admin|usuario|editor",
  "activo": "boolean?"
}
```

**Lógica**:

1. Valida campos obligatorios y formato del correo.
2. Verifica que el email no exista previamente.
3. Hashea la contraseña con bcrypt.
4. Crea el usuario con rol asignado.
5. Devuelve el usuario sin incluir la contraseña.

---

## GET /api/usuarios/ — listarUsuarios

**Descripción**: Obtiene un listado paginado de usuarios.

**Query Params**:

```txt
page: number?
limit: number?
estado: activo|inactivo?
```

**Lógica**:

1. Valida parámetros de paginación.
2. Filtra usuarios según estado si aplica.
3. Ejecuta consulta paginada.
4. Devuelve usuarios con metadatos de paginación.

---

## GET /api/usuarios/:id — obtenerUsuarioPorId

**Descripción**: Obtener un usuario por su ID.

**Params**:

```txt
id: ObjectId
```

**Lógica**:

1. Valida formato del ID.
2. Busca al usuario correspondiente.
3. Si no existe, devuelve error 404.
4. Retorna los datos del usuario sin contraseña.

---

## PUT /api/usuarios/:id — actualizarUsuario

**Descripción**: Actualizar datos de un usuario existente.

**Params**:

```txt
id: ObjectId
```

**Body**:

```json
{
  "nombre": "string?",
  "email": "string?",
  "rol": "admin|usuario|editor?",
  "activo": "boolean?"
}
```

**Lógica**:

1. Valida parámetros y campos editables.
2. Verifica que el email nuevo no esté en uso (si se edita).
3. Actualiza los campos permitidos.
4. Devuelve el usuario actualizado.

---

## DELETE /api/usuarios/:id — eliminarUsuario

**Descripción**: Elimina (lógicamente o físicamente) un usuario.

**Params**:

```txt
id: ObjectId
```

**Lógica**:

1. Valida el ID.
2. Verifica que el usuario exista.
3. Elimina físicamente o marca como `activo: false` según implementación.
4. Devuelve estado de la operación.

---

## POST /api/usuarios/login — loginUsuario

**Descripción**: Autentica un usuario y genera un JWT.

**Body**:

```json
{
  "email": "string",
  "password": "string"
}
```

**Lógica**:

1. Verifica existencia del email en BD.
2. Compara contraseña hasheada.
3. Genera JWT con payload básico (id, rol).
4. Devuelve token y datos del usuario.

---

## feat: Middleware de roles

## Descripción General
El middleware **roles.middleware.js** permite controlar el acceso a rutas según el rol del usuario autenticado. Su función principal es verificar si el rol del usuario incluido en `req.user` coincide con alguno de los roles permitidos por la ruta.  
En caso contrario, bloquea el acceso con un código de estado **403**.

Este middleware depende de que el middleware de autenticación (`verifyToken`) haya establecido previamente `req.user`.

---

## Funcionamiento
- Recibe una lista de roles permitidos para la ruta.
- Verifica que el usuario esté autenticado.
- Comprueba si el rol del usuario (`req.user.rol`) corresponde a uno de los roles autorizados.
- Si el rol no está permitido, retorna un error de acceso restringido.
- Si el rol es válido, continúa hacia el controlador.

---

## Integración en las Rutas

### 1. Módulo de Libros (`libro.routes.js`)
- **admin / profesor / estudiante:** consultar categorías y libros.
- **admin / profesor:** crear, editar y eliminar categorías, libros y ejemplares.

---

### 2. Módulo de Préstamos (`prestamo.routes.js`)
- **admin / profesor:** gestión completa de préstamos y reservas.
- **admin / profesor / estudiante:** búsquedas generales, consulta de libros disponibles, detalles de préstamos y reservas.

---

### 3. Módulo de Usuarios (`usuario.routes.js`)
- **admin:** gestión completa de usuarios.
- **admin / profesor / estudiante:** consulta y edición limitada de usuarios (dependiendo del controlador).

---

## fix: Actualización de Endpoints

## 1. Nuevos endpoints en `/api/usuarios/perfil`

Se agregaron los endpoints para **consultar y modificar el perfil del usuario autenticado**, sin necesidad de enviar el `userId` en el body.
El backend extrae automáticamente el ID desde el **JWT** a través del middleware de autenticación.

### Endpoints añadidos:

* **GET /api/usuarios/perfil** — Obtiene los datos del usuario loggeado.
* **PUT /api/usuarios/perfil** — Actualiza la información del usuario autenticado.

Ambos endpoints utilizan el identificador presente en `req.user.sub`, establecido por la verificación del token.

---

## 2. Nuevos endpoints relacionados con préstamos y reservas

Se añadieron endpoints para permitir al usuario autenticado obtener sus préstamos y reservas directamente, sin enviar su ID.
El sistema determina internamente el usuario a partir del JWT.
Todos requieren rol: `admin`, `profesor` o `estudiante`.

### Endpoints agregados:

#### 📌 Préstamos

* **GET /api/prestamos/mis-prestamos**
  Obtiene la lista de préstamos asociados al usuario autenticado.

#### 📌 Reservas

* **GET /api/prestamos/reservas/mis-reservas**
  Devuelve todas las reservas del usuario loggeado.

* **GET /api/prestamos/reservas/mis-reservas/vigentes**
  Lista únicamente las reservas vigentes del usuario.

* **GET /api/prestamos/reservas/mis-reservas/expiradas**
  Devuelve las reservas expiradas del usuario.

---

## 3. Consideración Importante

🔒 **Ninguno de los endpoints anteriores requiere ni aceptará un `userId` en el body, query o params.**

El backend obtiene el ID del usuario autenticado desde el token JWT decodificado, asegurando:

* Mayor seguridad (evita suplantación enviando otro ID).
* Simplicidad para el cliente.
* Consistencia en todos los módulos (usuarios, préstamos, reservas).

---


