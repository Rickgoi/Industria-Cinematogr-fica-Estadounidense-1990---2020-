# 🎬 Análisis de Inversión y ROI en la Industria Cinematográfica (1990-2020)

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg) 
![Status](https://img.shields.io/badge/Status-Completed-success.svg)
![Data](https://img.shields.io/badge/Source-BoxOfficeMojo-orange.svg)

## 📌 Executive Summary
Este proyecto analiza el ecosistema financiero de la industria cinematográfica de EE.UU. para identificar patrones de rentabilidad. Mediante el uso de **Machine Learning y Estadística Avanzada**, se determinaron los factores que maximizan el ROI, permitiendo a los estudios mitigar riesgos en producciones de alto presupuesto.

## 🛠️ Tech Stack & Herramientas
* **Data Wrangling:** `Pandas`, `NumPy`, `DateTime`.
* **Visualización:** `Seaborn`, `Matplotlib`, `Plotly Express` (Gráficos interactivos).
* **Estadística:** `Scipy.stats` (ANOVA, Tukey HSD, Shapiro-Wilk).
* **Machine Learning:** `XGBoost`, `Random Forest`, `LightGBM`, `K-Means Clustering`.

## 📊 Hallazgos Crave (Business Insights)
* **Rentabilidad por Riesgo:** El género **Horror** presenta el ratio de retorno más alto frente a presupuestos modestos, mientras que **Acción/Aventura** domina el volumen total de ingresos pero con mayor riesgo financiero.
* **Poder de Distribución:** Disney lidera la recaudación doméstica, evidenciando el impacto de la consolidación de franquicias.
* **Predictibilidad:** Se logró reducir el error de predicción de ingresos (MAE) a **36.3M USD** utilizando modelos de ensamble (Random Forest), superando significativamente a la regresión lineal simple.
* **Segmentación de Mercado:** Mediante **K-Means**, se identificaron 3 nichos claros: *Blockbusters de alto riesgo*, *Éxitos rentables de bajo presupuesto* y *Cine independiente/nicho*.

## 🏗️ Fases del Proyecto
1.  **Data Engineering:** Limpieza de +3000 registros, imputación de nulos mediante investigación externa y normalización de variables financieras.
2.  **Análisis Estadístico:** Validación de hipótesis sobre el impacto de la calificación MPAA y el género en la recaudación.
3.  **Modelado Predictivo:** Comparativa de algoritmos de regresión para estimar taquilla.
4.  **Clustering:** Agrupación estratégica de películas para análisis de competencia.

## 🚀 Instalación y Uso
1. Clonar: `git clone https://github.com/Rickgoi/movie-industry-analysis.git`
2. Instalar dependencias: `pip install -r requirements.txt`
3. Ejecutar: `jupyter notebook notebooks/Analisis_Cinematografico.ipynb
  

## 📊 Fase 2: Business Intelligence & Dashboard Ejecutivo (Power BI)

Como evolución del análisis exploratorio realizado en Python, se diseñó un modelo dimensional en estrella y un reporte interactivo de 3 páginas en **Power BI** (`PowerBI/Mojo_budget_modelado.pbix`) orientado a la toma de decisiones de inversión y ventanas de estreno en la industria cinematográfica (1990–2020).

### Arquitectura del Modelo de Datos
* **Tabla de Hechos (`Fact_Financials`):** Presupuestos, recaudación doméstica, recaudación internacional, taquilla mundial y cálculo de ROI.
* **Dimensiones (`Dim_Movies`, `Dim_Genres`, `Dim_Crew`, `Dim_Role`, `Dim_Calendar`):** Normalización de metadatos, géneros, clasificación MPAA y estacionalidad mensual.
* **Métricas DAX Destacadas:** Uso de **ROI Mediano (`3.01x`)** frente al promedio para neutralizar el sesgo de producciones independientes de micro-presupuesto (ej. *Paranormal Activity*, *The Blair Witch Project*), junto con participación porcentual del mercado internacional (**56.02%**).

### Vistas del Dashboard

#### 1. Resumen Ejecutivo y Rentabilidad por Género
Visión global de **$451 mil M** en taquilla acumulada frente a **$149.89 mil M** invertidos en 3,243 películas, evolución histórica de la expansión internacional y matriz de dispersión presupuesto vs. recaudación por género.
![Resumen Ejecutivo](PowerBI/assets/01_executive_overview.png)

#### 2. Rendimiento de Estudios, Directores y Hall of Fame
Comparativa de cuota de mercado entre los principales estudios (liderados por **Walt Disney Studios** con $74.87 mil M y **Warner Bros.** con $67.62 mil M), ranking de directores más taquilleros y tabla dinámica con formato condicional película por película.
![Estudios y Hall of Fame](PowerBI/assets/02_estudios_hall_of_fame.png)

#### 3. Estacionalidad, Clasificación MPAA y Talento
Análisis de ventanas de estreno (picos de recaudación y eficiencia en **junio** y **diciembre** frente a la congestión de **octubre**), impacto financiero de la clasificación **PG-13** (más del doble de taquilla que clasificación **R**) y ranking de actores protagonistas.
![Estacionalidad y Talento](PowerBI/assets/03_estacionalidad_talento.png)

### Cómo explorar el archivo interactivo
1. Descarga el archivo [`Mojo_budget_modelado.pbix`](PowerBI/Mojo_budget_modelado.pbix).
2. Ábrelo con **Power BI Desktop** (gratuito) para interactuar con los segmentadores de año, género y clasificación MPAA.`

---
📫 **Contacto:** (https://www.linkedin.com/in/ricardo-goitia-659a5895/) - goitiaricardo@gmail.com
