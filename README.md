
# Reconstrucción acelerada de MRI cine cardíaca

**IBM2101 — Imágenes Biomédicas**  
Saba Gacitúa Vergara, Constanza Montti Alvear y Catalina Rivas Barraza.

Se comparan máscaras cartesianas fijas y variables en el tiempo mediante reconstrucción adjunta (zero-filling) y Compressed Sensing con FISTA y Fourier temporal. Se utilizan dos series de OCMR y factores de aceleración R = 2 y R = 4.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/constanzamontti/IBM2101-MRI/blob/entrega-final/main.ipynb)

**Repositorio público:** [GitHub](https://github.com/constanzamontti/IBM2101-MRI)

**Versión de publicación:** `entrega-final`

## Ejecución

El notebook `main.ipynb` se ejecuta desde el inicio mediante **Entorno de ejecución → Ejecutar todas / Runtime → Run all**, en Google Colab con CPU.

Una ejecución local completa tomó aproximadamente 18 minutos. Se estima un tiempo de ejecución de 15–20 minutos, más la descarga inicial de los datos, sujeto a los recursos computacionales disponibles.

La celda de configuración establece las rutas automáticamente, clona el repositorio desde GitHub y verifica la versión seleccionada. Para la entrega definitiva se utiliza la versión `entrega-final`.

Las dependencias necesarias se instalan automáticamente si no están disponibles. Los datos se descargan directamente desde OCMR. La ejecución no requiere montar Google Drive, cargar archivos manualmente ni ingresar credenciales.

## Datos y comparación

Se utilizan las series `fs_0009_1_5T.h5`, de eje corto, y `fs_0007_1_5T.h5`, de eje largo. Ambas contienen 18 bobinas y 144 líneas adquiridas por fotograma; presentan 22 y 23 fotogramas, respectivamente. El notebook descarga aproximadamente 346 MiB, verifica los archivos y los almacena en `data/`.

Los datos provienen de [OCMR, Chen et al. (2020)](https://arxiv.org/abs/2008.03410), bajo licencia [CC BY-NC 4.0, según el registro oficial](https://registry.opendata.aws/ocmr_data/).

Con R = 2 se conservan 72 líneas por fotograma y con R = 4, 36, incluyendo las mismas 24 líneas centrales. Se mantienen los mapas de sensibilidad y los parámetros de reconstrucción de cada serie, y se ejecutan 40 iteraciones de FISTA.

Se evalúan PSNR y SSIM en una región de interés (ROI) cardíaca respecto de la referencia obtenida a partir de los datos completos y combinados mediante sensibilidades. Se reportan la media y la desviación estándar entre fotogramas.

## Estimación de sensibilidades

Se promedia temporalmente el espacio k, se selecciona una región central de 48 × 24 muestras y se aplica una ventana de Hann. Mediante IFFT se obtienen imágenes de baja resolución, que se dividen por la RSS de las bobinas para estimar sus sensibilidades relativas.

El promedio temporal se apoya en [OCMR, sección 2.2](https://arxiv.org/html/2008.03410), bajo la condición de disponer de una región completamente muestreada. En este proyecto, las 24 líneas centrales están disponibles en todos los fotogramas y patrones.

El suavizado con Hann y la normalización por RSS tienen un precedente en [Maier et al. (2021), sección 2.6, implementación Python](https://arxiv.org/html/2008.04308). Se conservan las bajas frecuencias para obtener perfiles suaves y se reduce aproximadamente la contribución anatómica común mediante la normalización.

El tamaño de la región central (48 × 24) y el umbral de 0,1 % del máximo son elecciones de esta implementación. El umbral evita divisiones por valores de señal cercanos a cero. Los mapas son aproximados y se consideran constantes durante la secuencia cardíaca.

## Mapas de error

La sección 26 calcula la diferencia absoluta entre la magnitud de cada reconstrucción y la referencia por sensibilidades obtenida a partir de los datos completos. Se evalúan ambas series, métodos de reconstrucción, patrones de muestreo y factores de aceleración.

Se utiliza una única escala de color, determinada por el máximo error entre todos los casos y fotogramas.

Estos mapas permiten localizar diferencias que no se distinguen mediante una métrica global. Su uso para estudiar errores locales en cine cardíaco aparece en [Wissmann et al. (2014), MRXCAT](https://doi.org/10.1186/s12968-014-0063-3). Los errores se expresan como diferencias absolutas en unidades arbitrarias de intensidad, sin introducir una normalización adicional.

## Estructura del repositorio

```text
.
├── main.ipynb       Desarrollo y ejecución de los experimentos
├── README.md        Documentación y correspondencia de resultados
├── read_ocmr.py     Lector oficial de OCMR
├── data/            Datos descargados automáticamente
└── outputs/         Resultados generados automáticamente
    ├── stage1/      Referencia y comprobaciones de Fourier
    ├── figuras/     Comparaciones y ROI del caso inicial
    ├── tablas/      Métricas del caso inicial
    ├── cines/       Cines y máscaras animadas en HTML
    └── comparacion/ Resultados de ambas series y aceleraciones
```

Las carpetas `data/` y `outputs/` se generan durante la ejecución del notebook y no se incluyen en el repositorio.

## Implementación y bibliotecas

El método se desarrolla en el notebook. Para la lectura de los datos se utiliza el [lector oficial de OCMR](https://github.com/MRIOSU/OCMR/tree/master/Python) sin modificaciones, conservando su atribución original. Las transformadas espaciales se apoyan en ISMRMRD Python Tools y las métricas de evaluación en scikit-image.

| Funciones implementadas en el notebook | Propósito |
| --- | --- |
| `descargar`, `leer_datos` | Descargar y verificar los archivos; organizar los datos y parámetros de adquisición. |
| `reconstruir_referencia` | Reconstruir las imágenes de las bobinas mediante IFFT, combinar por RSS y ajustar el FOV. |
| `generar_mascaras`, `obtener_mascaras` | Generar y reutilizar los patrones fijo y variable para R = 2 y R = 4. |
| `estimar_sensibilidades` | Obtener mapas aproximados mediante calibración central y normalización RSS. |
| `adquirir_multibobina`, `aplicar_adjunto` | Aplicar el operador de adquisición multibobina y su adjunto. |
| `fourier_temporal`, `inversa_fourier_temporal`, `proximal_fourier_temporal` | Implementar la transformación temporal y el operador proximal de la regularización. |
| `obtener_parametros_cs`, `reconstruir_cs_fista`, `reconstruir_caso` | Establecer los parámetros de reconstrucción y ejecutar FISTA en cada caso. |
| `evaluar_reconstrucciones` | Calcular PSNR y SSIM respecto de la referencia en la ROI. |
| `mostrar_mascaras`, `reproducir_cine`, `guardar_cine` | Visualizar los patrones de muestreo y las secuencias cardíacas, y exportar las animaciones. |

| Biblioteca pública | Uso |
| --- | --- |
| NumPy | Arreglos complejos y cálculo numérico, incluida la transformada de Fourier temporal. |
| ISMRMRD Python Tools | Transformadas espaciales de Fourier. |
| h5py | Acceso a los archivos HDF5. |
| ismrmrd | Lectura de adquisiciones y parámetros ISMRMRD. |
| Matplotlib | Generación de figuras y animaciones. |
| scikit-image | Cálculo de PSNR y SSIM. |
| IPython | Visualización de tablas y animaciones dentro del notebook. |
| Biblioteca estándar de Python | Descarga, verificación SHA-256, gestión de rutas, archivos CSV y JSON, y clonación del repositorio. |

La implementación de FISTA se basa en Beck y Teboulle (2009), [DOI: 10.1137/080716542](https://doi.org/10.1137/080716542). Se utilizó Codex como apoyo para la adaptación, revisión y documentación del código.


## Correspondencia de resultados

La siguiente tabla relaciona las figuras y tablas del informe con las secciones de `main.ipynb` que las generan y sus respectivos archivos de salida.

| Resultado del informe | Sección de `main.ipynb` | Archivo de salida |
| --- | --- | --- |
| Tabla 1. PSNR y SSIM de los cuatro escenarios experimentales | 25 | `outputs/comparacion/metricas.csv`, `outputs/comparacion/metricas.md` |
| Figura 1. Comparación de fotogramas de eje corto | 25 | `outputs/comparacion/fs_0009_1_5T/comparacion_R2_R4.png` |
| Figura 2. Perfiles espacio-temporales de eje corto | 25 | `outputs/comparacion/fs_0009_1_5T/perfiles_R2_R4.png` |
| Figura 3. Mapas de error de ambas series con escala común | 26 | `outputs/comparacion/fs_0009_1_5T/errores_R2_R4.png`, `outputs/comparacion/fs_0007_1_5T/errores_R2_R4.png` |
| Figura 4 (Anexo A). Comparación de fotogramas de eje largo | 25 | `outputs/comparacion/fs_0007_1_5T/comparacion_R2_R4.png` |
| Figura 5 (Anexo A). Perfiles espacio-temporales de eje largo | 25 | `outputs/comparacion/fs_0007_1_5T/perfiles_R2_R4.png` |

### Resultados complementarios del notebook

El notebook también genera las siguientes visualizaciones y resultados intermedios, que permiten examinar las distintas etapas de la reconstrucción.

| Resultado | Sección de `main.ipynb` | Archivo de salida |
| --- | --- | --- |
| Cine de referencia RSS | 5 | `outputs/cines/referencia_rss.html` |
| Referencia y cobertura original | 6 | `outputs/stage1/referencia_ocmr.png` |
| Máscaras fijas y variables para R = 2 y R = 4 | 9 | `outputs/cines/mascaras_R2.html`, `outputs/cines/mascaras_R4.html` |
| Comparación de reconstrucciones adjuntas | 14 | `outputs/figuras/adjunta_R2.png` |
| Comparación de referencia, zero-filling y CS | 20 | `outputs/figuras/comparacion_R2.png` |
| Tabla de PSNR y SSIM del caso inicial | 21 | `outputs/tablas/metricas_R2.csv`, `outputs/tablas/metricas_R2.md` |
| ROI de evaluación | 21 | `outputs/figuras/roi_R2.png` |
| Perfiles espacio-temporales del caso inicial | 22 | `outputs/figuras/perfiles_R2.png` |
| Cines de zero-filling fijo y variable | 23 | `outputs/cines/zero_filling_fijo.html`, `outputs/cines/zero_filling_variable.html` |
| Cines de CS fijo y variable | 23 | `outputs/cines/cs_fista_fijo.html`, `outputs/cines/cs_fista_variable.html` |

### Verificaciones y parámetros

Todas las rutas son relativas a la raíz del repositorio. `<serie>` corresponde a `fs_0009_1_5T` o `fs_0007_1_5T`.

- Verificación de Fourier: `outputs/stage1/verificacion_etapa1.json`.
- Parámetros e historiales de FISTA: `outputs/comparacion/<serie>/R2/parametros.json` y `outputs/comparacion/<serie>/R4/parametros.json`.
- Escala compartida de los mapas de error: `outputs/comparacion/escala_error.json`.
