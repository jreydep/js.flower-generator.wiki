# Semillas y Generación Pseudoaleatoria (Mulberry32)

Para lograr que cada flor tenga variaciones orgánicas únicas sin perder la capacidad de analizar o depurar una generación concreta, **ASCII Flowers** sustituye `Math.random()` por un generador pseudoaleatorio determinista basado en **Mulberry32**.

---

## Random vs. Seed

Al trabajar con generación procedural conviene distinguir claramente entre dos conceptos fundamentales:

* **Random (Generador PRNG):** Es el algoritmo matemático (**Mulberry32**) que produce una secuencia determinista de números en coma flotante en el rango `[0, 1)` a partir de un estado interno de 32 bits.
* **Seed (Semilla):** Es el valor entero inicial utilizado para fijar el estado de partida del generador antes de comenzar a dibujar.

---

## Determinismo y orden de ejecución

Aunque dos ejecuciones partan de la misma **semilla**, la semilla por sí sola no constituye una descripción completa de la flor.

El resultado visual final depende estrictamente de:

1. **La semilla inicial (`seed`)** que alimenta al algoritmo Mulberry32.
2. **El orden exacto de las operaciones** en el que cada componente (tallo, hojas, pétalos y pistilo) solicita valores al generador.
3. **La configuración activa** (`FLOWER_TYPES`, dimensiones de `GRID` y rangos de `variation`) vigente en el momento de la ejecución.

Si se altera el número de capas de pétalos o se añade una llamada aleatoria extra en mitad del trazado, los valores siguientes de la secuencia se desplazarán y producirán una flor distinta.

---

## Reproducción de generaciones

> **Estado:** *Work in Progress (WIP)*

Para garantizar la reproducción fiel de una flor concreta a lo largo del tiempo (por ejemplo, para compartir o guardar una generación favorita mediante URL o JSON), es necesario serializar junto con la **semilla** los metadatos mínimos del contexto:

* Identificador del tipo de flor (`FLOWER_TYPES`, p. ej. `Daisy` o `Sunflower`).
* Dimensiones lógicas de la cuadrícula (`columns` × `rows`) o relación de aspecto.
* Versión del motor generador y de los parámetros de configuración utilizados.
