# Trabajo final de Imágenes Biomédicas — Grupo 3

**16.63 Procesamiento de Señales e Imágenes Biomédicas · ITBA · 2.º cuatrimestre de 2026**

Integrantes: Cendoya, Sanchez y Tobal.

El trabajo final extiende el [TPI de segmentación y extracción de características](https://github.com/gintonic06/PSIB2026Q2-TPI-Grupo03-Cendoya-Sanchez-Tobal) a la **clasificación binaria de melanoma frente a nevus y queratosis seborreica** en imágenes dermatoscópicas de ISIC 2017. Se conserva el análisis de forma, color y textura GLCM del TPI y se estudia el aporte de la normalización de color, las wavelets Haar y la reducción de dimensionalidad con PCA.

## Pipeline

1. **Preprocesamiento.** Se reduce el lado mayor a 256 píxeles, manteniendo la proporción y evitando ampliar las imágenes. Se corrigen pelos mediante black-hat e inpainting. Para las variables de color se aplica Shades of Gray.
2. **Segmentación.** Se comparan umbral fijo, Otsu, crecimiento de regiones, Canny y Chan–Vese sobre el canal S del espacio HSV. El método empleado para clasificar se selecciona en el conjunto de ajuste. En prueba se reportan Dice y Jaccard respecto de las máscaras de referencia.
3. **Extracción de características.** Se calculan descriptores de forma, color y textura GLCM. La transformada wavelet discreta Haar 2D aporta 18 características por lesión: energía media y entropía en tres orientaciones y tres niveles. Se usan los coeficientes cuyos bloques quedan completamente dentro de la máscara.
4. **Clasificación.** Random Forest y Gradient Boosting se ajustan mediante validación cruzada estratificada de cinco pliegues. Se comparan cuatro variantes acumulativas: **TPI → Color normalizado → Wavelet → PCA**. La variante PCA conserva al menos el 95 % de la varianza del entrenamiento. La imputación y, cuando corresponde, la estandarización y el PCA se ajustan dentro de cada pliegue.
5. **Evaluación.** Se reportan curvas ROC, AUC con IC del 95 % por bootstrap, sensibilidad y especificidad al umbral de 0,5. Se comparan modelos entrenados con características extraídas de máscaras automáticas y de referencia, manteniendo las mismas particiones. También se analiza la asimetría por diagnóstico y el rendimiento por resolución original.

## Dataset

Se usa el conjunto público de entrenamiento de [ISIC 2017](https://challenge.isic-archive.com/data/#2017), con 2.000 imágenes. El notebook genera particiones internas de ajuste, entrenamiento y prueba estratificadas por los tres diagnósticos originales. Reserva el 20 % para prueba y excluye de esa partición las muestras de ajuste y evaluación reconstruidas del TPI.

El notebook espera esta estructura junto a `pipeline.ipynb`:

```text
Data/
├── ISIC-2017_Training_Data/               # Imágenes .jpg
├── ISIC-2017_Training_Part1_GroundTruth/   # Máscaras *_segmentation.png
└── ISIC-2017_Training_Part3_GroundTruth.csv
```

Si falta `Data/` en la copia local, se pueden descargar los archivos del desafío ISIC 2017 y ubicarlos con los nombres indicados. Las etiquetas `melanoma` y `seborrheic_keratosis` del CSV identifican las clases. Si ambas valen cero, la lesión se etiqueta como nevus.

## Instalación y ejecución

Se recomienda Python 3.10 o superior y un entorno virtual. Desde la raíz del proyecto:

```bash
python -m pip install -r requirements.txt "PyWavelets>=1.4" "scikit-learn>=1.2"
python -m jupyter notebook pipeline.ipynb
```

También se puede abrir `pipeline.ipynb` en VS Code seleccionando el mismo entorno de Python. Para reproducir el análisis, ejecutar todas las celdas en orden desde la raíz. La comparación de segmentadores, la extracción de características y el ajuste de modelos pueden demorar según el equipo.

## Resultados

AUC en el conjunto de prueba con **máscara automática**, redondeado a dos decimales:

| Modelo | TPI | Color | Wavelet | PCA |
| --- | ---: | ---: | ---: | ---: |
| Gradient Boosting | 0,71 | 0,72 | **0,74** | 0,73 |
| Random Forest | 0,69 | 0,69 | **0,73** | 0,72 |

Agregar las wavelets a la variante con color normalizado produjo el mayor aumento de AUC observado en ambos modelos. Con PCA, el AUC disminuyó levemente. Las diferencias son descriptivas y corresponden a una partición interna de ISIC 2017.

El notebook incluye ejemplos del pipeline, mapas de las subbandas Haar, comparaciones de Dice y Jaccard, curvas ROC y figuras de asimetría con ambas máscaras. La ejecución guarda las figuras y los CSV de particiones, características, predicciones y métricas en `resultados_final/`.

## Referencias

- Garnavi, R., Aldeen, M. y Bailey, J. (2012). *Computer-aided diagnosis of melanoma using border- and wavelet-based texture analysis*. IEEE Transactions on Information Technology in Biomedicine, 16(6), 1239–1252.
- Barata, C., Celebi, M. E. y Marques, J. S. (2015). *Improving dermoscopy image classification using color constancy*. IEEE Journal of Biomedical and Health Informatics, 19(3), 1146–1152.
