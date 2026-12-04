# Reconstrucción acelerada de MRI cine cardíaca

**IBM2101 — Imágenes Biomédicas**  
Saba Gacitúa Vergara, Constanza Montti Alvear y Catalina Rivas Barraza.

Se comparan máscaras cartesianas fijas y variables en el tiempo mediante reconstrucción adjunta (zero-filling) y Compressed Sensing con FISTA y Fourier temporal. Se utilizan dos series de OCMR y factores de aceleración R = 2 y R = 4.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/constanzamontti/IBM2101-MRI/blob/entrega-final/main.ipynb)

**Repositorio público:** (https://github.com/constanzamontti/IBM2101-MRI) 
**Enlace Open in Colab:** https://colab.research.google.com/github/constanzamontti/IBM2101-MRI/blob/entrega-final/main.ipynb 
**Versión de publicación:** `entrega-final`.  
**Validación completa en una sesión nueva de Google Colab:** PENDIENTE.

## Ejecución

Se ejecuta `main.ipynb` desde el inicio mediante **Entorno de ejecución → Ejecutar todas / Runtime → Run all**, en un entorno gratuito de Google Colab con CPU. Una ejecución local completa tomó aproximadamente 15 minutos; se estima un tiempo de 15–20 minutos, más la descarga inicial, sujeto al equipo disponible.

La celda de configuración prepara las rutas automáticamente. Cuando se complete el campo `REPOSITORIO_GITHUB` con la URL pública real, la ejecución en Colab clonará la versión `entrega-final` y comprobará su revisión. El enlace de Colab se construye a partir de esa URL y de `main.ipynb`. Hasta la publicación, los campos permanecen identificados como pendientes; el notebook conserva la descarga directa de los datos de OCMR.

Las dependencias necesarias se instalan automáticamente si no están disponibles. La ejecución no requiere montar Google Drive, cargar datos a mano ni ingresar credenciales. Para ejecución local, las dependencias también se pueden instalar con:

```bash
python -m pip install -r requirements.txt
```

## Datos y comparación

Se utilizan las series `fs_0009_1_5T.h5`, de eje corto, y `fs_0007_1_5T.h5`, de eje largo. Ambas contienen 18 bobinas y 144 líneas adquiridas por fotograma; presentan 22 y 23 fotogramas, respectivamente. El notebook descarga aproximadamente 346 MiB, verifica los archivos y los almacena en `data/`.

Los datos provienen de [OCMR, Chen et al. (2020)](https://arxiv.org/abs/2008.03410), bajo licencia [CC BY-NC 4.0, según el registro oficial](https://registry.opendata.aws/ocmr_data/).

Con R = 2 se conservan 72 líneas por fotograma y con R = 4, 36, incluyendo las mismas 24 líneas centrales. Se mantienen los mapas y parámetros de reconstrucción de cada serie y se ejecutan 40 iteraciones de FISTA. Se evalúan PSNR y SSIM en una ROI cardíaca, respecto de los datos completos combinados mediante sensibilidades, con media y desviación estándar entre fotogramas.

## Estimación de sensibilidades

Se promedia temporalmente el espacio k, se selecciona una región central de 48 × 24 muestras y se aplica una ventana de Hann. Mediante IFFT se obtienen imágenes de baja resolución, que se dividen por la RSS de las bobinas para estimar sus sensibilidades relativas.

El promedio temporal se apoya en [OCMR, sección 2.2](https://arxiv.org/html/2008.03410), bajo la condición de disponer de una región completamente muestreada. Aquí, las 24 líneas centrales están disponibles en todos los fotogramas y patrones.

El suavizado con Hann y la normalización por RSS tienen un precedente en [Maier et al. (2021), sección 2.6, implementación Python](https://arxiv.org/html/2008.04308). Se conservan bajas frecuencias para obtener perfiles suaves y se reduce aproximadamente la contribución anatómica común mediante la normalización.

El tamaño 48 × 24 y el umbral de 0,1 % del máximo son elecciones de esta implementación. El umbral evita divisiones por señal cercana a cero. Los mapas son aproximados y se consideran constantes durante el cine.

## Mapas de error

La sección 26 calcula la diferencia absoluta entre la magnitud de cada reconstrucción y la referencia por sensibilidades de los datos completos. Se evalúan ambas series, métodos, patrones y aceleraciones. Se utiliza una única escala de color, determinada por el máximo error entre todos los casos y fotogramas.

Estos mapas permiten localizar diferencias que no se distinguen mediante una métrica global. Su uso para estudiar errores locales en cine cardíaco aparece en [Wissmann et al. (2014), MRXCAT](https://doi.org/10.1186/s12968-014-0063-3). Aquí se expresan como diferencias absolutas en unidades arbitrarias de intensidad; no se introduce una normalización adicional.

## Estructura del repositorio

```text
.
├── main.ipynb             Desarrollo y ejecución de los experimentos
├── README.md             Descripción, ejecución y correspondencia de resultados
├── read_ocmr.py          Lector oficial de OCMR
├── requirements.txt      Dependencias de Python
├── data/                 Datos descargados automáticamente; no se versionan
└── outputs/              Resultados generados automáticamente
    ├── stage1/           Referencia y comprobaciones de Fourier
    ├── figuras/          Comparaciones y ROI del caso inicial
    ├── tablas/           Métricas del caso inicial
    ├── cines/            Cines y máscaras animadas en HTML
    └── comparacion/      Resultados de ambas series y aceleraciones
```

## Implementación y bibliotecas

El método se desarrolla en el notebook. La lectura utiliza el [lector oficial de OCMR](https://github.com/MRIOSU/OCMR/tree/master/Python), conservando su atribución. Las transformadas espaciales se apoyan en ISMRMRD Python Tools y las métricas en scikit-image.

| Funciones implementadas en el notebook | Propósito |
| --- | --- |
| `descargar`, `leer_datos` | Descargar y verificar los archivos; organizar sus datos y parámetros. |
| `reconstruir_referencia` | Reconstruir las bobinas mediante IFFT, combinar por RSS y ajustar el FOV. |
| `generar_mascaras`, `obtener_mascaras` | Generar y reutilizar los patrones fijo y variable para R = 2 y R = 4. |
| `estimar_sensibilidades` | Obtener mapas aproximados desde la calibración central y normalización RSS. |
| `adquirir_multibobina`, `aplicar_adjunto` | Aplicar el operador de adquisición y su adjunto. |
| `fourier_temporal`, `inversa_fourier_temporal`, `proximal_fourier_temporal` | Implementar la transformación y el proximal de la regularización temporal. |
| `obtener_parametros_cs`, `reconstruir_cs_fista`, `reconstruir_caso` | Establecer los parámetros existentes y ejecutar FISTA en cada caso. |
| `evaluar_reconstrucciones` | Calcular PSNR y SSIM respecto de la referencia en la ROI. |
| `mostrar_mascaras`, `reproducir_cine`, `guardar_cine` | Visualizar los patrones y cines, y exportar las animaciones. |

| Biblioteca pública | Uso |
| --- | --- |
| NumPy | Arreglos complejos y cálculo numérico, incluida la Fourier temporal. |
| ISMRMRD Python Tools | Transformadas espaciales de Fourier. |
| h5py | Acceso a los archivos HDF5. |
| ismrmrd | Lectura de adquisiciones y parámetros ISMRMRD. |
| Matplotlib | Figuras y animaciones. |
| scikit-image | PSNR y SSIM. |
| IPython | Visualización de tablas y animaciones dentro del notebook. |
| Biblioteca estándar de Python | Descarga, verificación SHA-256, rutas, CSV, JSON y clonación del repositorio. |

FISTA se basa en Beck y Teboulle (2009), [DOI: 10.1137/080716542](https://doi.org/10.1137/080716542). Se utilizó Codex como apoyo para la adaptación, revisión y documentación del código.

## Correspondencia de resultados

La numeración de figuras y tablas del informe permanece pendiente. La tabla identifica cada resultado por su contenido y por la sección que lo genera; todas las rutas son relativas a la raíz del repositorio. `<serie>` corresponde a `fs_0009_1_5T` o `fs_0007_1_5T`.

| Resultado del informe: numeración pendiente | Sección de `main.ipynb` | Archivo de salida |
| --- | --- | --- |
| Cine de referencia RSS | 5 | `outputs/cines/referencia_rss.html` |
| Referencia y cobertura original | 6 | `outputs/stage1/referencia_ocmr.png` |
| Máscaras fijas y variables para R = 2 y R = 4 | 9 | `outputs/cines/mascaras_R2.html`, `outputs/cines/mascaras_R4.html` |
| Comparación de reconstrucciones adjuntas | 14 | `outputs/figuras/adjunta_R2.png` |
| Comparación de referencia, zero-filling y CS | 20 | `outputs/figuras/comparacion_R2.png` |
| Tabla de PSNR y SSIM del caso inicial | 21 | `outputs/tablas/metricas_R2.csv`, `outputs/tablas/metricas_R2.md` |
| ROI de evaluación | 21 | `outputs/figuras/roi_R2.png` |
| Perfiles del caso inicial | 22 | `outputs/figuras/perfiles_R2.png` |
| Cines de zero-filling fijo y variable | 23 | `outputs/cines/zero_filling_fijo.html`, `outputs/cines/zero_filling_variable.html` |
| Cines de CS fijo y variable | 23 | `outputs/cines/cs_fista_fijo.html`, `outputs/cines/cs_fista_variable.html` |
| Tabla de métricas de los cuatro casos | 25 | `outputs/comparacion/metricas.csv`, `outputs/comparacion/metricas.md` |
| Comparaciones de ambas aceleraciones | 25 | `outputs/comparacion/<serie>/comparacion_R2_R4.png` |
| Perfiles de ambas aceleraciones | 25 | `outputs/comparacion/<serie>/perfiles_R2_R4.png` |
| Mapas de error con escala común | 26 | `outputs/comparacion/<serie>/errores_R2_R4.png` |

La verificación de Fourier se registra en `outputs/stage1/verificacion_etapa1.json`. Los parámetros e historiales se guardan en `outputs/comparacion/<serie>/R2/parametros.json` y `R4/parametros.json`. La escala compartida de error se registra en `outputs/comparacion/escala_error.json`.
