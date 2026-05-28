# Data Engineering Checklist para Explotación BI

## 1. Entender el negocio
- Definir KPIs
- Identificar granularidad
- Entender dimensiones y jerarquías
- Detectar reglas de negocio
- Identificar escenarios y comparativas

---

## 2. Analizar fuentes
- Identificar sistemas origen
- Validar accesos
- Revisar schema
- Detectar incrementalidad
- Revisar volumen y frecuencia
- Evaluar calidad de datos

### Script base — Análisis inicial schema

```python
import polars as pl

# Load
_df = pl.read_csv("data.csv")

# Schema
print(_df.schema)

# Shape
print(_df.shape)

# Preview
print(_df.head())
```

---

## 3. Data Profiling y Calidad
- Analizar tipos de datos
- Detectar nulls/vacíos
- Detectar duplicados
- Revisar cardinalidad
- Detectar outliers
- Revisar formatos inconsistentes
- Validar claves primarias
- Validar integridad referencial
- Detectar columnas inútiles
- Detectar cambios históricos de schema

### Script base — Data profiling

```python
import polars as pl

_df = pl.read_csv("data.csv")

# Nulls
nulls = _df.null_count()
print(nulls)

# Duplicados
print(_df.is_duplicated().sum())

# Cardinalidad
cardinality = _df.select([
    pl.col(c).n_unique().alias(c)
    for c in _df.columns
])
print(cardinality)

# Estadísticas
print(_df.describe())
```

### Script base — Calidad de datos

```python
# Rows con nulls críticos
critical_cols = ["id", "date", "amount"]

bad_rows = _df.filter(
    pl.any_horizontal([
        pl.col(c).is_null()
        for c in critical_cols
    ])
)

print(bad_rows)
```

---

## 4. Estandarización y Limpieza
- Normalizar nombres de columnas
- Homogeneizar formatos fecha/hora
- Homogeneizar monedas y unidades
- Estandarizar texto (trim, upper/lower)
- Corregir encoding/caracteres especiales
- Eliminar columnas innecesarias
- Resolver duplicados
- Gestionar nulls
- Crear claves surrogate si aplica
- Estandarizar catálogos y códigos

### Script base — Limpieza estándar

```python
import polars as pl

_df = pl.read_csv("data.csv")

# Column names
_df.columns = [
    c.lower().strip().replace(" ", "_")
    for c in _df.columns
]

# Text normalization
_df = _df.with_columns([
    pl.col("customer")
      .str.strip_chars()
      .str.to_uppercase()
])

# Date casting
_df = _df.with_columns([
    pl.col("date").str.strptime(pl.Date, "%Y-%m-%d")
])

# Null handling
_df = _df.fill_null(0)

# Remove duplicates
_df = _df.unique()

# Remove unnecessary cols
_df = _df.drop(["unnamed_column"])
```

---

## 5. Diseñar arquitectura
- Definir Medallion (Bronze/Silver/Gold)
- Definir naming conventions
- Separar raw vs business logic
- Diseñar particionado
- Definir estrategia de refresh

---

## 6. Bronze Layer
- Ingesta raw sin lógica
- Mantener trazabilidad
- Añadir metadata técnica
- Evitar transformaciones complejas

---

## 7. Silver Layer
- Limpieza
- Normalización
- Tipado
- Deduplicación
- Standardización de claves
- Validaciones de calidad

---

## 8. Gold Layer
- Crear star schema
- Definir facts y dimensions
- Crear dimensiones conformadas
- Resolver granularidad
- Crear tablas agregadas si hace falta
- Evitar joins ambiguos

---

## 9. Semantic Model
- Relaciones 1:N
- Measures centralizadas
- Calculation groups
- Perspectives
- Naming funcional
- Evitar lógica en reportes

---

## 10. Performance
- Incremental refresh
- Particiones
- Aggregations
- Optimizar cardinalidad
- Evitar columnas innecesarias
- Medir tiempos de refresh

---

## 11. Seguridad y gobernanza
- RLS
- Ownership
- Lineage
- Documentación
- Control de cambios
- Ambientes Dev/Test/Prod

---

## 12. Reporting
- Thin reports
- Reutilizar semantic model
- Evitar datasets duplicados
- Validar KPIs con negocio
- Monitorizar uso y performance

---

# Regla general

- Transformación pesada → Gold
- Métricas → Semantic Model
- Visualización → Report
- Nunca lógica compleja en Power BI report
- Siempre mantener single source of truth

