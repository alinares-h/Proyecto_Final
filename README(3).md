# Análisis de la cobertura de movilidad en rutas de transporte

Proyecto final del máster de Data Analyst. El objetivo es analizar la correspondencia entre las rutas registradas en un sistema de gestión de transporte (TMS) y los datos de una aplicación de movilidad, y presentar los resultados de forma visual mediante un dashboard de Power BI.

## Objetivos y alcance

- Consolidar y preparar los datos procedentes de ambos sistemas.
- Revisar la calidad de los datos, los tipos de variables, los valores nulos y las posibles duplicidades.
- Medir la cobertura de movilidad por actividad, origen de carga, transportista, tipo de vehículo, provincia de entrega y periodo.
- Analizar los estados de las rutas, las incidencias registradas y la distribución de los intervalos de cierre.
- Generar las tablas de salida y un cuadro de mando que facilite el seguimiento operativo.

El periodo de estudio comprende del **1 de enero al 31 de agosto de 2026**, ambos incluidos, según la fecha de movimiento del TMS (`FEMOV`). La unidad principal es una ruta, identificada por `CODEUT`. La cobertura expresa la proporción de rutas del TMS con correspondencia en movilidad; no demuestra por sí sola el uso efectivo de la aplicación ni el cumplimiento de un SLA. El análisis por parada queda fuera del alcance.

## Tecnologías

- DBeaver: extracción de información de las bases de datos.
- Python y pandas: limpieza, transformación, cruce y análisis exploratorio de los datos.
- Jupyter Notebook (Visual Studio Code): desarrollo y ejecución del análisis.
- Power BI Desktop y DAX: construcción de indicadores, filtros y visualizaciones.

## Datos de entrada

El notebook requiere siete CSV de entrada, que deben estar disponibles en la carpeta de trabajo desde la que se ejecuta. Los extractos originales son de uso restringido y no forman parte del repositorio por defecto.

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
4. **Dashboard:** visualización de los resultados en las páginas Resumen_general, Resumen_transportista y Resumen_cliente.

## Tablas de salida

| Archivo | Unidad de información | Filas | Rutas distintas |
|---|---|---:|---:|
| `rutas_analisis.csv` | Una ruta TMS, con o sin correspondencia | 179.464 | 179.464 |
| `analisis_movilidad.csv` | Una ruta con correspondencia y estado | 90.348 | 90.348 |
| `detalle_movilidad.csv` | Ruta, actividad y origen de carga | 307.971 | 179.464 |
| `detalle_movilidad_provincia.csv` | Ruta, actividad, origen y provincia de entrega | 288.780 | 158.626 |
| `detalle_estado_rutas.csv` | Ruta con correspondencia, estado, fechas, incidencia y duración calculable | 90.348 | 90.348 |
| `movilidad_vehiculo.csv` | Ruta, tipo de cliente y origen, con vehículo unificado e importe TMS una sola vez por ruta | 272.050 | 179.464 |

Los archivos se exportan con separador punto y coma (`;`), coma decimal, codificación UTF-8 con BOM y sin columna de índice. Los códigos de actividad y provincia deben conservarse como texto en Power BI para mantener los ceros iniciales.

## Cómo revisar el proyecto

### Revisar el dashboard guardado

Abrir el archivo PBIX final en Power BI Desktop. El modelo contiene los datos importados de la última ejecución; es posible consultar el dashboard guardado sin volver a generar los CSV. En Resumen_general se encuentran los indicadores globales y la evolución mensual. Las otras páginas permiten profundizar por transportista, vehículo, actividad y centro de carga.

### Reproducir el análisis con los datos autorizados

1. Instalar Python, Visual Studio Code y las extensiones Python y Jupyter, o utilizar un entorno Jupyter equivalente.
2. Instalar las dependencias del notebook en el entorno de ejecución: **pandas (versión 2.0 o posterior)** e **ipykernel**. Ejecutar el siguiente comando en la terminal:

   ```bash
   python -m pip install "pandas>=2.0" ipykernel
   ```

3. Copiar el notebook y los siete archivos de entrada a una carpeta de trabajo local autorizada. Mantener los nombres de entrada indicados arriba. El notebook utiliza rutas relativas y escribe las salidas en esa misma carpeta.
4. Abrir el notebook, seleccionar el kernel y ejecutar todas las celdas mediante **Run All**. Si ya hay archivos de salida, se sobrescribirán con los resultados de la ejecución.
5. Comprobar la salida de la última celda: deben aparecer los seis CSV y sus recuentos. Los datos originales revisados generan los valores de la tabla anterior.
6. Abrir el PBIX y acceder a **Transformar datos > Configuración de origen de datos**. Si la ubicación del equipo es diferente, cambiar el origen de las seis consultas para que apunten a los CSV recién generados en una misma carpeta. Aplicar los cambios, actualizar y guardar.

La ejecución completa se ha comprobado con Python 3.12 y pandas 2.2.3; el notebook se ha trabajado también en Visual Studio Code con Python 3.14.6 y pandas 3.0.5. La función `pd.to_datetime(..., format="mixed")` requiere pandas 2.0 o posterior. Abrir el PBIX guardado no es lo mismo que actualizarlo desde los CSV.

## Interpretación de los indicadores

- **Cobertura de movilidad:** rutas TMS con correspondencia / rutas TMS distintas. No equivale al uso efectivo ni a la documentación completa.
- **Incidencias:** porcentaje de rutas con al menos una incidencia registrada, sobre las rutas con correspondencia. No se asigna a una parada ni se considera que las rutas sin correspondencia estén libres de incidencias.
- **Duración registrada:** intervalo entre el primer evento de progreso (60) y el último evento de finalización (100). Solo se calcula si la ruta está finalizada, ambos eventos existen y el intervalo no es negativo. No es tiempo de conducción ni de descarga.
- **Importe TMS:** importe registrado en `UTCOSTE`; no equivale necesariamente a facturación contable. Los costes se calculan por ruta.
- **Detalle por actividad, origen o provincia:** una ruta puede aparecer en varios grupos; deben utilizarse recuentos distintos de `CODEUT` y no sumar indiscriminadamente los subtotales.

El informe final documenta los principales resultados, las limitaciones y las líneas de mejora del seguimiento.

## Organización de los archivos

Estructura recomendada para la entrega académica, manteniendo los datos originales y los CSV generados fuera del control de versiones:

```text
proyecto-movilidad-transporte/
├── README.md
├── notebook/
│   └── Proyecto_Final.ipynb
└── docs/
    └── Informe_final_analisis_movilidad.pdf
```

El PBIX final y el notebook ejecutado con los datos reales pueden facilitarse al evaluador mediante el canal de entrega autorizado. Para reproducir el análisis, los siete ficheros de entrada deben estar disponibles de forma independiente y autorizada. Los nombres de los ficheros del apartado anterior son los que espera el código.

## Confidencialidad

Los datos de origen y los resultados proceden de una actividad real y contienen información interna. El proyecto está destinado a evaluación académica. Antes de compartirlo se debe comprobar que el destinatario tiene autorización para acceder a la información. No se deben publicar los extractos originales, las tablas generadas, el PBIX con datos importados ni las salidas del notebook con registros reales en un repositorio público. Una versión pública requeriría datos sintéticos o adecuadamente anonimizados y una revisión de los resultados, las rutas de archivos y los metadatos.
