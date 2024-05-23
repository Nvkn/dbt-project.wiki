# Parte A: Estudio del Dataset

## Introducción

En esta sección realizaremos un análisis inicial del conjunto de datos proporcionado por Snowflake TPCH_SF1. El objetivo es entender la información y la estructura de las tablas, lo que nos permitirá planificar y ejecutar adecuadamente las siguientes etapas del proyecto.

## Guía de la Documentación de Snowflake

Para familiarizarnos con el dataset, hemos consultado la guía de documentación disponible en la web de Snowflake. La documentación proporciona una descripción detallada de las tablas, columnas y relaciones entre ellas. Esta información es crucial para comprender el contenido y la organización del dataset.

## Acceso a Snowflake

Para realizar el análisis, utilizamos cuentas de prueba en Snowflake. A continuación, se detallan los pasos para acceder y configurar estas herramientas:

### Configuración de Snowflake

1. **Creación de una cuenta de prueba**: Accedimos a la página de Snowflake y creamos una cuenta de prueba gratuita según hemos visto en el curso de Udemy.
2. **Acceso al dataset TPCH_SF1**: Una vez dentro de Snowflake, utilizamos la interfaz de usuario para explorar el dataset TPCH_SF1, que se encuentra en la base de datos SNOWFLAKE_SAMPLE_DATA.
3. **Exploración de las tablas**: Analizamos las tablas principales del dataset, revisando las columnas, tipos de datos y relaciones entre ellas.

## Análisis Inicial del Dataset

A continuación, se presenta un resumen de las tablas principales del dataset TPCH_SF1 y su propósito. Se pueden encontrar en la [documentación oficial de Snowflake](https://docs.snowflake.com/en/user-guide/sample-data-tpch):

<img width="615" alt="sample-data-tpch-schema" src="https://github.com/Nvkn/dbt-project/assets/72815843/19513854-55c5-4cbe-b0bf-75f382e0d5b9">


- **CUSTOMER**: Contiene información sobre los clientes, incluyendo detalles como nombre, dirección, y saldo de cuenta.
- **ORDERS**: Almacena los pedidos realizados por los clientes, incluyendo información sobre fechas, prioridades y estados de los pedidos.
- **LINEITEM**: Detalles de cada línea de pedido, incluyendo cantidad, precio, y descuentos aplicados.
- **PART**: Información sobre los productos disponibles, incluyendo nombres, fabricantes, y categorías.
- **SUPPLIER**: Datos de los proveedores que suministran los productos, incluyendo nombres, direcciones, y detalles de contacto.
- **NATION**: Información sobre las naciones relacionadas con clientes, proveedores y pedidos.
- **REGION**: Detalles sobre las regiones geográficas relacionadas con las naciones.

## Conclusión

Este análisis inicial nos ha proporcionado una comprensión sólida de la estructura y contenido del dataset TPCH_SF1. Con esta base, estamos preparados para avanzar a la siguiente etapa del proyecto, que consiste en la creación de la capa de datos RAW.

[Volver al Home](https://github.com/tu-repositorio/wiki/Home)
