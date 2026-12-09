# 🎧 ¿Qué hace popular una canción en Spotify?

Análisis de **28.000 canciones** de Spotify para descubrir si las características musicales (energía, bailabilidad, duración…) explican la popularidad. Spoiler: casi no la explican, y eso también es un hallazgo.

![Gráfico principal](images/02_correlaciones.png)

## 🎯 Preguntas de negocio

1. ¿Qué géneros son más populares?
2. ¿Qué características de audio se relacionan con la popularidad?
3. ¿En qué se diferencian las canciones más populares de las menos populares?
4. ¿Cómo ha cambiado la música con los años?

## 📊 Hallazgos principales

1. **Pop es el género más popular** (49 de popularidad promedio, sin contar canciones con popularidad 0) y **EDM el menos** (35), aunque EDM tiene más de 4.000 canciones en el dataset.
2. **No hay fórmula mágica:** ninguna característica de audio tiene una correlación mayor a 0,13 con la popularidad. Lo que hace popular una canción depende más del artista, el marketing y las playlists que del sonido.
3. **Las canciones instrumentales y las muy largas tienden a ser menos populares:** las de más de 6 minutos tienen una popularidad promedio de 33, frente a 45 de las que duran entre 2,5 y 3,5 minutos.
4. **Las canciones son cada vez más cortas:** pasaron de ~4,5 minutos en los 80 a ~3,2 minutos en 2020, una tendencia ligada al modelo de pago por reproducción del streaming.

<p float="left">
  <img src="images/01_generos.png" width="49%" />
  <img src="images/04_duracion_decadas.png" width="49%" />
</p>

## 💡 Recomendaciones

- Para un sello o artista: priorizar la distribución en playlists y la promoción, no solo ajustar el sonido.
- Mantener las canciones entre 2,5 y 3,5 minutos para el mercado de streaming.
- Usar estas variables de audio como complemento (no como predictor único) en sistemas de recomendación.

## 🛠️ Herramientas

- **Python**: pandas (deduplicación, correlaciones, cuartiles), numpy, matplotlib
- **Jupyter Notebook**

## 📁 Estructura del proyecto

```
├── analisis_spotify.ipynb                # Notebook con todo el análisis
├── data/
│   └── spotify_songs.csv
├── images/                               # Gráficos exportados
├── requirements.txt
└── README.md
```

## ▶️ Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook analisis_spotify.ipynb
```

También puedes abrirlo en [Google Colab](https://colab.research.google.com/) subiendo el notebook y la carpeta `data/`.

## 📚 Fuente de datos

[Spotify Songs](https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-01-21), extraído de la API de Spotify con el paquete `spotifyr` y publicado en TidyTuesday.

## ⚠️ Limitaciones

- La popularidad es una foto de enero de 2020.
- Las canciones vienen de playlists seleccionadas, no de todo el catálogo.

---

**Autor:** Esteban · [GitHub](https://github.com/Esteban-design12)
