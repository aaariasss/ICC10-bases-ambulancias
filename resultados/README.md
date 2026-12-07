# Resultados

Al correr el experimento principal, el notebook guarda en `MyDrive/CE_Proyecto_Final/resultados/` (Mexicali) o `resultados_cdmx/` (CDMX):

- `resultados_q0.2_B50000.csv`: una fila por corrida (p, corrida, algoritmo, costo, evaluaciones, segundos y la solución encontrada).
- `curvas_q0.2_B50000.npz`: las curvas de convergencia de cada corrida.

Si estos archivos existen, el experimento los carga y solo corre lo que falte. Para repetirlo desde cero, hay que borrar o renombrar la carpeta.

Las tablas, gráficas y mapas se generan en el mismo notebook a partir de estos archivos.
