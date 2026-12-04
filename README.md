
# Análisis del comportamiento de clientes mediante Machine Learning

Proyecto final de Machine Learning de la Universidad del Valle.

## Descripción

El proyecto tiene como finalidad analizar el comportamiento de clientes de una empresa fintech mediante técnicas de aprendizaje supervisado, no supervisado y por refuerzo.

## Objetivo

Clasificar clientes según su comportamiento, identificar segmentos comerciales y evaluar estrategias simuladas de fidelización.

## Dataset

- Nombre: Colombian Fintech Financial Analytics Dataset (COFINFAD).
- Archivo: customer_data.csv.
- Registros: 48.723.
- Variables: 54.
- Periodo: enero a diciembre de 2023.
- Formato: CSV.
- Fuente: Mendeley Data.
- Licencia de la publicación: CC BY 4.0.

Fuente original:
https://doi.org/10.17632/mhb4zn3258.1

## Algoritmos

| Enfoque | Algoritmo |
|---|---|
| Aprendizaje supervisado | K-Nearest Neighbors (KNN) |
| Aprendizaje no supervisado | Gaussian Mixture Models (GMM) |
| Aprendizaje por refuerzo | Monte Carlo |

## Tecnologías

- Python 3.12
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Estructura del repositorio

- `data/raw/`: dataset original.
- `data/processed/`: datos preprocesados.
- `notebooks/`: análisis e implementación de los modelos.
- `results/`: métricas y visualizaciones.
- `docs/`: informe final y presentación.
- `requirements.txt`: dependencias del proyecto.

## Instalación

Crear el entorno virtual:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Instalar las dependencias:

```powershell
python -m pip install -r requirements.txt
```

## Ejecución

Ejecutar los notebooks en el siguiente orden:

1. 01_EDA.ipynb
2. 02_preprocessing.ipynb
3. 03_supervised_model.ipynb
4. 04_unsupervised_model.ipynb
5. 05_reinforcement_learning.ipynb
6. 06_model_comparison.ipynb

## Resultados

Pendientes de implementación y evaluación.

## Documentación

- Informe final.
- Presentación del proyecto.

## Autor

Edson Marcelo Cayo Ali

Universidad del Valle - UNIVALLE
