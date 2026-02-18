# Manuel Erazo Valadez – Portafolio

Perfil orientado a construcción de soluciones end-to-end en Data Science, Machine Learning y automatización con enfoque práctico y validación cuantitativa.

Este portafolio reúne proyectos desarrollados desde cero: consumo de datos, ingeniería de características, modelado, validación, métricas y documentación técnica.



## Proyecto 1 – VH-VL Antibody Classification (Bioinformatics ML)

Repositorio:
https://github.com/manuel98390-dotcom/covid-antibody-classifier

### Objetivo
Clasificar anticuerpos relacionados vs no relacionados a SARS-CoV-2 utilizando factores fisicoquímicos (Atchley factors) extraídos de regiones IMGT.

### Qué construí
- Pipeline completo de transformación IMGT → vectores numéricos
- Dataset builder automatizado
- Balanceo de clases
- Entrenamiento comparativo de modelos:
  - Random Forest
  - Logistic Regression
  - Support Vector Machine
- Métrica principal: F1-score
- Validación cuantitativa
- Serialización de modelos

### Resultado clave
- F1-score balanceado: 0.82
- Pipeline reproducible
- Dataset generado automáticamente



## Proyecto 2 – Energy Load Anomaly Detection & Forecasting

Repositorio:
https://github.com/manuel98390-dotcom/deteccionDeAnomalias

### Objetivo
Construir un sistema reproducible para detección de anomalías y forecasting de demanda eléctrica usando datos reales (OPSD).

### Qué construí
- Descarga automática del dataset
- Preprocesamiento temporal
- Feature engineering:
  - Lags
  - Rolling statistics
  - Variables temporales
- Detección de anomalías con Isolation Forest
- Forecasting con Random Forest Regressor
- Baseline naive (t-24)
- Validación temporal (Time Series Cross Validation)
- Comparación cuantitativa vs baseline

### Resultados clave
- Mejora vs baseline:
  - MAE: +86%
  - RMSE: +87%
- Validación temporal robusta (5 splits)
- Feature importance interpretada



## Stack Técnico

- Python
- Pandas / NumPy
- Scikit-learn
- Series temporales
- Modelado supervisado y no supervisado
- Feature engineering
- Evaluación cuantitativa
- Git / GitHub



## Enfoque como Builder

- Construcción desde datos crudos hasta modelo productizable
- Validación cuantitativa obligatoria
- Comparación contra baseline
- Código estructurado y modular
- Automatización reproducible
- Documentación técnica clara

## Contacto

LinkedIn: www.linkedin.com/in/manuel-erazo-3141981b1
Email: manuel98390@gmail.com
GitHub: https://github.com/manuel98390-dotcom  
