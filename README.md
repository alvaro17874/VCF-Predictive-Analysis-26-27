# Valencia CF | Análisis predictivo de LaLiga 2026/27

[English below ↓](#english)

**¿Cómo cambió la previsión del Valencia tras la llegada de Javier Aguirre?** El proyecto compara dos pronósticos de final de temporada. El primero utiliza los resultados disponibles tras los ocho primeros partidos del Valencia. El segundo incorpora los ocho siguientes.

[Ver el notebook](notebooks-python/Valencia_LaLiga_26_27.ipynb) · [Descargar el informe de Power BI](dashboards/PowerBI_VCF.pbix) · [Consultar los resultados](data/outputs/)

## Resultados

El Valencia sumó **5 puntos en los primeros ocho partidos y 12 en los ocho siguientes**. El primer pronóstico estimaba 7,5 puntos para ese segundo tramo. Solo en el 11,3 % de las simulaciones el equipo logró 12 puntos o más.

| Datos disponibles | Puntos finales previstos | Puesto medio redondeado | Probabilidad de descenso |
|---|---:|---:|---:|
| Tras 8 partidos | 34 | 17.º | 48,76 % |
| Tras 16 partidos | 44 | 13.º | 5,35 % |

El riesgo estimado de descenso bajó **43,41 puntos porcentuales**. La comparación recoge cómo cambió la previsión al incorporar nuevos resultados. Por sí sola, no permite atribuir toda la mejora al cambio de entrenador.

## Método y validación

- **Modelo de Poisson.** Se estiman los goles de cada equipo a partir de su rendimiento en ataque y defensa y de la ventaja de jugar en casa.
- **Simulación de Monte Carlo.** Se conservan los resultados conocidos y se simula el calendario pendiente 100.000 veces por escenario. La proporción de simulaciones en las que el Valencia acaba entre los tres últimos determina el riesgo de descenso.
- **Validación histórica.** Se comparan las predicciones de victoria, empate y derrota con un modelo sencillo. La temporada 2025/26 se reserva para la prueba final de esos pronósticos.
- **Clasificación final.** En una evaluación independiente con diez temporadas, el error absoluto medio en el corte de la jornada 16 fue de 5,53 puntos y 2,21 puestos por equipo.
- **Análisis de tiros.** Los tiros y los goles esperados (xG) sirven para comparar la calidad de las ocasiones creadas y concedidas. El modelo predictivo se ajusta con los marcadores.

## Cómo reproducir el análisis

Descarga el repositorio completo y descomprímelo. Desde la carpeta principal, ejecuta estos comandos con Python 3.13, la versión utilizada en la prueba.

```bash
python -m pip install jupyterlab numpy pandas scipy matplotlib openpyxl
python -m jupyter lab
```

Abre [Valencia_LaLiga_26_27.ipynb](notebooks-python/Valencia_LaLiga_26_27.ipynb) y ejecuta todas las celdas en orden. También puedes abrirlo con VS Code y la extensión Jupyter. El notebook admite como directorio de trabajo la raíz del repositorio o la carpeta `notebooks-python`.

Todas las funciones están en el notebook. La última celda sustituye las dos exportaciones de `data/outputs/`. Cierra el Excel de salida antes de ejecutarla.

## Archivos del proyecto

| Ruta | Contenido |
|---|---|
| `notebooks-python/Valencia_LaLiga_26_27.ipynb` | Preparación de datos, modelo, validación, gráficos y exportación. |
| `data/proyecto_laliga.xlsx` | Marcadores y calendario pendiente de LaLiga 2026/27. El primer escenario se reconstruye por fecha desde este libro. |
| `data/seasons/` | Diez CSV históricos, desde 2016/17 hasta 2025/26. |
| `data/laliga_2026-27_resultados.csv` | Estadísticas de 162 partidos. Se toman los primeros 16 de cada equipo por fecha para comparar dos tramos de ocho. |
| `data/outputs/LaLiga_PowerBI.xlsx` | Doce tablas con los pronósticos, la validación y la evolución del Valencia. |
| `data/outputs/Dispersion_LaLiga.csv` | Indicadores ofensivos y defensivos de los 20 equipos por tramo. |
| `dashboards/PowerBI_VCF.pbix` | Informe interactivo de Power BI. |

Los archivos `data/proyecto_laliga_hasta_jornada_8.xlsx` y `data/Dispersion_LaLiga.csv` son versiones de referencia. El notebook no los necesita.

## Power BI

Abre el archivo PBIX con Power BI Desktop. Para actualizarlo en otro equipo, entra en **Transformar datos → Configuración de origen de datos → Cambiar origen** y apunta las conexiones a los dos archivos de [data/outputs](data/outputs/). El CSV utiliza punto y coma como separador y coma decimal.

## Fuentes de datos

- [Football-Data.co.uk · España](https://www.football-data.co.uk/spainm.php) para los resultados históricos y las estadísticas de partido de [2026/27](https://www.football-data.co.uk/mmz4281/2627/SP1.csv).
- [Libro de resultados y calendario del proyecto](data/proyecto_laliga.xlsx) para fijar los partidos disputados y pendientes en la fecha de análisis.

Para reproducir las cifras publicadas, utiliza los archivos incluidos en el repositorio. Los datos de la temporada en curso pueden cambiar en la fuente original.

---

<a name="english"></a>

# Valencia CF | Predictive analysis of the 2026/27 LaLiga season

**How did Valencia’s outlook change after Javier Aguirre took charge?** This project compares two forecasts for the end of the season. The first uses the results available after Valencia’s opening eight matches. The second includes the next eight.

[View the notebook](notebooks-python/Valencia_LaLiga_26_27.ipynb) · [Download the Power BI report](dashboards/PowerBI_VCF.pbix) · [Explore the results](data/outputs/)

## Results

Valencia earned **5 points from their first eight matches and 12 from their next eight**. The first forecast projected 7.5 points for that second stretch. Valencia earned 12 points or more in just 11.3% of simulations.

| Results available | Projected final points | Mean finishing position (rounded) | Relegation probability |
|---|---:|---:|---:|
| After 8 matches | 34 | 17th | 48.76% |
| After 16 matches | 44 | 13th | 5.35% |

The estimated risk of relegation fell by **43.41 percentage points**. The comparison shows how the forecast changed as new results became available. It cannot establish how much of the improvement was due to the managerial change.

## Method and validation

- **Poisson model.** The model estimates how many goals each team will score based on attacking strength, defensive strength and home advantage.
- **Monte Carlo simulation.** Each scenario keeps completed results fixed and simulates the remaining fixtures 100,000 times. The share of simulations in which Valencia finish in the bottom three gives the estimated probability of relegation.
- **Backtesting.** The analysis compares win, draw and loss predictions against a simple baseline. The 2025/26 season serves as the final holdout test for these predictions.
- **Final standings.** In a separate evaluation covering ten seasons, forecasts made at the matchday 16 cutoff had a mean absolute error of 5.53 points and 2.21 league positions per team.
- **Shot analysis.** Shots and expected goals (xG) help compare the quality of chances created and conceded. The predictive model uses match scores for fitting.

## How to reproduce the analysis

Download and extract the full repository. From the repository root, run the following commands using Python 3.13, the version used for testing.

```bash
python -m pip install jupyterlab numpy pandas scipy matplotlib openpyxl
python -m jupyter lab
```

Open [Valencia_LaLiga_26_27.ipynb](notebooks-python/Valencia_LaLiga_26_27.ipynb) and run all cells in order. You can also use VS Code with the Jupyter extension. The working directory can be either the repository root or the `notebooks-python` folder.

The notebook contains all the functions it needs. The last cell overwrites both exports in `data/outputs/`. Close the output workbook in Excel before running that cell.

## Project files

| Path | Contents |
|---|---|
| `notebooks-python/Valencia_LaLiga_26_27.ipynb` | Data preparation, modelling, validation, charts and data exports. |
| `data/proyecto_laliga.xlsx` | Scores and remaining fixtures for the 2026/27 LaLiga season. The notebook uses match dates in this workbook to reconstruct the first scenario. |
| `data/seasons/` | Ten historical CSV files covering the 2016/17 to 2025/26 seasons. |
| `data/laliga_2026-27_resultados.csv` | Statistics for 162 matches. The analysis takes each team’s first 16 matches in chronological order and compares two stretches of eight. |
| `data/outputs/LaLiga_PowerBI.xlsx` | Twelve tables covering forecasts, validation and Valencia’s performance over time. |
| `data/outputs/Dispersion_LaLiga.csv` | Attacking and defensive metrics for all 20 teams across both stretches. |
| `dashboards/PowerBI_VCF.pbix` | Interactive Power BI report. |

The files `data/proyecto_laliga_hasta_jornada_8.xlsx` and `data/Dispersion_LaLiga.csv` are included for reference. The notebook runs without them.

## Power BI

Open the PBIX file in Power BI Desktop. To refresh the report on another computer, go to **Transform data → Data source settings → Change Source** and point the connections to the two files in [data/outputs](data/outputs/). The CSV uses semicolons as field separators and commas as decimal separators.

## Data sources

- [Football-Data.co.uk · Spain](https://www.football-data.co.uk/spainm.php) provides historical results and [2026/27 match statistics](https://www.football-data.co.uk/mmz4281/2627/SP1.csv).
- The [results and fixtures workbook](data/proyecto_laliga.xlsx) identifies completed and remaining matches at the analysis cutoff.

To reproduce the published figures, use the files included in the repository. The original source may update the current season’s data.

