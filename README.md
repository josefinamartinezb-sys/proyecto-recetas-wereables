
# Proyecto de recomendación de recetas y wearables

## Información del proyecto

- **Curso:** INF3862 - Plataformas Big Data para Data Science
- **Programa:** Magíster en Inteligencia Artificial
- **Profesor:** Sebastián Hagedorn
- **Integrantes:** Josefina Martínez y Felipe Richard

## Objetivo

Diseñar e implementar una plataforma de datos orientada a la recomendación personalizada de recetas para personas físicamente activas, integrando información nutricional, valoraciones históricas y registros de actividad física provenientes de dispositivos wearables.

El proyecto contempla el desarrollo progresivo de una arquitectura de datos, desde su diseño conceptual hasta la construcción de un sistema de recomendación híbrido.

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

[Consultar Entrega 1](entregas/E1/)

### Entrega 2 - Ingesta, transformación y procesamiento

- Implementación del pipeline ELT.
- Construcción de las capas Bronze, Silver y Gold.
- Aplicación de reglas de calidad y homologación.
- Implementación del modelo dimensional.
- Ejecución de consultas analíticas OLAP.
- Benchmark de rendimiento.
- Análisis de escalabilidad y procesamiento distribuido.

[Consultar informe y notebook de la Entrega 2](entregas/E2/)

### Entrega 3 - Dataset analítico y arquitectura final

Pendiente de desarrollo.

## Tecnologías utilizadas

| Tecnología | Utilización |
|---|---|
| Python | Implementación del pipeline |
| DuckDB | Procesamiento y consultas analíticas SQL |
| Pandas | Manipulación y análisis de datos |
| PyArrow | Manejo de archivos Parquet |
| Parquet | Almacenamiento columnar |
| Google Colab | Entorno de ejecución del notebook |
| GitHub | Control de versiones y documentación |

## Reproducibilidad

El notebook de la segunda entrega contiene las etapas de instalación de dependencias, carga de datos, transformación, validación y ejecución de consultas analíticas.

Para ejecutar el notebook en Google Colab:

1. Descargar los datos originales desde Canvas.
2. Abrir el notebook disponible en la carpeta entregas/E2.
3. Cargar los archivos recipes.parquet, reviews.parquet y wearable.zip.
4. Ejecutar las celdas secuencialmente.

La gestión de dependencias del entorno local mediante uv se documentará junto con los archivos pyproject.toml y uv.lock.

## Registro de decisiones

Las decisiones de diseño, alternativas evaluadas y justificaciones técnicas se documentan en el registro de decisiones del proyecto.

## Estado del proyecto

- [x] Entrega 1 - Diseño de la plataforma.
- [x] Entrega 2 - Ingesta, transformación y procesamiento.
- [ ] Entrega 3 - Dataset analítico y arquitectura final.
