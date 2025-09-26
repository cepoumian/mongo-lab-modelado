# Backup de ejemplo – Parte opcional

Esta carpeta contiene datos de ejemplo en formato **JSON** que corresponden a las extensiones opcionales del modelo de datos del portal eLearning.

Los documentos ilustran el uso de los patrones de modelado aplicados en la parte opcional.

## Contenido

- **categorias.json**
  - Jerarquía de categorías usando **Tree Pattern**.
  - Ejemplo:
    - `Front End → React → Testing`
    - `DevOps → Docker`
  - Campos clave: `padreId`, `ancestros[]`, `ruta`, `profundidad`.
- **planes.json**
  - Definición de planes de suscripción.
  - Ejemplo: Plan **Básico** y Plan **Premium**.
  - Incluye: `slug`, `nombre`, `nivelAcceso`, `descripcion`, `precioMensual`.
- **usuarios.json**
  - Usuarios con distintos escenarios de acceso.
  - Ejemplo:
    - Carlos → suscripción activa a plan Premium.
    - Lucía → sin suscripción, pero con compra individual de curso.
  - Demuestra el uso de **subdocumentos embebidos** (`suscripciones[]`) y **referencias a planes y cursos**.
- **cursos.json** (extendido)
  - Incluye el campo `nivelRequeridoPlanId` apuntando a un plan específico.
  - Ejemplo: Curso **Node.js desde cero** requiere Plan Premium.
  - También mantiene `autores[]` y `lecciones[]` del modelo básico.
- **metricas_videos.json**
  - Métricas acumuladas de vistas por video.
  - Aplica el patrón **Computed/Approximation**.
  - Campos: `videoId`, `vistasAcumuladas`, `actualizadoEn`.

## Notas

- Estos datos son **ejemplo mínimo** (2–3 documentos por colección).
- Están pensados para ilustrar las relaciones y patrones explicados en `opcional/explicacion.md`.
- Pueden importarse en MongoDB con `mongoimport` o cargarse en MongoDB Compass para validar el modelo.
