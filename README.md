<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/banner_dark.svg">
  <img alt="Luis Fernando Mamani, Data Engineering" src="img/banner_light.svg" width="100%">
</picture>

## Sobre mí

Me dedico a **Data Engineering** desde Moquegua, Perú. Me gusta construir pipelines de datos de punta a punta: traer datos de distintas fuentes, ordenarlos en la nube y convertirlos en respuestas concretas.

Actualmente sigo el [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) de DataTalksClub, aplicando cada módulo en un proyecto propio con datos reales.

## Herramientas

<p>
  <img src="https://skillicons.dev/icons?i=python,postgres,docker,gcp,git,linux&perline=6" alt="Python, PostgreSQL, Docker, Google Cloud, Git, Linux">
</p>

| | |
|---|---|
| **Uso con soltura** | Python (pandas, SQLAlchemy), SQL, PostgreSQL, Docker y Docker Compose, Git, Kestra, BigQuery, Cloud Storage |
| **Usado en proyecto** | Terraform, BigQuery ML, TensorFlow Serving |
| **Aprendiendo** | dbt, Looker Studio |

## Proyecto destacado

### [bici-clima](https://github.com/Cotrine/bici-clima): ¿el clima cambia cómo se usan las bicis en Nueva York?

<a href="https://github.com/Cotrine/bici-clima">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/resultado_clima_dark.svg">
    <img alt="Con lluvia o nieve, los viajes por hora caen entre 62% y 67% en Nueva York y Jersey City" src="img/resultado_clima_light.svg" width="100%">
  </picture>
</a>

Cruza 1.2 millones de viajes de Citi Bike con el clima de cada hora. El hallazgo se repite en dos ciudades (Nueva York y Jersey City) y en dos motores (PostgreSQL y BigQuery).

| Etapa | Qué hice |
|---|---|
| Ingesta | script en Python que carga los viajes por partes, dentro de contenedores Docker |
| Orquestación | flujos en Kestra: cargas que no duplican datos, programadas y con backfill |
| Nube | Data Lake y Data Warehouse en Google Cloud, creados con Terraform |
| Optimización | tablas particionadas en BigQuery: una consulta por fecha lee 96% menos datos |
| Transformación | modelos en dbt, de datos crudos a una tabla final por hora |
| Machine Learning | regresión en BigQuery ML, servida como API REST con TensorFlow Serving |

## Formación

**Oracle Next Education (ONE), G9: Data Science**, Oracle y Alura Latam · julio 2025 a abril 2026 · más de 390 horas · [ver certificado](https://cursos.alura.com.br/user/2022204050/fullCertificate/9abeb75d6616bd00c890a6a4c39af79b)

| Ruta | Horas | Contenido |
|---|---:|---|
| Aprendiendo a hacer ETL | 71 | NumPy, pandas (lectura de formatos, transformación y agrupación), visualización de datos |
| Estadística y Machine Learning | 65 | estadística con Python, regresión lineal, clasificación, validación de modelos |
| Fundamentos de Python y Datos | 49 | Python para datos, pandas, modelado de bases de datos |
| Principiante en Programación | 78 | lógica de programación, Git y GitHub, HTML y CSS |
| Cursos complementarios | 42 | SQL con MySQL, terminal, redes y protocolos |

**Data Engineering Zoomcamp**, DataTalksClub · en curso · Docker, Terraform, Kestra, BigQuery, dbt

## Próximos pasos

- dbt: tests de calidad de datos y documentación
- Dashboard en Looker Studio sobre el proyecto bici-clima
- AWS: llevar una parte del pipeline a S3 y Athena
- Procesamiento por lotes con Spark y streaming con Kafka
