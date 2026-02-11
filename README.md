# Modelado Estadístico y Modelos Lineales Generalizados

Este repositorio contiene análisis estadísticos utilizando Modelos Lineales Generalizados (GLMs) con aplicaciones en diversos dominios incluyendo reclamos de seguros, datos médicos, estudios ecológicos y análisis de supervivencia.

## Descripción General

El proyecto demuestra técnicas avanzadas de modelado estadístico, incluyendo regresión logística, regresión Poisson, modelos log-lineales y modelos probit. Los análisis cubren pruebas de hipótesis, comparación de modelos e interpretación de resultados en contextos prácticos.

## Contenido del Repositorio

### Notebooks de Análisis

- **[E1_FRANCISCOHERNANANDEZ.ipynb](E1_FRANCISCOHERNANANDEZ.ipynb)**: Prueba de McNemar para proporciones pareadas. Análisis de cambios en aprobación de funcionarios públicos utilizando datos de encuestas longitudinales.

- **[E2_FRANCISCOHERNANANDEZ.ipynb](E2_FRANCISCOHERNANANDEZ.ipynb)**: Comparación de modelos GLM con enlaces logit y probit. Análisis de la relación entre intensidad de ronquidos y enfermedad cardiovascular, incluyendo curvas ROC, diagnósticos de residuos y pruebas de razón de verosimilitud.

- **[E3_FRANCISCOHERNANANDEZ.ipynb](E3_FRANCISCOHERNANANDEZ.ipynb)**: Regresión Poisson para datos de conteo. Modelado de machos satélite en cangrejos cacerola con múltiples predictores (color, condición de espina, peso, anchura). Incluye selección de variables y comparación de modelos.

- **[E5_FRANCISCOHERNANANDEZ.ipynb](E5_FRANCISCOHERNANANDEZ.ipynb)**: Construcción de curva ROC para enfermedad coronaria. Análisis de la relación entre edad y riesgo coronario, cálculo de estadístico J de Youden y determinación del umbral óptimo de clasificación.

- **[E6_FRANCISCOHERNANANDEZ.ipynb](E6_FRANCISCOHERNANANDEZ.ipynb)**: Modelo GLM Poisson para conteo de células T4. Comparación entre pacientes con enfermedad de Hodgkin y otros grupos, análisis de tasas de incidencia, diagnósticos de modelo y prueba de Wald para diferencias de medias.

- **[E7_FRANCISCOHERNANANDEZ.ipynb](E7_FRANCISCOHERNANANDEZ.ipynb)**: Análisis de reclamos de seguros utilizando regresión logística. Modelado de la probabilidad de reclamos en función de clase de vehículo, edad del titular y distrito. Incluye análisis exploratorio, términos de interacción y comparación de modelos mediante AIC/BIC.

- **[E8_FRANCISCOHERNANANDEZ.IPYNB](E8_FRANCISCOHERNANANDEZ.IPYNB)**: Estimación de parámetros mediante minimización de chi-cuadrada (implementado en R). Optimización numérica para estimación de proporciones multinomiales con restricciones, utilizando el paquete nlminb para minimización con límites.

- **[E9_FRANCISCOHERNANANDEZ.IPYNB](E9_FRANCISCOHERNANANDEZ.IPYNB)**: Modelos log-lineales para datos del Titanic (implementado en R). Análisis exhaustivo de supervivencia con tabla de contingencia de cuatro vías (Clase, Sexo, Edad, Supervivencia). Incluye ajuste de múltiples modelos con efectos principales, interacciones de 2 y 3 vías, comparación mediante pruebas de razón de verosimilitud y visualizaciones de mosaico.

- **[E10_FRANCISCOHERNANANDEZ.ipynb](E10_FRANCISCOHERNANANDEZ.ipynb)**: Modelo de regresión logística para efectos de tratamiento. Evaluación del efecto del ácido ascórbico (Vitamina C) sobre la gripe común utilizando análisis de tabla de contingencia 2x2 y cálculo de odds ratios.

### Análisis Principales

**Problema 1: Regresión Logística y Pruebas de Proporciones**
- Estimación por máxima verosimilitud para regresión logística
- Derivación de estimadores de razón de momios logarítmica
- Pruebas de hipótesis para proporciones (prueba de McNemar)
- Aplicación a datos de encuestas de opinión pública

**Problema 2: GLM con Enlaces Logit y Probit**
- Comparación de modelos logit y probit
- Análisis de la relación entre intensidad de ronquidos y enfermedad cardiovascular
- Interpretación de modelos y diagnósticos

**Problema 3: Regresión Poisson para Datos de Conteo**
- Análisis de machos satélite en cangrejos cacerola
- Variables predictoras múltiples: color, condición de espina, peso, anchura del caparazón
- Interpretación de razones de tasas y coeficientes del modelo

**Problema 4-5: Análisis de Curvas ROC**
- Construcción e interpretación de curvas ROC
- Evaluación del desempeño de clasificación
- Aplicación a evaluación de riesgo de enfermedad coronaria

**Problema 9: Modelos Log-lineales**
- Análisis de datos de supervivencia del Titanic
- Modelado de tabla de contingencia de cuatro vías
- Examen de efectos principales e interacciones:
  - Clase, Sexo, Edad, Supervivencia
  - Interacciones de dos, tres y cuatro vías
- Selección e interpretación de modelos

**Problema 10: Modelo Lineal para Efecto de Tratamiento**
- Análisis del efecto del ácido ascórbico (Vitamina C) sobre la gripe común
- Análisis de tabla de contingencia 2x2
- Evaluación de evidencia para valor terapéutico

## Stack Técnico

### Bibliotecas y Herramientas

**Python:**
- **pandas**: Manipulación y agregación de datos
- **numpy**: Cálculos numéricos
- **matplotlib**: Visualización de datos
- **seaborn**: Gráficos estadísticos
- **statsmodels**: Modelado estadístico y pruebas de hipótesis
  - GLM con varias funciones de enlace
  - Regresión logística
  - Diagnóstico y comparación de modelos
- **scipy**: Pruebas estadísticas y optimización
- **sklearn**: Métricas de evaluación (ROC, AUC)

**R:**
- **MASS**: Modelos log-lineales y estadística aplicada
- **vcd**: Visualización de datos categóricos (gráficos de mosaico)
- **nlminb**: Optimización numérica con restricciones

### Métodos Estadísticos
- Estimación por Máxima Verosimilitud
- Pruebas de Hipótesis
- Comparación de Modelos (AIC, BIC, Pruebas de Razón de Verosimilitud)
- Razones de Momios e Intervalos de Confianza
- Efectos de Interacción
- Diagnóstico de Modelos

## Metodología

### Preprocesamiento de Datos
- Transformación de datos agregados a nivel individual
- Creación de variables dummy para predictores categóricos
- Generación de términos de interacción

### Análisis Exploratorio
- Cálculo de tasas de reclamos por categoría
- Visualización de relaciones entre variables
- Mapas de calor para patrones multidimensionales

### Construcción de Modelos
- Especificación de modelo base
- Adición de términos de interacción
- Comparación de modelos usando criterios de información
- Pruebas de razón de verosimilitud para modelos anidados

### Interpretación de Resultados
- Interpretación de coeficientes en escala log-odds
- Conversión a razones de momios para interpretación práctica
- Intervalos de confianza para estimaciones de efectos
- Balance entre parsimonia del modelo y bondad de ajuste

## Hallazgos Clave

El análisis demuestra que modelos más simples frecuentemente proveen ajuste adecuado mientras mantienen interpretabilidad. La prueba de razón de verosimilitud indicó que no hay mejora significativa al agregar términos de interacción (p-valor = 1.0000), sugiriendo que el modelo de efectos principales es preferible para este conjunto de datos.

Métricas de comparación de modelos:
- Modelo simplificado: AIC más bajo, indicando mejor balance entre ajuste y complejidad
- Modelo con interacciones: Más parámetros sin mejora sustancial en log-verosimilitud

## Aplicaciones

Las técnicas demostradas en este repositorio son aplicables a:
- Análisis de seguros y ciencia actuarial
- Investigación médica y epidemiológica
- Estudios ecológicos y biológicos
- Investigación en ciencias sociales
- Evaluación de riesgos y modelado predictivo

## Fuentes de Datos

Los análisis utilizan diversos conjuntos de datos incluyendo:
- Datos de reclamos de seguros (clase de auto, edad del titular, distrito)
- Datos de encuestas médicas
- Estudios de campo ecológicos
- Registros históricos de supervivencia (dataset Titanic)
- Datos de ensayos clínicos

## Licencia

Este repositorio es para fines educativos y de portafolio.
