# 🩺 Detección de Diabetes Tipo 2 con XGBoost

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Libraries](https://img.shields.io/badge/Library-Scikit--Learn%20|%20XGBoost-orange)
![Status](https://img.shields.io/badge/Status-Completed-green)

Este proyecto desarrolla un modelo de aprendizaje automático para predecir la probabilidad de diabetes tipo 2 en pacientes, priorizando la sensibilidad clínica (**Recall**) para minimizar los falsos negativos en el diagnóstico.

## 📋 Descripción del Proyecto

Utilizando el **Pima Indians Diabetes Database**, se ha construido un pipeline de clasificación binaria que incluye limpieza de datos, ingeniería de características, y optimización de hiperparámetros.

* **Problema:** Clasificación Binaria (Sano vs. Diabético).
* **Métrica Principal:** **Recall (Sensibilidad)**. En el contexto médico, es crítico detectar a todos los pacientes enfermos, incluso si esto implica un mayor número de falsos positivos.
* **Modelo Final:** XGBoost Classifier con ajuste de pesos (`scale_pos_weight`).

## 🚀 Instalación y Uso

1.  **Clonar el repositorio:**
    ```bash
    git clone https://github.com/ToniSureda/diabetes-prediction.git
    cd diabetes-prediction
    ```

2.  **Instalar dependencias:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Ejecutar el Notebook:**
    ```bash
    jupyter notebook notebooks/analisis_diabetes.ipynb
    ```

## ⚙️ Metodología y Resultados

El modelo final alcanza un equilibrio óptimo para el cribado médico tras una búsqueda de hiperparámetros (`RandomizedSearchCV`):

| Métrica | Valor (Test Set) | Interpretación |
| :--- | :--- | :--- |
| **Recall (Clase 1)** | **90%** | Detecta a casi 9 de cada 10 pacientes diabéticos. |
| **Precision (Clase 1)** | 57% | De los diagnosticados, el 57% son realmente positivos. |

> **Nota:** La precisión moderada es una decisión de diseño intencional para maximizar el Recall.

## 🔗 Fuente de Datos
Datos originales del *National Institute of Diabetes and Digestive and Kidney Diseases*, disponibles en [Kaggle](https://www.kaggle.com/uciml/pima-indians-diabetes-database).

---
**Autor:** Toni Sureda Cardona