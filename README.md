# Dashboard de Ventas Internacionales en Excel

Proyecto de análisis comercial desarrollado en Microsoft Excel para transformar una base de datos de ventas en un dashboard interactivo.

![Dashboard de ventas](images/graficos_dinamicos_power_pivot.png)

## Herramientas y habilidades aplicadas

- Microsoft Excel avanzado
- Power Pivot
- Modelo de datos relacional
- Relaciones uno a muchos entre tablas
- BUSCARX
- Tablas dinámicas
- Gráficos dinámicos
- Segmentadores de datos
- Escala de tiempo
- KPI vinculados a tablas dinámicas
- Limpieza y normalización de datos
- Fórmulas con referencias estructuradas
- Validación y análisis de consistencia de datos

## Modelo de datos

Se construyeron cuatro tablas relacionadas:

- Tabla de ventas
- Tabla de pedidos
- Tabla de productos
- Tabla de clientes

Las relaciones se realizaron mediante:

- `ORDERNUMBER`
- `PRODUCTCODE`
- `CUSTOMERNAME`

Esto permitió analizar campos de distintas tablas dentro de un mismo dashboard.

## Indicadores principales

- Ventas totales
- Número de pedidos
- Unidades vendidas
- Variación total respecto al MSRP

## Visualizaciones

- Evolución mensual de ventas
- Ventas por línea de producto
- Top de países por ventas
- Clasificación de ventas sobre, bajo o igual al MSRP

## Funcionalidades del dashboard

El dashboard permite filtrar todas las visualizaciones e indicadores mediante:

- Año
- País
- Estado del pedido
- Línea de producto
- Clasificación respecto al MSRP

## Archivo principal

`dashboard_ventas_internacionales_power_pivot.xlsx`
