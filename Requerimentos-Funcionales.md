# 📋Requerimientos Funcionales

## 📌1. Gestión de Libros

### 1.1 Alta, edición y baja de libros
- **Historia de usuario (Bibliotecario):**  
  Como bibliotecario quiero poder registrar, editar o eliminar libros en el sistema para mantener el catálogo actualizado.  
- **Criterios de aceptación:**  
  - Formulario de registro con título, autor, ISBN, categoría, editorial, año de publicación y número de ejemplares.  
  - Validación de campos obligatorios.  
  - Confirmación antes de eliminar un registro.
- **Issue:**  

### 1.2 Búsqueda y filtrado avanzado
- **Historia de usuario (Bibliotecario/Estudiante):**  
  Como usuario quiero buscar y filtrar libros por título, autor, categoría o ISBN para encontrar fácilmente el material que necesito.  
- **Criterios de aceptación:**  
  - Campo de búsqueda con filtros combinables.  
  - Resultados mostrados en lista o tabla con paginación.
- **Issue:**  

### 1.3 Disponibilidad de libros
- **Historia de usuario (Estudiante):**  
  Como estudiante quiero consultar la disponibilidad de un libro para saber si está prestado o disponible.  
- **Criterios de aceptación:**  
  - Estado visible en los resultados de búsqueda.  
  - Opción de ver número de ejemplares disponibles y reservados.
- **Issue:**  

---

## 📌2. Gestión de Préstamos y Devoluciones

### 2.1 Registro de préstamos
- **Historia de usuario (Bibliotecario):**  
  Como bibliotecario quiero registrar un préstamo indicando fecha de entrega y devolución estimada para controlar los tiempos de uso.  
- **Criterios de aceptación:**  
  - Selección del libro y estudiante desde listas.  
  - Cálculo automático de fecha de devolución (según política de la biblioteca).
- **Issue:**  

### 2.2 Devolución de ejemplares
- **Historia de usuario (Bibliotecario):**  
  Como bibliotecario quiero registrar la devolución de un libro para actualizar el inventario.  
- **Criterios de aceptación:**  
  - Cambio automático del estado del ejemplar a "disponible".  
  - Registro en el historial de préstamos.
- **Issue:**  

### 2.3 Control de disponibilidad
- **Historia de usuario (Sistema):**  
  El sistema debe actualizar automáticamente la disponibilidad de los ejemplares cuando se registren préstamos o devoluciones.  

### 2.4 Reservación de libros
- **Historia de usuario (Estudiante):**  
  Como estudiante quiero reservar un libro en línea para asegurarme de poder retirarlo cuando esté disponible.  
- **Criterios de aceptación:**  
  - Notificación al estudiante cuando el ejemplar reservado quede disponible.  
  - Límite de reservas activas por usuario.
- **Issue:**  

---

## 📌3. Alertas Automáticas

### 3.1 Notificaciones de vencimiento
- **Historia de usuario (Estudiante):**  
  Como estudiante quiero recibir un correo electrónico cuando se acerque la fecha de devolución para evitar retrasos.  
- **Historia de usuario (Bibliotecario):**  
  Como bibliotecario quiero que el sistema notifique automáticamente los préstamos próximos a vencer para facilitar el seguimiento.  
- **Criterios de aceptación:**  
  - Envío automático 2 días antes de la fecha límite.  
  - Recordatorio adicional en caso de retraso.
- **Issue:**  

---

## 📌4. Reportes

### 4.1 Reporte de inventario
- **Historia de usuario (Bibliotecario):**  
  Como bibliotecario quiero generar un reporte del inventario actual para conocer el estado de los recursos disponibles.  
- **Criterios de aceptación:**  
  - Exportación en formato PDF/Excel.
- **Issue:**  

### 4.2 Historial de préstamos
- **Historia de usuario (Bibliotecario):**  
  Como bibliotecario quiero consultar el historial de préstamos para tener trazabilidad de los ejemplares.
- **Issue:**  

### 4.3 Libros más solicitados
- **Historia de usuario (Bibliotecario):**  
  Como bibliotecario quiero visualizar cuáles son los libros más solicitados para optimizar adquisiciones.
- **Issue:**  

---

## 📌5. Gestión de Usuarios

### 5.1 Creación de cuentas
- **Historia de usuario (Bibliotecario):**  
  Como bibliotecario quiero registrar cuentas de estudiantes y bibliotecarios para controlar el acceso al sistema.  
- **Criterios de aceptación:**  
  - Formulario de registro con datos básicos (nombre, correo, rol).  
  - Validación de correo único. 
- **Issue:** 

### 5.2 Roles y permisos
- **Historia de usuario (Sistema):**  
  El sistema debe permitir diferenciar roles con distintos niveles de acceso (Bibliotecario vs Estudiante).  
- **Criterios de aceptación:**  
  - Los estudiantes no pueden modificar registros de libros.  
  - Los bibliotecarios tienen acceso a todos los módulos administrativos.
- **Issue:**  

### 5.3 Autenticación
- **Historia de usuario (Todos los usuarios):**  
  Como usuario quiero iniciar sesión de manera segura para acceder a mis funciones según mi rol.  
- **Criterios de aceptación:**  
  - Inicio de sesión con correo y contraseña.  
  - Recuperación de contraseña vía correo electrónico.  
- **Issue:**
