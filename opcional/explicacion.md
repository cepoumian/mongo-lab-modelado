# Explicación – Parte Opcional (Laboratorio Modelado MongoDB)

## Introducción

En la parte opcional del laboratorio extendimos el modelo básico de datos para cubrir casos de uso más avanzados en el portal eLearning:

- **Jerarquía de categorías** con el patrón Tree.
- **Usuarios y suscripciones** a planes de acceso.
- **Control de visibilidad** de cursos y videos.
- **Métricas de visualización** para videos.

El objetivo es preparar el modelo para soportar escalabilidad, flexibilidad en el acceso y análisis de uso, manteniendo el enfoque en un alto volumen de lecturas.

---

## Diagrama de colecciones

## ![Diagrama de colecciones](diagrama.png)

## Categorías con jerarquía (Tree Pattern)

La colección `categorias` se rediseñó para soportar subniveles.

Campos clave:

- `padreId`: referencia al `_id` del padre (null si es raíz).
- `ancestros[]`: lista de ObjectId desde la raíz hasta el padre.
- `ruta`: string con la ruta legible (`front-end/react/testing`).
- `profundidad`: nivel en el árbol (raíz=0, hijo=1, etc.).
- `orden`: número para ordenar hermanos.

**Patrón aplicado:** Tree Pattern

- Permite recuperar subárboles mediante búsquedas por `ancestros`.
- Mantiene rutas y profundidad precalculadas para optimizar consultas.

---

## Usuarios y suscripciones

La colección `usuarios` representa a los estudiantes registrados.

Campos clave:

- `estado`: string con valores `"activo"` o `"suspendido"` (**enum lógico**).
- `suscripciones[]`: array embebido con histórico y estado de suscripción.
  - Incluye `planId` (ref a `planes._id`), `estado`, fechas y `renovacionAuto`.
- `compras[]`: lista de cursos comprados directamente.

La colección `planes` define los planes de suscripción:

- `slug`, `nombre`, `nivelAcceso`, `descripcion`, `precioMensual`.

**Patrón aplicado:**

- Subdocumentos embebidos (`usuarios.suscripciones[]`).
- Relación 1→M hacia `planes` mediante `planId`.

---

## Cursos y visibilidad

En la colección `cursos` añadimos:

- `visibilidad`: string con valores `"publico" | "mixto" | "privado"` (**enum lógico**).
- `nivelRequeridoPlanId`: referencia a `planes._id` (cuando un curso requiere un plan específico).

En la colección `videos` añadimos:

- `esPreview`: booleano que marca si un video es gratuito o parte de la sección libre de un curso.

**Decisión:**

- Controlar acceso con reglas simples (`visibilidad` y `esPreview`) evita consultas complejas en tiempo de lectura.
- Delegamos la lógica de validación de acceso a la aplicación, no a la base de datos.

---

## Métricas de visualización

Creamos la colección `metricas_videos` para almacenar vistas acumuladas:

- `videoId`: referencia a `videos._id`.
- `vistasAcumuladas`: número entero.
- `actualizadoEn`: fecha de última actualización.

**Patrón aplicado:** Computed / Approximation

- No contamos las vistas en tiempo real.
- Se acumulan y actualizan de forma periódica o por lotes.
- Evitamos sobrecargar los documentos principales de `videos`.

---

## Convenciones de enumeraciones

En MongoDB no existe un tipo `enum` nativo.

Nuestra convención es:

- Guardar los valores como **string** (`estado`, `visibilidad`, `nivelAcceso`).
- Documentar los valores permitidos.

Ejemplo en `usuarios.estado`: `"activo" | "suspendido"`.

---

## Resumen de patrones aplicados

- **Tree Pattern** → `categorias` jerárquicas (`padreId`, `ancestros`, `ruta`, `profundidad`).
- **Referencia Extendida** → `cursos.autores[]`, `videos.autor`.
- **Subset Pattern** → `cursos.lecciones[]`.
- **Separación de contenido externo** → `bioGuid`, `descripcionGuid`, `videoGuid`, `transcripcionGuid`.
- **Patrón Atributo** → `autores.redes[]` como `{k,v}`.
- **Subdocumentos embebidos** → `usuarios.suscripciones[]`.
- **Computed / Approximation** → `metricas_videos`.
- **Enumeraciones lógicas (string)** → `usuarios.estado`, `cursos.visibilidad`, `planes.nivelAcceso`.
