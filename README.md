# Laboratorio Modelado MongoDB

Repositorio del **Laboratorio Módulo 1A — Bootcamp Backend Node.js**.

Aquí se documenta y entrega el modelado de la base de datos para un **portal eLearning** orientado al mundo de la programación.

---

## Descripción del laboratorio

El objetivo fue diseñar un modelo de datos en MongoDB que soportara:

- Un portal con **cursos, videos, artículos y autores**.
- Consultas frecuentes: últimos cursos publicados, cursos por categoría, detalle de curso y detalle de video con autor.
- Optimización para **lecturas frecuentes** y pocas escrituras.
- Aplicación de **patrones de modelado en MongoDB** (Relaciones, Subset, Extended Reference, Tree Pattern, etc.).

---

## Estructura del repositorio

```
mogo_lab_modelado/
│
├── basico/                → Parte obligatoria
│   ├── diagrama.png       → Diagrama del modelo básico (MongoModeler)
│   ├── explicacion.md     → Justificación del modelado básico
│   └── backup_obligatorio/
│       ├── categorias.json
│       ├── autores.json
│       ├── cursos.json
│       ├── videos.json
│       ├── articulos.json
│       └── README.md
│
└── opcional/              → Parte opcional
    ├── diagrama.png       → Diagrama del modelo extendido (MongoModeler)
    ├── explicacion.md     → Justificación del modelado opcional
    └── backup_opcional/
        ├── categorias.json
        ├── planes.json
        ├── usuarios.json
        ├── cursos.json
        ├── metricas_videos.json
        └── README.md
```

---

## Entregables

### Parte básica

- **Colecciones:** `categorias`, `autores`, `cursos`, `videos`, `articulos`.
- **Patrones aplicados:**
  - Referencia Extendida (autores en cursos y videos).
  - Subset Pattern (lecciones dentro de cursos).
  - Separación de contenido externo (`descripcionGuid`, `videoGuid`, etc.).
  - Patrón Atributo (redes sociales en autores).
- **Backup JSON:** datos de ejemplo para validar las colecciones.

### Parte opcional

- **Categorías jerárquicas** → Tree Pattern (`padreId`, `ancestros[]`, `ruta`, `profundidad`).
- **Usuarios y planes de suscripción** → subdocumentos embebidos en `usuarios.suscripciones[]`, relación a `planes`.
- **Control de visibilidad** → `cursos.visibilidad`, `cursos.nivelRequeridoPlanId`, `videos.esPreview`.
- **Métricas de videos** → colección `metricas_videos` con vistas acumuladas (Patrón Computed/Approximation).
- **Backup JSON:** datos de ejemplo para categorías jerárquicas, usuarios, planes, cursos extendidos y métricas.

---

## Mapa comparativo

El siguiente esquema resume la evolución del modelo **básico** hacia el **opcional**:
![Diagrama de colecciones](mapa_basico_opcional.png)

---

## Uso de los backups

1. Abrir MongoDB Compass o usar `mongoimport`.
2. Seleccionar la base de datos (ej. `elearning_lab`).
3. Importar los `.json` de cada carpeta (`basico/backup_obligatorio` u `opcional/backup_opcional`).
4. Explorar colecciones y validar que reflejen el modelo explicado en cada `explicacion.md`.

---

## Conclusión

Este laboratorio muestra cómo modelar una base de datos MongoDB para un portal de cursos, aplicando distintos patrones según las necesidades:

- **Eficiencia de lectura** (Extended Reference, Subset Pattern).
- **Escalabilidad de contenidos** (Separación de contenido externo).
- **Flexibilidad jerárquica** (Tree Pattern).
- **Gestión de acceso** (Usuarios/Planes, visibilidad).
- **Análisis de uso** (Métricas aproximadas).
