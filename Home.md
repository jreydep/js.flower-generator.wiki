# ASCII Flowers — Documentación Técnica

Bienvenido a la Wiki de **ASCII Flowers**, un motor de generación procedural de flores en arte ASCII construido con **HTML5 Canvas** y **JavaScript** puro.

---

## Arquitectura y flujo de generación

Cada vez que se solicita una nueva flor (al cargar la página o pulsar **Generar otra flor**), el motor ejecuta un *pipeline* determinista en cuatro fases:

1. **Inicialización de la semilla (*PRNG*):** Se arranca el generador pseudoaleatorio **Mulberry32** a partir de una semilla numérica para garantizar que todas las variaciones posteriores (ángulos, curvaturas, colores y caracteres) sigan una secuencia reproducible.
2. **Cálculo de la cuadrícula (`GRID`):** Se miden las métricas tipográficas (`FONT`) y se calcula dinámicamente el número de filas y columnas (`rows` × `columns`) disponibles en el elemento `<canvas>`.
3. **Composición por componentes (`FLOWER_TYPES`):** Se construye la estructura de la flor por capas independientes en memoria:
   * **Tallo (`STEM`):** Trazo vertical con curvatura e irregularidad orgánica.
   * **Hojas (`LEAVES`):** Ramificaciones laterales con variaciones de longitud, anchura y ángulo.
   * **Pétalos (`PETALS`):** Capas radiales con distribuciones angulares y geometrías configurables.
   * **Pistilo (`PISTIL`):** Núcleo central con variaciones de textura ASCII y luminosidad.
4. **Renderizado en Canvas (`DEBUG`):** Se vuelca la matriz de caracteres y colores sobre el lienzo HTML5 y, si hay categorías de depuración activas, se superponen las guías de métricas, límites o volcados de texto.

---

## Índice de la Wiki

* **[Configuración y Parámetros](Configuración-y-Parámetros)**: Referencia completa de los objetos globales (`FONT`, `GRID`, `COLORS`, `LEAVES`, `PISTIL`, `PETALS`, `STEM`, `FLOWER_TYPES` y `DEBUG`).
* **[Semillas y Mulberry32](Semillas-y-Mulberry32)**: Cómo funciona el motor pseudoaleatorio, la diferencia entre *Random* y *Seed*, y la hoja de ruta para reproducir generaciones exactas.

