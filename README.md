# GenreML · Análisis exploratorio

**Entrega 2 del Proyecto Integrador de Ciencia de Datos · UTN Facultad Regional Mendoza · 2026**

¿Se puede predecir el género musical de una canción usando sus características de audio? En esta etapa exploramos el dataset de GenreML para entender qué señales aporta cada descriptor y decidir cuáles evaluar en un futuro modelo de clasificación.

El [notebook de análisis](entrega2.ipynb) usa **Python, pandas, NumPy, SciPy y Matplotlib**. Incluye el perfil de los datos, gráficos, cuatro hipótesis y una tabla de variables candidatas. El CSV de entrada es la capa Plata que genera el pipeline de la [Entrega 1](https://github.com/zabruno/genreml-entrega-1) a partir del [Spotify Tracks Dataset](https://huggingface.co/datasets/maharshipandya/spotify-tracks-dataset).

## Datos analizados

El CSV del análisis contiene **89.741 pistas únicas**, **15 columnas** y **113 géneros**. Cada fila corresponde a una pista identificada por `track_id`, con 13 descriptores de audio y `track_genre` como objetivo. El perfil inicial encontró cero nulos, cero columnas constantes y cero identificadores duplicados. Para el análisis de tempo, **157 valores de 0 BPM** se trataron como faltantes. Entre los descriptores continuos, `duration_ms` y `speechiness` muestran las colas derechas más pronunciadas (asimetría de **11,072** y **4,546**).

La clase más frecuente, `acoustic`, representa **1,11 %** del dataset (1.000 pistas). La menos frecuente, `reggaeton`, representa **0,08 %** (74 pistas). La diferencia entre clases importa al evaluar el rendimiento del futuro clasificador.

## Cuatro hipótesis y sus decisiones

| Hipótesis | Resultado | Decisión |
| --- | --- | --- |
| **H1. La electrónica se distingue por el tempo** | Separación estandarizada de **0,270** (amarillo) en la familia completa. Al aislar *drum and bass* y *hardstyle*, sube a **1,035** (verde). | Conservar `tempo` como candidato. La señal fuerte apareció en ese subgrupo. |
| **H2. El hip-hop tiene más presencia de habla** | La proporción de pistas con `speechiness > 0.33` es **2,68 veces** la referencia musical sin comedia (amarillo). En hip-hop con `energy ≤ 0.6`, sube a **4,49 veces** (verde, 226 pistas). | Conservar `speechiness` y evaluar su interacción con `energy`. |
| **H3. `energy` y `loudness` aportan información redundante** | Pearson **0,759** y Spearman **0,753** (verde). Combinarlas tras estandarizar mejora η² en **0,015**, por debajo de la tolerancia de 0,02. | Priorizar `energy` y evaluar la exclusión de `loudness` comparando modelos con y sin esa columna. |
| **H4. El compás aporta señal para distinguir géneros** | `time_signature` alcanza η² de **0,073** (amarillo) en el dataset y **0,045** (rojo) en el último subgrupo. La hipótesis queda refutada según el criterio del EDA. | Dejar `time_signature` fuera del conjunto prioritario y evaluar por separado su posible aporte multivariado. |

La revisión de redundancia también encontró una correlación fuerte entre `energy` y `acousticness` (Pearson **−0,733**). Como la combinación aumentó η² en **0,031**, ambas quedan como candidatas. Las señales encontradas al seleccionar subgrupos son resultados exploratorios. Su utilidad predictiva queda para la etapa de modelado.

## Cómo abrir y ejecutar el notebook

Desde la raíz del repositorio, con Python 3.12 y un entorno virtual activo:

```bash
python -m pip install -r requirements.txt
jupyter lab entrega2.ipynb
```

El notebook incluye las tablas y figuras ejecutadas. Para recalcularlas, seleccioná **Run → Run All Cells**. La primera celda usa `genreML_tracks_latest.csv` si está en la carpeta del notebook. En caso contrario, descarga la copia usada para el análisis desde [Google Drive](https://drive.google.com/file/d/1peoa_CazOdTVAIDC10R1MJkikk6P-IVj/view). Otra corrida del pipeline puede reflejar una revisión distinta de la fuente.
