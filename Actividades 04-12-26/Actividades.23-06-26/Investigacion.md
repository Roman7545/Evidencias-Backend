# Investigación: La propiedad `box-sizing` en CSS

**Objetivo:** Comprender el funcionamiento de la propiedad `box-sizing` y aplicarla correctamente en el diseño de una página web.

---

## 1. ¿Qué es la propiedad `box-sizing` en CSS?

La propiedad `box-sizing` establece cómo el navegador debe calcular el ancho total (`width`) y el alto total (`height`) de un elemento HTML dentro del Modelo de Caja (*Box Model*) de CSS. Determina si el relleno interno (`padding`) y el borde (`border`) se suman por fuera de las dimensiones declaradas o si quedan contenidos dentro de ellas.

---

## 2. ¿Para qué sirve y qué problema resuelve?

Sirve para controlar con precisión el tamaño real que ocupan los elementos en el diseño web y evitar desbordamientos inesperados.

* **Problema que resuelve:** Por defecto en CSS, cuando a un contenedor se le asigna un ancho específico (por ejemplo, `width: 300px` o `width: 50%`) y luego se le añade `padding` y `border`, el navegador suma esos valores adicionales al ancho original. Esto provoca que las cajas crezcan más de lo planeado, rompan estructuras de columnas o generen barras de desplazamiento horizontal no deseadas.

---

## 3. ¿Cuál es la diferencia entre `content-box` y `border-box`?

| Característica | `content-box` (Valor por defecto) | `border-box` |
| :--- | :--- | :--- |
| **Qué mide `width` y `height`** | Únicamente el área del contenido interno. | Contenido + `padding` + `border`. |
| **Comportamiento del `padding`** | Se suma por fuera del ancho/alto definido, agrandando la caja. | Se resta del espacio disponible para el contenido interno; la caja mantiene su tamaño exterior. |
| **Comportamiento del `border`** | Se suma por fuera del ancho/alto definido, agrandando la caja. | Se dibuja hacia adentro; la caja mantiene su tamaño exterior. |
| **Márgenes (`margin`)** | Siempre son externos al tamaño de la caja. | Siempre son externos al tamaño de la caja. |

---

## 4. ¿Cómo afecta `box-sizing` al cálculo del ancho (`width`) y alto (`height`) de un elemento?

Supongamos un elemento con las siguientes reglas CSS:

```css
.caja {
  width: 300px;
  height: 150px;
  padding: 20px;
  border: 5px solid black;
}
```

* **Con `box-sizing: content-box`:**
  * **Ancho total real:** $300\text{px} + 20\text{px (izq)} + 20\text{px (der)} + 5\text{px (izq)} + 5\text{px (der)} = \mathbf{350\text{px}}$
  * **Alto total real:** $150\text{px} + 20\text{px (sup)} + 20\text{px (inf)} + 5\text{px (sup)} + 5\text{px (inf)} = \mathbf{200\text{px}}$

* **Con `box-sizing: border-box`:**
  * **Ancho total real:** $\mathbf{300\text{px}}$ (el área útil para el texto se reduce a $250\text{px}$).
  * **Alto total real:** $\mathbf{150\text{px}}$ (el área útil para el texto se reduce a $100\text{px}$).

---

## 5. ¿Por qué es común utilizar la regla `box-sizing: border-box` en todos los elementos de una página?

Aplicar un *reset* global de `border-box` (`* { box-sizing: border-box; }`) es una práctica estándar en el desarrollo frontend moderno por tres razones principales:

1. **Maquetación predecible:** Si defines dos columnas al `50%` de ancho con `padding` interno, ambas caben exactamente una al lado de la otra sin saltar a la siguiente línea.
2. **Facilidad de mantenimiento:** Permite modificar bordes o rellenos internos durante el diseño sin tener que recalcular manualmente los anchos o alturas de los contenedores.
3. **Diseño responsivo:** Al trabajar con porcentajes o unidades relativas (`vw`, `rem`), garantiza que ningún elemento exceda el ancho de su contenedor padre.

---

## 6. Ejemplos de cada valor de `box-sizing`

### Ejemplo con `content-box`

```css
.caja-tradicional {
  box-sizing: content-box;
  width: 200px;
  padding: 15px;
  border: 2px solid #dc2626;
  /* El elemento ocupará 234px de ancho total en pantalla */
}
```

### Ejemplo con `border-box`

```css
.caja-moderna {
  box-sizing: border-box;
  width: 200px;
  padding: 15px;
  border: 2px solid #2563eb;
  /* El elemento ocupará exactamente 200px de ancho total en pantalla */
}
```