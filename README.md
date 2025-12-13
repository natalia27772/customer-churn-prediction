# Customer Churn Prediction – Interconnect
## Machine Learning Project

✅ Description
Interconnect, a telecommunications provider, aims to anticipate customer churn in order to offer incentives (such as discounts and special plans) before customers leave the service.
To achieve this, a predictive model was developed to identify customers with a high probability of canceling their contracts.

The project includes exploratory data analysis, extensive data cleaning, feature engineering, and comparison of multiple machine learning models.

✅ Project Objective
Build a classification model to predict whether a customer will churn, improving the company’s customer retention strategy.

✅ Interconnect Services (Dataset Context)
The company provides:
  - Landline phone services
  - Internet services (DSL or fiber optic)
  - Online security
  - Antivirus software
  - Online backup
  - TV and movie streaming
  - Technical support
  - Monthly payment options or 1–2 year contracts (This variety of services directly influences customer behavior and their likelihood of churn).

✅ Technologies Used

  -  Python
  -  Pandas
  -  NumPy
  -  Matplotlib
  -  Seaborn
  -  Scikit-learn
  -  LightGBM

✅ Project Workflow
1. Data Loading and Integration
The original datasets were separated into multiple tables (contract, personal, internet, phone).
They were merged using customerID to create a single consolidated DataFrame.

2. Data Cleaning and Preparation
   - Data type correction
   - Handling missing values
   - Numerical feature scaling
   - Categorical variable encoding
   - Duplicate and consistency checks

3. Feature Engineering
A key feature was created:
✔ contract_duration_days → difference between contract start and end dates.
This feature significantly improved the model’s ability to learn meaningful patterns.

4. Modeling
Multiple models were trained and evaluated:
  - Logistic Regression
  - Decision Tree
  - Random Forest
  - LightGBM (final model)

5. Evaluation
The primary evaluation metric was AUC-ROC, complemented by Accuracy and overfitting analysis.

✅ Results

- Final selected model: LightGBM
AUC-ROC: 0.9280
Accuracy: 0.8910
- No signs of overfitting were detected
- The model significantly outperformed baseline approaches
- The project highlighted that improving dataset quality (not only tuning hyperparameters) is crucial for achieving strong model performance


# Predicción de Cancelación de Clientes (Churn) – Interconnect
## Proyecto de Machine Learning

✅ Descripción  
Interconnect, un operador de telecomunicaciones, busca anticipar la tasa de cancelación de clientes para ofrecer incentivos (como descuentos y planes especiales) antes de que abandonen el servicio.
Para lograrlo, se desarrolló un modelo predictivo capaz de identificar clientes con alta probabilidad de cancelar su contrato.

El proyecto incluye análisis exploratorio, limpieza profunda de datos, ingeniería de características y comparación de múltiples modelos de machine learning.

✅ Objetivo del proyecto  
Construir un modelo de clasificación que prediga si un cliente abandonará el servicio (churn), optimizando la capacidad de retención de la empresa.

✅ Servicios ofrecidos por Interconnect (contexto del dataset)
La empresa provee:
  - Telefonía fija
  - Internet (DSL o fibra óptica)
  - Seguridad en línea
  - Antivirus
  - Backup online
  - Streaming de TV y películas
  - Soporte técnico
  - Opciones de pago mensual o contratos de 1–2 años (Esta variedad de servicios influye en el comportamiento del cliente y en su probabilidad de cancelar.)

✅ Tecnologías utilizadas
  - Python
  - Pandas, NumPy
  - Matplotlib, Seaborn
  - Scikit-learn
  - LightGBM

✅ Proceso del proyecto
  1. Carga y unificación de datos
     Los datasets originales se encontraban separados (contract, personal, internet, phone).
     Se unificaron usando customerID para formar un solo DataFrame principal.

  2. Limpieza y preparación
     Corrección de tipos de datos
     Manejo de valores nulos
     Escalado de variables numéricas
     Codificación de variables categóricas
     Revisión de duplicados y consistencia
  
  3. Ingeniería de características
     Se creó una nueva feature crucial:
     ✔ contract_duration_days → diferencia entre fecha de inicio y fin del contrato. (Esta mejora aportó información clave para el modelo).

  4. Modelado
     Se entrenaron varios modelos:
       - Logistic Regression
       - DecisionTree
       - RandomForest
       - LightGBM (modelo final)

  5. Evaluación
     La métrica principal fue AUC-ROC, complementada con Accuracy y revisión de sobreajuste.

✅ Resultados
- El modelo final seleccionado fue:
  LightGBM
  AUC-ROC: 0.9280
  Accuracy: 0.8910
- No presentó señales de sobreajuste
- Superó ampliamente a los modelos base
- El proyecto demostró que mejorar la calidad del dataset (no solo ajustar hiperparámetros) es clave en el rendimiento del modelo.
