# Demand Forecasting Model — Random Forest

Modelo de pronóstico de demanda con Random Forest sobre series de tiempo, con validación cruzada k-fold y análisis de importancia de variables. Aplicable a forecasting de flujos de caja y planificación financiera.

## Contexto

La planificación de inventario, compras y flujo de caja depende de proyectar la demanda futura. Los métodos basados en promedios históricos no capturan estacionalidad ni tendencias, lo que deriva en quiebres de stock o sobreinventario.

## Objetivo

Transformar una serie temporal en un problema de aprendizaje supervisado y entrenar un Random Forest que prediga la demanda futura, evaluando con validación cronológica y explicando qué variables impulsan cada predicción.

## Arquitectura

```mermaid
flowchart LR
    A[Serie temporal historica] --> B[Feature engineering<br/>lags + variables de calendario]
    B --> C[Split cronologico train/test]
    C --> D[Random Forest Regressor]
    D --> E[Validacion cruzada k-fold]
    E --> F[Importancia de variables]
    F --> G[Pronostico de demanda]
```

## Stack

| Categoría | Herramientas |
|---|---|
| Lenguaje | Python |
| Modelado | scikit-learn (RandomForestRegressor) |
| Datos | pandas, NumPy |
| Visualización | Matplotlib |
| Entorno | Jupyter Notebook |

## Estructura del proyecto

```
demand-forecasting-model/
├── Trabajo_Villanueva_RF.ipynb   # Notebook principal
└── README.md
```

## Ejecución

1. Clona el repositorio: `git clone https://github.com/Alvaro192023/demand-forecasting-model.git`
2. Instala dependencias: `pip install scikit-learn pandas numpy matplotlib`
3. Abre `Trabajo_Villanueva_RF.ipynb` en Jupyter y ejecuta las celdas en orden.

## Resultados e impacto

- Serie temporal convertida en aprendizaje supervisado mediante **ventanas deslizantes (lags)** que capturan la dependencia temporal.
- **Validación cruzada k-fold** con split cronológico para evitar fuga de información del futuro.
- **Ranking de importancia de variables** que explica los drivers de la demanda.
- Directamente aplicable a **forecasting de flujos de caja** y planificación financiera.

## Próximos pasos

- Comparar contra Gradient Boosting / XGBoost y modelos clásicos (SARIMA) como baseline.
- Backtesting con validación rolling-origin.
- Intervalos de predicción (cuantiles) para cuantificar la incertidumbre.

## Licencia y contacto

MIT. Álvaro Villanueva Kobayashi — alvarovillakoba515@gmail.com · [GitHub](https://github.com/Alvaro192023)
