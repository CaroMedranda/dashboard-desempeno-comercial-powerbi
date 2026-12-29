# 📊 Dashboard de Desempeño Comercial – Andes Retail Group

## 1. Descripción del proyecto

Análisis del desempeño comercial y la rentabilidad de Andes Retail Group durante los años 2024 y 2025 mediante un dashboard interactivo desarrollado en Power BI.

El proyecto permite analizar los ingresos, pedidos, clientes, ganancias y costos, identificando el comportamiento comercial por país, categoría de producto, temporada y segmento de clientes.

El análisis busca identificar oportunidades de mejora a partir de los datos y proporcionar información útil para la toma de decisiones comerciales.

## 2. Objetivo del análisis

Evaluar el desempeño comercial de Andes Retail Group durante 2024 y 2025, mediante el análisis de indicadores de ventas y rentabilidad, para identificar tendencias, diferencias entre mercados y categorías, y oportunidades de mejora en los resultados del negocio.

## 3. Herramientas utilizadas

- **Power BI Desktop:** desarrollo del dashboard y visualización de resultados.
- **Power Query:** transformación y preparación de los datos.
- **DAX:** creación de medidas e indicadores para el análisis.
- **Excel:** revisión y exploración de la información.

## 4. Preparación y transformación de los datos

Se trabajó con una base de datos comercial de 5.000 registros de pedidos correspondientes al periodo 2024–2025.

Durante la preparación de los datos se realizaron actividades de:

- Revisión de la estructura y calidad de la información.
- Transformación de tipos de datos.
- Verificación de campos y variables.
- Preparación de dimensiones para el análisis comercial.
- Creación de indicadores mediante medidas DAX.
- Clasificación de las ventas en niveles altos y bajos mediante el campo `Nivel_Venta`.

## 5. Indicadores principales

El dashboard presenta los siguientes indicadores generales:

| Indicador | Resultado |
|---|---:|
| Ingresos totales | $5.531.994 |
| Ganancia total | $1.941.749,33 |
| Margen de ganancia | 35,10 % |
| Pedidos totales | 5.000 |
| Clientes identificados | 3.821 |

## 6. Estructura del dashboard

El dashboard está organizado en dos páginas que permiten analizar el desempeño comercial desde una perspectiva general y detallada.

### 6.1. Vista General (Overview)

Esta página presenta los principales indicadores del negocio y permite identificar el comportamiento de los ingresos durante los dos años analizados.

Incluye:

- Indicadores generales de ingresos, ganancias, margen y pedidos.
- Comparación de ingresos totales por país: Perú, Chile y Colombia.
- Comparación de ingresos por categoría de producto: Deportes, Electrónica, Hogar y Ropa.
- Evolución mensual de los ingresos durante 2024 y 2025.
- Filtro por año para facilitar la consulta de la información.

![Vista general del dashboard](imagenes/vista_overview.png)

### 6.2. Vista de Detalle

Esta página permite profundizar en los resultados comerciales mediante el análisis de ingresos, ganancias y costos.

Incluye:

- Ingresos totales por temporada.
- Comparación de ganancias y costos por segmento de clientes.
- Tabla detallada por país, categoría y nivel de venta.
- Información de pedidos, clientes, ingresos y ganancias.
- Filtros por año de consulta, país, segmento de cliente y categoría de producto.

La tabla permite identificar las diferencias entre ventas altas y bajas sin necesidad de incorporar visualizaciones adicionales.

![Vista de detalle del dashboard](imagenes/vista_detalle.png)

## 7. Principales hallazgos del análisis

### 7.1. Evolución de los ingresos: 2024 vs. 2025

Al comparar los resultados de ambos años, se identifica una disminución de los ingresos comerciales.

| Indicador | 2024 | 2025 |
|---|---:|---:|
| Ingresos | $2.863.384 | $2.668.610 |

La disminución fue de **$194.774, equivalente al 6,80 %** respecto a 2024.

Este resultado evidencia la necesidad de profundizar en los mercados y categorías que presentan las mayores reducciones.

### 7.2. ¿Qué país explica la mayor disminución?

Al comparar los ingresos de cada país, se identificaron los siguientes resultados:

| País | Ingresos 2024 | Ingresos 2025 | Variación |
|---|---:|---:|---:|
| Perú | $1.138.222 | $1.020.356 | -10,36 % |
| Chile | $1.036.861 | $990.808 | -4,44 % |
| Colombia | $688.301 | $657.446 | -4,48 % |

**Hallazgo principal:** Perú concentra el **60,51 % de la disminución neta de ingresos**, con una reducción de $117.866.

Aunque los tres países registraron disminuciones, Perú representa el mercado que requiere mayor atención comercial.

### 7.3. ¿Qué categorías explican la disminución?

La comparación por categoría de producto muestra los siguientes resultados:

| Categoría | Ingresos 2024 | Ingresos 2025 | Variación |
|---|---:|---:|---:|
| Electrónica | $746.412 | $662.244 | -11,28 % |
| Ropa | $693.404 | $626.264 | -9,68 % |
| Deportes | $753.295 | $687.532 | -8,73 % |
| Hogar | $670.273 | $692.570 | +3,33 % |

**Hallazgo principal:** Electrónica presenta la mayor disminución absoluta, con $84.168 menos, equivalente al **43,21 % de la caída neta**.

Por otra parte, Hogar fue la única categoría que presentó crecimiento, con un incremento del 3,33 %.

### 7.4. ¿Dónde se concentra la disminución?

Al cruzar los resultados por país y categoría, se identifican las combinaciones que más contribuyeron a la reducción de los ingresos:

| País y categoría | Disminución |
|---|---:|
| Perú – Ropa | $54.874 |
| Perú – Deportes | $52.759 |
| Colombia – Electrónica | $49.638 |
| Perú – Electrónica | $34.849 |

Estos resultados muestran que las mayores disminuciones se concentran principalmente en Perú, especialmente en las categorías Ropa y Deportes.

### 7.5. Comportamiento por temporada y segmento de clientes

El análisis de la vista de detalle permitió identificar diferencias en los ingresos según la temporada:

| Temporada | Ingresos |
|---|---:|
| Verano | $2,24 millones |
| Otoño | $1,34 millones |
| Primavera | $1,29 millones |
| Invierno | $0,65 millones |

Verano presenta los mayores ingresos, mientras que invierno registra el menor resultado.

Es importante considerar que las temporadas no corresponden necesariamente a los mismos meses en los tres países, debido a sus diferencias geográficas y climáticas.

En cuanto a los segmentos de clientes, Premium y Estándar concentran los mayores valores de ganancias y costos, mientras que Económico presenta valores inferiores.

## 8. Narrativa ejecutiva del dashboard (Modelo SCQA)

### Vista General (Overview)

**Situación:**

Durante 2024 y 2025, Andes Retail Group registró ingresos totales de $5.531.994, 5.000 pedidos, una ganancia total de $1.941.749,33 y un margen de ganancia del 35,10 %.

**Complicación:**

Aunque la empresa registra ingresos importantes durante el periodo analizado, los resultados muestran una disminución del 6,80 % en 2025 frente a 2024, equivalente a $194.774. Esta reducción se presenta en los tres países y en tres de las cuatro categorías de productos.

**Pregunta:**

¿Qué mercados y categorías explican la disminución de los ingresos y cómo ha evolucionado el desempeño comercial durante los dos años?

**Respuesta:**

Perú concentra el 60,51 % de la disminución neta de ingresos, mientras que Electrónica representa el 43,21 % de la caída. Las mayores reducciones por combinación de mercado y categoría corresponden a Perú–Ropa y Perú–Deportes. Por otra parte, Hogar fue la única categoría que presentó crecimiento, con un 3,33 %.

Se recomienda fortalecer el seguimiento comercial en Perú, revisar el comportamiento de las categorías con mayores disminuciones e identificar oportunidades de crecimiento en Hogar.

### Vista de Detalle

**Situación:**

La vista de detalle permite analizar los ingresos, pedidos, clientes, ganancias y costos según temporada, país, categoría de producto y segmento de clientes. Además, incorpora la clasificación `Nivel_Venta`, que diferencia las ventas altas y bajas.

**Complicación:**

Se observan diferencias importantes en los ingresos por temporada: verano registra $2,24 millones, mientras que invierno presenta el menor resultado, con $0,65 millones. Por segmento de clientes, Premium y Estándar concentran los mayores valores de ganancias y costos.

También se identifican diferencias entre los niveles de venta según el país y la categoría de producto, lo que permite profundizar en el comportamiento comercial.

**Pregunta:**

¿Qué temporadas y segmentos presentan mejores resultados y cómo se comportan las ventas altas y bajas según el país y la categoría de producto?

**Respuesta:**

Verano presenta los mayores ingresos, mientras que invierno registra los menores resultados. Los segmentos Premium y Estándar concentran los mayores valores de ganancias y costos.

La tabla detallada permite comparar las ventas altas y bajas por país y categoría. En los resultados de 2025, por ejemplo, las ventas altas de Deportes en Chile registraron ingresos de $397.004, mientras que las ventas bajas de Deportes en el mismo país registraron $131.945.

Se recomienda aprovechar el comportamiento favorable de la temporada de verano, revisar las oportunidades de mejora durante invierno y realizar seguimiento a las categorías y mercados con mayores diferencias entre los niveles de venta.

## 9. Recomendaciones comerciales

A partir de los resultados obtenidos, se plantean las siguientes recomendaciones:

1. **Fortalecer el seguimiento comercial en Perú:** es el país que concentra la mayor disminución de ingresos y requiere especial atención.

2. **Revisar las categorías con mayores reducciones:** Electrónica, Ropa y Deportes presentan disminuciones frente a 2024.

3. **Identificar oportunidades de crecimiento en Hogar:** fue la única categoría que aumentó sus ingresos durante 2025.

4. **Analizar el comportamiento de las ventas altas y bajas:** utilizar la clasificación por nivel de venta para identificar diferencias entre países y categorías.

5. **Realizar seguimiento a los resultados por temporada:** revisar las variaciones de ingresos y evaluar oportunidades comerciales teniendo en cuenta las particularidades geográficas de cada mercado.

## 10. Conclusión

El análisis del desempeño comercial de Andes Retail Group permitió identificar una disminución del 6,80 % en los ingresos durante 2025 frente a 2024.

A través del dashboard fue posible determinar que Perú concentra la mayor parte de la disminución y que Electrónica es la categoría con la mayor reducción absoluta. También se identificaron oportunidades de crecimiento en Hogar y diferencias importantes en el comportamiento de las ventas según temporada, segmento de clientes, país y categoría.

Este proyecto demuestra cómo la preparación, transformación y visualización de datos permiten convertir información comercial en hallazgos que facilitan la interpretación de resultados y apoyan la toma de decisiones.

---

**Proyecto desarrollado como parte del Bootcamp de Análisis de Datos de TripleTen.**
