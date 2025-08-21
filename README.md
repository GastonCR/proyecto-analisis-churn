# Proyecto de Análisis de Datos — Predicción de Churn

Este repositorio contiene un proyecto **end‑to‑end** para predecir la baja de clientes (*churn*) en un servicio por suscripción. Incluye exploración de datos, modelado (Regresión Logística y Random Forest), interpretabilidad (importancias por permutación y PDP) y una simulación del **umbral óptimo** según **beneficio esperado** para apoyar decisiones de retención.

## Contenido
- `proyecto_churn_end_to_end.ipynb`: notebook principal con todo el flujo (EDA → preparación → modelos → métricas → interpretabilidad → ROI).
- `datos_churn.csv`: dataset sintético generado para el análisis.
- `Explicacion_Proyecto_Churn.txt`: resumen detallado de lo realizado en el proyecto.

## Cómo ejecutar
1. Crear y activar un entorno (opcional pero recomendado).
2. Instalar dependencias mínimas:
   ```bash
   pip install pandas numpy matplotlib scikit-learn joblib jupyter
   ```
3. Abrir el notebook:
   ```bash
   jupyter notebook proyecto_churn_end_to_end.ipynb
   ```

## Resultados esperados (resumen)
- Métricas en test: Accuracy, Precision, Recall, F1, ROC‑AUC.
- Curvas ROC y Precision‑Recall.
- Top de variables influyentes y gráficos PDP.
- Umbral de probabilidad con **máximo beneficio esperado** para una campaña de retención.

## Notas
- El dataset es sintético y no contiene datos sensibles.
- El modelo entrenado puede exportarse a `.joblib` para inferencia.
