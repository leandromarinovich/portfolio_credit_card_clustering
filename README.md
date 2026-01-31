# 💳 Segmentación de Clientes de Tarjetas de Crédito

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange)
![Pandas](https://img.shields.io/badge/Library-Pandas-150458)

## Descripción del Proyecto
Este proyecto de Ciencia de Datos utiliza técnicas de aprendizaje no supervisado (Clustering) para identificar grupos de clientes basados en su comportamiento de uso de tarjetas de crédito. El objetivo es proporcionar información accionable al equipo de marketing para personalizar campañas y mejorar la retención de clientes.

## Hallazgos Clave
A través del análisis detallado y el algoritmo K-Means, identificamos 3 perfiles distintos de clientes:

| Cluster | Perfil | Características Principales | Estrategia Sugerida |
| :--- | :--- | :--- | :--- |
| **0** | **VIP Gastadores** | Balance alto, compras frecuentes, límite de crédito alto. | Ofrecer productos premium, aumento de límite. |
| **1** | **Ahorradores** | Balance bajo, pocas compras, uso mínimo de efectivo. | Incentivar uso frecuente con cashback en compras pequeñas. |
| **2** | **Deudores Riesgo** | Balance medio-alto, alto uso de avances de efectivo, pagos mínimos. | Monitorear riesgo, ofrecer planes de refinanciamiento. |

## Tecnologías Usadas
*   **Python**: Lenguaje principal.
*   **Pandas**: Manipulación y limpieza de datos.
*   **Scikit-learn**: Algoritmos de ML (K-Means, PCA, StandardScaler).
*   **Matplotlib / Seaborn**: Visualización de datos.

## Estructura del Repositorio
```
portfolio_credit_card_clustering/
├── data/               # Dataset original (CC GENERAL.csv)
├── images/             # Gráficos generados (Codo, Clusters, etc.)
├── notebooks/          # Jupyter Notebooks con el análisis paso a paso
├── .gitignore          # Archivos ignorados por git
├── README.md           # Documentación del proyecto
└── requirements.txt    # Dependencias necesarias
```

## Cómo Ejecutar este Proyecto

1.  **Clonar el repositorio**
    ```bash
    git clone https://github.com/leandromarinovich/portfolio_credit_card_clustering.git
    cd portfolio_credit_card_clustering
    ```

2.  **Instalar dependencias**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Ejecutar el Notebook**
    ```bash
    jupyter notebook notebooks/Segmentacion_Clientes_Credito.ipynb
    ```

## Metología
1.  **Limpieza de Datos**: Tratamiento de valores nulos con imputación (mediana) y lógica de negocio.
2.  **EDA**: Análisis exploratorio para entender distribuciones y correlaciones.
3.  **Preprocesamiento**: Estandarización de datos (`StandardScaler`) para asegurar que todas las variables pesen igual.
4.  **PCA (Análisis de Componentes Principales)**: Evaluación de reducción de dimensionalidad (descartado por baja varianza explicada, demostrando rigor técnico).
5.  **Modelado**: Selección de K óptimo usando el Método del Codo y Silhouette Score.

---
