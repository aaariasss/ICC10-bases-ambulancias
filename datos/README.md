# Datos

Aquí están todos los datos que usa el código. Los notebooks los leen directamente de estas carpetas: en Colab, clonando el repositorio; en una computadora, desde `../datos/`.

## `mexicali/`: lo usa `notebooks/ICC390_bases_ambulancias.ipynb`

| Archivo | Qué es | Fuente |
|---|---|---|
| `RESAGEBURB_02CSV20.csv` | Población por AGEB y manzana urbana de Baja California. El notebook suma la población de las manzanas de cada AGEB de la ciudad de Mexicali (municipio 002, localidad 0001). | INEGI, Censo de Población y Vivienda 2020, *Principales resultados por AGEB y manzana urbana* ([SCITEL](https://www.inegi.org.mx/app/scitel/)) |
| `02a.shp`, `02a.shx`, `02a.dbf`, `02a.prj`, `02a.cpg` | Polígonos de las AGEB urbanas de Baja California (capa `02a`). Dan el centroide de cada zona y el contorno de la ciudad. Los cinco archivos forman un solo shapefile. | INEGI, [Marco Geoestadístico 2020](https://www.inegi.org.mx/temas/mg/default.html#Descargas) |
| `instancia_mexicali_ageb.npz` | La instancia ya armada: población y coordenadas de las 421 zonas, los 500 sitios candidatos y la matriz de tiempos (minutos por calles de cada sitio a cada zona). | Calculada por el notebook con la red de calles de [OpenStreetMap](https://www.openstreetmap.org) (OSMnx + Dijkstra) |
| `pmed1.txt`, `pmed2.txt`, `pmed4.txt`, `pmed6.txt`, `pmed7.txt`, `pmed8.txt`, `pmed9.txt` | Instancias de p-mediana con óptimo publicado, para validar el código con q = 0. | [OR-Library](http://people.brunel.ac.uk/~mastjjb/jeb/orlib/pmedinfo.html) (Beasley, 1990) |

## `cdmx/`: lo usa `notebooks/ICC390_CDMX.ipynb`

| Archivo | Qué es | Fuente |
|---|---|---|
| `RESAGEBURB_09CSV20.csv` | Población por AGEB y manzana urbana de la Ciudad de México (las 16 alcaldías). | INEGI, Censo de Población y Vivienda 2020, *Principales resultados por AGEB y manzana urbana* ([SCITEL](https://www.inegi.org.mx/app/scitel/)) |
| `09a.shp`, `09a.shx`, `09a.dbf`, `09a.prj`, `09a.cpg` | Polígonos de las AGEB urbanas de la Ciudad de México (capa `09a`). | INEGI, [Marco Geoestadístico 2020](https://www.inegi.org.mx/temas/mg/default.html#Descargas) |
| `instancia_cdmx_ageb_n2500.npz` | La instancia ya armada: las 2 414 zonas, los 2 500 sitios candidatos y la matriz de tiempos. | Calculada por el notebook con la red de calles de OpenStreetMap |

## Cómo se usan

- **La matriz de tiempos (`.npz`)** es lo que usan los algoritmos. Si el archivo está, el notebook la carga en segundos y no vuelve a bajar la red de calles. Así se usan exactamente los mismos datos con los que obtuvimos nuestros resultados, porque OpenStreetMap cambia con el tiempo.
- **El CSV y el shapefile** son los datos originales del INEGI con los que se armó la matriz. Si se quita el `.npz`, el notebook vuelve a calcularla a partir de ellos: agrega la población por AGEB, baja la red de calles, elige los sitios candidatos (hospitales, clínicas y bomberos de OpenStreetMap, más puntos de la red vial) y corre un Dijkstra por sitio. En Mexicali tarda unos minutos; en la CDMX, bastante más.
- **Las instancias `pmed`** se leen de esta carpeta. Si no estuvieran, el notebook las descargaría de la OR-Library.

## Opcional

- `sitios_extra.csv`, con columnas `lat`, `lon` y `tipo`, en `mexicali/` o `cdmx/`, para agregar sitios candidatos (por ejemplo, terrenos municipales). Solo se usa al recalcular la matriz.
