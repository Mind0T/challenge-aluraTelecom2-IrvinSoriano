hola# 📊 Desafío Telecom X - Parte 2: Predicción de Cancelación (Churn)

## 🎯 Objetivo del Proyecto
Este proyecto representa la segunda fase del Desafío Telecom X. El objetivo es construir un pipeline de Machine Learning robusto para predecir la probabilidad de que un cliente cancele sus servicios (Churn). A través del análisis estadístico y la creación de modelos predictivos, el proyecto busca entregar *insights* estratégicos para mejorar la retención de clientes en la empresa.

## 🛠️ Tecnologías y Herramientas
* **Lenguaje:** Python
* **Entorno:** Jupyter Notebook
* **Manipulación y Análisis de Datos:** Pandas, NumPy
* **Visualización:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn (Regresión Logística, Random Forest)
* **Tratamiento de Datos Desbalanceados:** Imbalanced-learn (SMOTE)

## 🧠 Estructura y Fases del Análisis
1. **Preparación de los Datos:** Extracción a partir de formato JSON, limpieza, codificación de variables categóricas (One-Hot Encoding), balanceo de clases sintético mediante SMOTE para mitigar el sesgo hacia la clase mayoritaria, y estandarización.
2. **Correlación y Selección:** Evaluación matemática de la relación entre las variables independientes y el *Churn* para seleccionar los predictores con mayor significancia estadística.
3. **Modelado Predictivo:** Entrenamiento, prueba y evaluación de modelos de clasificación. Se contrastaron los resultados de una Regresión Logística y un Random Forest utilizando matrices de confusión y reportes de clasificación.
4. **Interpretación de Resultados:** Análisis de la importancia de características (*feature importance*) para traducir los resultados matemáticos en acciones de negocio.

## 📈 Hallazgos Estratégicos Principales
El algoritmo de **Random Forest** permitió identificar los factores críticos que impulsan la salida de los clientes:
* **Contratos a corto plazo:** Los clientes con esquemas de pago mes a mes (*Month-to-month*) presentan el mayor índice de fuga.
* **Fidelización temprana:** El tiempo de permanencia (*Tenure*) demostró que los primeros meses son críticos; el riesgo cae drásticamente conforme aumenta la antigüedad.
* **Calidad/Costo de la Fibra Óptica:** El servicio de *Fiber optic* y los altos cargos mensuales operan como fuertes detonantes de cancelación, sugiriendo la necesidad de auditar la calidad y competitividad de este producto.

## 🚀 Cómo ejecutar este proyecto
1. Clona el repositorio o descarga los archivos localmente.
2. Asegúrate de tener Python 3 y Jupyter Notebook instalados.
3. Instala las dependencias necesarias ejecutando:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn


## 👨‍💻 Autor

**Irving Soriano** | Estudiante de la Licenciatura en Ciencia de Datos en ESCOM (IPN).

📫 **Contacto y Redes:**
* **LinkedIn:** [Irving Soriano](https://www.linkedin.com/in/irving-soriano)