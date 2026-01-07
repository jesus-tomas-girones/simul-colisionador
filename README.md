# Simulación de Sesgo del Colisionador (Collider Bias)

## Descripción

Esta es una aplicación web interactiva de una sola página diseñada para demostrar y explicar el fenómeno estadístico conocido como **sesgo del colisionador (collider bias)**.

El sesgo del colisionador puede crear una **correlación espuria (falsa)** entre dos variables que originalmente no están correlacionadas. Esto ocurre cuando la selección de una muestra se basa en una combinación de esas dos variables (el "colisionador").

Esta herramienta genera una población de puntos de datos donde dos variables tienen una correlación inicial definida por el usuario (por defecto, cero). Luego, permite seleccionar un subgrupo "de élite" que se encuentra por encima de un cierto percentil en *ambas* variables simultáneamente. La simulación muestra visualmente cómo esta selección sesgada puede inducir una correlación negativa en el subgrupo, incluso cuando no existía en la población general.

La simulación está inspirada en los siguientes artículos científicos:
- [The spurious correlation between generosity and beauty](https://www.science.org/doi/10.1126/science.adt7790)
- [The "collider bias": a graphical lesson](https://zenodo.org/records/18002186)

## Características

- **Simulación Interactiva:** Genera una muestra de 500 puntos de datos a partir de una distribución normal bivariada.
- **Correlación Ajustable:** Controla la correlación real entre las dos variables en la población general.
- **Corte de Élite Parametrizable:** Define el percentil (de 0% a 100%) para seleccionar el subgrupo de "élite". La selección es una condición AND (es decir, deben superar el percentil en la variable X **Y** en la variable Y).
- **Etiquetas Personalizables:** Permite cambiar dinámicamente los nombres de los ejes y de los grupos de datos en el gráfico.
- **Estadísticas Detalladas:** Calcula y muestra en tiempo real la siguiente información para la muestra completa y el subgrupo de élite:
    - Correlación
    - Media
    - Desviación Estándar (STD)
    - Valor Mínimo y Máximo
- **Visualización Clara:**
    - Un **diagrama de dispersión** muestra la distribución de ambos grupos.
    - **Líneas de regresión** para cada grupo que se proyectan para ilustrar visualmente la correlación.
- **Regeneración de Muestra:** Un botón para generar una nueva muestra aleatoria manteniendo los parámetros actuales.

## ¿Cómo se usa?

Simplemente abre el archivo `index.html` en cualquier navegador web moderno.

1.  Usa el deslizador de **"Correlation"** para definir la correlación base en la población general.
2.  Usa el deslizador de **"Elite Cutoff Percentile"** para ver cómo cambia la correlación en el subgrupo a medida que te vuelves más selectivo.
3.  Edita los campos de texto para cambiar las etiquetas del gráfico y ver cómo se actualizan al instante.
4.  Pulsa el botón **"Regenerate Sample"** para obtener un nuevo conjunto de datos aleatorios.
5.  Observa las estadísticas y las líneas de regresión para entender cómo la selección del subgrupo afecta a la correlación.

## Detalles Técnicos

- **Tecnología:** HTML y JavaScript puro, sin necesidad de frameworks ni dependencias externas más allá de la librería de gráficos.
- **Gráficos:** Se utiliza [Chart.js](https://www.chartjs.org/) para la renderización del diagrama de dispersión.
- **Estructura:** Todo el código (HTML, CSS y JavaScript) está contenido en un único archivo `index.html` para máxima portabilidad.
