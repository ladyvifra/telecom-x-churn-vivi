# Proyecto Telecom X - Análisis de Evasión de Clientes (Churn)

En este proyecto realicé un análisis de datos para la empresa Telecom X con el objetivo de comprender los factores que influyen en la evasión de clientes (churn). A continuación, resumo el trabajo que desarrollé:

## Objetivo

El propósito principal fue analizar datos reales de clientes para identificar patrones y factores asociados a la cancelación del servicio. Esto permitirá a Telecom X diseñar estrategias efectivas para retener a sus clientes.

## Qué hice

- Importé los datos desde una API en formato JSON y los convertí en un DataFrame de Pandas para facilitar su manipulación.
- Realicé una limpieza y tratamiento de los datos, corrigiendo inconsistencias y preparando la información para el análisis.
- Añadí una nueva columna llamada `Cuentas_Diarias` que representa el valor diario de facturación mensual, para entender mejor el comportamiento del cliente.
- Hice un análisis exploratorio de datos (EDA), generando estadísticas descriptivas y visualizaciones para identificar tendencias y patrones relevantes.
- Analicé la distribución de la evasión de clientes según variables categóricas (género, tipo de contrato, método de pago, etc.) y numéricas (tiempo de permanencia, edad).
- Realicé un análisis de correlación entre variables para entender mejor las relaciones numéricas y su posible influencia en la evasión.
- Finalmente, elaboré conclusiones y recomendaciones basadas en los hallazgos.

## Herramientas utilizadas

- Python (Pandas, Matplotlib, Seaborn)
- Jupyter Notebook / Google Colab
- Git y GitHub para control de versiones

## Cómo usar este proyecto

1. Clonar el repositorio.
2. Ejecutar el notebook principal para reproducir el análisis.
3. Revisar las visualizaciones y el informe con las conclusiones para entender mejor el comportamiento de evasión en Telecom X.
