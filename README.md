# Análisis de uso de clientes – ConnectaTel

Análisis exploratorio del uso de llamadas y mensajes de los clientes de ConnectaTel, una empresa de telecomunicaciones con operaciones en México y Colombia (datos hasta 2024). Proyecto del Sprint 6 del bootcamp de Análisis de Datos de TripleTen.

## Objetivo

Entender cómo usan los clientes los servicios móviles, detectar comportamientos atípicos y segmentar a los clientes por edad y nivel de uso, para proponer mejoras a la oferta de planes.

## Datasets

| Archivo | Contenido |
|---|---|
| `plans.csv` | Planes Basico y Premium: precio, minutos, mensajes y GB incluidos, costo por excedente |
| `users_latam.csv` | 4,000 clientes: edad, ciudad, fecha de registro, plan y fecha de baja (churn) |
| `usage.csv` | 40,000 eventos de 2024: tipo (llamada o mensaje), fecha, duración y longitud |

## Etapas del análisis

1. **Carga y exploración**: estructura, tipos de datos y vista previa.
2. **Calidad de datos**: nulos, sentinels (`age = -999`, `city = "?"`) y fechas imposibles (registros en 2026).
3. **Limpieza**: mediana para la edad, `NA` para ciudad y fechas fuera de rango; nulos de `duration` y `length` tratados como MAR.
4. **Estadísticas por usuario**: total de mensajes, llamadas y minutos en 2024.
5. **Distribuciones y outliers**: histogramas por plan, boxplots y límites con el método IQR.
6. **Segmentación**: grupos por nivel de uso (bajo, medio, alto) y por edad (joven, adulto, adulto mayor).
7. **Insight ejecutivo**: conclusiones y recomendaciones comerciales.

## Hallazgos principales

- El 73.6 % de los clientes tiene uso medio, el 19.5 % uso bajo y el 7 % uso alto.
- La edad y el plan casi no cambian el comportamiento: Basico y Premium usan lo mismo, aunque Premium cuesta más del doble.
- El uso real está muy por debajo de lo que incluyen los planes.
- Los clientes de alto uso tienen la tasa de baja más alta (14 % frente a ~11.5 %).

## Cómo ejecutarlo

1. Clona el repositorio o descarga el notebook.
2. Ábrelo en Google Colab (**File → Upload notebook**) o en Jupyter.
3. Sube los tres CSV y ajusta las rutas de `pd.read_csv()` si no están en `/datasets/`.
4. Ejecuta todas las celdas en orden (**Runtime → Run all**).

Requisitos: Python 3, `pandas`, `numpy`, `matplotlib` y `seaborn`.

## Estructura

```
├── README.md                    descripción del proyecto
└── connectatel_analysis.ipynb   notebook con todo el análisis
```
