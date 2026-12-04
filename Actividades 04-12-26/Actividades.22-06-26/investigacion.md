# Investigación: Metodología BEM y Variables Nativas de CSS

**Objetivo:** Comprender la metodología BEM y el uso de las variables nativas de CSS, aplicándolas en el desarrollo de interfaces web escalables y mantenibles.

---

## Parte 1: Metodología BEM

### 1. ¿Qué es la metodología BEM?
**BEM** (por sus siglas en inglés: **B**lock, **E**lement, **M**odifier / Bloque, Elemento, Modificador) es una convención de nomenclatura para clases en HTML y CSS creada por el equipo de Yandex. Su propósito principal es ayudar a los desarrolladores a comprender la relación entre el HTML y el CSS en un proyecto determinado, facilitando la creación de interfaces modulares y reutilizables.

### 2. ¿Qué problemas resuelve BEM en el desarrollo de interfaces?
* **Conflictos de especificidad:** Evita el uso excesivo de selectores anidados (como `.header .nav ul li a`), manteniendo una especificidad plana y baja (generalmente de una sola clase), lo que hace que sobrescribir estilos sea predecible y sencillo.
* **Colisión de nombres:** Al estructurar los nombres de las clases de forma jerárquica pero plana, se evita que los estilos de un componente afecten accidentalmente a otro en proyectos grandes o colaborativos.
* **Falta de contexto en el CSS:** Permite saber exactamente qué hace una clase, de qué componente depende y cuál es su estado con solo leer su nombre, sin necesidad de revisar el archivo HTML.
* **Dificultad para reutilizar componentes:** Al aislar los estilos dentro de bloques independientes, es posible mover un componente completo de una página a otra (o de un proyecto a otro) sin romper su diseño.

### 3. ¿Cuáles son los conceptos de Block, Element y Modifier?
* **Block (Bloque):** Es una entidad independiente y reutilizable que tiene significado propio por sí misma. Puede contener otros bloques en su interior.
  * *Ejemplos:* `header`, `menu`, `card`, `button`, `form`.
* **Element (Elemento):** Es una parte constitutiva de un bloque que no tiene significado independiente y está semánticamente ligada a su bloque padre. Se separa del bloque usando **dos guiones bajos (`__`)**.
  * *Ejemplos:* `card__title`, `card__image`, `menu__item`, `form__input`.
* **Modifier (Modificador):** Es una bandera o indicador que se aplica a un bloque o a un elemento para cambiar su apariencia, comportamiento o estado. Se separa usando **dos guiones medios (`--`)**.
  * *Ejemplos:* `button--primary`, `button--disabled`, `card--featured`, `menu__item--active`.

### 4. ¿Cómo se utiliza BEM en HTML?
En HTML, se asignan las clases siguiendo la estructura `bloque__elemento--modificador`. Cuando se utiliza un modificador, **siempre** debe ir acompañado de la clase base del bloque o elemento al que modifica.

```html
<!-- Bloque principal: card -->
<article class="card card--highlighted">
  <!-- Elementos dentro del bloque card -->
  <img src="producto.jpg" alt="Producto" class="card__image">
  <div class="card__body">
    <h2 class="card__title">Título de la tarjeta</h2>
    <p class="card__description">Descripción breve del contenido.</p>
    
    <!-- Bloque independiente (button) con modificador -->
    <button class="button button--primary">Comprar ahora</button>
    <button class="button button--secondary">Ver detalles</button>
  </div>
</article>
```

### 5. ¿Cómo se utiliza BEM en CSS?
En CSS, se seleccionan directamente las clases creadas sin anidamientos innecesarios (evitando selectores de etiquetas o descendientes). Esto garantiza que cada regla tenga la misma especificidad.

```css
/* Bloque */
.card {
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 16px;
}

/* Modificador del bloque */
.card--highlighted {
  border-color: #007bff;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

/* Elementos */
.card__title {
  font-size: 1.5rem;
  margin-bottom: 8px;
}

.card__description {
  font-size: 1rem;
  color: #555;
}

/* Bloque botón y sus modificadores */
.button {
  padding: 10px 20px;
  border: none;
  cursor: pointer;
}

.button--primary {
  background-color: #007bff;
  color: #ffffff;
}

.button--secondary {
  background-color: #6c757d;
  color: #ffffff;
}
```

### 6. Ejemplos de nomenclatura correcta e incorrecta utilizando BEM

| Caso | Incorrecto  | Correcto  | Motivo / Explicación |
| :--- | :--- | :--- | :--- |
| **Jerarquía profunda** | `.card__body__header__title` | `.card__title` | BEM no refleja la estructura profunda del DOM; los elementos siempre pertenecen directamente al bloque principal. |
| **Uso de modificadores** | `<button class="button--primary">` | `<button class="button button--primary">` | Un modificador solo contiene los estilos que cambian; necesita la clase base para heredar la estructura principal. |
| **Separadores** | `.card_title-active` | `.card__title--active` | Se debe respetar estrictamente el doble guion bajo (`__`) para elementos y doble guion medio (`--`) para modificadores. |
| **Nombres compuestos** | `.mainNav__listItem` | `.main-nav__list-item` | Se recomienda usar minúsculas y un solo guion medio (`-`) para separar palabras dentro de un mismo nombre. |

---

## Parte 2: Variables Nativas de CSS

### 1. ¿Qué son las variables nativas de CSS (Custom Properties)?
Las variables nativas de CSS (oficialmente llamadas **Propiedades Personalizadas** o *Custom Properties*) son entidades definidas por los autores de CSS que contienen valores específicos que pueden ser reutilizados a lo largo de todo un documento. Se definen utilizando un prefijo de doble guion (`--nombre-variable`) y se acceden mediante la función `var()`.

### 2. ¿Cuáles son sus ventajas y beneficios?
* **Mantenibilidad centralizada:** Permiten cambiar un color, tipografía o espaciado en un solo lugar y que el cambio se refleje automáticamente en todo el sitio web.
* **No requieren preprocesadores:** A diferencia de las variables de Sass o Less, funcionan de forma nativa directamente en el navegador sin necesidad de compilación.
* **Dinamismo en tiempo de ejecución:** Al formar parte del DOM, pueden ser modificadas dinámicamente mediante JavaScript o mediante *Media Queries* (ideal para implementar modo oscuro o diseño responsivo).
* **Herencia y cascada:** Respetan las reglas normales de cascada de CSS, permitiendo sobrescribir variables dentro de componentes específicos.
* **Código más legible:** Facilitan la comprensión del diseño al usar nombres semánticos (ej. `--color-primary` en lugar de `#3b82f6`).

### 3. ¿Cómo se declaran utilizando `:root`?
La pseudo-clase `:root` representa el elemento raíz del documento (la etiqueta `<html>`), pero con mayor especificidad. Declarar las variables dentro de `:root` las convierte en **variables globales**, accesibles desde cualquier selector en toda la hoja de estilos.

```css
:root {
  --nombre-de-variable: valor;
}
```

### 4. ¿Cómo se utilizan mediante la función `var()`?
Para aplicar el valor almacenado en una variable a una propiedad CSS, se utiliza la función `var()`. Además, esta función acepta un segundo parámetro opcional que actúa como **valor de respaldo (fallback)** en caso de que la variable no esté definida.

```css
.elemento {
  /* Uso estándar */
  color: var(--color-texto);
  
  /* Uso con valor de respaldo (fallback) */
  background-color: var(--color-fondo-no-definido, #f4f4f4);
}
```

### 5. Ejemplos prácticos de uso

```css
/* 1. Declaración global en :root */
:root {
  /* Colores */
  --color-primary: #2563eb;
  --color-secondary: #475569;
  --color-background: #f8fafc;
  --color-surface: #ffffff;
  --color-text: #0f172a;

  /* Tipografía y tamaños de fuente */
  --font-main: 'Segoe UI', Roboto, sans-serif;
  --font-size-sm: 0.875rem;
  --font-size-base: 1rem;
  --font-size-lg: 1.25rem;
  --font-size-xl: 1.75rem;

  /* Espaciados */
  --spacing-xs: 0.5rem;
  --spacing-sm: 1rem;
  --spacing-md: 1.5rem;
  --spacing-lg: 2.5rem;

  /* Bordes */
  --border-radius-sm: 4px;
  --border-radius-md: 8px;
}

/* 2. Aplicación en componentes */
body {
  font-family: var(--font-main);
  font-size: var(--font-size-base);
  background-color: var(--color-background);
  color: var(--color-text);
  margin: 0;
  padding: var(--spacing-md);
}

.card {
  background-color: var(--color-surface);
  padding: var(--spacing-md);
  border-radius: var(--border-radius-md);
  margin-bottom: var(--spacing-lg);
}

.card__title {
  font-size: var(--font-size-xl);
  color: var(--color-primary);
  margin-bottom: var(--spacing-xs);
}
```