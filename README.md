# IEI097_GXX-churn-credit-card

# Predicción de Abandono de Clientes (Churn) — Metodología CRISP-DM

Proyecto final de modelamiento y evaluación de Machine Learning desarrollado bajo la metodología **CRISP-DM** para la asignatura **IEI097 (Grupo 01)**.

## Objetivo del proyecto
Predecir la probabilidad de abandono (*churn*) de clientes de tarjetas de crédito mediante un flujo reproducible que abarca exploración de datos (EDA), preprocesamiento sin fuga de datos (`Pipeline`), entrenamiento comparativo de tres modelos y trazabilidad de experimentos en **MLflow**.

## Estructura del repositorio
* `IEI097_G01_Prediccion_Churn_CRISP_DM.ipynb`: Notebook principal con el desarrollo completo de las fases CRISP-DM, métricas, contraste de hipótesis y registro de cambios.
* `evidencias_mlflow/`: Capturas de respaldo de la interfaz web de MLflow (`mlflow_runs_list.png`, `mlflow_compare_runs.png` y `mlflow_run_detail.png`).

## Modelos evaluados (Experimento `IEI097-G01`)
1. **Modelo Base:** `DummyClassifier` (`strategy="stratified"`).
2. **Modelo Lineal:** `LogisticRegression` (`class_weight="balanced"`).
3. **Modelo No Lineal (Seleccionado):** `RandomForestClassifier` (`class_weight="balanced"`), logrando el mejor equilibrio entre precisión ($0.938$), recall ($0.748$) y F1-score ($0.832$).

## Integrantes — Grupo 01
* [Nombre Integrante 1]
* [Nombre Integrante 2]

## Ejecución
1. Abrir el archivo `.ipynb` en **Google Colab**.
2. Configurar las credenciales de Kaggle (`KAGGLE_USERNAME` y `KAGGLE_KEY`) en *Colab Secrets* (o disponer del archivo CSV local).
3. Ejecutar **Entorno de ejecución → Reiniciar sesión y ejecutar todo**.
