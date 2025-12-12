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
