Predicción de la Causa de Accidentes con Machine Learning

Este proyecto desarrolla y evalúa un modelo de aprendizaje automático para predecir la causa de un accidente a partir de información detallada del incidente, características del entorno y atributos de las víctimas y operadores involucrados. 
Se utiliza un conjunto de datos históricos que incluye variables categóricas de alta y baja cardinalidad, así como atributos temporales derivados de la fecha y hora del evento.
El problema se plantea como una clasificación multiclase desbalanceada con cinco categorías de causa de accidente, lo que requiere un preprocesamiento cuidadoso de las variables, transformación de campos relevantes y selección de características mediante SelectKBest.

Se implementa un pipeline en Python usando scikit-learn que integra:
- Preprocesamiento y transformación de datos.
- Selección de variables relevantes.
- Entrenamiento de un clasificador Random Forest.
- Evaluación mediante métricas estándar: precisión, recall, F1-score y matriz de confusión, incluyendo validación cruzada para estimar la generalización.

El análisis incluye la identificación de las características más influyentes, permitiendo entender qué variables aportan mayor información a la predicción, y visualizaciones que facilitan la interpretación de patrones subyacentes en los datos.
El repositorio contiene el dataset, el desarrollo completo del código para preprocesamiento, modelado, evaluación y extracción de conclusiones.
