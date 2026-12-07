# Ubicación de bases de ambulancias con un algoritmo genético en CUDA

Proyecto final de **ICC390 · Cómputo Evolutivo**.

Equipo: Valeria Guitron · Aarian Arredondo · Carlos Romo

## El problema

Elegir en qué lugares de la ciudad poner **p** bases de ambulancias para que, cuando alguien llame, la ambulancia libre más cercana llegue lo antes posible. Si la base más cercana está ocupada (con probabilidad **q**), responde la siguiente. Este es el modelo de p-mediana con respaldo de Snyder y Daskin.

Se minimiza el tiempo esperado de respuesta de un habitante promedio:

```
f(S) = (1 / Σ wᵢ) · Σᵢ wᵢ · [ Σₖ q^(k−1) · (1 − q) · d(i, jₖ(i))  +  q^L · D ]
```

- **wᵢ**: población de la zona i (AGEB, Censo 2020 del INEGI).
- **d(i, j)**: minutos por calles de la base j a la zona i (OpenStreetMap + Dijkstra).
- **jₖ(i)**: la k-ésima base más cercana a la zona i.
- **q = 0.2**: probabilidad de que una base esté ocupada.
- **L = min(p, 16)**: niveles de respaldo.
- **D**: tiempo de penalización si todas están ocupadas.

Con q = 0, el modelo es la p-mediana clásica.

> Es un ejercicio académico con datos públicos, no una recomendación de política pública.

## Qué hace el código

| Parte | Qué hace |
|---|---|
| Datos | Agrega la población por AGEB, baja la red de calles, elige 500 sitios candidatos y calcula la matriz de tiempos una sola vez (se guarda en disco). |
| Función objetivo en CUDA | Un kernel de CuPy (`RawKernel`) con un hilo por pareja (solución, zona) evalúa toda una población en una sola llamada. Se valida contra la versión en CPU. |
| Líneas base | Búsqueda al azar, voraz por adición y Teitz y Bart (intercambio de vértices con reinicios). |
| Validación (q = 0) | Óptimo exacto por enumeración (C(30, 5) = 142 506 soluciones) y por programación lineal entera (HiGHS), e instancias de la OR-Library con óptimo publicado. |
| Algoritmo genético | Individuo = lista de p sitios distintos. Población 100, torneo k = 3, cruza por unión y muestreo (pc = 0.9), mutación a un sitio vecino (pm = 1/p), 2 élites, 50 000 evaluaciones (≈ 509 generaciones). |
| Experimento | p de 5 a 40, 30 corridas por algoritmo, el mismo presupuesto para todos. Prueba de Mann–Whitney U, curva de desempeño relativo y perfil de desempeño. |
| Resultados | Mapa con las bases, cobertura a ≤ 8 min y sensibilidad a q. |

## Estructura del repositorio

```
ICC390-bases-ambulancias/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── ICC390_bases_ambulancias.ipynb   ← caso principal: Mexicali
│   └── ICC390_CDMX.ipynb                ← segundo caso: Ciudad de México
├── datos/
│   └── README.md                         ← qué archivos del INEGI hay que descargar
└── resultados/
    └── README.md                         ← qué guarda el notebook al correr
```

## Cómo ejecutarlo

El código está hecho para **Google Colab con GPU**, porque la función objetivo corre en CUDA. Si no hay GPU, corre igual en CPU (numpy), solo que más lento.

1. **Abrir el notebook en Colab.** En Colab: *Archivo → Subir notebook* y elegir `notebooks/ICC390_bases_ambulancias.ipynb`.
2. **Activar la GPU.** *Entorno de ejecución → Cambiar tipo de entorno de ejecución → GPU T4*.
3. **Preparar la carpeta en Google Drive.** Crear `MyDrive/CE_Proyecto_Final/datos/` y subir ahí los archivos del INEGI (ver [`datos/README.md`](datos/README.md)).
4. **Ejecutar todo.** *Entorno de ejecución → Ejecutar todo*. La primera celda instala `osmnx` y pide permiso para montar Google Drive.
5. **Esperar.** La primera vez se baja la red de calles y se calcula la matriz de tiempos (unos minutos). Después se carga desde Drive en segundos. El experimento de 30 corridas tarda del orden de 10 a 20 minutos en una T4 e imprime su avance.

**Sin datos del INEGI:** si los archivos no están, el notebook genera una **instancia sintética** del mismo tamaño (800 zonas, 500 sitios) y corre todo igual. Sirve para probar el código, pero los números no son los de Mexicali.

**Ensayo rápido:** en la sección 0, poner `MODO_RAPIDO = True` para correr 5 corridas con p = 5, 20 y 40.

**Retomar:** los resultados del experimento se guardan en `CE_Proyecto_Final/resultados/`. Si la sesión se corta, al volver a correr se retoma donde se quedó. Para repetir el experimento desde cero, hay que borrar o renombrar esa carpeta.

**Caso CDMX:** `notebooks/ICC390_CDMX.ipynb` se usa igual, con los archivos de la Ciudad de México en `CE_Proyecto_Final/datos_cdmx/`. La primera vez tarda bastante más, porque la red de calles es varias veces más grande.

## Qué imprime el algoritmo genético

En la sección 5, la corrida del genético imprime un encabezado, **cada generación** y, al final, la **última generación y el mejor individuo**:

```
==============================================================================
ALGORITMO GENÉTICO · p = 20 bases de 500 sitios · población 100 · presupuesto 50,000 evaluaciones
cruza por unión (pc = 0.9) · mutación a un vecino (pm = 1/20) · torneo k = 3 · 2 élites · GPU (CUDA)
==============================================================================
Generación   0 | evaluaciones    100 | mejor … min | promedio … min
Generación   1 | evaluaciones    198 | mejor … min | promedio … min
…
Generación 509 | evaluaciones 49,982 | mejor … min | promedio … min
==============================================================================
FIN · última generación: 509 · evaluaciones usadas: 49,982 de 50,000
Mejor individuo (los 20 sitios donde van las bases, índices de candidato):
    [ … ]
Aptitud del mejor individuo: tiempo esperado de respuesta = … min
==============================================================================
```

Lo mismo pasa en todas las corridas del genético: en la validación y en el experimento de 30 corridas, cada línea empieza con la corrida a la que pertenece (por ejemplo, `p = 20  corrida 17/30 · Genético · Generación 312 | …`). Para no imprimir nada, se puede llamar `genetico(..., imprimir=None)`.

## Resultados principales

**Mexicali** (421 AGEB, 854 186 habitantes, 500 candidatos, q = 0.2, 30 corridas):

| p | Teitz y Bart (media) | Genético (media) | AG gana a TB | p-valor | Lectura |
|---|---|---|---|---|---|
| 5 | 5.604 | 5.612 | 3 % | 0.02 | Gana TB |
| 10 | 4.202 | 4.225 | 5 % | 5 × 10⁻⁸ | Gana TB |
| 20 | 3.169 | 3.180 | 7 % | 1 × 10⁻⁸ | Gana TB |
| 30 | 2.677 | 2.690 | 15 % | 3 × 10⁻⁶ | Gana TB |
| 40 | 2.359 | 2.360 | 41 % | 0.26 | Empate |

Tiempos en minutos. La hipótesis («el genético le gana a Teitz y Bart cuando p es grande») **no se cumple en Mexicali**, aunque la tendencia va a su favor. En la **CDMX**, con muchas más bases, el vecindario de Teitz y Bart ya no cabe en el presupuesto y el genético sí le gana.

- **Validación:** el genético encuentra el óptimo exacto de la instancia chica en 10 de 10 corridas. Teitz y Bart llega al óptimo publicado de la OR-Library en 6 de 7 instancias, y el genético queda a menos de 1.8 %.
- **Respaldo:** con q = 0.2, 9 de las 20 bases cambian de lugar respecto a la p-mediana clásica, y usar la solución clásica cuesta +1.69 %.
- **Cobertura:** con 20 bases en Mexicali, el 99.9 % de la población queda a 8 minutos o menos.

## Referencias

- Snyder, L. V. y Daskin, M. S. (2005). Reliability models for facility location: the expected failure cost case. *Transportation Science*, 39(3), 400–416.
- Teitz, M. B. y Bart, P. (1968). Heuristic methods for estimating the generalized vertex median of a weighted graph. *Operations Research*, 16(5), 955–961.
- Beasley, J. E. (1990). OR-Library: distributing test problems by electronic mail. *Journal of the Operational Research Society*, 41(11), 1069–1072.
- INEGI. Censo de Población y Vivienda 2020 y Marco Geoestadístico 2020.
- Colaboradores de OpenStreetMap.
