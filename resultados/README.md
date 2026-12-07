# Resultados

Al correr cada notebook, se guardan aquí sus resultados, en `resultados/mexicali/` o `resultados/cdmx/`:

| Archivo | Qué contiene |
|---|---|
| `resultados_q0.2_B50000.csv` | Una fila por corrida: p, número de corrida, algoritmo, costo (minutos), evaluaciones, segundos y la solución encontrada. |
| `curvas_q0.2_B50000.npz` | Las curvas de convergencia de cada corrida (mejor valor contra evaluaciones). |
| `tabla_resumen_q0.2.csv` | La tabla comparativa: medias, mejor resultado, «AG gana a TB» y p-valores de Mann–Whitney U. |
| `bases_p20_q0.2.csv` | Las bases de la mejor solución, con su latitud, longitud y liga a Google Maps. |
| `mapa_bases_p20_q0.2.html` | El mapa interactivo de esas bases. |

En Colab, estos archivos quedan en la copia del repositorio que clona el notebook (panel de archivos, a la izquierda), y desde ahí se pueden descargar.

Con `REUSAR_RESULTADOS = True` (sección 0 del notebook), el experimento carga estos archivos en lugar de volver a correr. Por defecto está en `False`, así que el experimento corre completo y los sobrescribe.
