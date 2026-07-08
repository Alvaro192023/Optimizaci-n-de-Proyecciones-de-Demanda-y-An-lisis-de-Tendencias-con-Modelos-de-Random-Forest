# Campaign Response Model — Propensión de Respuesta

Modelo supervisado de clasificación para predecir la probabilidad de que un cliente **responda a una campaña** (`response_03`), comparando tres algoritmos —KNN, Árbol de Decisión y Random Forest— y eligiendo el mejor por ROC-AUC y coeficiente de Gini.

## Contexto

Las campañas comerciales tienen presupuesto limitado. Contactar a todos por igual es ineficiente: conviene priorizar a los clientes con mayor probabilidad de responder para maximizar el retorno de la campaña.

## Objetivo

Estimar un score de propensión de respuesta por cliente a partir de variables de segmentación, comparar varios algoritmos y elegir el de mejor desempeño (ROC-AUC / Gini) para priorizar el targeting comercial.

## Arquitectura

```mermaid
flowchart LR
    A[customer_dbase CSV] --> B[EDA + chequeo de asimetria]
    B --> C[Split estratificado train/test]
    C --> D[KNN]
    C --> E[Arbol de Decision]
    C --> F[Random Forest]
    D --> G[Comparacion ROC / AUC / Gini]
    E --> G
    F --> G
    G --> H[Score de propension + importancia de variables]
```

## Stack

| Categoría | Herramientas |
|---|---|
| Lenguaje | Python |
| Modelado | scikit-learn (KNN, DecisionTree, RandomForest) |
| Datos | pandas, NumPy, SciPy |
| Visualización | Matplotlib, Seaborn |
| Entorno | Jupyter Notebook |

## Estructura del proyecto

```
campaign-response-model/
├── data/                          # Coloca aqui customer_dbase_ver4_csv.csv (no versionado)
├── campaign_response_model.ipynb  # Notebook principal (EDA -> modelos -> comparacion)
├── requirements.txt               # Dependencias
└── README.md
```

## Ejecución

1. Clona el repositorio: `git clone https://github.com/Alvaro192023/campaign-response-model.git`
2. Instala dependencias: `pip install -r requirements.txt`
3. Coloca `customer_dbase_ver4_csv.csv` dentro de la carpeta `data/`.
4. Abre `campaign_response_model.ipynb` en Jupyter y ejecuta las celdas en orden.

## Resultados e impacto

- Comparación de **tres algoritmos** (KNN, Árbol de Decisión, Random Forest) por **ROC-AUC** y **Gini**.
- El Árbol de Decisión aporta **interpretabilidad** (reglas explícitas) y Random Forest entrega la **importancia de variables** para el equipo comercial.
- **Score de propensión** que permite priorizar clientes y enfocar el presupuesto de campaña donde hay mayor probabilidad de respuesta.

## Próximos pasos

- Tuning de hiperparámetros con validación cruzada.
- Calibración de probabilidades para reportar propensiones confiables.
- Umbral de decisión por costo (ROI de la campaña).

## Licencia y contacto

MIT. Álvaro Villanueva Kobayashi — alvarovillakoba515@gmail.com · [GitHub](https://github.com/Alvaro192023)
