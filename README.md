# Seguimiento de Proyectos y Rendimiento Comercial con Excel

## Descripción

Proyecto desarrollado en Microsoft Excel para analizar el seguimiento de proyectos comerciales y evaluar el rendimiento de los ejecutivos de ventas en una empresa ficticia dedicada a la comercialización de materiales para construcción.

El trabajo incluye la limpieza y transformación de datos, la creación de un modelo de datos y el desarrollo de indicadores y gráficos interactivos para facilitar el análisis de la información comercial.

## Dashboard

El dashboard permite visualizar los principales indicadores comerciales y explorar los resultados mediante filtros por periodo, ejecutivo y estado del proyecto.

![Dashboard de seguimiento y rendimiento comercial](dashboard/dashboard_comercial.PNG)

## Herramientas utilizadas

- **Microsoft Excel:** tablas dinámicas, gráficos y dashboard.
- **Power Query:** limpieza y transformación de datos.
- **Power Pivot:** creación del modelo de datos y relaciones entre tablas.
- **DAX:** elaboración de medidas e indicadores.

## Desarrollo del proyecto

### 1. Preparación de datos

Se utilizaron siete tablas relacionadas con clientes, ejecutivos, proyectos, seguimiento, ventas, metas comerciales y periodos.

Con Power Query se realizaron las siguientes tareas:

- Limpieza y normalización de datos.
- Revisión de tipos de datos.
- Identificación de registros duplicados.
- Tratamiento de valores nulos.
- Validación de identificadores.

### 2. Modelado de datos

Se construyó un modelo de datos en Power Pivot, estableciendo relaciones entre las tablas para analizar conjuntamente la información de proyectos, ventas y metas comerciales.

### 3. Indicadores con DAX

Se crearon medidas para calcular los principales indicadores del análisis:

- Total de proyectos.
- Proyectos abiertos, ganados y perdidos.
- Tasa de cierre.
- Ventas netas.
- Importe estimado de proyectos.
- Importe potencial ponderado.
- Meta de ventas.
- Cumplimiento de ventas.
- Diferencia respecto a la meta.

### 4. Análisis comercial

Se elaboraron tablas dinámicas y gráficos para analizar:

- Evolución mensual de ventas frente a las metas.
- Rendimiento de los ejecutivos comerciales.
- Distribución de proyectos según su estado.
- Importe estimado de los proyectos por estado.

También se incorporaron segmentadores para consultar la información por periodo, ejecutivo y estado del proyecto.

## Principales resultados

Los resultados generales obtenidos fueron:

| Indicador | Resultado |
|---|---:|
| Total de proyectos | 500 |
| Proyectos abiertos | 168 |
| Proyectos ganados | 203 |
| Proyectos perdidos | 129 |
| Tasa de cierre | 61.14% |
| Ventas netas | S/ 25,515,361.32 |
| Meta de ventas | S/ 9,435,576.00 |
| Cumplimiento de ventas | 270.42% |

## Conclusión

Este proyecto permitió aplicar herramientas de Excel para organizar, transformar y analizar información comercial. Además, permitió desarrollar indicadores y un dashboard interactivo para facilitar el seguimiento de proyectos y la evaluación del rendimiento de ventas.

## Nota

La empresa y todos los datos utilizados son ficticios y fueron creados exclusivamente con fines educativos y de práctica.
