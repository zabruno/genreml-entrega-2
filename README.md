# GenreML ? An?lisis exploratorio

**Entrega 2 del Proyecto Integrador de Ciencia de Datos ? UTN Facultad Regional Mendoza ? 2026**

?Se puede predecir el g?nero musical de una canci?n usando sus caracter?sticas de audio? En esta etapa exploramos el dataset de GenreML para entender qu? se?ales aporta cada descriptor y decidir cu?les evaluar en un futuro modelo de clasificaci?n.

El [notebook de an?lisis](entrega2.ipynb) usa **Python, pandas, NumPy, SciPy y Matplotlib**. Incluye el perfil de los datos, gr?ficos, cuatro hip?tesis y una tabla de variables candidatas. El CSV de entrada es la capa Plata que genera el pipeline de la [Entrega 1](https://github.com/zabruno/genreml-entrega-1) a partir del [Spotify Tracks Dataset](https://huggingface.co/datasets/maharshipandya/spotify-tracks-dataset).

## Datos analizados

El CSV del an?lisis contiene **89.741 pistas ?nicas**, **15 columnas** y **113 g?neros**. Cada fila corresponde a una pista identificada por `track_id`, con 13 descriptores de audio y `track_genre` como objetivo. El perfil inicial encontr? cero nulos, cero columnas constantes y cero identificadores duplicados. Para el an?lisis de tempo, **157 valores de 0 BPM** se trataron como faltantes. Entre los descriptores continuos, `duration_ms` y `speechiness` muestran las colas derechas m?s pronunciadas (asimetr?a de **11,072** y **4,546**).

La clase m?s frecuente, `acoustic`, representa **1,11 %** del dataset (1.000 pistas). La menos frecuente, `reggaeton`, representa **0,08 %** (74 pistas). La diferencia entre clases importa al evaluar el rendimiento del futuro clasificador.

## Cuatro hip?tesis y sus decisiones

| Hip?tesis | Resultado | Decisi?n |
| --- | --- | --- |
| **H1. La electr?nica se distingue por el tempo** | Separaci?n estandarizada de **0,270** (amarillo) en la familia completa. Al aislar *drum and bass* y *hardstyle*, sube a **1,035** (verde). | Conservar `tempo` como candidato. La se?al fuerte apareci? en ese subgrupo. |
| **H2. El hip-hop tiene m?s presencia de habla** | La proporci?n de pistas con `speechiness > 0.33` es **2,68 veces** la referencia musical sin comedia (amarillo). En hip-hop con `energy ? 0.6`, sube a **4,49 veces** (verde, 226 pistas). | Conservar `speechiness` y evaluar su interacci?n con `energy`. |
| **H3. `energy` y `loudness` aportan informaci?n redundante** | Pearson **0,759** y Spearman **0,753** (verde). Combinarlas tras estandarizar mejora ?? en **0,015**, por debajo de la tolerancia de 0,02. | Priorizar `energy` y evaluar la exclusi?n de `loudness` comparando modelos con y sin esa columna. |
| **H4. El comp?s aporta se?al para distinguir g?neros** | `time_signature` alcanza ?? de **0,073** (amarillo) en el dataset y **0,045** (rojo) en el ?ltimo subgrupo. La hip?tesis queda refutada seg?n el criterio del EDA. | Dejar `time_signature` fuera del conjunto prioritario y evaluar por separado su posible aporte multivariado. |

La revisi?n de redundancia tambi?n encontr? una correlaci?n fuerte entre `energy` y `acousticness` (Pearson **?0,733**). Como la combinaci?n aument? ?? en **0,031**, ambas quedan como candidatas. Las se?ales encontradas al seleccionar subgrupos son resultados exploratorios. Su utilidad predictiva queda para la etapa de modelado.

## C?mo abrir y ejecutar el notebook

Desde la ra?z del repositorio, con Python 3.12 y un entorno virtual activo:

```bash
python -m pip install -r requirements.txt
jupyter lab entrega2.ipynb
```

El notebook incluye las tablas y figuras ejecutadas. Para recalcularlas, seleccion? **Run ? Run All Cells**. La primera celda usa `genreML_tracks_latest.csv` si est? en la carpeta del notebook. En caso contrario, descarga la copia usada para el an?lisis desde [Google Drive](https://drive.google.com/file/d/1peoa_CazOdTVAIDC10R1MJkikk6P-IVj/view). Otra corrida del pipeline puede reflejar una revisi?n distinta de la fuente.
