<div align="center">

# Fundamentos de Almacenamiento de Información

**Curso interactivo de bases de datos en 10 módulos: del modelo relacional al despliegue en la nube.**

Docente: Ing. Andrés Felipe Osorio Quintero

[Ver el curso en YouTube](https://youtube.com/playlist?list=PLHO2Xa66Ddbc&si=2XbHnjmUVaOm9FTu)

</div>

---

## Descripción

Sitio web dinámico y responsive, en azul y blanco, donde cada módulo es un botón desplegable. Cada tema explica qué es, cómo se usa y por qué seguirá siendo importante hacia el futuro, con una mirada actualizada que incluye IA, la nube, bases vectoriales y seguridad moderna.

> Sin dependencias, sin instalación y sin servidor propio: solo HTML, CSS y JavaScript.

## Módulos

| N.º | Módulo | Temas principales |
|---|---|---|
| 1 | Introducción a las bases de datos | Definición, historia, ventajas y desventajas |
| 2 | Modelos de datos y diseño | Tablas, claves, modelo entidad-relación, diseño conceptual y lógico |
| 3 | Teoría de la normalización | 1FN, 2FN, 3FN, BCNF y ejemplos prácticos |
| 4 | Introducción a SQL | DDL, DML, SELECT, JOIN, agregaciones |
| 5 | Administración y gestión | Roles, seguridad, copias, restricciones, transacciones |
| 6 | Proyectos prácticos | Requerimientos, diseño, implementación y consultas |
| 7 | SQL avanzado | Subconsultas, vistas, procedimientos, triggers, optimización |
| 8 | Bases de datos NoSQL | Documentales, clave-valor, grafos, MongoDB y CRUD |
| 9 | Conexión con aplicaciones | Drivers, web, APIs, CRUD y seguridad |
| 10 | Proyecto integrador | Planificación, despliegue, documentación y presentación |

## Funciones

- Módulos desplegables con animación suave.
- Buscador que abre solo los módulos con coincidencias.
- Botones para abrir o cerrar todo.
- Botón directo a la lista de reproducción de YouTube.
- Diseño adaptable a celular, tableta y computador.
- Navegación con teclado y respeto por la preferencia de movimiento reducido.

## Estructura

```text
fundamentos-almacenamiento-informacion/
├── index.html     Estructura de la página
├── styles.css     Diseño azul y blanco, responsive
├── script.js      Contenido (DATA) y comportamiento
└── README.md      Este documento
```

## Uso con Live Server

1. Abre la carpeta del proyecto en Visual Studio Code.
2. Instala la extensión **Live Server** si aún no la tienes.
3. Haz clic derecho sobre `index.html` y elige **Open with Live Server**.

## Publicar en GitHub Pages

1. Crea un repositorio público y sube los cuatro archivos a la raíz.
2. Ve a **Settings**, luego **Pages**.
3. En **Source** elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
4. Tu sitio quedará en `https://TU_USUARIO.github.io/NOMBRE_DEL_REPOSITORIO/`.

## Editar el contenido

Todo el texto está en el arreglo `DATA` de `script.js`. Cada tema se escribe así:

```js
L("Nombre del tema", "Qué es y cómo funciona", "Por qué importa hacia el futuro")
```

---

<div align="center">

*Los datos bien organizados son la base de todo sistema inteligente.*

</div>
