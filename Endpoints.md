# 📌 **AUTH**


## **POST /api/auth/login — loginUsuario**

**Descripción**:
Autentica un usuario mediante email y contraseña. Si las credenciales son correctas, genera:

* un **access token** (JWT) que se devuelve en el body (JSON) — de corta duración; y
* un **refresh token** que **no** se devuelve en el body sino que se envía en una **cookie HttpOnly** (ruta `/api/auth/refreshToken`) para uso seguro en futuras renovaciones.

---

**Body**

```json
{
  "email": "string",
  "password": "string"
}
```

---

**Response (200 OK)**

La respuesta JSON contiene el `accessToken` y la información básica del usuario:

```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": "string",
      "nombre": "string",
      "email": "string",
      "rol": "string",
      "activo": true
    }
  },
  "mensaje": "Inicio de sesión exitoso"
}
```

**Además**: el servidor establecerá una cookie `refreshToken` con flags de seguridad:

```
Set-Cookie: refreshToken=<token>; HttpOnly; Path=/api/auth/refreshToken; SameSite=Strict; Secure=(depending on env); Max-Age=<...>
```

---

**Códigos de respuesta relevantes**

* `200` — Login exitoso (cookie establecida + JSON con access token y user).
* `400` — Faltan `email` o `password`.
* `401` — Credenciales inválidas (usuario no existe o password incorrecto).
* `500` — Error del servidor.

---

**Lógica (paso a paso)**

1. Validar que `email` y `password` vienen en el body; si falta alguno → `400`.
2. Buscar el usuario por email (repositorio `UsuarioRepository.findByEmail`); si no existe → `401`.
3. Comparar contraseña (hash) con `comparePassword`; si falla → `401`.
4. Generar:

   * `accessToken` (JWT): firmado con `JWT_SECRET`, expiración corta (`ACCESS_JWT_EXPIRES_IN`, ej. `15m`).
   * `refreshToken`: token opaco (cadena aleatoria) o JWT según implementación; **se guarda en BD sólo su hash** (`tokenHash`).
5. Calcular `fechaExpiracion` del refresh token (ej. `7d`) y persistir en la colección `RefreshToken`:

   * Campos: `usuarioId`, `tokenHash` (SHA256), `infoDispositivo` (ip, userAgent), `fechaExpiracion`, timestamps.
6. Rotación/limpieza: después de crear el nuevo refresh token, se llama a `limpiarTokensAntiguos(usuarioId)` para conservar sólo los 2 más recientes (actual + anterior).
7. En la respuesta:

   * Colocar `refreshToken` en cookie `HttpOnly` con `path: "/api/auth/refreshToken"`, `sameSite: "strict"`, `maxAge` acorde a expiración.
   * Enviar JSON con `accessToken` y `user`.
8. Nota de seguridad: **NO** devolver `refreshToken` en el body JSON; mantenerlo sólo en cookie httpOnly para mitigar XSS.

---

**Consideraciones OAuth2 / seguridad**

* El `accessToken` es de corta duración y se usa para autorizar requests (cabecera `Authorization: Bearer <accessToken>`).
* El `refreshToken` se considera secreto de larga duración → se guarda hasheado en BD y se envía como cookie httpOnly.
* Rotación de refresh tokens: cuando se hace refresh, se emite un nuevo refresh token y se revoca el anterior (o se marca `reemplazadoPor`).
* TTL en BD (`fechaExpiracion` con índice TTL) elimina tokens caducados eventualmente; siempre validar `fechaExpiracion` en queries porque TTL no borra de forma inmediata.

---

---

## **POST /api/auth/refreshToken — refreshToken**

**Descripción**:
Renueva la sesión: a partir del `refreshToken` almacenado en la cookie httpOnly (`refreshToken`), valida y genera un nuevo `accessToken` y un nuevo `refreshToken` (rotación). Devuelve un nuevo `accessToken` en JSON y emite la cookie `refreshToken` actualizada.

---

**Body**

* **Ninguno**: El `refreshToken` se envía desde el cliente vía cookie `refreshToken`.

**Headers**

* No requiere `Authorization`.
* Necesita que la cookie `refreshToken` esté presente. (En Postman puedes enviar `Cookie: refreshToken=<token>` en headers o usar la pestaña Cookies.)

---

**Response (200 OK)**

```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": "string",
      "nombre": "string",
      "email": "string",
      "rol": "string",
      "activo": true
    }
  },
  "mensaje": "Token refrescado"
}
```

**Además**: el servidor enviará una nueva cookie `refreshToken` (rotada) con las mismas flags de seguridad.

---

**Códigos de respuesta relevantes**

* `200` — Refresh exitoso (cookie rotada + JSON con nuevo access token).
* `400` — Cookie `refreshToken` no enviada.
* `401` — Refresh token inválido, revocado o usuario no encontrado.
* `500` — Error del servidor.

---

**Lógica (paso a paso)**

1. Obtener `refreshToken` desde `req.cookies.refreshToken`. Si no existe → `400`.
2. Calcular `tokenHash = hash(refreshToken)` con SHA256 (mismo algoritmo usado al guardar).
3. Buscar registro en BD por `tokenHash` (`AuthRepository.findbyHashToken`):

   * Si no existe → `401`.
   * Si `fechaRevocacion` existe o `fechaExpiracion <= now` → `401`.
4. Cargar el `usuario` asociado (`UsuarioRepository.findById`). Si no existe → `401`.
5. (Opcional/seguridad) Detectar reuse: si se identifica uso de un token ya reemplazado → tomar medidas (revocar todos, alertar).
6. Generar:

   * `nuevoAccessToken` (JWT) con `ACCESS_JWT_EXPIRES_IN`.
   * `nuevoRefreshToken` opaco (cadena aleatoria).
7. Guardar hash del `nuevoRefreshToken` en BD como nuevo documento (o actualizar el documento existente), setear `reemplazadoPor` en el anterior y `fechaRevocacion` si aplica.
8. Llamar `limpiarTokensAntiguos(usuarioId)` para mantener sólo 2 tokens.
9. Enviar la cookie `refreshToken` con `Set-Cookie` (httpOnly) y responder JSON con `accessToken` y `user`.
10. Si algo falla -> devolver `401` (refresh inválido) o `500`.

---

**Notas sobre seguridad / OAuth2**

* **Rotación**: cada refresh genera nuevo refresh token y el anterior queda invalidado.
* Evitar enviar refresh token en body o en localStorage. Cookie httpOnly es la opción segura.
* Validar `userAgent` / IP opcionalmente para aumentar detección de abuso.

---

---

## **POST /api/auth/logout — logoutUsuario**

**Descripción**:
Cierra la sesión del usuario actual. Requiere autorización (middleware `verifyToken` que valida el access token). En el backend se revoca el refresh token correspondiente y se limpia la cookie `refreshToken`. El access token en posesión del cliente debe eliminarse en el cliente (frontend) y expirará por su corta vida.

---

**Headers**

```http
Authorization: Bearer <accessToken>
Cookie: refreshToken=<refreshToken>   // opcional, pero backend revoca por usuario
```

---

**Body**

* **Ninguno**. 
---

**Response**

* **200 OK (o 204 No Content)** — según implementación. Ejemplo JSON:

```json
{
    "success": true,
    "data": {
        "user": {
      "id": "string",
      "nombre": "string",
      "email": "string",
      "rol": "string",
      "activo": true
    }
    },
    "mensaje": "Cierre de sesión exitoso"
}
```

El servidor también **borra la cookie**:

```
Set-Cookie: refreshToken=; Path=/api/auth/refreshToken; Max-Age=0
```

---

**Códigos de respuesta relevantes**

* `200` o `204` — Logout exitoso.
* `401` — token de acceso inválido/no provisto (middleware `verifyToken`).
* `500` — Error del servidor.

---

**Lógica (paso a paso)**

1. El middleware `verifyToken` valida el `accessToken` (firma, expiración). Si inválido → `401`.
2. Obtener `usuarioId` desde el claim `sub` del JWT (`req.user.sub`).
3. En el servicio:

   * Revocar token(s) de refresh asociado(s): típicamente `revocarUltimoRefreshToken(usuarioId)` o `revocarTodosLosTokens(usuarioId)` según el comportamiento deseado (logout local vs global).
   * Esto consiste en setear `fechaRevocacion = now` para el registro correspondiente o eliminar el registro.
4. Borrar la cookie en la respuesta (`res.clearCookie("refreshToken", { path: "/api/auth/refreshToken" })`).
5. Responder con status final: `204 No Content` o `200` con JSON indicando éxito.
6. En el cliente: borrar el `accessToken` de memoria / almacenamiento (ej. `localStorage.removeItem("accessToken")` o limpiar estado).

---

**Consideraciones adicionales**

* El `accessToken` *no* se revoca en el backend (salvo que implementes blacklist). Se acepta que expirará en su corto tiempo de vida.
* Si necesitas invalidar access tokens inmediatamente, debes introducir un sistema de blacklist en Redis o usar `tokenVersion` en el usuario y verificarlo en cada request.


---


# 📌 **USUARIOS**

---

## **POST /api/usuarios/crear-usuario — crearUsuario**

**Descripción:**
Crea un nuevo usuario en el sistema. Solo permitido para administradores.

---

 **Body**

```json
{
  "nombre": "string",
  "email": "string",
  "password": "string",
  "rol": "admin | consultor | docente | estudiante",
  "activo": true
}
```

---

 **Response**

```json
{
  "success": true,
  "data": {
    "id": "string",
    "nombre": "string",
    "email": "string",
    "rol": "string",
    "activo": true
  }
}
```

---

 **Lógica**

1. Valida los datos mediante `validarCreacionUsuario`.
2. Verifica que el rol sea permitido.
3. Hashea la contraseña antes de guardar.
4. Guarda el usuario en la BD.
5. Retorna el usuario sin el campo `password`.

---

---

## **GET /api/usuarios/perfil — obtenerPerfilAutenticado**

**Descripción:**
Devuelve la información del usuario autenticado, usando el ID contenido en el token JWT.

---

 **Response**

```json
{
  "success": true,
  "data": {
    "id": "string",
    "nombre": "string",
    "email": "string",
    "rol": "string",
    "activo": true
  }
}
```

---

 **Lógica**

1. Obtiene `req.user.sub` desde el JWT decodificado.
2. Busca al usuario por su ID.
3. Sanitiza el usuario (elimina contraseña).
4. Devuelve sus datos.

---

---

## **PUT /api/usuarios/perfil — editarPerfilAutenticado**

**Descripción:**
Actualiza el perfil del usuario autenticado.

---

 **Body**

*(todos opcionales)*

```json
{
  "nombre": "string",
  "email": "string",
  "password": "string"
}
```

---

 **Response**

```json
{
  "success": true,
  "data": {
    "id": "string",
    "nombre": "string",
    "email": "string",
    "rol": "string",
    "activo": true
  }
}
```

---

 **Lógica**

1. Valida datos mediante `validarEdicionUsuario`.
2. Si viene `password`, la hashea antes de guardar.
3. Actualiza el usuario (solo sus propios datos).
4. Devuelve la versión sanitizada.

---

---

## **GET /api/usuarios — buscarUsuarios**

**Descripción:**
Busca usuarios por nombre o email. Si no se envía filtro, devuelve todos. Solo para administradores.

---

 **Query params**

```
?nombre=string
?email=string
```

 **Response**

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "nombre": "string",
      "email": "string",
      "rol": "string",
      "activo": true
    }
  ]
}
```

---

 **Lógica**

1. Si viene `nombre`, busca por nombre.
2. Si viene `email`, busca por email.
3. De lo contrario, devuelve todos los usuarios.
4. Sanitiza cada usuario (sin contraseña).

---

---

## **GET /api/usuarios/:id — obtenerUsuarioById**

**Descripción:**
Devuelve la información de un usuario por su ID.

Roles permitidos: **admin**.

---

 **Response**

```json
{
  "success": true,
  "data": {
    "id": "string",
    "nombre": "string",
    "email": "string",
    "rol": "string",
    "activo": true
  }
}
```

---

 **Lógica**

1. Busca al usuario por su ID.
2. Sanitiza eliminando la contraseña.
3. Devuelve su información.

---

---

## **PUT /api/usuarios/:id — editarUsuario**

**Descripción:**
Actualiza los datos de un usuario específico. Roles: **admin**.

---

 **Body**

```json
{
  "nombre": "string",
  "email": "string",
  "password": "string",
  "rol": "string",
  "activo": true
}
```

---

 **Response**

```json
{
  "success": true,
  "data": {
    "id": "string",
    "nombre": "string",
    "email": "string",
    "rol": "string",
    "activo": true
  }
}
```

---

 **Lógica**

1. Valida datos mediante `validarEdicionUsuario`.
2. Si se envía `password`, la hashea.
3. Actualiza usuario en BD.
4. Retorna datos sanitizados.

---

---

## **DELETE /api/usuarios/:id — deshabilitarUsuario**

**Descripción:**
Deshabilita un usuario (no lo elimina). Solo para administradores.

---

 **Response**

```json
{
  "success": true,
  "data": {
    "id": "string",
    "nombre": "string",
    "email": "string",
    "rol": "string",
    "activo": false
  }
}
```

---

 **Lógica**

1. Busca al usuario por ID.
2. Marca el campo `activo` como `false`.
3. Sanitiza usuario.
4. Devuelve los datos actualizados.

---

# 📌**PRESTAMOS**

## GET /api/prestamos/buscar — buscarPorNombreAlumno

**Descripción**:
Busca préstamos por nombre de alumno (query param `nombre`). Requiere `?nombre`.

**Query params**:

```
?nombre=string
```

**Response**:

```json
{
  "success": true,
  "data": [ /* Array de préstamos (resumen por préstamo) */ ],
  "total": 0,
  "mensaje": null
}
```

**Lógica**:

1. Valida que exista `nombre` en query (400 si falta).
2. Llama a `PrestamoService.buscarPorNombreAlumno(nombre)`.
3. Formatea cada préstamo con datos de alumno, libro, ejemplar, fechas, estado calculado y `diasRetraso`.
4. Devuelve lista, total y mensaje si está vacía.

---

## GET /api/prestamos/buscar-libros — buscarLibrosParaPrestamo

**Descripción**:
Busca libros disponibles para préstamo por `nombre` (título o autor). Requiere `?nombre`.

**Query params**:

```
?nombre=string
```

**Response**:

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "titulo": "string",
      "autor": "string",
      "isbn": "string",
      "categoria": "string",
      "ejemplaresDisponibles": [
        {
          "id": "string",
          "cdu": "string",
          "ubicacionFisica": "string",
          "estado": "disponible"
        }
      ]
    }
  ],
  "total": 0,
  "mensaje": null
}
```

**Lógica**:

1. Valida `nombre` en query (400 si falta).
2. Busca libros por título/autor (regex).
3. Filtra libros que tengan ejemplares con `estado === 'disponible'`.
4. Mapea y retorna lista con ejemplares disponibles y total.

---

## GET /api/prestamos/buscar-usuarios — buscarUsuariosParaPrestamo

**Descripción**:
Busca usuarios (activos) por `nombre` o email para seleccionar prestatarios. Requiere `?nombre`.

**Query params**:

```
?nombre=string
```

**Response**:

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "nombre": "string",
      "email": "string",
      "telefono": "string",
      "rol": "string"
    }
  ],
  "total": 0,
  "mensaje": null
}
```

**Lógica**:

1. Valida `nombre` en query (400 si falta).
2. Busca usuarios activos por nombre o email (regex).
3. Mapea campos relevantes y devuelve lista.

---

## GET /api/prestamos/resumen — obtenerResumen

**Descripción**:
Devuelve resumen estadístico de préstamos: totales por estado y % atrasados.

**Response**:

```json
{
  "success": true,
  "data": {
    "total": 0,
    "activos": 0,
    "atrasados": 0,
    "cerrados": 0,
    "porcentajeAtrasados": 0
  }
}
```

**Lógica**:

1. Recupera listas por estado (`todos`, `activos`, `atrasados`, `cerrados`) desde repositorio.
2. Calcula totales y porcentaje de atrasados sobre activos.
3. Devuelve el objeto resumen.

---

## GET /api/prestamos/reservas — obtenerTodasLasReservas

**Descripción**:
Devuelve todas las reservas (todos los préstamos cuyo estado es reserva), mapeadas con info de usuario, libro y ejemplar.

**Response**:

```json
{
  "success": true,
  "data": [ /* Array de reservas mapeadas */ ],
  "total": 0
}
```

**Lógica**:

1. Llama a `PrestamoRepository.obtenerTodasLasReservas()`.
2. Mapea cada reserva con `mapearReservas`.
3. Retorna lista y total.

---

## GET /api/prestamos/estado/:estado — obtenerPorEstado

**Descripción**:
Obtiene préstamos filtrados por clasificación: `todos`, `activos`, `atrasados`, `cerrados`.

**Path params**:

```
:estado = todos | activos | atrasados | cerrados
```

**Response**:

```json
{
  "success": true,
  "data": [ /* Préstamos mapeados */ ],
  "total": 0,
  "estado": "string"
}
```

**Lógica**:

1. Valida que `estado` esté entre los permitidos; si no, lanza error.
2. Llama a `PrestamoService.obtenerPorClasificacion(estado)`.
3. En cada préstamo calcula estado (p. ej. marcar como `atrasado` si aplica) y `diasRetraso`.
4. Retorna lista, total y el estado solicitado.

---

## PUT /api/prestamos/:id/cerrar — cerrarPrestamo

**Descripción**:
Cierra (finaliza) un préstamo: fija `fechaDevolucionReal`, cambia estado a `cerrado` y libera el ejemplar.

**Path params**:

```
:id = string (id del préstamo)
```

**Body**:

```json
{
  "fechaDevolucionReal": "ISO8601 | string opcional"
}
```

**Response**:

```json
{
  "success": true,
  "data": {
    "id": "string",
    "estado": "cerrado",
    "fechaDevolucionReal": "ISO8601",
    "mensaje": "Préstamo cerrado exitosamente"
  }
}
```

**Lógica**:

1. Obtiene préstamo por id; error si no existe o ya está cerrado.
2. Determina `fechaDevolucionReal` (si viene en body o ahora).
3. Actualiza préstamo como finalizado en repositorio.
4. Actualiza ejemplar a `disponible` en `LibroRepository`.
5. Retorna resumen de la operación.

---

## GET /api/prestamos/mis-prestamos — obtenerPrestamosDelUsuario

**Descripción**:
Devuelve préstamos del usuario autenticado (usa `req.user.sub`).

**Response**:

```json
{
  "success": true,
  "data": [ /* Préstamos mapeados para el usuario */ ],
  "total": 0
}
```

**Lógica**:

1. Obtiene `usuarioId` desde `req.user.sub`.
2. Recupera préstamos del usuario desde repositorio.
3. Para cada uno calcula estado/`diasRetraso` y añade datos de libro/ejemplar.
4. Retorna lista y total.

---

## POST /api/prestamos/crear — crearPrestamoConBusqueda

**Descripción**:
Crea un préstamo usando datos amigables (puede incluir `fechaPrestamo`, `fechaDevolucionEstimada`, `tipoPrestamo`) y toma el primer ejemplar disponible.

**Body**:

```json
{
  "libroId": "string",
  "usuarioId": "string",
  "fechaPrestamo": "ISO8601 | opcional",
  "fechaDevolucionEstimada": "ISO8601 | opcional",
  "tipoPrestamo": "string"
}
```

**Response** (201):

```json
{
  "success": true,
  "data": { /* Detalles completos del préstamo (ver obtenerDetalles) */ },
  "message": "Préstamo creado exitosamente"
}
```

**Lógica**:

1. Valida libro y que existan ejemplares disponibles.
2. Toma el primer ejemplar disponible.
3. Verifica que el usuario exista y esté activo.
4. Calcula fechas (por defecto 15 días si falta).
5. Crea el préstamo en repositorio y marca ejemplar como `prestado`.
6. Retorna los detalles completos usando `obtenerDetalles`.

---

## GET /api/prestamos/:id — obtenerDetalles

**Descripción**:
Devuelve detalles completos de un préstamo específico (usuario, libro, ejemplar, fechas, estado, notificaciones).

**Path params**:

```
:id = string
```

**Response**:

```json
{
  "success": true,
  "data": {
    "id": "string",
    "usuario": {
      "id": "string",
      "nombre": "string",
      "email": "string",
      "telefono": "string",
      "rol": "string"
    },
    "libro": {
      "id": "string",
      "titulo": "string",
      "autor": "string",
      "isbn": "string",
      "editorial": "string",
      "fechaPublicacion": "ISO8601",
      "categoria": "string"
    },
    "ejemplar": {
      "id": "string",
      "cdu": "string",
      "ubicacionFisica": "string",
      "estado": "string"
    },
    "fechaPrestamo": "ISO8601",
    "fechaDevolucionEstimada": "ISO8601",
    "fechaDevolucionReal": "ISO8601 | null",
    "estado": "activo | atrasado | cerrado | reserva",
    "diasRetraso": 0,
    "diasRestantes": 0,
    "notificaciones": [ /* ... */ ],
    "fechaCreacion": "ISO8601",
    "fechaActualizacion": "ISO8601"
  }
}
```

**Lógica**:

1. Recupera el préstamo por id (error si no existe).
2. Calcula `estado` real (marcar `atrasado` si corresponde), `diasRetraso` o `diasRestantes`.
3. Recupera libro/ejemplar desde `LibroRepository`.
4. Devuelve objeto detallado.

---

## GET /api/prestamos — obtenerTodos

**Descripción**:
Devuelve todos los préstamos (equivalente a clasificación `todos`). Solo para admin/consultor.

**Response**:

```json
{
  "success": true,
  "data": [ /* Préstamos mapeados */ ],
  "total": 0
}
```

**Lógica**:

1. Llama a `PrestamoService.obtenerPorClasificacion('todos')`.
2. Calcula estados y campos adicionales para cada préstamo.
3. Devuelve lista y total.

---

## POST /api/prestamos — crearPrestamo

**Descripción**:
Crea un préstamo usando el método original (requiere `libroId`, `usuarioId`, `tipoPrestamo`). Selecciona un ejemplar disponible automáticamente.

**Body**:

```json
{
  "libroId": "string",
  "usuarioId": "string",
  "fechaDevolucionEstimada": "ISO8601 | opcional",
  "tipoPrestamo": "string"
}
```

**Response** (201):

```json
{
  "success": true,
  "data": { /* Detalles completos del préstamo */ },
  "message": "Préstamo creado exitosamente"
}
```

**Lógica**:

1. Valida campos obligatorios (`libroId`, `usuarioId`, `tipoPrestamo`).
2. Busca ejemplares disponibles y toma el primero.
3. Verifica usuario existente.
4. Establece fechaDevolucion (15 días por defecto si falta).
5. Crea préstamo, marca ejemplar como `prestado`.
6. Devuelve detalles completos.

---

## POST /api/prestamos/renovar/:id — renovarPrestamo

**Descripción**:
Renueva la fecha de devolución estimada de un préstamo (no se puede renovar si está cerrado).

**Path params**:

```
:id = string
```

**Body**:

```json
{
  "nuevaFechaDevolucionEstimada": "ISO8601"
}
```

**Response**:

```json
{
  "success": true,
  "data": {
    "id": "string",
    "nuevaFechaDevolucionEstimada": "ISO8601",
    "mensaje": "Préstamo renovado exitosamente"
  }
}
```

**Lógica**:

1. Obtiene préstamo por id; error si no existe o está `cerrado`.
2. Valida `nuevaFechaDevolucionEstimada` (fecha posterior a la actual).
3. Llama a repositorio para renovar la fecha.
4. Devuelve id y nueva fecha.

---

## GET /api/prestamos/reservas/vigentes — obtenerReservasVigentes

**Descripción**:
Devuelve todas las reservas vigentes (no expiradas).

**Response**:

```json
{
  "success": true,
  "data": [ /* Reservas vigentes mapeadas */ ],
  "total": 0
}
```

**Lógica**:

1. Recupera reservas desde repositorio.
2. Filtra por `reserva.fechaExpiracion >= ahora`.
3. Mapea y devuelve lista.

---

## GET /api/prestamos/reservas/expiradas — obtenerReservasExpiradas

**Descripción**:
Devuelve todas las reservas que ya expiraron.

**Response**:

```json
{
  "success": true,
  "data": [ /* Reservas expiradas mapeadas */ ],
  "total": 0
}
```

**Lógica**:

1. Recupera reservas desde repositorio.
2. Filtra por `reserva.fechaExpiracion < ahora`.
3. Mapea y devuelve lista.

---

## GET /api/prestamos/reservas/usuario/:usuarioId — obtenerReservasPorUsuario

**Descripción**:
Devuelve las reservas de un usuario específico.

**Path params**:

```
:usuarioId = string
```

**Response**:

```json
{
  "success": true,
  "data": [ /* Reservas mapeadas */ ],
  "total": 0
}
```

**Lógica**:

1. Llama a `PrestamoRepository.obtenerReservasPorUsuario(usuarioId)`.
2. Mapea las reservas (usuario, libro, ejemplar, detalles de reserva).
3. Retorna lista y total.

---

## GET /api/prestamos/reservas/mis-reservas — obtenerMisReservas

**Descripción**:
Devuelve las reservas del usuario autenticado (`req.user.sub`).

**Response**:

```json
{
  "success": true,
  "data": [ /* Reservas del usuario */ ],
  "total": 0
}
```

**Lógica**:

1. Obtiene `usuarioId` desde `req.user.sub`.
2. Reusa `obtenerReservasPorUsuario(usuarioId)`.
3. Devuelve lista y total.

---

## GET /api/prestamos/reservas/mis-reservas/vigentes — obtenerMisReservasVigentes

**Descripción**:
Devuelve las reservas vigentes del usuario autenticado.

**Response**:

```json
{
  "success": true,
  "data": [ /* Reservas vigentes del usuario */ ],
  "total": 0
}
```

**Lógica**:

1. Obtiene reservas del usuario y filtra por expiración >= ahora.
2. Mapea y devuelve.

---

## GET /api/prestamos/reservas/mis-reservas/expiradas — obtenerMisReservasExpiradas

**Descripción**:
Devuelve las reservas expiradas del usuario autenticado.

**Response**:

```json
{
  "success": true,
  "data": [ /* Reservas expiradas del usuario */ ],
  "total": 0
}
```

**Lógica**:

1. Obtiene reservas del usuario y filtra por expiración < ahora.
2. Mapea y devuelve.

---

## GET /api/prestamos/reserva/:id — obtenerDetallesReserva

**Descripción**:
Devuelve los detalles de una reserva específica (solo si el préstamo está en estado `reserva`).

**Path params**:

```
:id = string
```

**Response**:

```json
{
  "success": true,
  "data": {
    "id": "string",
    "usuario": { "id": "string", "nombre": "string", "email": "string" },
    "libro": { "id": "string", "titulo": "string", "autor": "string", "isbn": "string", "editorial": "string" },
    "ejemplar": { "id": "string", "cdu": "string", "ubicacionFisica": "string", "estado": "string" },
    "fechaReserva": "ISO8601",
    "fechaExpiracion": "ISO8601"
  }
}
```

**Lógica**:

1. Obtiene préstamo por id; error si no existe o si `estado !== 'reserva'`.
2. Recupera ejemplar y libro asociados.
3. Devuelve los campos de reserva.

---

## POST /api/prestamos/reservar-libro — reservarLibro

**Descripción**:
Crea una reserva para un libro (usa `req.user.sub` como `usuarioId`). Requiere `libroId` y `fechaExpiracion`.

**Body**:

```json
{
  "libroId": "string",
  "fechaExpiracion": "ISO8601",
  "tipoPrestamo": "string (opcional)"
}
```

**Response** (201):

```json
{
  "success": true,
  "data": {
    "id": "string",
    "fechaReserva": "ISO8601",
    "fechaExpiracion": "ISO8601"
  },
  "message": "Reserva creada exitosamente"
}
```

**Lógica**:

1. Valida `libroId` y `fechaExpiracion` (fecha válida).
2. Crea un préstamo temporal vía `crearPrestamoConBusqueda` para reservar el ejemplar disponible.
3. Cambia estado del préstamo a `reserva`.
4. Crea entrada de reserva con `fechaReserva` y `fechaExpiracion`.
5. Devuelve datos de la reserva creada.

---

## POST /api/prestamos/:id/activar-reserva — activarReserva

**Descripción**:
Activa una reserva (estado `reserva`) y la convierte en préstamo (marca ejemplar como `prestado`). No debe estar expirado.

**Path params**:

```
:id = string (id del préstamo/reserva)
```

**Response**:

```json
{
  "success": true,
  "data": {
    "id": "string",
    "estado": "activo",
    "fechaPrestamo": "ISO8601",
    "fechaDevolucionEstimada": "ISO8601",
    "mensaje": "Reserva activada y convertida en préstamo exitosamente"
  }
}
```

**Lógica**:

1. Recupera préstamo; error si no existe o su `estado !== 'reserva'`.
2. Comprueba que `fechaExpiracion >= ahora`.
3. Transforma reserva a préstamo en repositorio.
4. Marca ejemplar como `prestado`.
5. Retorna datos de activación.

---

## POST /api/prestamos/:id/cancelar-reserva — cancelarReserva

**Descripción**:
Cancela una reserva vigente (solo si `estado === 'reserva'`).

**Path params**:

```
:id = string
```

**Response**:

```json
{
  "success": true,
  "data": {
    "id": "string",
    "estado": "cancelado",
    "mensaje": "Reserva cancelada exitosamente"
  }
}
```

**Lógica**:

1. Recupera préstamo; error si no existe o no es `reserva`.
2. Llama a repositorio para cancelar la reserva (cambiar estado).
3. Retorna resultado de la operación.

---

# 📌**LIBROS**

## GET /api/libros — getLibros

**Descripción**:
Obtiene la lista de libros. Puede filtrarse por `isbn`, `autor`, `titulo` o `categoria` vía query params. Requiere autenticación.

**Query params** (opcionales):

```
?isbn=string
?autor=string
?titulo=string
?categoria=string (id de categoría)
```

**Response**:

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "titulo": "string",
      "autor": "string",
      "isbn": "string",
      "categoria": "string | { id, descripcion }",
      "ejemplares": [ /* array de ejemplares */ ],
      /* otros campos del modelo */
    }
  ]
}
```

**Lógica**:

1. Lee filtros desde `req.query`.
2. Si `isbn` está presente llama a `LibroRepository.findByISBN(isbn)` (devuelve array con un elemento).
3. Si `autor` llama a `LibroRepository.findByAuthor(autor)`.
4. Si `titulo` llama a `LibroRepository.findByTitle(titulo)`.
5. Si `categoria` llama a `LibroRepository.findbyCategory(categoria)`.
6. Si no hay filtros llama a `LibroRepository.findAll()`.
7. Retorna la lista de libros (envolver en `{ success: true, data }`).

---

## GET /api/libros/:id — getLibroById

**Descripción**:
Obtiene un libro por su `id`. Requiere autenticación y rol permitido.

**Path params**:

```
:id = string
```

**Response**:

```json
{
  "success": true,
  "data": {
    "id": "string",
    "titulo": "string",
    "autor": "string",
    "isbn": "string",
    "categoria": "string | { id, descripcion }",
    "ejemplares": [ /* ... */ ],
    /* otros campos */
  }
}
```

**Lógica**:

1. Llama a `LibroRepository.findById(id)`.
2. Si no existe, lanzar error 404 ("Libro no encontrado").
3. Si existe, devolver el objeto libro en `data`.

---

## POST /api/libros — createLibro

**Descripción**:
Crea un nuevo libro. Valida campos obligatorios y que la categoría exista. Roles permitidos: `admin`. Respuesta 201 en caso de éxito.

**Body**:

```json
{
  "titulo": "string",
  "autor": "string",
  "isbn": "string",
  "categoria": "string (id de categoría)",
  "editorial": "string (opcional)",
  "fechaPublicacion": "ISO8601 (opcional)",
  "ejemplares": [ /* opcional: array de ejemplares iniciales */ ]
}
```

**Response** (201):

```json
{
  "success": true,
  "data": {
    "id": "string",
    "titulo": "string",
    "autor": "string",
    "isbn": "string",
    "categoria": "string",
    /* resto de campos */
  }
}
```

**Lógica**:

1. Verifica que `titulo`, `autor`, `isbn` y `categoria` estén presentes (400 si faltan).
2. Valida que la categoría exista con `CategoriaRepository.findById(data.categoria)` (400 si no existe).
3. Llama a `LibroRepository.create(data)`.
4. Devuelve el libro creado (201).

---

## PUT /api/libros/:id — updateLibro

**Descripción**:
Actualiza los datos de un libro. Si se indica `categoria` valida que exista. Roles: `admin`.

**Path params**:

```
:id = string
```

**Body** (parcialmente opcional):

```json
{
  "titulo": "string (opcional)",
  "autor": "string (opcional)",
  "isbn": "string (opcional)",
  "categoria": "string (id) (opcional)",
  "editorial": "string (opcional)",
  "fechaPublicacion": "ISO8601 (opcional)"
}
```

**Response**:

```json
{
  "success": true,
  "data": {
    "id": "string",
    "titulo": "string",
    "autor": "string",
    "isbn": "string",
    "categoria": "string",
    /* campos actualizados */
  }
}
```

**Lógica**:

1. Si `data.categoria` viene, validar que la categoría exista (400 si no).
2. Llamar a `LibroRepository.update(id, data)`.
3. Si no existe el libro, lanzar error 404.
4. Devolver el libro actualizado.

---

## DELETE /api/libros/:id — deleteLibro

**Descripción**:
Elimina (remueve) un libro por su `id`. Roles: `admin`. Respuesta 204 en caso de éxito.

**Path params**:

```
:id = string
```

**Response**:

* **204 No Content** (sin body) si eliminación exitosa.

**Lógica**:

1. Llamar a `LibroRepository.remove(id)`.
2. Si no se encuentra, lanzar error 404.
3. Si se elimina, responder 204.

---

## POST /api/libros/:libroId/ejemplares — addEjemplar

**Descripción**:
Agrega un ejemplar a un libro existente. Valida campos obligatorios del ejemplar. Roles: `admin`. Respuesta 201 con el libro actualizado.

**Path params**:

```
:libroId = string
```

**Body**:

```json
{
  "cdu": "string",
  "estado": "disponible | prestado | perdido | ...",
  "ubicacionFisica": "string",
  "edificio": "string",
  "origen": "Comprado | Donado",
  "precio": "number",
  "donado_por": "string"
}
```

**Response** (201):

```json
{
  "success": true,
  "data": {
    "id": "string",           // id del libro
    "titulo": "string",
    "ejemplares": [
      {
        "id": "string",
        "cdu": "string",
        "estado": "string",
        "ubicacionFisica": "string",
        "edificio": "string",
        "origen": "string"
      }
      /* ... */
    ]
  }
}
```

**Lógica**:

1. Valida que `cdu`, `estado` y `origen` (y normalmente `ubicacionFisica`, `edificio`) estén presentes (400 si faltan).
2. Verifica que el libro exista (`LibroRepository.findById(libroId)`) — 404 si no existe.
3. Llama a `LibroRepository.addEjemplar(libroId, ejemplarData)`.
4. Devuelve el libro con el nuevo ejemplar (201).

---

## DELETE /api/libros/:libroId/ejemplares/:ejemplarId — removeEjemplar

**Descripción**:
Elimina un ejemplar específico de un libro. Roles: `admin`.

**Path params**:

```
:libroId = string
:ejemplarId = string
```

**Response**:

```json
{
  "success": true,
  "data": {
    "id": "string",           // id del libro
    "titulo": "string",
    "ejemplares": [ /* array sin el ejemplar eliminado */ ]
  }
}
```

**Lógica**:

1. Verifica que el libro existe (`LibroRepository.findById(libroId)`) — 404 si no.
2. Comprueba que el `ejemplarId` pertenezca al libro (si no, 404 "Ejemplar no encontrado en este libro").
3. Llama a `LibroRepository.removeEjemplar(libroId, ejemplarId)`.
4. Devuelve el libro actualizado.

---

## GET /api/libros/categorias — getAllCategorias

**Descripción**:
Devuelve todas las categorías del sistema. Roles: `admin`, `consultor`, `docente`, `estudiante`.

**Response**:

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "descripcion": "string",
      /* otros campos */
    }
  ]
}
```

**Lógica**:

1. Llama a `CategoriaRepository.findAll()`.
2. Devuelve la lista de categorías.

---

## POST /api/libros/categorias — createCategoria

**Descripción**:
Crea una nueva categoría. Valida que no exista otra con la misma descripción (case-insensitive). Roles: `admin`. Respuesta 201.

**Body**:

```json
{
  "descripcion": "string"
}
```

**Response** (201):

```json
{
  "success": true,
  "data": {
    "id": "string",
    "descripcion": "string"
  }
}
```

**Lógica**:

1. Recupera todas las categorías (`CategoriaRepository.findAll()`).
2. Si ya existe una con la misma `descripcion` (ignorar mayúsculas/minúsculas), retorna 400.
3. Crea la nueva categoría con `CategoriaRepository.create(data)`.
4. Devuelve la categoría creada (201).

---

## GET /api/libros/categorias/:id — getCategoriaById

**Descripción**:
Obtiene una categoría por su `id`. Roles: `admin`, `consultor`, `docente`, `estudiante`.

**Path params**:

```
:id = string
```

**Response**:

```json
{
  "success": true,
  "data": {
    "id": "string",
    "descripcion": "string"
  }
}
```

**Lógica**:

1. Llama a `CategoriaRepository.findById(id)`.
2. Si no existe, lanzar 404.
3. Devolver la categoría.

---

## PUT /api/libros/categorias/:id — updateCategoria

**Descripción**:
Actualiza una categoría. Valida que no existan duplicados de descripción. Roles: `admin`.

**Path params**:

```
:id = string
```

**Body**:

```json
{
  "descripcion": "string"
}
```

**Response**:

```json
{
  "success": true,
  "data": {
    "id": "string",
    "descripcion": "string"
  }
}
```

**Lógica**:

1. Llama a `CategoriaRepository.update(id, data)`.
2. Si no existe, retornar 404.
3. Verificar que no haya otra categoría con la misma descripción (ignorando mayúsculas) distinta al id actual; si existe, 400.
4. Devolver la categoría actualizada.

---

## DELETE /api/libros/categorias/:id — deleteCategoria

**Descripción**:
Elimina una categoría si no hay libros asociados. Roles: `admin`. Responde con la categoría eliminada.

**Path params**:

```
:id = string
```

**Response**:

```json
{
  "success": true,
  "data": {
    "id": "string",
    "descripcion": "string"
  }
}
```

**Lógica**:

1. Verificar que la categoría exista (404 si no).
2. Buscar libros asociados `LibroRepository.findbyCategory(id)`.
3. Si existen libros asociados, devolver 400 (no se puede eliminar).
4. Llamar a `CategoriaRepository.remove(id)` y devolver el resultado.

---

# 📌**ESTADÍSTICAS**

## **GET /api/estadisticas/categorias — getMetricasCategoria**

**Descripción:**
Obtiene métricas detalladas por categoría, incluyendo total de libros, ejemplares, préstamos y porcentajes de distribución.

---

 **Headers**

```http
Authorization: Bearer {jwt_token}
```

---

 **Response**

```json
{
  "success": true,
  "data": {
    "totalLibrosPorCategoria": [
      {
        "categoriaId": "string",
        "categoria": "string",
        "totalLibros": 0
      }
    ],
    "totalEjemplaresPorCategoria": [
      {
        "categoriaId": "string",
        "categoria": "string",
        "totalEjemplares": 0
      }
    ],
    "totalPrestamosPorCategoria": [
      {
        "categoriaId": "string",
        "categoria": "string",
        "totalPrestamos": 0
      }
    ],
    "porcentajeCategorias": [
      {
        "categoriaId": "string",
        "categoria": "string",
        "totalLibros": 0,
        "porcentaje": 0
      }
    ]
  }
}
```

---

 **Lógica**

1. Valida token y permisos de usuario (admin/consultor).
2. Consulta múltiples agregaciones en paralelo:
   - Conteo de libros por categoría.
   - Suma de ejemplares por categoría.
   - Conteo de préstamos por categoría.
   - Cálculo de porcentajes de distribución.
3. Combina resultados en respuesta estructurada.
4. Retorna estadísticas para análisis de inventario.

---

## **GET /api/estadisticas/metricas — getMetricas**

**Descripción:**
Obtiene métricas generales del sistema para un período específico o total acumulado.

---

 **Headers**

```http
Authorization: Bearer {jwt_token}
```

---

 **Query Parameters**

| Parámetro | Tipo   | Descripción                                                      |
| --------- | ------ | ---------------------------------------------------------------- |
| periodo   | string | (Opcional) Período de tiempo: `hoy`, `mensual`, `anual`. Si no se envía, retorna total acumulado. |

---

 **Response**

```json
{
  "success": true,
  "data": {
    "librosTotales": 0,
    "prestamosTotales": 0,
    "prestamosActivos": 0,
    "reservasTotales": 0,
    "reservasActivas": 0
  }
}
```

---

 **Lógica**

1. Valida token y permisos de usuario (admin/consultor).
2. Extrae parámetro `periodo` de la query string.
3. Genera filtro de fecha basado en el período:
   - `hoy`: Desde inicio del día actual.
   - `mensual`: Desde inicio del mes actual.
   - `anual`: Desde inicio del año actual.
   - Vacío: Sin filtro (total acumulado).
4. Ejecuta consultas paralelas a la base de datos:
   - Conteo de libros creados.
   - Conteo de préstamos totales y activos.
   - Conteo de reservas totales y vigentes.
5. Retorna métricas agregadas.

---

## **GET /api/estadisticas/tendencias — getTendencias**

**Descripción:**
Obtiene tendencias temporales de métricas en intervalos específicos según el período seleccionado.

---

 **Headers**

```http
Authorization: Bearer {jwt_token}
```

---

 **Query Parameters**

| Parámetro | Tipo   | Descripción                                                      |
| --------- | ------ | ---------------------------------------------------------------- |
| periodo   | string | (Requerido) Período de análisis: `hoy`, `mensual`, `anual`. |

---

 **Response**

```json
{
  "success": true,
  "data": [
    {
      "periodo": "string",
      "librosTotales": 0,
      "prestamosTotales": 0,
      "prestamosActivos": 0,
      "reservasTotales": 0,
      "reservasActivas": 0
    }
  ]
}
```

---

 **Lógica**

1. Valida token y permisos de usuario (admin/consultor).
2. Genera rangos de tiempo según período:
   - `hoy`: 12 intervalos de 2 horas (00:00, 02:00, ...).
   - `mensual`: Semanas del mes actual (Sem 1, Sem 2, ...).
   - `anual`: 12 meses (Ene, Feb, ... Dic).
3. Para cada intervalo, ejecuta consultas en paralelo:
   - Conteo de libros, préstamos y reservas.
   - Filtra por fecha de creación en el rango.
4. Retorna array de objetos con métricas por intervalo.

---

## **GET /api/estadisticas/libros/top — getLibrosPorOrden**

**Descripción:**
Obtiene ranking de libros según cantidad de préstamos, orden ascendente o descendente.

---

 **Headers**

```http
Authorization: Bearer {jwt_token}
```

---

 **Query Parameters**

| Parámetro | Tipo   | Descripción                                                      |
| --------- | ------ | ---------------------------------------------------------------- |
| orden     | string | (Opcional) Orden: `asc` (menos prestados) o `desc` (más prestados). Default: `desc`. |
| limite    | number | (Opcional) Cantidad máxima de resultados. Default: 5. |

---

 **Response**

```json
{
  "success": true,
  "data": [
    {
      "libroId": "string",
      "totalPrestamos": 0,
      "libro": {
        "titulo": "string",
        "autor": "string",
        "isbn": "string",
        "imagenURL": "string",
        "totalEjemplares": 0
      },
      "categoria": {
        "_id": "string",
        "nombre": "string",
        "descripcion": "string"
      }
    }
  ]
}
```

---

 **Lógica**

1. Valida token y permisos de usuario (admin/consultor).
2. Extrae parámetros `orden` y `limite` con valores por defecto.
3. Ejecuta agregación en MongoDB:
   - Agrupa préstamos por libro y cuenta totales.
   - Ordena según parámetro (`1` para asc, `-1` para desc).
   - Limita resultados.
   - Popula datos del libro y categoría.
4. Retorna ranking con información completa.

---

## **GET /api/estadisticas/libro — getEstadisticasLibro**

**Descripción:**
Obtiene estadísticas detalladas de un libro específico por ID.

---

 **Headers**

```http
Authorization: Bearer {jwt_token}
```

---

 **Query Parameters**

| Parámetro | Tipo   | Descripción                                                      |
| --------- | ------ | ---------------------------------------------------------------- |
| id        | string | (Requerido) ID del libro a consultar. |

---

 **Response**

```json
{
  "success": true,
  "data": {
    "libroId": "string",
    "titulo": "string",
    "autor": "string",
    "isbn": "string",
    "editorial": "string",
    "imagenURL": "string",
    "fechaRegistro": "string",
    "precio": 0,
    "disponibilidad": true,
    "createdAt": "string",
    "updatedAt": "string",
    "totalEjemplares": 0,
    "totalPrestamos": 0,
    "categoria": {
      "_id": "string",
      "categoria": "string"
    }
  }
}
```

---

 **Lógica**

1. Valida token y permisos de usuario (admin/consultor).
2. Valida que el ID sea un ObjectId válido.
3. Verifica existencia del libro en la base de datos.
4. Ejecuta agregación en MongoDB:
   - Filtra libro por ID.
   - Popula información de categoría.
   - Cuenta préstamos asociados al libro.
   - Calcula total de ejemplares disponibles.
5. Retorna objeto con datos completos y estadísticas.

---

# 📌 PERMISOS


Módulo: Usuarios

| Endpoint | Método | Admin | Consultor | Docente | Estudiante |
|----------|--------|-------|-----------|---------|------------|
| `/crear-usuario` | POST | ✅ | ❌ | ❌ | ❌ |
| `/perfil` | GET | ✅ | ✅ | ✅ | ✅ |
| `/perfil` | PUT | ✅ | ✅ | ✅ | ✅ |
| `/` (buscar usuarios) | GET | ✅ | ❌ | ❌ | ❌ |
| `/:id` | GET | ✅ | ❌ | ❌ | ❌ |
| `/:id` | PUT | ✅ | ❌ | ❌ | ❌ |
| `/:id` | DELETE | ✅ | ❌ | ❌ | ❌ |

## Módulo: Préstamos

| Endpoint | Método | Admin | Consultor | Docente | Estudiante |
|----------|--------|-------|-----------|---------|------------|
| `/buscar` | GET | ✅ | ✅ | ❌ | ❌ |
| `/buscar-libros` | GET | ✅ | ✅ | ✅ | ✅ |
| `/buscar-usuarios` | GET | ✅ | ✅ | ❌ | ❌ |
| `/resumen` | GET | ✅ | ✅ | ❌ | ❌ |
| `/mis-prestamos` | GET | ✅ | ✅ | ✅ | ✅ |
| `/estado/:estado` | GET | ✅ | ✅ | ❌ | ❌ |
| `/:id/cerrar` | PUT | ✅ | ❌ | ❌ | ❌ |
| `/crear` | POST | ✅ | ❌ | ❌ | ❌ |
| `/reservas` | GET | ✅ | ✅ | ❌ | ❌ |
| `/reservas/vigentes` | GET | ✅ | ✅ | ❌ | ❌ |
| `/reservas/expiradas` | GET | ✅ | ✅ | ❌ | ❌ |
| `/reservas/mis-reservas/vigentes` | GET | ✅ | ✅ | ✅ | ✅ |
| `/reservas/mis-reservas/expiradas` | GET | ✅ | ✅ | ✅ | ✅ |
| `/reservas/mis-reservas` | GET | ✅ | ✅ | ✅ | ✅ |
| `/reservas/usuario/:usuarioId` | GET | ✅ | ✅ | ✅ | ✅ |
| `/reserva/:id` | GET | ✅ | ✅ | ✅ | ✅ |
| `/reservar-libro` | POST | ✅ | ✅ | ✅ | ✅ |
| `/:id/activar-reserva` | POST | ✅ | ✅ | ❌ | ❌ |
| `/:id/cancelar-reserva` | POST | ✅ | ✅ | ✅ | ✅ |
| `/renovar/:id` | POST | ✅ | ❌ | ❌ | ❌ |
| `/:id` | GET | ✅ | ✅ | ✅ | ✅ |
| `/` (obtener todos) | GET | ✅ | ✅ | ❌ | ❌ |
| `/` (crear préstamo) | POST | ✅ | ❌ | ❌ | ❌ |

Módulo: Libros

| Endpoint | Método | Admin | Consultor | Docente | Estudiante |
|----------|--------|-------|-----------|---------|------------|
| `/categorias` | GET | ✅ | ✅ | ✅ | ✅ |
| `/categorias/:id` | GET | ✅ | ✅ | ✅ | ✅ |
| `/categorias` | POST | ✅ | ✅ | ❌ | ❌ |
| `/categorias/:id` | PUT | ✅ | ✅ | ❌ | ❌ |
| `/categorias/:id` | DELETE | ✅ | ✅ | ❌ | ❌ |
| `/` (libros) | GET | ✅ | ✅ | ✅ | ✅ |
| `/:id` | GET | ✅ | ✅ | ✅ | ✅ |
| `/` (crear libro) | POST | ✅ | ✅ | ❌ | ❌ |
| `/:id` | PUT | ✅ | ✅ | ❌ | ❌ |
| `/:id` | DELETE | ✅ | ✅ | ❌ | ❌ |
| `/:libroId/ejemplares` | POST | ✅ | ✅ | ❌ | ❌ |
| `/:libroId/ejemplares/:ejemplarId` | DELETE | ✅ | ✅ | ❌ | ❌ |

Módulo: Estadísticas

| Endpoint | Método | Admin | Consultor | Docente | Estudiante |
|----------|--------|-------|-----------|---------|------------|
| `/categorias` | GET | ✅ | ✅ | ❌ | ❌ |
| `/metricas` | GET | ✅ | ✅ | ❌ | ❌ |
| `/tendencias` | GET | ✅ | ✅ | ❌ | ❌ |
| `/libros/top` | GET | ✅ | ✅ | ❌ | ❌ |
| `/libro` | GET | ✅ | ✅ | ❌ | ❌ |

Resumen de Permisos por Rol:

- **Admin**: Acceso completo a todos los endpoints
- **Consultor**: Acceso principalmente a consultas, búsquedas, estadísticas y gestión básica de libros/categorías, pero no puede modificar usuarios ni realizar ciertas operaciones administrativas
- **Docente**: Solo puede acceder a su perfil, buscar libros, gestionar sus préstamos y reservas
- **Estudiante**: Mismos permisos que docente
