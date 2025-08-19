# Propuesta de Aplicación

El equipo propone un sistema de análisis supervisado para el mantenimiento predictivo de luminarias urbanas. El objetivo es obtener predicciones sobre el estado de cada lámpara (bueno, regular, malo), realizar reducción de dimensionalidad para visualizar agrupamientos y analizar la importancia de variables que influyen en el deterioro. Se busca facilitar la toma de decisiones y optimizar recursos de mantenimiento.

# Elección del Mecanismo a Utilizar

Se seleccionó el algoritmo Random Forest para el análisis supervisado, debido a su robustez ante datos mixtos, capacidad de manejar variables numéricas y categóricas, y su utilidad para calcular la importancia de cada variable. Este mecanismo permite realizar predicciones, clasificaciones y recomendaciones basadas en principios matemáticos y estadísticos.

# Marco Teórico

El análisis supervisado utiliza algoritmos de aprendizaje automático que, a partir de datos etiquetados, aprenden patrones para predecir nuevas observaciones.  
Random Forest es un conjunto de árboles de decisión que se entrenan con subconjuntos aleatorios de datos y variables. La predicción final se obtiene por votación de los árboles.

Las métricas principales son:

- **Accuracy**: proporción de predicciones correctas.
- **Precision**: exactitud de las predicciones positivas.
- **Recall**: capacidad de encontrar todos los positivos reales.
- **F1-score**: media armónica entre precision y recall.

La reducción de dimensionalidad (PCA) permite visualizar los datos en 2D, facilitando la identificación de agrupamientos y la comprensión de la estructura interna del dataset.

# Aplicación del Mecanismo

Se aplicaron los siguientes comandos y pasos al dataset:

1. Limpieza de datos: eliminación de duplicados, nulos y outliers.
2. Ingeniería de features: creación de variables derivadas.
3. Selección y escalado de variables.
4. Entrenamiento y evaluación del modelo Random Forest.
5. Visualización de resultados y agrupamientos.

# Gráficos Generados

- **Importancia de Variables**  
  Visualiza el peso de cada característica en la predicción del estado de la lámpara.

- **Matriz de Confusión**  
  Muestra cómo el modelo clasifica cada estado y dónde ocurren los errores.

- **Reducción de Dimensionalidad (PCA) (Análisis de Componentes Principales)**  
  Permite observar la distribución y agrupamiento de las luminarias según sus características principales.

# Resultados Obtenidos

El modelo logró un accuracy promedio del 33%, indicando que el estado de las luminarias es difícil de predecir con las variables actuales. La matriz de confusión muestra que las clases se confunden entre sí, y los gráficos de importancia de variables destacan factores como vida útil restante y horas de funcionamiento total. La visualización PCA revela que no existen agrupamientos claros, lo que explica el bajo desempeño del modelo.

# Conclusión de la Fase del Proyecto

Esta fase permitió estructurar y depurar el dataset, aplicar técnicas de análisis supervisado y visualizar los resultados. Aunque el modelo aún no logra una alta precisión, se identificaron variables clave y se sentaron las bases para futuras mejoras. La importancia de esta etapa radica en la generación de conocimiento y en la validación de los datos, fundamentales para la toma de decisiones y el desarrollo de soluciones inteligentes en