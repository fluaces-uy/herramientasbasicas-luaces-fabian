# Oferta educativa de UTU en Uruguay en 2026

**Fabián Luaces Noria**

Trabajo Final Integrador del curso Herramientas básicas para el Análisis de Datos. UTN Buenos Aires, cohorte 2026.

## ¿Qué opciones de estudio quedarían fuera si miráramos solo las capitales departamentales?

En la Escuela Técnica de Sarandí del Yí se ofrece Muebles por Diseño. Esta propuesta no figura en la oferta de las ciudades de Durazno, Trinidad y Florida.

Me propuse analizar la distribución de la oferta de UTU en Uruguay y, en particular, la diversidad de propuestas del Campus Regional Centro.

## Datos y criterios de análisis

Elegí la [base de ANEP sobre la oferta de UTU](https://catalogodatos.gub.uy/dataset/anep-centros-y-oferta-educativa-de-dgetp/resource/638697f2-1935-4b19-8ebc-bf40d8774ac1) porque permite comparar los 19 departamentos con los mismos criterios. El [CSV original](https://catalogodatos.gub.uy/dataset/45584e9f-6a4a-41ab-9db0-9ab57d01dc8e/resource/638697f2-1935-4b19-8ebc-bf40d8774ac1/download/oferta_anep-dgetp_2026.csv) contiene 4.651 registros. Los tres departamentos del Campus, Durazno, Flores y Florida, reúnen 236.

En Python utilicé pandas para revisar tipos de datos, faltantes, duplicados y valores atípicos. Quité espacios sobrantes y conservé las 4.651 filas.

Para contar las propuestas distintas combiné el tipo de curso, el plan y la orientación. Por ejemplo, Producción Agrícola Ganadera se ofrece en Ismael Cortinas y en Sarandí Grande. En el total regional la conté una sola vez.

## Resultados

Si tomo la localidad informada por ANEP, 10 de las 71 propuestas del Campus se ofrecen únicamente fuera de las capitales.

La [Intendencia de Florida](https://www.gub.uy/intendencia-florida/comunicacion/noticias/utu-inaugura-nuevo-centro-estudios-casupa-anexos-florida-cerro-colorado) distingue el anexo de Cerro Colorado del ubicado en Florida capital. Al ubicar los dos registros de Cerro Colorado fuera de la capital, solo Maquillaje Social se suma al recuento. Así, **11 de las 71 propuestas (15,5 %) se ofrecen exclusivamente fuera de las tres capitales**.

![Propuestas en las capitales y otras localidades según la clasificación de Cerro Colorado](figs/04_propuestas.png)

Para orientar a los estudiantes conviene consultar la oferta de cada localidad. Para estudiar las posibilidades de acceso habría que considerar también los cupos y el transporte.

## Cómo reproducir el análisis

1. Consultar las [fuentes y los criterios de preparación](data/raw/README.md).
2. Ejecutar las celdas del [notebook](notebooks/M2.U4-Oferta-UTU-2026.ipynb) en orden. Utilicé [pandas, Matplotlib y Seaborn](requirements.txt).
3. Consultar los gráficos de [niveles educativos](figs/01_niveles.png), [volumen y diversidad](figs/02_volumen_diversidad.png) y [distribución territorial](figs/03_capitales.png).

## Tablero de Power BI

Elaboré el tablero con la [tabla procesada](data/processed/oferta_utu_2026.csv). La [guía de lectura](dashboard/README.md) explica los indicadores y el filtro por departamento.

[Ver el tablero en PDF](dashboard/DUR_FLO_FLO.pdf)

![Campus Centro con 236 registros y 71 propuestas](dashboard/DUR_FLO_FLO.png)

Gráficos y tablero de elaboración propia con datos de ANEP.
