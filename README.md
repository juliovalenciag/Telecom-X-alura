# TelecomX LATAM - Análisis de Churn

Este proyecto corresponde a un desafío de ciencia de datos enfocado en el análisis de clientes de **TelecomX**, una empresa de telecomunicaciones en LATAM.  
El objetivo principal es **predecir y analizar el churn (tasa de cancelación de clientes)** a partir de un conjunto de datos proporcionado en formato JSON.

---

## 📌 Contexto del Proyecto
El proyecto fue desarrollado como parte de un **challenge de Data Science LATAM**, con énfasis en el ciclo completo de un proyecto de datos:

1. **Extracción de datos (ETL)** desde un archivo JSON proporcionado en GitHub.  
2. **Transformación y limpieza de datos** (manejo de valores nulos, codificación de variables categóricas, estandarización de columnas).  
3. **Carga y análisis exploratorio de datos (EDA)**.  
4. **Visualizaciones clave** para identificar patrones asociados al churn.  
5. **Cálculo de métricas principales** como la **tasa global de churn**.  

El desarrollo y análisis completo se encuentran en el notebook:

📓 `TelecomX_LATAM.ipynb`

Este notebook fue ejecutado y documentado en **Google Colab**.

---

## 📂 Estructura del Repositorio

```
├── TelecomX_LATAM.ipynb   # Notebook principal con el análisis completo
├── README.md              # Documentación del proyecto
```

---

## 🚀 Cómo ejecutar el proyecto

1. Abre el siguiente enlace en Google Colab:  
   [Google Colab](https://colab.research.google.com/)  

2. Carga el notebook `TelecomX_LATAM.ipynb` desde tu repositorio o carpeta local.

3. Ejecuta las celdas en orden para reproducir:  
   - Extracción de datos desde GitHub.  
   - Limpieza y transformación.  
   - Análisis exploratorio (EDA).  
   - Visualizaciones y métricas.  

---

## 🔍 Resultados principales

- **Tasa global de churn**: ~26.5%  
- Se identificaron variables relacionadas al churn, como:  
  - Tipo de contrato (mensual, anual).  
  - Uso de servicios adicionales.  
  - Variables sociodemográficas (edad, dependientes, etc.).  

---

## 📌 Herramientas utilizadas

- **Google Colab** (ejecución en la nube).  
- **Python 3.10+**  
- Librerías principales:  
  - `pandas`  
  - `numpy`  
  - `matplotlib`  
  - `seaborn`  

---

## 📖 Notas finales

Este proyecto muestra el flujo completo de un análisis de datos en un entorno realista.  
El notebook puede adaptarse fácilmente para implementar modelos de machine learning de predicción de churn.

