# Proyecto de recomendación de recetas y wearables

## Información del proyecto

- **Curso:** INF3862 - Plataformas Big Data para Data Science
- **Programa:** Magíster en Inteligencia Artificial
- **Profesor:** Sebastián Hagedorn
- **Integrantes:** Josefina Martínez y Felipe Richard

## Objetivo

Diseñar e implementar una plataforma de datos orientada a la recomendación personalizada de recetas para personas físicamente activas, integrando información nutricional, valoraciones históricas y registros de actividad física provenientes de dispositivos wearables.

El proyecto contempla el desarrollo progresivo de una arquitectura de datos, desde su diseño conceptual hasta la construcción de un sistema de recomendación híbrido que combina criterios nutricionales orientativos y afinidad de gustos mediante filtrado colaborativo.

La solución tiene un alcance orientativo y no contempla prescripciones nutricionales ni estimaciones de ingesta efectiva.

## Fuentes de datos

- **Food.com:** catálogo de recetas, atributos nutricionales y valoraciones de usuarios.
- **Wearables:** dispositivos, mediciones de actividad física, sesiones deportivas y registros de alimentación.

Los datos originales son proporcionados a través de Canvas y no se incluyen en este repositorio debido a su volumen.

## Entregas del proyecto

### Entrega 1 - Diseño de la plataforma de datos

- Definición del objetivo y alcance.
- Caracterización de las fuentes de datos.
- Diseño de los modelos OLTP y OLAP.
- Diseño conceptual de la arquitectura de datos.

[Consultar Entrega 1](entregas/E1)

### Entrega 2 - Ingesta, transformación y procesamiento

- Implementación del pipeline ELT.
- Construcción de las capas Bronze, Silver y Gold.
- Aplicación de reglas de calidad y homologación.
- Implementación del modelo dimensional.
- Ejecución de consultas analíticas OLAP.
- Benchmark de rendimiento.
- Análisis de escalabilidad y procesamiento distribuido.

[Consultar informe y notebook de la Entrega 2](entregas/E2)

### Entrega 3 - Datos para ML y arquitectura final

- Incorporación de mejoras a partir de la retroalimentación de E2.
- Deduplicación de comidas por contenido.
- Construcción de un dataset de modelamiento con ocho variables explicativas.
- Definición de ventanas históricas y separación temporal de entrenamiento y evaluación.
- Implementación y evaluación de un modelo base de regresión lineal.
- Implementación del recomendador híbrido mediante compatibilidad nutricional y filtrado colaborativo.
- Versionamiento de datos y artefactos de modelamiento.
- Validaciones de calidad e idempotencia de escritura.
- Comparación de alternativas tecnológicas y estimación de costos.
- Definición de políticas de operación, monitoreo, recuperación y gobierno de datos.

[Consultar informe y notebook de la Entrega 3](entregas/E3)

## Resultados principales

| Indicador | Resultado |
|---|---:|
| Recetas disponibles en las fuentes originales | 522.517 |
| Reseñas originales | 1.401.982 |
| Usuarios con wearables | 300 |
| Comidas duplicadas eliminadas en E3 | 110 |
| Valoraciones del dataset de modelamiento | 42.705 |
| Variables explicativas | 8 |
| Observaciones de entrenamiento | 34.162 |
| Observaciones de evaluación | 8.543 |
| MAE de la referencia trivial | 0,5154 |
| MAE de la regresión lineal | 0,3779 |
| Reducción relativa del MAE | 26,68 % |
| Usuarios con vecinos elegibles en entrenamiento | 193 de 300 |

La regresión lineal se utiliza como modelo base independiente para evaluar la capacidad predictiva del dataset. Sus resultados no constituyen una evaluación directa de la calidad del ranking del recomendador híbrido.

## Tecnologías utilizadas

| Tecnología | Utilización |
|---|---|
| Python | Implementación del pipeline y recomendador |
| DuckDB | Procesamiento y consultas analíticas SQL |
| Pandas | Manipulación y análisis de datos |
| NumPy | Operaciones numéricas |
| PyArrow | Manejo de archivos Parquet |
| Parquet | Almacenamiento columnar |
| Scikit-learn | Modelamiento y evaluación |
| SciPy | Representación dispersa y operaciones matriciales |
| Joblib | Persistencia del modelo entrenado |
| Google Colab | Entorno de ejecución del notebook |
| GitHub | Control de versiones y documentación |

## Arquitectura propuesta para operación futura

La arquitectura final mantiene el procesamiento batch con DuckDB y Parquet, incorporando los siguientes componentes propuestos:

| Tecnología | Función propuesta |
|---|---|
| Almacenamiento de objetos compatible con S3 | Persistencia de datos y respaldos |
| Dagster | Orquestación del pipeline |
| PostgreSQL | Almacenamiento operacional y publicación de recomendaciones |
| FastAPI | Servicio de consulta de recomendaciones |
| MLflow | Seguimiento de experimentos y modelos |
| Apache Spark | Alternativa de procesamiento distribuido ante mayores requerimientos de escala |

Estos componentes corresponden a una propuesta de evolución tecnológica y no a servicios desplegados en el prototipo actual.

## Reproducibilidad

El notebook de E3 contiene las etapas de instalación de dependencias, carga de datos, transformación, validación, construcción del dataset, entrenamiento, evaluación e implementación del recomendador híbrido.

Para ejecutar el notebook en Google Colab:

1. Descargar los datos originales desde Canvas.
2. Abrir el notebook disponible en la carpeta `entregas/E3`.
3. Cargar los archivos `recipes.parquet`, `reviews.parquet` y `wearable.zip`.
4. Ejecutar las celdas secuencialmente.
5. Revisar los resultados y controles de validación.

El notebook incorpora versiones de dependencias y genera artefactos para conservar la trazabilidad del dataset y del modelo.

La consolidación del entorno local mediante `uv`, `pyproject.toml` y `uv.lock` forma parte de las tareas de reproducibilidad del proyecto.

## Registro de decisiones

Las decisiones de diseño, alternativas consideradas y justificaciones técnicas de las tres entregas se documentan en el archivo [decisiones.md](decisiones.md).

El registro distingue las decisiones implementadas de las políticas propuestas para una futura operación productiva.

## Limitaciones y trabajo futuro

- Completar la validación de idempotencia del pipeline integral.
- Evaluar la calidad del ranking del recomendador híbrido.
- Validar el consumo de memoria y los tiempos de procesamiento a mayor escala.
- Implementar la orquestación, recuperación y monitoreo automatizado.
- Validar los costos de infraestructura mediante una configuración específica.

## Estado del proyecto

- [x] Entrega 1 - Diseño de la plataforma.
- [x] Entrega 2 - Ingesta, transformación y procesamiento.
- [x] Entrega 3 - Datos para ML y arquitectura final.
