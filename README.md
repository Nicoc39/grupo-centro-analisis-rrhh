# Grupo Centro S.A. – Análisis de Recursos Humanos

Proyecto de análisis de datos desarrollado a partir de información ficticia de una empresa, con el objetivo de analizar su estructura de personal y la evolución de sus principales indicadores de Recursos Humanos.

## Herramientas

- Google Sheets
- Looker Studio

## Análisis realizado

El trabajo incluye:

- Organización de la información de empleados.
- Registro de movimientos de altas y bajas.
- Seguimiento mensual de la dotación por área.
- Controles de calidad y consistencia de los datos.
- Cálculo de indicadores de personal.
- Desarrollo de un dashboard para visualizar los resultados.

## Metodología

1. Organización de los datos en tablas de referencia, empleados, movimientos y dotación mensual.
2. Validación de identificadores, fechas, áreas y tipos de movimientos.
3. Cálculo de indicadores de dotación, altas, bajas y rotación.
4. Análisis de la evolución temporal y distribución por área.
5. Visualización de resultados mediante un dashboard interactivo.

## Principales resultados

| Indicador | Resultado |
|---|---:|
| Empleados registrados | 356 |
| Empleados activos | 268 |
| Empleados inactivos | 88 |
| Porcentaje de empleados activos | 75,28 % |

### Movimientos de personal

| Año | Altas | Bajas |
|---|---:|---:|
| 2025 | 65 | 45 |
| 2026 | 71 | 43 |

### Tasa de rotación

| Año | Tasa |
|---|---:|
| 2025 | 19,40 % |
| 2026 | 16,79 % |

La dotación pasó de 223 empleados en enero de 2025 a 268 en diciembre de 2026.

## Dashboard

[Ver dashboard interactivo en Looker Studio](https://datastudio.google.com/reporting/fd362039-5201-4d0c-bbf5-4b27be341157)
![Dashboard de Recursos Humanos](dashboard.png)

El informe permite consultar:
- Evolución mensual de la dotación.
- Distribución de empleados activos por área.
- Altas y bajas por año.
- Tasa de rotación anual.

## Estructura de los datos

- `dim_areas.csv`: información de las áreas.
- `maestro_empleados.csv`: registro de empleados.
- `movimientos_personal.csv`: movimientos de personal.
- `dotacion_mensual_por_area.csv`: dotación mensual por área.
- `diccionario_de_datos.csv`: descripción de los campos utilizados.

## Controles de calidad

Se verificaron identificadores duplicados, fechas de ingreso y baja, asignación de áreas, asociación de movimientos con empleados y validez de los tipos de movimiento. Los controles realizados no detectaron inconsistencias.

## Conclusiones

- La dotación aumentó de 223 a 268 empleados entre enero de 2025 y diciembre de 2026, un crecimiento del 20,18 %.
- Operaciones concentra la mayor cantidad de empleados activos, con 74 personas (27,61 %).
- Durante 2026 se registraron más altas que bajas: 71 ingresos y 43 egresos.
- La tasa de rotación pasó del 19,40 % en 2025 al 16,79 % en 2026, una disminución de 2,61 puntos porcentuales.

## Datos del proyecto

La empresa y todos los registros utilizados son ficticios. El proyecto tiene fines demostrativos y no contiene información personal real.
