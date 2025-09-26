# Laboratorio – Modelado de base de datos MongoDB (Portal eLearning)

## Introducción

En este laboratorio se nos pidió modelar la base de datos para un portal de **eLearning** orientado al mundo de la programación.

El portal incluye **cursos**, **videos**, **artículos** y **autores**, además de una categorización por áreas temáticas (Front End, Backend, DevOps, etc.).

El objetivo del modelado es:

- Poder mostrar **los últimos cursos publicados**.
- Listar **cursos por área temática**.
- Mostrar un **curso con su temario (videos/artículos)**.
- Mostrar un **video con su autor**.

El sistema tendrá un **alto volumen de lectura** y pocas escrituras diarias, por lo que hemos priorizado optimizaciones de consulta y uso eficiente de memoria (working set).

---

## Diagrama de colecciones

![Diagrama de colecciones](diagrama.png)

Colecciones principales:

- **categorias**
- **autores**
- **cursos**
- **videos**
- **articulos** (opcional)

---

## Diseño de las colecciones

### **categorias**

```json
{
  "_id": ObjectId,
  "slug": string,
  "nombre": string
}
```

### **autores**

```json
{
  "_id": ObjectId,
  "nombre": string,
  "bioGuid": string,          // contenido largo en CMS externo
  "avatarUrl": string,
  "redes": [
    { "k": string, "v": string }   // Patrón Atributo (opcional)
  ]
}
```

### **cursos**

```json
{
  "_id": ObjectId,
  "slug": string,
  "titulo": string,
  "categoriaId": ObjectId,      // referencia a categorias
  "fechaPublicacion": date,
  "imagenPortada": string,
  "descripcionGuid": string,    // texto largo en CMS externo

  "autores": [                  // Referencia Extendida
    { "id": ObjectId, "nombre": string }
  ],

  "lecciones": [                // Subset Pattern
    { "id": ObjectId, "titulo": string, "duracionSegundos": int, "orden": int }
  ]
}
```

### **videos**

```json
{
  "_id": ObjectId,
  "cursoId": ObjectId,          // referencia a cursos
  "categoriaId": ObjectId,      // referencia a categorias
  "titulo": string,
  "orden": int,
  "duracionSegundos": int,
  "fechaPublicacion": date,
  "videoGuid": string,          // puntero a S3/CDN
  "transcripcionGuid": string,  // puntero a CMS
  "esPreview": bool,

  "autor": {                    // Referencia Extendida
    "id": ObjectId,
    "nombre": string
  }
}
```

### **articulos** (opcional dentro del obligatorio)

```json
{
  "_id": ObjectId,
  "cursoId": ObjectId,          // referencia a cursos
  "titulo": string,
  "articuloGuid": string,       // puntero a CMS
  "orden": int,
  "fechaPublicacion": date
}
```

---

## Patrones aplicados

- **Referencia Extendida (Extended Reference Pattern)**
  - En `cursos.autores[]` y `videos.autor`.
  - Justificación: evitar joins al mostrar fichas de curso y video (páginas más visitadas).
  - Trade-off: si cambia el nombre de un autor, hay que actualizar en varios lugares, pero es poco frecuente.
- **Subset Pattern**
  - En `cursos.lecciones[]`.
  - Justificación: cargar el temario de un curso sin tener que consultar todos los videos.
  - Trade-off: duplicación parcial de datos (id, titulo, duración).
- **Separación de contenido externo**
  - `bioGuid`, `descripcionGuid`, `videoGuid`, `transcripcionGuid`.
  - Justificación: mantener documentos ligeros, evitar inflar el working set con contenido largo o multimedia.
- **Patrón Atributo (Attribute Pattern)** (opcional en `autores.redes`)
  - Justificación: flexibilidad para representar diferentes redes sociales de un autor sin llenar el documento de campos vacíos.

---

## Índices propuestos

- **cursos**
  - `unique(slug)` → garantiza URLs únicas.
  - `(fechaPublicacion desc)` → mostrar últimos cursos.
  - `(categoriaId, fechaPublicacion desc)` → últimos cursos por área.
- **videos**
  - `(cursoId, orden)` → mostrar videos en orden dentro de un curso.
  - `(categoriaId, fechaPublicacion desc)` → últimos videos por área.
- **autores**
  - `(nombre)` → búsquedas por nombre (opcional).

---

## Notas adicionales

- La relación **N:M entre autores y cursos** se resolvió **sin tabla intermedia**, usando **referencia extendida** en `cursos.autores[]`.
- Este diseño está preparado para crecer a cientos de cursos y miles de videos sin afectar el rendimiento del _working set_.
