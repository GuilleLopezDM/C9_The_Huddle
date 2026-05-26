# Challenge 9: Product Activity Analytics

## Escenario y Reto

El sistema ya corre en produccion: usuarios crean posts, reciben votos e interactuan. Pero el tablero no cierra: metricas inconsistentes, planes que no rinden como esperabas y actividad concentrada en pocos usuarios.

> "Construir sistemas es solo la mitad del trabajo. Entender lo que producen es la otra mitad."

Tu mision no es "hacer graficos". Tu mision es hacer que los datos sean confiables y extraer senales para decisiones reales.

## Tu Mision

Recibiras un dataset de actividad: `product_activity.csv`.

Debes:

- Entender la estructura y la unidad de analisis.
- Detectar y medir inconsistencias.
- Limpiar con criterio, no con perfeccion.
- Calcular metricas descriptivas y segmentaciones.
- Visualizar y concluir con evidencia.

No es Data Science avanzada. Es pensamiento estructurado aplicado a datos reales.

## Dataset

Archivo unico: `product_activity.csv`

Cada fila representa actividad asociada a un post, es decir, un evento.

Campos importantes:

- `votes_received`: engagement del post.
- `user_total_posts`: atributo del usuario repetido en multiples filas. Ojo con sesgos.

### Columnas Principales

- `user_id`
- `created_at` (signup)
- `country`
- `plan_type` (`free`, `pro`, `enterprise`, con datos sucios)
- `user_age`
- `post_id`
- `post_category` (con typos)
- `post_created_at`
- `votes_received`
- `user_total_posts`
- `days_since_signup` (columna derivada; no confiar ciegamente)
- `device_type` (`web`, `mobile`, `desktop`)

## Reglas Obligatorias del Challenge

### 1. Exploracion Inicial: Medir Antes de Limpiar

Mostrar en el notebook:

- `head()`
- `info()`
- `describe()`
- Conteo de nulos.
- Conteo de duplicados exactos.
- Valores unicos y frecuencias de:
  - `plan_type`
  - `post_category`
  - `device_type`
- Chequeos logicos:
  - Cuantos posts ocurren antes del signup.
  - Cuantos `days_since_signup` son inconsistentes.

### 2. Limpieza Basica con Criterio

#### Normalizacion Canonica

Mapear variantes a diccionarios fijos:

- `plan_type`: `free`, `pro`, `enterprise`
- `device_type`: `web`, `mobile`, `desktop`
- `post_category`: `tech`, `life`, `sports`, `science`, `finance`, `gaming`, `music`, `health`, `education`, `travel`

#### Fechas

- Convertir fechas a `datetime`.
- Reportar valores no parseables.

#### Recalculo Obligado

Crear la columna:

```text
days_since_signup_calc = post_created_at - created_at
```

Comparar esta columna con `days_since_signup` original y usar la version calculada para el analisis.

#### Quarantine

Separar en un DataFrame aparte las filas con errores duros:

- `post_created_at < created_at`
- Fechas no parseables.
- Valores fuera de diccionario.

Ese DataFrame debe incluir una columna `reason_code`.

## Data Quality Report

Presentar un resumen con:

- Filas RAW vs CORE (clean).
- Porcentaje de quarantine.
- Duplicados removidos.
- Porcentaje de mismatches en fechas.

## Metricas y Analisis

### 4.1 Distribuciones: Volumen

Calcular:

- Usuarios unicos por plan.
- Actividad, medida como numero de posts, por:
  - Pais
  - Categoria
  - Dispositivo

### 4.2 Engagement: Votos

Calcular:

- Votos por plan:
  - Media
  - Mediana
  - Percentiles
- Votos por:
  - Pais
  - Categoria
  - Dispositivo

### 4.3 Promedios e Interpretacion

Calcular:

- Promedio de votos por plan.
- Posts por usuario.

Explicar obligatoriamente:

- Que significa la unidad de analisis.
- Que sesgos pueden existir, especialmente por outliers.

### 4.4 Evento vs Usuario

Calcular:

- Promedio de votos por fila.
- Promedio de votos agrupado por usuario.

Explicar por que estos resultados difieren.

## Concentracion y Temporalidad

### Concentracion

Responder:

- Que porcentaje de posts viene del top 1% de usuarios.
- Que porcentaje de votos viene del top 1% de usuarios.

### Tendencia

Analizar:

- Actividad por semana o mes.
- Engagement por semana o mes.

## Product Decisions

### Preguntas

Responder con evidencia:

- Que segmento priorizarias y por que.
- Que parte del tablero "mentia" antes de limpiar.
- Que nuevo dato agregarias al tracking.

### Acciones

Proponer 2 acciones concretas:

- Cada accion debe estar respaldada por una tabla o grafico.
- Mencionar las limitaciones del dataset.

## Entregables Obligatorios

Un unico Jupyter Notebook ordenado con:

- Exploracion y limpieza:
  - Quarantine.
  - Recalculo de fechas.
- Data Quality Report.
- Metricas, visualizacion y segmentacion.
- Product Decisions y conclusiones.

Ademas, exportar los siguientes archivos:

- `clean_product_activity.csv`: dataset core.
- `quarantine_product_activity.csv`: filas excluidas con motivo.
- `metrics_summary.csv`: tabla de metricas principales.
