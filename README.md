# ANÁLISIS DE COBERTURA DE MOVILIDAD EN RUTAS DE TRANSPORTE

Proyecto final del máster de Data Analyst. El objetivo es analizar la correspondencia entre las rutas registradas en un sistema de gestión de transporte (TMS) y los datos de una aplicación de movilidad, y presentar los resultados de forma visual mediante un dashboard de Power BI.

## Objetivos y alcance

- Consolidar y preparar los datos procedentes de ambos sistemas.
- Revisar la calidad de los datos, los tipos de variables, los valores nulos y las posibles duplicidades.
- Medir la cobertura de movilidad por actividad, origen de carga, transportista, tipo de vehículo, provincia de entrega y periodo.
- Analizar los estados de las rutas, las incidencias registradas y la distribución de los intervalos de cierre.
- Generar las tablas de salida y un cuadro de mando que facilite el seguimiento operativo.

El periodo de estudio comprende del **1 de enero al 31 de agosto de 2026**, ambos incluidos, según la fecha de movimiento del TMS (`FEMOV`). La unidad principal es una ruta, identificada por `CODEUT`. La cobertura expresa la proporción de rutas del TMS con correspondencia en movilidad, no demuestrando por sí sola el uso efectivo de la aplicación ni el cumplimiento de un SLA. El análisis por parada queda fuera del alcance.

## Tecnologías

- DBeaver: extracción de información de las bases de datos del operador logístico (incluidos ficheros extraídos en el repositorio).
- Python y pandas: limpieza, transformación, cruce y análisis exploratorio de los datos.
- Jupyter Notebook (Visual Studio Code): desarrollo y ejecución del análisis.
- Power BI Desktop: construcción de indicadores, filtros y visualizaciones.

## Datos de entrada

El notebook requiere siete CSV de entrada, que deben estar disponibles en la carpeta de trabajo desde la que se ejecuta. Los datos pueden descargarse desde la sección de Releases (ficheros de gran tamaño) a través del fichero `Datos_origen_ALH.zip`.

| Archivo | Contenido |
|---|---|
| `SALDAT027_parte1.csv` | Primera parte del detalle de transporte del TMS |
| `SALDAT027_parte2.csv` | Segunda parte del detalle de transporte del TMS |
| `rutas.csv` | Códigos, identificadores internos y estados de rutas en movilidad |
| `config_estados_ruta.csv` | Catálogo de estados de ruta |
| `historico_eventos_ruta.csv` | Eventos de las rutas y sus fechas y horas |
| `incidencias.csv` | Registros de incidencias de movilidad |
| `correspondencia_tipos_camion.csv` | Equivalencias de tipos de vehículo |

## Estructura del análisis

1. **Fuentes e importación:** lectura de los CSV y consolidación de las dos partes del TMS mediante `pd.concat()`.
2. **Preparación de tablas y análisis exploratorio:** selección del periodo, revisión de nulos y tipos, conversión de datos, comprobación de duplicados, cruce entre sistemas por código de ruta y análisis de cobertura, estados, incidencias y duración.
3. **Exportación:** comprobaciones de unicidad y correspondencia y generación de las seis tablas que alimentan el modelo de Power BI.
4. **Dashboard:** visualización de los resultados en las tres páginas generadas: Resumen_general, Resumen_transportista y Resumen_cliente.

## Tablas de salida

| Archivo | Unidad de información | Filas | Rutas distintas |
|---|---|---:|---:|
| `rutas_analisis.csv` | Rutas Tms con o sin correspondencia | 179.464 | 179.464 |
| `analisis_movilidad.csv` | Rutas TMS con correspondencia en movilidad | 90.348 | 90.348 |
| `detalle_movilidad.csv` | Ruta, actividad y origen de carga | 307.971 | 179.464 |
| `detalle_movilidad_provincia.csv` | Ruta, actividad, origen de carga y provincia de entrega | 288.780 | 158.626 |
| `detalle_estado_rutas.csv` | Rutas con correspondencia en movilidad, estado, fechas de inicio y fin, incidencias y tiempo de ruta | 90.348 | 90.348 |
| `movilidad_vehiculo.csv` | Rutas, tipo de cliente y origen de carga, tipo de vehículo unificado e importe de facturación en TMS | 272.050 | 179.464 |

Los archivos se exportan con separador punto y coma (`;`), coma decimal y codificación UTF-8. Los códigos de actividad y provincia deben conservarse como texto en Power BI para mantener los ceros iniciales.

## Organización del proyecto

### Dashboard

Abrir el archivo PBIX final en Power BI Desktop. El modelo contiene los datos importados de la última ejecución; es posible consultar el dashboard guardado sin volver a generar los CSV. En Resumen_general se encuentran los indicadores globales y la evolución mensual. Las otras dos páginas permiten profundizar en la información tanto por transportista como por actividad.

### Importación de datos generados en DBeaver, cálculo y exportación de ficheros para el análisis en el dasboard

1. Instalar Python, Visual Studio Code y las extensiones Python y Jupyter Notebook.
2. Copiar el notebook y los siete archivos de entrada en un misma carpeta. Mantener los nombres de entrada indicados arriba. El notebook genera las salidas en esa misma carpeta.
3. Abrir el notebook, seleccionar el kernel y ejecutar todas las celdas mediante **Run All**.
4. Comprobar la salida de la última celda: deben aparecer los seis CSV y sus recuentos.
5. Abrir el fichero con extensión PBIX y acceder a **Transformar datos > Configuración de origen de datos**. Si la ubicación del equipo es diferente, cambiar el origen de las seis consultas para que apunten a los CSV recién generados en una misma carpeta. Aplicar los cambios, actualizar y guardar.

## Interpretación de los indicadores

- **Cobertura de movilidad:** rutas TMS con correspondencia en movilidad / rutas TMS distintas.
- **Incidencias:** porcentaje de rutas con al menos una incidencia registrada en cualquiera de sus paradas, sobre el total de rutas con correspondencia en movilidad.
- **Duración de la ruta:** intervalo entre el primer evento de puesta en progreso de la ruta (60) y el último evento de finalización (100). Solo se calcula si la ruta está finalizada, ambos eventos existen y el intervalo no es negativo (diferencia fin ruta menos inicio ruta).
- **Importe TMS:** importe de facturación registrado en TMS para cada transportista.
- **Detalle por actividad, origen y provincia:** análisis de cada ruta en función de la/s actividad/es que transporta, dónde carga y dónde descarga.
