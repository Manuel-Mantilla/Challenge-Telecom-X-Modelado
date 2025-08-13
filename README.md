# 📊 Telecom X - Análisis y Clasificación de Churn de Clientes

Este proyecto forma parte de un desafío de análisis de datos para **Telecom X**, cuyo objetivo es **predecir la cancelación de clientes (churn)** y entender los factores que más influyen en esta decisión.

## 🧠 Objetivos del Proyecto

- **Preparación de datos**: Limpieza, tratamiento de valores faltantes, codificación y normalización de variables.
- **Análisis exploratorio**: Identificación de correlaciones y selección de variables relevantes.
- **Entrenamiento de modelos**: Comparación de al menos dos modelos de clasificación (ej. Árboles de Decisión, Random Forest, KNN).
- **Evaluación del rendimiento**: Uso de métricas como `accuracy`, `precision`, `recall` y `f1-score`.
- **Interpretación de resultados**: Identificación de las variables más importantes que influyen en la cancelación.
- **Conclusiones estratégicas**: Recomendaciones para reducir la tasa de churn.

## ⚙️ Tecnologías y Librerías Utilizadas

- **Manipulación de datos**: `pandas`, `numpy`, `json`
- **Visualización**: `matplotlib`, `seaborn`
- **Preprocesamiento**: `OneHotEncoder`, `LabelEncoder`, `MinMaxScaler`
- **Modelado**: 
  - Modelos de referencia: `DummyClassifier`
  - Modelos principales: `DecisionTreeClassifier`, `RandomForestClassifier`, `KNeighborsClassifier`
- **Evaluación**: `classification_report`, `confusion_matrix`, `accuracy_score`, `precision_score`, `recall_score`, `f1_score`
- **Balanceo de clases**: `SMOTE` (Synthetic Minority Oversampling Technique)
- **Validación cruzada**: `KFold`, `StratifiedKFold`, `cross_validate`

## 📂 Estructura del Proyecto

1. **Configuración inicial**: Importación de librerías necesarias.
2. **Extracción de datos**: Carga del dataset de clientes de Telecom X.
3. **Limpieza y preprocesamiento**: Tratamiento de valores nulos, codificación de variables categóricas y normalización.
4. **Análisis exploratorio de datos (EDA)**: Visualización de la distribución de variables y relaciones clave.
5. **Modelado**: Entrenamiento y comparación de múltiples algoritmos de clasificación.
6. **Evaluación**: Comparación de métricas y selección del modelo con mejor desempeño.
7. **Interpretación**: Análisis de importancia de variables.
8. **Conclusiones y recomendaciones**.

## 📊 Métricas de Evaluación

Se utilizan las siguientes métricas para medir el rendimiento de los modelos:

- **Accuracy**: Proporción de predicciones correctas.
- **Precision**: Proporción de verdaderos positivos entre las predicciones positivas.
- **Recall**: Proporción de verdaderos positivos detectados (minimiza falsos negativos).
- **F1-score**: Media armónica entre `precision` y `recall`.

## 🚀 Cómo Ejecutar el Proyecto

1. Clonar este repositorio o descargar los archivos.
2. Instalar las dependencias necesarias:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
   ```
3. Abrir y ejecutar el notebook `TelecomX_LATAM_clasificacion.ipynb` en Jupyter Notebook o Jupyter Lab.
4. Seguir el flujo de celdas desde la carga de datos hasta las conclusiones.

## 📌 Notas Finales

Este proyecto está enfocado en la **predicción y análisis de churn**, priorizando el **recall** para reducir la cantidad de clientes que se pierden sin ser detectados. Las conclusiones pueden servir como base para estrategias de retención.

---
✍️ **Autor**: Proyecto de análisis para Alura Latam por Manuel Mantilla
