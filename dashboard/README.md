# Tablero de oferta educativa de UTU 2026

## Objetivo

El tablero, elaborado en Power BI, permite explorar la distribución territorial de la oferta educativa de la Dirección General de Educación Técnico Profesional de Uruguay (DGETP-UTU), con especial atención a los departamentos de Durazno, Flores y Florida, correspondientes al Campus Regional Centro.

## Fuente de datos

Se utilizaron los datos abiertos publicados por la Administración Nacional de Educación Pública (ANEP), previamente procesados mediante Python y pandas.

- [Fuente original de los datos](https://catalogodatos.gub.uy/dataset/anep-centros-y-oferta-educativa-de-dgetp/resource/638697f2-1935-4b19-8ebc-bf40d8774ac1)
- [Base de datos procesada](../data/processed/oferta_utu_2026.csv)
- [Notebook de procesamiento y análisis](../notebooks/M2.U4-Oferta-UTU-2026.ipynb)

## Indicadores

- **Registros de oferta (236).** Cantidad de registros correspondientes a los tres departamentos seleccionados.
- **Propuestas educativas distintas (71).** Cantidad de combinaciones diferentes de tipo de curso, plan y orientación.

Una misma propuesta puede ofrecerse en diferentes centros o localidades. Por este motivo, la cantidad de registros es superior a la cantidad de propuestas distintas.

## Visualizaciones

El tablero presenta tres gráficos.

1. Propuestas educativas distintas por nivel educativo.
2. Registros de oferta por departamento y zona.
3. Propuestas educativas distintas por localidad.

El segmentador por departamento permite modificar la selección territorial y explorar los indicadores y gráficos correspondientes.

## Consideraciones metodológicas

Para el análisis por zona se distingue entre capitales departamentales y otras localidades. Los dos registros correspondientes al anexo de Cerro Colorado se clasificaron fuera de la capital departamental, conservando la información original en la base de datos.

Los criterios adoptados y sus implicancias se encuentran documentados en el notebook.

## Archivos disponibles

- [Visualizar el tablero en formato PNG](DUR_FLO_FLO.png)
- [Consultar el tablero en formato PDF](DUR_FLO_FLO.pdf)

Ambos archivos son representaciones estáticas del tablero interactivo elaborado en Power BI.