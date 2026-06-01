# Laboratorio 7 — Parte B: Reglas de Asociación

---
## Nota sobre la visualización en GitHub

Actualmente, GitHub presenta un problema que impide la correcta visualización de los Jupyter Notebooks (`.ipynb`). Si el contenido del notebook no se carga o muestra un error, se puede visualizar localmente.

Para más detalles sobre el problema: [Discusión en GitHub Community](https://github.com/orgs/community/discussions/197350)

*Por si no se logra observar ello, pero si funciona localmente.*
---

## Descripción

Este repositorio contiene la implementación en Python del Laboratorio 7 sobre
Reglas de Asociación. Se aplican los algoritmos Apriori y FP-Growth sobre el
dataset Online Retail (UCI/Kaggle) para descubrir patrones de compra conjunta,
comparar tiempos de ejecución y extraer reglas accionables en lenguaje de negocio.

---

## Estructura del repositorio

```
dir/
│
├── datasets/
│   └── Online_Retail.csv          # Dataset original (ver sección Datos)
│
├── lab7.ipynb   # Notebook principal
│
└── README.md                      # Este archivo
```

---

## Requisitos

### Python

Se requiere **Python 3.9 o superior** para usar la sintaxis de tipos built-in
(`list[float]`) sin importar `List` de `typing`.

Verificar versión instalada:

```bash
python --version
```

### Entorno virtual (recomendado)

Se recomienda crear un entorno virtual para aislar las dependencias del proyecto
y evitar conflictos con otras instalaciones de Python.

**Crear y activar el entorno:**

```bash
# Crear el entorno dentro del proyecto
python -m venv .venv

# Activar en Windows (PowerShell)
.venv\Scripts\Activate.ps1

# Activar en Windows (CMD)
.venv\Scripts\activate.bat

# Activar en Linux / macOS
source .venv/bin/activate
```

El prompt del terminal cambiará a `(.venv)` cuando el entorno esté activo.
Todas las instalaciones de `pip` que se hagan a partir de ese momento quedarán
aisladas dentro de `.venv/` y no afectarán al Python global del sistema.

Para desactivar el entorno al terminar:

```bash
deactivate
```

> **Nota:** la carpeta `.venv/` no debe subirse al repositorio. Si se usa Git,
> agregar `.venv/` al archivo `.gitignore`.

---

### Alternativa: abrir desde VSCode

Si se prefiere trabajar con Visual Studio Code en lugar de la terminal:

1. Abrir la carpeta del proyecto en VSCode (`File → Open Folder`).
2. Instalar la extensión **Python** y la extensión **Jupyter** desde el
   Marketplace si aún no están instaladas.
3. Abrir el archivo `lab7.ipynb`.
4. En la esquina superior derecha del notebook, hacer clic en **Select Kernel**
   y elegir el intérprete del entorno `.venv` creado anteriormente
   (aparece como `Python 3.x.x ('.venv')`).
5. Ejecutar todas las celdas con **Run All** (ícono ▶▶ en la barra del notebook)
   o con el atajo `Ctrl+Alt+R`.

VSCode detecta automáticamente el `.venv` del directorio si fue creado con
`python -m venv .venv` dentro de la misma carpeta del proyecto.

---

### Dependencias

Con el entorno virtual activado, instalar todas las librerías con:

```bash
pip install pandas numpy matplotlib seaborn mlxtend jupyter
```

Versiones usadas durante el experimento:

| Librería    | Versión recomendada |
|:------------|:-------------------:|
| pandas      | ≥ 1.5               |
| numpy       | ≥ 1.23              |
| matplotlib  | ≥ 3.6               |
| seaborn     | ≥ 0.12              |
| mlxtend     | ≥ 0.21              |
| jupyter     | ≥ 1.0               |

---

## Datos

El dataset **Online Retail** está disponible en Kaggle.

- **Fuente Kaggle:** https://www.kaggle.com/datasets/tunguz/online-retail

Una vez descargado, colocar el archivo con el nombre exacto `Online_Retail.csv`
dentro de la carpeta `datasets/` en el mismo directorio que el notebook:

```
dir/
└── datasets/
    └── Online_Retail.csv
```

El notebook lee el archivo con la ruta relativa `./datasets/Online_Retail.csv`.
Si se cambia la ubicación del archivo, actualizar esa ruta en la celda de carga
(sección 2 del notebook).

**Características del dataset original:**

| Atributo | Valor |
|:---------|:-----:|
| Filas    | 541,909 |
| Columnas | 8 |
| Codificación | ISO-8859-1 |
| Período  | 01/12/2010 — 09/12/2011 |

---

## Pasos para reproducir el experimento

### 1. Clonar o descargar el repositorio

```bash
git clone https://github.com/jeanpzh/S7_Reglas_Asociacion.git
cd lab7-parte-b
```

### 2. Instalar dependencias

```bash
pip install pandas numpy matplotlib seaborn mlxtend jupyter
```

### 3. Colocar el dataset

Descargar `Online_Retail.csv` y ubicarlo en `./datasets/Online_Retail.csv`.

### 4. Abrir el notebook

```bash
jupyter notebook lab7.ipynb
```

O con JupyterLab:

```bash
jupyter lab lab7.ipynb
```

### 5. Ejecutar todas las celdas en orden

Desde el menú de Jupyter: **Kernel → Restart & Run All**

Esto ejecuta las siguientes etapas en secuencia:

| Sección | Descripción |
|:--------|:------------|
| 1 | Importación de librerías y configuración de pandas |
| 2 | Carga del CSV, limpieza y agrupación por `InvoiceNo` |
| 3 | Codificación con `TransactionEncoder` → matriz booleana (20,136 × 4,060) |
| 4 | Entrenamiento de Apriori y FP-Growth con `min_support = 0.02`; comparación de tiempos |
| 5 | Barrido de parámetros: 3 soportes × 2 confianzas; gráfico de barras |
| 6 | Reglas finales, Top 10 por lift, scatter plot e interpretación de negocio |

---

## Parámetros principales

Los valores clave del experimento están definidos como variables al inicio de
cada sección para facilitar su modificación:

| Variable | Valor usado | Sección |
|:---------|:-----------:|:-------:|
| `MIN_SUPPORT_BASE` | `0.02` | 4 — comparación de algoritmos |
| `supports` | `[0.02, 0.03, 0.04]` | 5 — barrido |
| `confidences` | `[0.50, 0.60]` | 5 — barrido |
| `MIN_SUPPORT_FINAL` | `0.02` | 6 — evaluación final |
| `MIN_CONFIDENCE_FINAL` | `0.50` | 6 — evaluación final |

Para explorar otros umbrales, modificar estas variables y ejecutar las celdas
correspondientes nuevamente.

---

## Advertencia sobre tiempos de ejecución

La sección 4 ejecuta Apriori y FP-Growth de forma secuencial sobre la matriz
completa. Los tiempos registrados durante el experimento fueron:

| Algoritmo | Tiempo (s) | Itemsets frecuentes |
|:----------|:----------:|:-------------------:|
| Apriori   | 30.4346    | 376 |
| FP-Growth | 13.7117    | 376 |

Estos tiempos pueden variar según el hardware disponible. En equipos con menos
de 8 GB de RAM o procesadores de gama baja, se recomienda subir `MIN_SUPPORT_BASE`
a `0.03` o `0.04` para reducir el tiempo de cómputo de Apriori.


