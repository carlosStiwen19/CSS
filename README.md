# Proyecto Catálogo CSS - Modelo de Caja

Este repositorio contiene el desarrollo del **Momento 2: Misión de Apropiación** del programa de formación del SENA, enfocado en la aplicación estricta del modelo de caja tradicional y la estructuración semántica de interfaces web.

## Estructura del Proyecto
- **index.html**: Archivo principal con la maquetación semántica (`header`, `main`, `aside`, `footer`, `article`).
- **estilos.css**: Hoja de estilos con reglas tradicionales (`inline-block`, `box-sizing: border-box`, `padding`, `margin`).
- **img/**: Carpeta que almacena los recursos gráficos oficiales como el logo de la heladería.

---

## Hallazgos: El Modelo de Caja

1. **Diferencia práctica entre Margin y Padding:**
   - El **Padding** es el espacio de relleno interno que se ubica entre el contenido de un elemento y su borde, permitiendo que los textos o elementos internos no queden pegados a los límites de la caja.
   - El **Margin** es el margen exterior que separa de manera física a un elemento de los demás elementos hermanos que lo rodean en la pantalla, evitando colisiones visuales directas.

2. **Por qué es obligatorio usar `box-sizing: border-box`:**
   - Es fundamental porque le indica al navegador que incluya tanto el relleno (*padding*) como los bordes (*border*) dentro de las dimensiones totales de ancho y alto que se le hayan asignado al elemento. Esto evita que las cajas se desborden o se descuadren al sumarles tamaños adicionales.

3. **Cómo se ven afectados los elementos hermanos cuando le aplicas un margen grande a uno de ellos:**
   - Al aplicarle un margen exterior muy grande a un elemento en particular, este empuja de forma evidente a los elementos hermanos adyacentes o inferiores, alterando el flujo tradicional de la interfaz y pudiendo provocar saltos de línea no deseados en diseños basados en bloques o `inline-block`.
 
 Qué significa BEM (Block, Element, Modifier) y cómo se escribe visualmente.

Por qué dividir el CSS en varios archivos facilita el trabajo en equipo.

Cómo esta metodología evita la guerra de especificidad manteniendo un peso plano (valor 10). 

## Hallazgos: Grid CSS Avanzado

1. **Legibilidad con `grid-template-areas`:** Usar nombres descriptivos para las zonas del layout (`header`, `contenido`, `footer` o `sidebar`) permite ver la distribución de la pantalla casi como un mapa visual dentro del mismo CSS. Así es mucho más fácil entender dónde va cada bloque y hacer cambios sin perderse contando líneas o coordenadas numéricas.
2. **Matemática de `repeat(auto-fit, minmax(280px, 1fr))`:** El navegador calcula cuántas columnas de al menos `280px` caben en el ancho disponible sin desbordarse. El espacio restante se reparte en partes iguales con `1fr` para que las tarjetas crezcan parejo, y cuando el ancho ya no alcanza para otra columna sin bajar de `280px`, los elementos pasan solos a la siguiente fila; además, `auto-fit` colapsa los carriles vacíos para que las tarjetas ocupen todo el ancho disponible de forma limpia.
3. **Regla de oro entre Grid y Flexbox:** Grid se usa para la macro-arquitectura bidimensional (organizar filas y columnas de la estructura general y de la vitrina de productos), mientras que Flexbox se reserva para componentes pequeños o internos unidimensionales (como alinear enlaces o acomodar el contenido y el botón dentro de una tarjeta). 

## Hallazgos: Mobile First y Media Queries

1. **¿Por qué la etiqueta `viewport` es la llave maestra del diseño responsivo?**
   Porque sin `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, los navegadores móviles asumen el ancho de una pantalla de escritorio y encogen toda la página para que quepa, haciendo que los textos y botones se vean diminutos. Al incluirla, el navegador reconoce las dimensiones reales de la pantalla del dispositivo y permite que las reglas CSS y las Media Queries actúen con precisión.

2. **Diferencia de impacto en rendimiento (CPU/Red) entre programar con `min-width` (Mobile First) versus `max-width` (Desktop First):**
   Con el enfoque **Mobile First (`min-width`)**, el navegador descarga y procesa primero una base CSS ligera diseñada para pantallas pequeñas, sumando estilos más complejos únicamente si el dispositivo tiene mayor ancho. En cambio, con **Desktop First (`max-width`)**, un celular con menor capacidad de procesamiento y datos móviles debe cargar todas las reglas pesadas de escritorio para luego anularlas y sobrescribirlas, consumiendo más CPU, memoria y tiempo de renderizado.

3. **¿Cómo lograron las áreas de Grid (`grid-template-areas`) reorganizar zonas completas del HTML sin mover etiquetas físicas?**
   Mediante `grid-area` asignado a cada contenedor semántico (`header`, `sidebar`, `contenido` y `footer`), la estructura visual se controla directamente desde la matriz `grid-template-areas` en CSS. Así, en móvil los bloques fluyen verticalmente en una columna (`"header" "sidebar" "contenido" "footer"`) y, al superar los `768px`, se reubican en dos columnas (`"header header" "sidebar contenido" "footer footer"`) sin duplicar ni alterar el orden del código HTML.