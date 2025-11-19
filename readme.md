README - PROYECTO DE REGRESIÓN

DESCRIPCIÓN DEL PROYECTO
Este proyecto desarrolla un proceso completo de regresión aplicado a un conjunto de datos con el objetivo de construir, evaluar y comparar distintos modelos predictivos. El flujo incluye la carga de datos, limpieza, exploración, visualizaciones, entrenamiento de modelos, ajuste de hiperparámetros y selección del mejor modelo en función de métricas de desempeño.

ARCHIVOS DEL REPOSITORIO

1. reporte.txt
   - Documento principal del análisis.
   - Contiene:
       * Descripción del dataset.
       * Preprocesamiento aplicado.
       * Visualizaciones usadas:  matriz de correlación, graficas de comparacion de los modelos, graficas de Importancia de variables — Random Forest y una Matriz de histogramas con las variables.
       * Modelos entrenados:
           - Regresión Lineal
           - Random Forest Regressor
           - Gradient Boosting Regressor
       * Métricas obtenidas: MAE, MSE, RMSE y R².
       * Mejores hiperparámetros encontrados por GridSearchCV.
       * Comparación entre modelos.
       * Conclusión del modelo elegido y justificación.

2. README.txt
   - Este archivo.
   - Explica el propósito, librerías, requisitos, estructura y enlaces usados(no tengo enlaces).

------------------------------------------------------------
LIBRERÍAS Y VERSIONES UTILIZADAS

numpy 1.24.0
pandas 1.5.3
matplotlib 3.6.3
seaborn 0.11.2
scikit-learn 1.1.3

------------------------------------------------------------
REQUIREMENTS
Para instalar las dependencias use:

pip install numpy==1.24.0 pandas==1.5.3 matplotlib==3.6.3 seaborn==0.11.2 scikit-learn==1.1.3

------------------------------------------------------------
CÓMO EJECUTAR EL PROYECTO

1. Crear y activar un entorno virtual (opcional pero recomendado).
2. Instalar las dependencias utilizando el comando anterior.
3. Abrir el archivo Regresion.ipynb en Visual Studio Code (modo Jupyter Notebook).
4. Ejecutar las celdas en orden para reproducir:
   - Exploración de datos.
   - Preprocesamiento.
   - Gráficas.
   - Entrenamiento de modelos.
   - Optimización de hiperparámetros.
   - Evaluación final.

------------------------------------------------------------

AUTOR
Cristobal Fernando Perez Chavarro
