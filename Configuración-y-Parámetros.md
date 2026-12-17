# Configuración y Parámetros

Todos los parámetros que controlan la tipografía, la cuadrícula, la paleta cromática y la geometría de cada componente floral están centralizados en objetos globales para facilitar su personalización y la creación de nuevas especies.

---

## Tipografía y Cuadrícula

### `FONT`

Define la configuración tipográfica utilizada tanto para calcular las dimensiones de cada celda como para pintar los caracteres sobre el elemento `<canvas>`.

* **`family`**: Familia tipográfica monoespaciada utilizada durante el renderizado.
* **`size`**: Tamaño de la fuente.
* **`lineHeight`**: Altura de línea de referencia empleada para ajustar las métricas verticales.

### `GRID`

Controla la resolución lógica en celdas de texto sobre la que se construye la flor.

* **`cellWidth`**: Anchura en píxeles de cada celda ASCII.
* **`cellHeight`**: Altura en píxeles de cada celda ASCII.
* **`columns`**: Número total de columnas calculado dinámicamente en función del ancho del lienzo.
* **`rows`**: Número total de filas calculado dinámicamente en función del alto del lienzo.

---

## Paleta de Color

### `COLORS`

Agrupa las paletas cromáticas aplicadas a cada capa del lienzo:

* **`background`**: Color de fondo del lienzo.
* **`petals`**: Paleta de colores disponible para los pétalos.
* **`pistil`**: Paleta de colores disponible para el núcleo o pistilo.
* **`stem`**: Paleta de colores disponible para el tallo y sus variaciones.

---

## Componentes Florales

### `STEM`

Parámetros que gobiernan el trazado del tallo desde la base hasta el centro floral:

* **`characters`**: Conjunto de caracteres ASCII empleados para dibujar el tallo.
* **`colors`**: Colores aplicables al trazo.
* **`curvature`**: Grado de inclinación o curvatura base del tallo.
* **`irregularity`**: Nivel de perturbación orgánica a lo largo del recorrido.
* **`variation`**: Rangos de variación aleatoria en color y curvatura por generación.

### `LEAVES`

Configuración de las hojas generadas a lo largo del tallo:

* **`characters`**: Caracteres ASCII disponibles para rellenar y perfilar las hojas.
* **`colors`**: Colores aplicables a las hojas.
* **`irregularity`**: Irregularidad aplicada al contorno de cada hoja.
* **`length`**: Longitud base de la hoja.
* **`width`**: Anchura base de la hoja.
* **`variation`**: Variaciones aleatorias de longitud, anchura y ángulo de inserción.

### `PETALS`

Define la estructura, distribución y geometría de las capas de pétalos:

* **`characters`**: Caracteres ASCII empleados en el cuerpo y bordes de los pétalos.
* **`colors`**: Paleta de colores aplicable a los pétalos.
* **`distributions`**: Modelos de distribución angular (desde disposiciones radiales uniformes hasta distribuciones orgánicas irregulares).
* **`shapes`**: Formas geométricas disponibles y sus proporciones características.
* **`variation`**: Variaciones por pétalo de ángulo, curvatura, bordes, color, longitud y anchura.

### `PISTIL`

Parámetros del núcleo central de la flor:

* **`characters`**: Caracteres ASCII que forman la textura del centro floral.
* **`colors`**: Colores disponibles para el pistilo.
* **`irregularity`**: Irregularidad aplicada al perímetro del núcleo.
* **`variation`**: Variaciones de luminosidad del color para aportar profundidad visual.

---

## Especies Predefinidas

### `FLOWER_TYPES`

Agrupa las configuraciones específicas de cada variedad floral combinando ajustes particulares de pistilo, pétalos, número de capas, tallo y hojas.

* Actualmente incluye las definiciones para **`Daisy`** y **`Sunflower`** (siendo `Sunflower` la variedad activa por defecto).

---

## Herramientas de Depuración

### `DEBUG`

Conjunto de indicadores booleanos que permiten inspeccionar visualmente o por consola el proceso de generación:

* **`ascii`**: Vuelca la representación textual ASCII completa de la flor generada.
* **`boundaries`**: Analiza y marca caracteres que exceden los límites de la cuadrícula (`GRID`).
* **`dimensions`**: Muestra las dimensiones y cajas envolventes ocupadas por cada componente.
* **`metrics`**: Visualiza las métricas tipográficas y los límites de cada celda.
* **`seed`**: Muestra la semilla exacta utilizada en la generación actual.
