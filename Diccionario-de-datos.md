# Diccionario de Datos - Biblioteca Arrupe

## 📚 Modelo: Libro

### Documento Principal
| Nombre | Tipo de datos | Descripción / Propósito | Tamaño o longitud | Restricciones / Reglas de integridad | Valores permitidos / Dominio | Valores por defecto |
|--------|---------------|-------------------------|-------------------|--------------------------------------|-----------------------------|---------------------|
| _id | ObjectId | Identificador único del documento | 12 bytes | Único, automático | Cualquier ObjectId válido | Generado automáticamente |
| autor | String | Nombre del autor del libro | Hasta 255 caracteres | Required | Texto válido | - |
| editorial | String | Editorial que publicó el libro | Hasta 255 caracteres | Required | Texto válido | - |
| isbn | String | ISBN del libro | Hasta 13 caracteres | Required, Unique | Formato ISBN válido | - |
| precio | Number | Precio del libro | Double | Required, min: 0 | Números positivos | - |
| titulo | String | Título del libro | Hasta 255 caracteres | Required | Texto válido | - |
| fechaRegistro | Date | Fecha de registro en el sistema | - | - | Fechas válidas | Date.now |
| imagenURL | String | URL de la imagen de portada | Hasta 1024 caracteres | - | URL válida o null | null |
| createdAt | Date | Fecha de creación del documento | - | Automático | Fechas válidas | Timestamp automático |
| updatedAt | Date | Fecha de última actualización | - | Automático | Fechas válidas | Timestamp automático |

### Subdocumento: Categoria
| Nombre | Tipo de datos | Descripción / Propósito | Tamaño o longitud | Restricciones / Reglas de integridad | Valores permitidos / Dominio | Valores por defecto |
|--------|---------------|-------------------------|-------------------|--------------------------------------|-----------------------------|---------------------|
| descripcion | String | Descripción de la categoría | Hasta 255 caracteres | Required | Texto válido | - |

### Subdocumento: Ejemplar
| Nombre | Tipo de datos | Descripción / Propósito | Tamaño o longitud | Restricciones / Reglas de integridad | Valores permitidos / Dominio | Valores por defecto |
|--------|---------------|-------------------------|-------------------|--------------------------------------|-----------------------------|---------------------|
| _id | ObjectId | Identificador único del ejemplar | 12 bytes | Único, automático | Cualquier ObjectId válido | Generado automáticamente |
| cdu | String | Clasificación Decimal Universal | Hasta 50 caracteres | Required | Texto válido | - |
| estado | String | Estado actual del ejemplar | - | - | ["disponible", "prestado", "reservado", "fuera de servicio"] | "disponible" |
| ubicacionFisica | String | Ubicación física en la biblioteca | Hasta 100 caracteres | Required | Texto válido | - |

## 📋 Modelo: Prestamo

### Documento Principal
| Nombre | Tipo de datos | Descripción / Propósito | Tamaño o longitud | Restricciones / Reglas de integridad | Valores permitidos / Dominio | Valores por defecto |
|--------|---------------|-------------------------|-------------------|--------------------------------------|-----------------------------|---------------------|
| _id | ObjectId | Identificador único del préstamo | 12 bytes | Único, automático | Cualquier ObjectId válido | Generado automáticamente |
| ejemplarId | ObjectId | Referencia al ejemplar prestado | 12 bytes | Required, Ref: "Libro" | ObjectId válido existente en Libro | - |
| usuarioId | ObjectId | Referencia al usuario que solicitó el préstamo | 12 bytes | Required, Ref: "Usuario" | ObjectId válido existente en Usuario | - |
| estado | String | Estado actual del préstamo | - | - | ["activo", "finalizado"] | "activo" |
| fechaPrestamo | Date | Fecha en que se realizó el préstamo | - | Required | Fechas válidas | Date.now |
| fechaDevolucionEstimada | Date | Fecha estimada de devolución | - | Required | Fechas válidas | - |
| fechaDevolucionReal | Date | Fecha real de devolución | - | - | Fechas válidas o null | null |
| createdAt | Date | Fecha de creación del documento | - | Automático | Fechas válidas | Timestamp automático |
| updatedAt | Date | Fecha de última actualización | - | Automático | Fechas válidas | Timestamp automático |

### Subdocumento: Notificacion
| Nombre | Tipo de datos | Descripción / Propósito | Tamaño o longitud | Restricciones / Reglas de integridad | Valores permitidos / Dominio | Valores por defecto |
|--------|---------------|-------------------------|-------------------|--------------------------------------|-----------------------------|---------------------|
| _id | ObjectId | Identificador único de la notificación | 12 bytes | Único, automático | Cualquier ObjectId válido | Generado automáticamente |
| asunto | String | Asunto de la notificación | Hasta 255 caracteres | Required | Texto válido | - |
| fechaEnvio | Date | Fecha de envío de la notificación | - | Required | Fechas válidas | - |
| mensaje | String | Contenido del mensaje | Hasta 1000 caracteres | Required | Texto válido | - |

## 👥 Modelo: Usuario

### Documento Principal
| Nombre | Tipo de datos | Descripción / Propósito | Tamaño o longitud | Restricciones / Reglas de integridad | Valores permitidos / Dominio | Valores por defecto |
|--------|---------------|-------------------------|-------------------|--------------------------------------|-----------------------------|---------------------|
| _id | ObjectId | Identificador único del usuario | 12 bytes | Único, automático | Cualquier ObjectId válido | Generado automáticamente |
| nombre | String | Nombre completo del usuario | Hasta 255 caracteres | Required, trim | Texto válido | - |
| email | String | Correo electrónico del usuario | Hasta 255 caracteres | Required, Unique, lowercase, match regex | Formato email válido | - |
| password | String | Contraseña cifrada del usuario | Mínimo 6 caracteres | Required | Texto cifrado | - |
| telefono | String | Número de teléfono | Hasta 20 caracteres | - | Números y símbolos o null | null |
| rol | String | Rol del usuario en el sistema | - | - | ["estudiante", "profesor", "admin"] | "estudiante" |
| activo | Boolean | Estado de la cuenta del usuario | - | - | true/false | true |
| createdAt | Date | Fecha de creación del documento | - | Automático | Fechas válidas | Timestamp automático |
| updatedAt | Date | Fecha de última actualización | - | Automático | Fechas válidas | Timestamp automático |

## 🔄 Relaciones entre Modelos

1. **Prestamo → Usuario**: Relación muchos a uno (muchos préstamos pueden pertenecer a un usuario)
2. **Prestamo → Libro (ejemplar)**: Relación muchos a uno (muchos préstamos pueden referenciar ejemplares de libros)
3. **Libro → Ejemplares**: Relación uno a muchos (un libro puede tener múltiples ejemplares)
4. **Prestamo → Notificaciones**: Relación uno a muchos (un préstamo puede tener múltiples notificaciones)

## 📝 Notas Adicionales

- Los campos `timestamps: true` generan automáticamente `createdAt` y `updatedAt`
- Las contraseñas deben cifrarse antes de almacenarse (bcrypt recomendado)
- El campo `email` se convierte automáticamente a minúsculas
- El campo `nombre` se limpia automáticamente de espacios innecesarios (trim)
- Los campos con `ref` establecen relaciones entre colecciones
- Los enum restringen los valores posibles para esos campos