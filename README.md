# parcial2
🧠 README.md – Proyecto ETL y Análisis de Datos
📊 Proyecto ETL + EDA en Python
Autor: Tu nombre aquí
Fecha: Octubre 2025
Materia: Ingeniería de Datos / Python para Análisis
📌 Objetivo del Proyecto

El objetivo de este proyecto es construir un pipeline ETL (Extract, Transform, Load) que permita procesar datos desde archivos CSV hasta una base de datos SQLite, asegurando limpieza, consistencia y análisis visual.

Además, se desarrolla un análisis exploratorio de datos (EDA) con al menos cinco visualizaciones para entender mejor el comportamiento de la información.

⚙️ Estructura del Proyecto
parcial2/
│
├── src/
│   ├── __init__.py
│   ├── run_etl.py              # Script principal que ejecuta todo el ETL
│   │
│   ├── config/                 # Configuración de rutas y base de datos
│   │   ├── __init__.py
│   │   └── config.py
│   │
│   ├── extract/                # Módulo de extracción de datos
│   │   ├── __init__.py
│   │   └── extract.py
│   │
│   ├── transform/              # Módulo de limpieza y transformación
│   │   ├── __init__.py
│   │   └── transform.py
│   │
│   ├── load/                   # Módulo de carga de datos limpios
│   │   ├── __init__.py
│   │   └── load.py
│   │
│   └── analist/                # Módulo de análisis exploratorio
│       ├── __init__.py
│       └── analist.py
│
├── data/
│   ├── raw/                    # Archivos de entrada (CSV originales)
│   ├── clean/                  # Archivos limpios exportados por el ETL
│   └── outputs/                # Gráficos y resultados EDA
│
├── README.md
└── requirements.txt

🧩 1. Extract – Extracción de Datos

El módulo extract.py lee los archivos CSV desde la carpeta data/raw, verifica sus columnas, tipos de datos y estructura general.
Usa pandas para importar y explorar los datos.

df_raw = pd.read_csv("data/raw/stock_senti_analysis.csv")
print(df_raw.info())


Se valida:

Presencia de nulos

Tipos de columnas (fechas, strings, numéricos)

Duplicados

🧪 2. Transform – Limpieza y Transformación

El módulo transform.py aplica las transformaciones necesarias:

Conversión de fechas (pd.to_datetime)

Eliminación de nulos y duplicados

Normalización de texto (minúsculas, espacios)

Conversión de tipos numéricos

Creación de nuevas columnas si es necesario

Ejemplo:

df['date'] = pd.to_datetime(df['date'])
df = df.drop_duplicates()
df = df.fillna({'sentiment': 'neutral'})

💾 3. Load – Carga de Datos

El módulo load.py guarda el dataset limpio en tres formatos distintos:

CSV limpio: data/clean/data_clean.csv

Parquet: data/clean/data_clean.parquet

Base de datos SQLite: conexión mediante SQLAlchemy

engine = create_engine("sqlite:///data/clean/database.db")
df.to_sql("clean_data", engine, if_exists="replace", index=False)

📈 4. Analist – Análisis Exploratorio de Datos (EDA)

El módulo analist.py genera mínimo 5 gráficas originales, utilizando matplotlib o seaborn.

Ejemplos de visualizaciones:

Conteo de registros por categoría de sentimiento

Evolución temporal del sentimiento medio

Histograma de valores de sentimiento

Comparación entre variables (scatter plot)

Gráfico de barras de los valores más frecuentes

Las gráficas se guardan automáticamente en data/outputs/.

🚀 Ejecución del Proyecto
1️⃣ Instalar dependencias

Crea tu entorno virtual y ejecuta:

pip install -r requirements.txt


Contenido recomendado de requirements.txt:

pandas
numpy
matplotlib
seaborn
sqlalchemy

2️⃣ Ejecutar el ETL completo

Desde la raíz del proyecto:

python -m src.run_etl


Esto ejecutará las 3 fases:

Extract: lee los datos desde data/raw/

Transform: limpia y formatea el DataFrame

Load: guarda los resultados en CSV, Parquet y SQLite

3️⃣ Ejecutar el análisis exploratorio

Después de limpiar los datos, genera las gráficas:

python -m src.analist.analist


Los resultados se guardarán en la carpeta data/outputs/.

🗄️ Base de Datos

El proyecto usa SQLite como motor local.
El archivo se crea automáticamente en data/clean/database.db.

Tabla generada:

clean_data
Contiene los datos ya transformados y listos para análisis o consumo.

🔄 Ramas de GitHub

Se recomienda mantener la siguiente estructura:

Rama	Descripción
main	Versión estable y funcional del proyecto
develop	Cambios en desarrollo y pruebas
feature/*	Nuevas funcionalidades o mejoras específicas

💡 Realiza al menos 5 commits significativos con mensajes claros:

feat: agrega módulo de extracción

fix: corrige tipos de fecha

feat: genera visualizaciones EDA

refactor: optimiza transformaciones

docs: agrega README detallado

📊 Resultados Esperados

Dataset limpio, consistente y sin errores.

Base de datos SQLite funcional.

5 visualizaciones de análisis exploratorio que describan las principales tendencias.

Repositorio bien documentado con estructura profesional.

📚 Tecnologías Utilizadas

Python 3.10+

Pandas

NumPy

Matplotlib / Seaborn

SQLAlchemy

Jupyter Notebook (opcional para visualización)

✨ Conclusión

Este proyecto demuestra el flujo completo de un pipeline ETL real:
desde la extracción de datos crudos hasta su carga en una base estructurada
y el análisis exploratorio visual que apoya la toma de decisiones basada en datos.