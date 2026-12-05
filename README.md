# Análisis Estadístico Reproducible: Mortalidad en COVID-19 y Diabetes (LRPD 03)

**Autora:** Quintanilla Fernandez Solange  
**Docente:** Mag. Elmer Leonidas Landeo Alfaro  
**Curso:** Sistematización y Métodos Estadísticos  
**Universidad:** Universidad Privada San Juan Bautista (UPSJB)  

## 1. Descripción del Proyecto
Este repositorio contiene el desarrollo del **Logro de Resultado de Aprendizaje (LRPD 03)**. El objetivo es evaluar los factores clínicos y demográficos asociados a la mortalidad hospitalaria en una cohorte de 287 pacientes con COVID-19 y diabetes mellitus mediante modelos de regresión logística univariada y multivariada en R y Quarto.

## 2. Estructura del Repositorio
* `datos/s12_hipert_covid.csv`: Base de datos clínica utilizada para el análisis.
* `scripts/reporte_lrpd03.qmd`: Código fuente documentado en Quarto con el procesamiento, modelamiento y visualización.
* `resultados/reporte_lrpd03.html`: Documento reproducible renderizado con las tablas finales (`gtsummary`) y gráfico Forest Plot.

## 3. Principales Resultados
* **Edad:** Predictor independiente significativo; por cada año adicional de edad, las probabilidades (*odds*) de mortalidad hospitalaria aumentan en un 6% (OR = 1.06; IC95%: 1.04–1.09; p < 0.001).
* **Frecuencia cardiaca:** Por cada incremento de 1 latido por minuto, las probabilidades de mortalidad aumentan en un 3% (OR = 1.03; IC95%: 1.01–1.05; p < 0.001).

## 4. Reproducibilidad
1. Clonar este repositorio en su computadora local.
2. Abrir el proyecto `lrpd_semana 15_sistematizacion.Rproj` en **RStudio**.
3. Ejecutar el archivo `scripts/reporte_lrpd03.qmd` mediante el botón **Render**.
