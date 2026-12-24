# Origen de los datos

Para este trabajo utilicé la oferta educativa de la Dirección General de Educación Técnico Profesional (DGETP) publicada por la ANEP en el Catálogo Nacional de Datos Abiertos de Uruguay.

Trabajé con la versión del 20 de noviembre de 2026. El archivo contiene 4.651 registros de los 19 departamentos. De ellos, 236 corresponden a Durazno, Flores y Florida, los tres departamentos del Campus Regional Centro.

## Fuentes

- [Ficha de la oferta educativa de UTU para 2026](https://catalogodatos.gub.uy/dataset/anep-centros-y-oferta-educativa-de-dgetp/resource/638697f2-1935-4b19-8ebc-bf40d8774ac1)
- [Descarga del archivo CSV original](https://catalogodatos.gub.uy/dataset/45584e9f-6a4a-41ab-9db0-9ab57d01dc8e/resource/638697f2-1935-4b19-8ebc-bf40d8774ac1/download/oferta_anep-dgetp_2026.csv)
- [Metadatos y diccionario de variables](https://catalogodatos.gub.uy/dataset/anep-centros-y-oferta-educativa-de-dgetp/resource/2cf3b752-253f-41f5-82ce-f6dac5c97529)
- [Licencia de Datos Abiertos de Uruguay](https://www.gub.uy/agencia-gobierno-electronico-sociedad-informacion-conocimiento/sites/agencia-gobierno-electronico-sociedad-informacion-conocimiento/files/documentos/publicaciones/licencia_de_datos_abiertos_0.pdf)

## Preparación de los datos

En esta carpeta dejé el enlace a la fuente original para evitar volver a publicar las direcciones, los teléfonos y los correos de los centros.

Conservé los 4.651 registros. Quité los espacios sobrantes, seleccioné las columnas necesarias para el análisis y agregué una clave para identificar cada propuesta por el tipo de curso, el año del plan y la orientación. De esta manera, una propuesta que se ofrece en varios centros se cuenta una sola vez al calcular la diversidad de la oferta regional.

En dos registros del anexo de Cerro Colorado, ANEP indica Florida como localidad. Para estudiar cómo incide este dato en los resultados, consulté una [publicación de la Intendencia de Florida sobre los anexos de la Escuela Técnica de Casupá](https://www.gub.uy/intendencia-florida/comunicacion/noticias/utu-inaugura-nuevo-centro-estudios-casupa-anexos-florida-cerro-colorado). Conservé la localidad informada por ANEP y agregué una clasificación alternativa que ubica el anexo fuera de la capital departamental.

## Cómo reproducir el análisis

1. Abrir el [notebook](../../notebooks/M2.U4-Oferta-UTU-2026.ipynb) en Google Colab o Jupyter. Para trabajar en Jupyter, desde la carpeta principal del proyecto se pueden instalar las [bibliotecas utilizadas](../../requirements.txt) con `python -m pip install -r requirements.txt`. El análisis se probó con Python 3.12.
2. Ejecutar las celdas en orden. Si el archivo original no está en la carpeta de trabajo ni en `data/raw`, el notebook intenta descargarlo. También se puede descargar el archivo desde el enlace anterior y subirlo a la sesión de Colab con el nombre `oferta_anep-dgetp_2026.csv`.
3. El notebook comprueba que el archivo coincida con la versión utilizada en este trabajo. Si detecta una versión diferente, detiene la ejecución.

Los resultados se guardan en la carpeta `salidas_utu`. En el repositorio se pueden consultar la [tabla procesada que utilicé en Power BI](../processed/oferta_utu_2026.csv) y los [cuatro gráficos del análisis](../../figs/).
