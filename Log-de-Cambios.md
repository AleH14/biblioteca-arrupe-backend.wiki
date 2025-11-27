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

# Fix: Catálogo y Préstamos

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



