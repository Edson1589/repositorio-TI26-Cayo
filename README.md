# Análisis del comportamiento de clientes mediante técnicas de Machine Learning

![Python 3.15](https://img.shields.io/badge/Python-3.15-3776AB?style=flat-square)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square)
![scikit-learn 1.9.1](https://img.shields.io/badge/scikit--learn-1.9.1-426B9C?style=flat-square)

Proyecto final de **Tecnologías Emergentes I** · Universidad del Valle (UNIVALLE) · Práctica LI22

## Índice

- [Descripción del proyecto](#descripción-del-proyecto)
- [Objetivos](#objetivos)
- [Dataset](#dataset)
- [Tecnologías utilizadas](#tecnologías-utilizadas)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Desarrollo del proyecto](#desarrollo-del-proyecto)
- [Resultados principales](#resultados-principales)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Documentación](#documentación)
- [Referencias bibliográficas](#referencias-bibliográficas)
- [Autor](#autor)

## Descripción del proyecto

Una fintech registra cómo sus clientes usan la aplicación, realizan transacciones, contratan productos y valoran el servicio. El proyecto estudia si esas señales permiten clasificar segmentos conocidos con **K-Nearest Neighbors (KNN)** e identificar perfiles de comportamiento con **Gaussian Mixture Models (GMM)**. Los perfiles de GMM sirven de entrada a un simulador de campañas en el que un agente de **Monte Carlo** aprende a elegir acciones de fidelización.

## Objetivos

**Objetivo general.** Analizar el comportamiento de los clientes de una fintech para clasificar clientes, identificar segmentos comerciales y evaluar estrategias simuladas de fidelización mediante aprendizaje supervisado, no supervisado y por refuerzo.

**Objetivos específicos**

- Explorar la calidad, las distribuciones y las relaciones de los datos para seleccionar y preparar las variables de los modelos.
- Comparar números de vecinos y métricas de distancia para clasificar los segmentos existentes con KNN.
- Identificar y describir perfiles comerciales mediante segmentación probabilística con GMM.
- Entrenar un agente Monte Carlo y evaluar su política de promociones frente a estrategias de referencia en el simulador.
- Interpretar los resultados y las limitaciones de cada enfoque según su objetivo y contexto de evaluación.

## Dataset

**Colombian Fintech Financial Analytics Dataset (COFINFAD)** reúne datos anonimizados de clientes de una fintech colombiana, recopilados del 4 de enero al 29 de diciembre de 2023. Luis Eduardo Muñoz Guerrero, Yony Fernando Ceballos y Luis David Trejos Rojas publicaron la versión 1 en Mendeley Data el 6 de junio de 2025. La licencia de esa publicación es [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [Registro original en Mendeley Data](https://data.mendeley.com/datasets/mhb4zn3258/1)

El proyecto utiliza el CSV consolidado por cliente, con **48.723 registros y 54 columnas**. Incluye datos demográficos, actividad transaccional, uso de la aplicación, productos financieros y satisfacción. Los importes están en pesos colombianos (COP). El CSV coincide con la copia publicada por los autores en Hugging Face, cuya ficha declara [ODC-By 1.0](https://opendatacommons.org/licenses/by/1-0/). [Ficha de COFINFAD en Hugging Face](https://huggingface.co/datasets/luisdavidtrejosrojas/cofinfad)

La variable objetivo de KNN, `customer_segment`, contiene cuatro clases. `occasional` es la mayoritaria (39,80 %) y `power` la minoritaria (9,97 %). [Distribución de las cuatro clases](results/metrics/eda/distribucion_clases.csv)

| Archivo | Contenido |
| --- | --- |
| [`customer_data.csv`](data/raw/customer_data.csv) | CSV original por cliente. |
| [`customer_data_cleaned.csv`](data/processed/customer_data_cleaned.csv) | 48.723 registros y 52 columnas después de tratar los nulos y retirar dos columnas redundantes. |
| [`knn_train.csv`](data/processed/knn_train.csv) y [`knn_test.csv`](data/processed/knn_test.csv) | Particiones estratificadas de 38.978 y 9.745 clientes, respectivamente. El *pipeline* de KNN ajusta el escalado y la codificación durante el entrenamiento. |
| [`gmm_data.csv`](data/processed/gmm_data.csv) | Ocho variables numéricas transformadas por cliente. El identificador permite asociar los resultados al archivo limpio. |
| [`gmm_segments.csv`](data/processed/gmm_segments.csv) y [`gmm_profiles.csv`](data/processed/gmm_profiles.csv) | Asignaciones y probabilidades por cliente, y resumen de los ocho perfiles que alimentan el simulador. |
| [`preprocessing_config.json`](data/processed/preprocessing_config.json) | Variables de entrada, transformaciones, proporción de prueba y semilla de la partición. |

## Tecnologías utilizadas

| Tecnología | Versión | Uso en el proyecto |
| --- | --- | --- |
| Python | 3.15.0 | Intérprete registrado en los seis notebooks. |
| Jupyter Notebook / IPykernel | 7.6.6 / 7.4.0 | Ejecución de celdas y visualización interactiva. |
| pandas / NumPy | 3.1.2 / 2.5.5 | Lectura, limpieza y análisis de datos, cálculo numérico y simulación de episodios. |
| scikit-learn | 1.9.1 | Preprocesamiento, validación cruzada, KNN, GMM, PCA y métricas. |
| Matplotlib / Seaborn | 3.11.2 / 0.13.2 | Visualización de distribuciones, resultados y perfiles. |
| Joblib / threadpoolctl | 1.6.0 / 3.8.0 | Paralelismo en la búsqueda de hiperparámetros y control de hilos. |

Las notas de referencia de KNN y GMM citan scikit-learn 1.8.0. Para reproducir las métricas publicadas en el repositorio se usa la versión 1.9.1 fijada en [`requirements.txt`](requirements.txt).

## Estructura del repositorio

| Ubicación | Finalidad |
| --- | --- |
| [`data/`](data/) | Datos de entrada y salidas reutilizadas entre notebooks. |
| [`data/raw/`](data/raw/) | CSV original de COFINFAD utilizado en el proyecto. |
| [`data/processed/`](data/processed/) | Datos limpios, particiones de KNN, matriz de GMM y perfiles para Monte Carlo. |
| [`notebooks/`](notebooks/) | Los seis notebooks que implementan el flujo completo. |
| [`results/`](results/) | Entregables generados por los notebooks. |
| [`results/metrics/`](results/metrics/) | Tablas CSV de análisis y evaluación, y configuraciones JSON de los modelos. |
| [`results/figures/`](results/figures/) | Gráficos PNG de EDA, KNN, GMM, Monte Carlo y la comparación final. |
| [`docs/`](docs/) | Informe final y presentación del proyecto en PDF. |
| [`requirements.txt`](requirements.txt) | Dependencias de Python con versiones fijadas. |
| [`.gitignore`](.gitignore) | Exclusiones para entornos virtuales, archivos temporales y salidas locales de Jupyter. |

<details>
<summary>Árbol completo de archivos</summary>

```text
repositorio-TI26-Cayo/
├── .gitignore
├── README.md
├── requirements.txt
├── data/
│   ├── raw/
│   │   └── customer_data.csv
│   └── processed/
│       ├── customer_data_cleaned.csv
│       ├── gmm_data.csv
│       ├── gmm_profiles.csv
│       ├── gmm_segments.csv
│       ├── knn_test.csv
│       ├── knn_train.csv
│       └── preprocessing_config.json
├── docs/
│   ├── LI22 - Análisis del comportamiento de clientes - Edson Cayo.pdf
│   └── Presentación - Análisis del comportamiento de clientes - Edson Cayo.pdf
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_supervised_model.ipynb
│   ├── 04_unsupervised_model.ipynb
│   ├── 05_reinforcement_learning.ipynb
│   └── 06_model_comparison.ipynb
└── results/
    ├── figures/
    │   ├── comparison/
    │   │   └── 01_diferencias_politicas.png
    │   ├── eda/
    │   │   ├── 01_distribuciones_numericas.png
    │   │   ├── 02_distribucion_clases.png
    │   │   ├── 03_distribuciones_categoricas.png
    │   │   ├── 04_valores_nulos.png
    │   │   ├── 05_diagramas_caja.png
    │   │   └── 06_matriz_correlaciones.png
    │   ├── gmm/
    │   │   ├── 01_seleccion_modelo.png
    │   │   ├── 02_distribucion_segmentos.png
    │   │   ├── 03_segmentos_pca.png
    │   │   ├── 04_probabilidades_pertenencia.png
    │   │   └── 05_perfiles_segmentos.png
    │   ├── knn/
    │   │   ├── 01_rendimiento_cv.png
    │   │   ├── 02_matriz_confusion.png
    │   │   ├── 03_curvas_roc.png
    │   │   └── 04_comparacion_baseline.png
    │   └── monte_carlo/
    │       ├── 01_evolucion_recompensas.png
    │       ├── 02_evolucion_epsilon.png
    │       ├── 03_comparacion_politicas.png
    │       ├── 04_politica_por_segmento.png
    │       └── 05_retorno_por_segmento.png
    └── metrics/
        ├── comparison/
        │   ├── comparison_approaches.csv
        │   ├── comparison_metrics.csv
        │   ├── comparison_policy_differences.csv
        │   └── comparison_segment_profiles.csv
        ├── eda/
        │   ├── calidad_datos.csv
        │   ├── correlaciones_pearson.csv
        │   ├── distribucion_clases.csv
        │   ├── estadisticas_descriptivas.csv
        │   ├── medianas_por_segmento.csv
        │   ├── pares_correlaciones.csv
        │   └── valores_atipicos_iqr.csv
        ├── gmm/
        │   ├── gmm_best_params.json
        │   ├── gmm_metrics.csv
        │   ├── gmm_pca_variance.csv
        │   ├── gmm_profiles.csv
        │   ├── gmm_profiles_standardized.csv
        │   ├── gmm_search_results.csv
        │   └── gmm_segment_sizes.csv
        ├── knn/
        │   ├── knn_auc_by_class.csv
        │   ├── knn_best_params.json
        │   ├── knn_classification_report.csv
        │   ├── knn_confusion_matrix.csv
        │   ├── knn_cv_results.csv
        │   └── knn_metrics.csv
        └── monte_carlo/
            ├── mc_config.json
            ├── mc_environment_probabilities.csv
            ├── mc_initial_states.csv
            ├── mc_metrics.csv
            ├── mc_paired_comparison.csv
            ├── mc_policy.csv
            ├── mc_segment_metrics.csv
            └── mc_training_history.csv
```

</details>

## Desarrollo del proyecto

### 1. Análisis exploratorio de datos (EDA)

Caracteriza el CSV original y guía las decisiones de limpieza. Comprueba tipos, nulos y duplicados. Resume el desbalance de las clases, identifica valores atípicos mediante el rango intercuartílico (IQR) y revisa correlaciones de Pearson y columnas redundantes.

- [Notebook de EDA](notebooks/01_EDA.ipynb)
- [Calidad de los datos](results/metrics/eda/calidad_datos.csv) · [Estadísticas descriptivas](results/metrics/eda/estadisticas_descriptivas.csv) · [Tablas de EDA](results/metrics/eda/)
- [Distribución de clases](results/figures/eda/02_distribucion_clases.png) · [Gráficos de EDA](results/figures/eda/)

### 2. Preprocesamiento de datos

Prepara los insumos para KNN y GMM. Trata los nulos según su significado, convierte fechas y elimina dos columnas idénticas a otras. Conserva los 48.723 clientes, crea una partición estratificada 80/20 para KNN y aplica `log1p` a dos variables transaccionales y `StandardScaler` a las ocho entradas numéricas de GMM.

- [Notebook de preprocesamiento](notebooks/02_preprocessing.ipynb)
- [Datos limpios](data/processed/customer_data_cleaned.csv) · [Datos preparados para los modelos](data/processed/) · [Configuración y semilla](data/processed/preprocessing_config.json)
- Las comprobaciones de dimensiones, nulos y escalado se muestran en las salidas del notebook.

### 3. Aprendizaje supervisado – KNN

Clasifica las cuatro categorías de `customer_segment` a partir de ocho variables numéricas y el tipo de transacción preferido. El *pipeline* ajusta las transformaciones y la codificación *one-hot* dentro de cada pliegue. La búsqueda compara siete valores de K y dos distancias con cinco pliegues estratificados y selecciona por F1 macro. La evaluación final usa el conjunto de prueba y una referencia de clase mayoritaria.

- [Notebook de KNN](notebooks/03_supervised_model.ipynb)
- [Búsqueda de hiperparámetros](results/metrics/knn/knn_cv_results.csv) · [Métricas de prueba](results/metrics/knn/knn_metrics.csv) · [Resultados completos de KNN](results/metrics/knn/)
- [Curvas ROC](results/figures/knn/03_curvas_roc.png) · [Gráficos de KNN](results/figures/knn/)

### 4. Aprendizaje no supervisado – GMM

Identifica perfiles probabilísticos a partir de ocho variables numéricas, sin usar `customer_segment`. Compara 28 configuraciones de componentes y covarianza sobre 12.000 clientes, selecciona por BIC entre los ajustes convergentes y reajusta sobre los 48.723 registros. Usa PCA para visualizar los segmentos y perfila los grupos con las variables en sus unidades originales.

- [Notebook de GMM](notebooks/04_unsupervised_model.ipynb)
- [Métricas del ajuste](results/metrics/gmm/gmm_metrics.csv) · [Asignaciones y probabilidades](data/processed/gmm_segments.csv) · [Perfiles por segmento](data/processed/gmm_profiles.csv) · [Resultados completos de GMM](results/metrics/gmm/)
- [Selección de configuración](results/figures/gmm/01_seleccion_modelo.png) · [Gráficos de GMM](results/figures/gmm/)

### 5. Aprendizaje por refuerzo – Monte Carlo

Aprende una política de fidelización en un entorno simulado de hasta cinco interacciones por campaña. Usa los perfiles GMM para definir los estados junto con el nivel de compromiso y las interacciones restantes. Entrena con *First-visit Monte Carlo Control* y exploración *epsilon-greedy* durante 40.000 episodios. Luego evalúa la política aprendida y cinco referencias sobre los mismos 20.000 escenarios simulados, con una semilla independiente del entrenamiento.

- [Notebook de Monte Carlo](notebooks/05_reinforcement_learning.ipynb)
- [Configuración del simulador](results/metrics/monte_carlo/mc_config.json) · [Política aprendida](results/metrics/monte_carlo/mc_policy.csv) · [Métricas por política](results/metrics/monte_carlo/mc_metrics.csv) · [Resultados completos de Monte Carlo](results/metrics/monte_carlo/)
- [Evolución de recompensas](results/figures/monte_carlo/01_evolucion_recompensas.png) · [Gráficos de Monte Carlo](results/figures/monte_carlo/)

### 6. Comparación de resultados

Consolida las métricas preservando sus unidades y ámbitos de evaluación. Vincula los perfiles GMM con los resultados simulados por segmento y muestra las diferencias pareadas de retorno entre políticas con sus intervalos aproximados del 95 %. Cada enfoque se interpreta según su tarea.

- [Notebook de comparación](notebooks/06_model_comparison.ipynb)
- [Métricas consolidadas](results/metrics/comparison/comparison_metrics.csv) · [Perfiles y resultados por segmento](results/metrics/comparison/comparison_segment_profiles.csv) · [Comparación completa](results/metrics/comparison/)
- [Diferencias de retorno entre políticas](results/figures/comparison/01_diferencias_politicas.png) · [Figuras de comparación](results/figures/comparison/)

## Resultados principales

| Algoritmo | Base de evaluación | Métricas principales |
| --- | --- | --- |
| KNN | 9.745 clientes de COFINFAD reservados para prueba | Accuracy **32,14 %**, precisión macro **25,24 %**, recall macro **25,17 %**, F1 macro **24,48 %**, ROC-AUC macro OvR **0,5002**. |
| GMM | Ajuste exploratorio sobre 48.723 clientes de COFINFAD. Silhouette calculado sobre 5.000. | **8** componentes con covarianza diagonal, BIC **498.859,62**, AIC **497.672,44**, silhouette **0,0394**, probabilidad máxima media de pertenencia **87,67 %**. |
| Monte Carlo | 20.000 episodios **simulados** por política | Recompensa acumulada media **8,80**, retorno descontado medio **7,80** y costo medio **4,59**, en unidades de utilidad simulada. Conversión **45,49 %** por interacción y retención **63,43 %** por episodio. |

Los valores redondeados provienen de las [métricas consolidadas](results/metrics/comparison/comparison_metrics.csv).

### KNN

La búsqueda seleccionó **5 vecinos y distancia euclidiana**. En prueba, el F1 macro superó el 14,23 % de la clase mayoritaria y el *accuracy* quedó por debajo del 39,79 % de esa referencia. El ROC-AUC cercano a 0,5 indica que el modelo apenas discrimina las clases. Solo identificó correctamente 40 de los 972 casos `power`. El desbalance y el desconocimiento de la regla que generó las etiquetas limitan la interpretación comercial. [Métricas de KNN](results/metrics/knn/knn_metrics.csv)

![Matriz de confusión de KNN en prueba. Predomina la predicción occasional y se identifican correctamente 40 casos power.](results/figures/knn/02_matriz_confusion.png)

### GMM

Los ocho perfiles permiten describir diferencias de actividad, uso de productos y satisfacción. El *silhouette* cercano a cero indica solapamiento y el 87,67 % de probabilidad máxima media expresa la certeza de asignación dentro del modelo. Ocho componentes era el límite superior de la búsqueda. Los grupos son exploratorios y carecen de validación externa. [Métricas y perfiles de GMM](results/metrics/gmm/)

![Proyección PCA de 8.000 clientes que muestra el solapamiento de los ocho segmentos de GMM.](results/figures/gmm/03_segmentos_pca.png)

### Monte Carlo

La política aprendida superó a las referencias aleatoria, sin promoción, *cashback* y beneficios en retorno descontado medio. La campaña personalizada fija obtuvo **8,02** frente a **7,80** de Monte Carlo. La diferencia pareada fue de **−0,216** unidades de utilidad simulada, con un intervalo aproximado del 95 % de **[−0,261, −0,172]**. Las probabilidades de respuesta, los costos y las recompensas son supuestos del simulador. La eficacia en campañas reales requiere datos de respuesta observados. [Comparación pareada](results/metrics/monte_carlo/mc_paired_comparison.csv)

![Retorno descontado medio de seis políticas simuladas. La personalizada fija obtiene 8,02 y Monte Carlo, 7,80.](results/figures/monte_carlo/03_comparacion_politicas.png)

## Instalación y ejecución

### Requisitos previos

- Git y acceso al repositorio de GitHub.
- Python **3.15.0** con `pip`, disponible como `python` en la terminal.
- PowerShell para los comandos de Windows que se muestran a continuación.

### Clonar y preparar el entorno

```powershell
git clone https://github.com/Edson1589/repositorio-TI26-Cayo.git
cd repositorio-TI26-Cayo
python --version
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Comprueba que `python --version` muestra **3.15.0** antes de crear el entorno. Si Python 3.15 está disponible con el comando `python3.15`, úsalo para comprobar la versión y crear `.venv`.

### Registrar el kernel e iniciar Jupyter

Desde la raíz del repositorio y con el entorno virtual activo, registra el kernel en ese entorno e inicia Jupyter Notebook.

```powershell
python -m ipykernel install --sys-prefix --name cofinfad --display-name "Python (COFINFAD)"
python -m notebook
```

Selecciona **Python (COFINFAD)** con **Kernel → Change Kernel** en cada notebook y ejecuta todas las celdas de arriba abajo. Completa cada notebook antes de abrir el siguiente.

| Orden | Notebook | Entrada principal |
| --- | --- | --- |
| 1 | [`01_EDA.ipynb`](notebooks/01_EDA.ipynb) | CSV original. |
| 2 | [`02_preprocessing.ipynb`](notebooks/02_preprocessing.ipynb) | CSV original y decisiones del EDA. |
| 3 | [`03_supervised_model.ipynb`](notebooks/03_supervised_model.ipynb) | Particiones de KNN y configuración del paso 2. |
| 4 | [`04_unsupervised_model.ipynb`](notebooks/04_unsupervised_model.ipynb) | Matriz de GMM y datos limpios del paso 2. |
| 5 | [`05_reinforcement_learning.ipynb`](notebooks/05_reinforcement_learning.ipynb) | Perfiles GMM del paso 4. |
| 6 | [`06_model_comparison.ipynb`](notebooks/06_model_comparison.ipynb) | Métricas y configuraciones de los pasos 3 a 5. |

El CSV original ya está incluido en el repositorio. Al volver a ejecutar los notebooks se regeneran los archivos correspondientes en [`data/processed/`](data/processed/) y [`results/`](results/).

## Documentación

- [Informe final de la práctica LI22 (PDF)](docs/LI22%20-%20An%C3%A1lisis%20del%20comportamiento%20de%20clientes%20-%20Edson%20Cayo.pdf) · Incluye el diccionario de las 54 variables, el diseño experimental, los resultados y las conclusiones.
- [Presentación del proyecto (PDF)](docs/Presentaci%C3%B3n%20-%20An%C3%A1lisis%20del%20comportamiento%20de%20clientes%20-%20Edson%20Cayo.pdf)
- [Configuración de preprocesamiento](data/processed/preprocessing_config.json) y [configuración del entorno Monte Carlo](results/metrics/monte_carlo/mc_config.json).

## Referencias bibliográficas

- Muñoz Guerrero, L. E., Ceballos, Y. F. y Trejos Rojas, L. D. (2025). *COFINFAD: Colombian Fintech Financial Analytics Dataset* (versión 1). Mendeley Data. [DOI 10.17632/mhb4zn3258.1](https://doi.org/10.17632/mhb4zn3258.1)
- Muñoz Guerrero, L. E., Ceballos, Y. F. y Trejos Rojas, L. D. (2024). *COFINFAD: Colombian Fintech Financial Analytics Dataset*. [Publicación en Hugging Face](https://huggingface.co/datasets/luisdavidtrejosrojas/cofinfad)
- James, G., Witten, D., Hastie, T., Tibshirani, R. y Taylor, J. (2023). *An Introduction to Statistical Learning with Applications in Python*. Springer. [Libro](https://link.springer.com/book/10.1007/978-3-031-38747-0)
- Murphy, K. P. (2022). *Probabilistic Machine Learning: An Introduction*. MIT Press. [Libro](https://mitpress.mit.edu/9780262046824/probabilistic-machine-learning/)
- Zhao, S. (2025). *Mathematical Foundations of Reinforcement Learning*. Springer. [Libro](https://link.springer.com/book/10.1007/978-981-97-3944-8)
- Hugging Face. (s. f.). *Monte Carlo vs Temporal Difference Learning*. [Deep Reinforcement Learning Course](https://huggingface.co/learn/deep-rl-course/en/unit2/mc-vs-td)

### Documentación oficial de las herramientas

- Preparación del entorno y ejecución en notebooks. [Python `venv`](https://docs.python.org/3.15/library/venv.html) · [Jupyter Notebook](https://jupyter-notebook.readthedocs.io/en/stable/notebook.html) · [Instalación de kernels](https://ipython.readthedocs.io/en/stable/install/kernel_install.html)
- Procesamiento y visualización. [pandas](https://pandas.pydata.org/docs/) · [NumPy](https://numpy.org/doc/stable/) · [Matplotlib](https://matplotlib.org/stable/) · [Seaborn](https://seaborn.pydata.org/)
- Modelado y evaluación en scikit-learn. [Vecinos más cercanos](https://scikit-learn.org/stable/modules/neighbors.html) · [Modelos de mezcla gaussiana](https://scikit-learn.org/stable/modules/mixture.html) · [`GridSearchCV`](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html) · [`silhouette_score`](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.silhouette_score.html)
- Paralelismo y control de hilos. [Joblib](https://joblib.readthedocs.io/en/stable/) · [threadpoolctl](https://github.com/joblib/threadpoolctl)

## Autor

**Edson Marcelo Cayo Ali**

Universidad del Valle (UNIVALLE) · Facultad de Informática y Electrónica · Carrera de Ingeniería de Sistemas Informáticos · Cochabamba, Bolivia.

| Dato académico | Detalle |
| --- | --- |
| Materia | Tecnologías Emergentes I, grupo B |
| Docente | Ing. Efrain Luna Mamani |
| Práctica | LI22 · Escenario n.º 8, Análisis del comportamiento de clientes |
| Gestión y fecha | 2/2026 · 4 de diciembre de 2026 |
