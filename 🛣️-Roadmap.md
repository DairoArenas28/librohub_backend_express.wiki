# 📚 Roadmap del Proyecto 

## 🎯 MVP (Producto Mínimo Viable)

| Módulo            | Funcionalidades MVP                                                               | Estado      |
|------------------|------------------------------------------------------------------------------------|-------------|
| Autenticación    | Registro, login, recuperación de contraseña con token de 6 dígitos                 | Completado  |
| Catálogo         | Grid de libros por categoría, filtros por categoría y año, búsqueda                | Completado  |
| Lectura          | Vista detalle de libro, botón Leer, calificación, sinopsis                         | Completado  |
| Comentarios      | Comentarios por libro con moderación (`is_active`)                                 | Completado  |
| Admin — Libros   | Crear, actualizar, eliminar libros + subida de archivos                            | Completado  |
| Admin — Usuarios | Gestión de cuentas, activar/desactivar usuarios                                    | Completado  |
| Base de Datos    | PostgreSQL, ENUMs, triggers, índices                                               | Completado  |

---

## 🚀 Funcionalidades Añadidas (Post-MVP)

| Funcionalidad    | Descripción                                                                | Estado     |
|------------------|----------------------------------------------------------------------------|------------|
| Lector integrado | Visor de PDF/EPUB dentro de la app (sin abrir otra app externa)            | Completado |
| Notificaciones   | Notifica al usuario cuando hay nuevos libros                               | Completado |
| API documentada  | Endpoints documentados                                                     | Completado |

---

## 🧭 Notas Generales

- El MVP cubre completamente el flujo principal: autenticación → exploración → lectura → interacción.
- Las funcionalidades añadidas mejoran significativamente la experiencia de usuario (UX).
- El proyecto está listo para escalar con nuevas funcionalidades según necesidades de negocio.

## 🔮 Futuro

- Mejoras en UI
- Recomendaciones de libros
- Sistema de favoritos
- Comentarios y calificaciones