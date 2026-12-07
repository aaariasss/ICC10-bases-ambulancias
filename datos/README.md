# Datos

Los archivos del INEGI no se incluyen en el repositorio porque pesan mucho. Hay que descargarlos y subirlos a Google Drive.

## Mexicali → `MyDrive/CE_Proyecto_Final/datos/`

1. **`RESAGEBURB_02CSV20.csv`**: Censo de Población y Vivienda 2020, *Principales resultados por AGEB y manzana urbana*, Baja California. Se descarga en SCITEL (https://www.inegi.org.mx/app/scitel/), eligiendo Baja California y el formato **CSV**. Da la población de cada AGEB.
2. **`02a.shp`, `02a.shx`, `02a.dbf`, `02a.prj`** (y `02a.cpg` si viene): Marco Geoestadístico 2020 de Baja California, capa de **AGEB urbanas** (`02a`, no `02ar`). Se descarga en https://www.inegi.org.mx/temas/mg/default.html#Descargas. Da la ubicación de cada AGEB.

## Ciudad de México → `MyDrive/CE_Proyecto_Final/datos_cdmx/`

1. **`RESAGEBURB_09CSV20.csv`**: lo mismo, para la Ciudad de México.
2. **`09a.shp`, `09a.shx`, `09a.dbf`, `09a.prj`** (y `09a.cpg`): Marco Geoestadístico 2020 de la Ciudad de México, capa de AGEB urbanas.

## Opcional

- **`sitios_extra.csv`**: columnas `lat`, `lon`, `tipo`, para agregar sitios candidatos (por ejemplo, terrenos municipales).

## Lo que se descarga solo

- La red de calles y los hospitales, clínicas y bomberos de **OpenStreetMap** (con OSMnx).
- Las instancias `pmed` de la **OR-Library** (Beasley) para la validación.

## Lo que genera el notebook

- `instancia_mexicali_ageb.npz` (o `instancia_cdmx_ageb_n2500.npz`): la matriz de tiempos, calculada una sola vez. Si existe, se carga en lugar de recalcularse.
