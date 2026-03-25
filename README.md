# 🌲 Sistema Predictivo de Cobertura Forestal
**Consultora:** GeoData AI Solutions 

## 📖 Contexto del Proyecto
Nuestra firma de consultoría ha desarrollado este sistema de Inteligencia Artificial para el Ministerio de Medio Ambiente. El objetivo es automatizar la clasificación de áreas forestales basándose únicamente en datos cartográficos y geográficos, optimizando así los recursos de conservación, la gestión forestal y la prevención de incendios.

Este proyecto aborda el problema de forma integral, desde el análisis exploratorio hasta la recomendación de un modelo en producción, cumpliendo con las 7 fases metodológicas de desarrollo.

## 🗂 Estructura del Repositorio
```text
Geodata-consulting-covtype/
├── .venv/                 # Entorno virtual local (ignorado por Git)
├── assets/                # Imágenes y gráficas (.png) exportadas por el código
├── data/                  # Almacenamiento de datos (ignorado el contenido pesado)
├── docs/                  # Memoria técnica  y Presentación
├── notebooks/             # El Notebook (.ipynb) limpio y documentado
├── .gitignore             # Filtro para no subir archivos basura o pesados
├── pyproject.toml         # Declaración de librerías (Pandas, Scikit-Learn, etc.)
├── uv.lock                # Bloqueo de versiones exactas para replicabilidad
└── README.md              # Presentación y guía de uso del proyecto
```

## ⚙️ Instalación y Uso (Gestor uv)
Para reproducir este proyecto, utilizamos uv por su extrema rapidez en la gestión de dependencias en Python:

1. Clonar el repositorio:
```bash
git clone https://github.com/Estefi-Esteban/GeoData-Consulting-Covtype
cd GeoData-Consulting-Covtype
```

2. Sincronizar el entorno (Recomendado):
Este comando creará automáticamente el entorno virtual e instalará todas las dependencias declaradas en pyproject.toml.
```bash
uv sync
```

3. Crear y activar el entorno virtual con uv:
```bash
uv venv
source .venv/bin/activate  # En Windows: .venv\Scripts\activate
```

4. Lanzar el proyecto:
```bash
jupyter notebook
```

---

## 📊 Metodología y Modelos Evaluados
Se ha utilizado el dataset **fetch_covtype** de Scikit-Learn (>581,000 registros). El pipeline incluye:

- **EDA y Preprocesamiento**: Análisis de distribuciones, manejo de desbalanceo de clases y escalado de variables (**StandardScaler**).
- **Modelado**: Se evaluaron 5 algoritmos distintos:
    1. Regresión Logística
    2. Naive Bayes
    3. Árbol de Decisión
    4. Random Forest 🏆 (**Modelo Seleccionado**)
    5. XGBoost
- **Optimización y Evaluación**: Búsqueda de hiperparámetros mediante **RandomizedSearchCV** (K-Fold=3) y evaluación exhaustiva usando F1-Score, Matriz de Confusión y ROC-AUC (Estrategia One-vs-Rest).


