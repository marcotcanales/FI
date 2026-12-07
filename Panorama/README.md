# Panorama de la Experiencia de Aprendizaje — Prototipo

Prototipo navegable del dashboard ejecutivo de la Reflexión Estudiantil (UNITEC y CEUTEC).

**Todos los datos son ficticios.** Los docentes (TH de 6 dígitos que empiezan con 9), las secciones, las materias, las cifras y los comentarios se generaron para la demostración y no corresponden a personas ni grupos reales. La versión con datos reales es de uso interno y no se publica en este repositorio.

## Contenido
- `index.html`: el Panorama de la Experiencia de Aprendizaje (dashboard ejecutivo), en un solo archivo.
- `mi-experiencia-de-aula.html`: Mi Experiencia de aula: Lo que mis estudiantes perciben (dashboard docente), con los mismos docentes ficticios. Se abre desde el detalle de cada TH en el Panorama (enlace `mi-experiencia-de-aula.html#TH`).
- `netlify.toml`: configuración de Netlify (publica la raíz y pide a los buscadores no indexar el sitio).

## Publicar
1. Sube estos archivos a la raíz del repositorio en GitHub.
2. En Netlify: *Add new site → Import an existing project*, elige el repositorio y deja el comando de compilación vacío.

## Regla para este repositorio
No agregar aquí archivos con datos reales (Excel, CSV o HTML del Panorama institucional).
