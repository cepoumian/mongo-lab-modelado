# Backup de ejemplo – Parte básica

Esta carpeta contiene datos de ejemplo en formato **JSON** exportados de MongoDB Compass / `mongoexport`.

Los archivos representan un pequeño conjunto de documentos para validar el modelo de datos definido en la parte obligatoria del laboratorio.

## Contenido

- **categorias.json**
  - Ejemplo de áreas temáticas del portal.
  - Incluye: `slug`, `nombre`.
- **autores.json**
  - Lista de autores con metadatos básicos.
  - Incluye: `nombre`, `bioGuid`, `avatarUrl`.
  - El campo `redes` aplica el **Patrón Atributo** (`{k, v}[]`) para soportar redes sociales flexibles.
- **cursos.json**
  - Cursos publicados en el portal.
  - Incluye: `slug`, `titulo`, `categoriaId`, `fechaPublicacion`, `descripcionGuid`.
  - Campos embebidos:
    - `autores[]` → **Patrón Referencia Extendida** (id + nombre).
    - `lecciones[]` → **Patrón Subconjunto** (id, título, duración, orden).
- **videos.json**
  - Videos asociados a cursos.
  - Incluye: `cursoId`, `categoriaId`, `titulo`, `duracionSegundos`, `videoGuid`, `esPreview`.
  - Objeto embebido `autor` → **Patrón Referencia Extendida**.
- **articulos.json**
  - Artículos que acompañan un curso.
  - Incluye: `cursoId`, `titulo`, `articuloGuid`, `fechaPublicacion`.

## Notas

- Estos datos son solo **ejemplo** (2–3 documentos por colección).
- Sirven para demostrar cómo se aplican los patrones de modelado y validar consultas básicas (últimos cursos, cursos por categoría, ficha de curso, ficha de video).
- Pueden importarse en MongoDB con `mongoimport` o visualizarse en MongoDB Compass.
