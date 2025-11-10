# Dashboard universitario — Admisiones, Retención y Satisfacción

**Autor:** Jhonatan Monterroza De Jesús Carreño  
**Curso:** Minería de Datos — Universidad de la Costa (CUC)

Este repositorio entrega un **dashboard en Streamlit** (`app.py`) para analizar indicadores académicos anuales: matrícula, retención y satisfacción estudiantil. El EDA se documenta en `EDA_colab.ipynb` como apoyo, pero el foco de la entrega es la **aplicación**.

---

## Estructura
```
app.py
requirements.txt
README.md
EDA_colab(3).ipynb
data/
  └─ university_student_data.csv
```

---

## Datos que usa la app
La aplicación trabaja con un archivo CSV llamado `university_student_data.csv`. Lee primero desde la raíz del proyecto y, si no está, desde `data/`. Si no encuentra el archivo, permite cargarlo desde la interfaz.

**Columnas utilizadas por el script:**
- `Year`
- `Enrolled`
- `Retention Rate (%)`
- `Student Satisfaction (%)`
- `Term` (valores: Spring/Fall)

El script limpia nombres de columnas y convierte tipos a numéricos cuando corresponde.

---

## Funcionalidad principal (app.py)
**Controles de la interfaz:**
- `Visualization mode`: *Cumulative up to year* | *Only selected year*
- `Select year` (slider)
- `Show grid` (checkbox)
- `Primary color` (color picker)

**Indicadores (KPIs):**
- `Enrolled` total
- `Weighted retention` (promedio ponderado por `Enrolled`)
- `Weighted satisfaction` (promedio ponderado por `Enrolled`)

**Gráficas:**
1. **Weighted retention by year** (línea)
2. **Weighted satisfaction by year** (barras)
3. **Weighted retention: Spring vs Fall** (donut)

**Tablas:**
- **📈 Displayed data**: resumen por año con retención y satisfacción ponderadas.
- **📚 Full data**: subconjunto de datos que alimenta las visualizaciones.

---

## Ejecución
Instalar dependencias y correr Streamlit:
```bash
pip install -r requirements.txt
streamlit run app.py
```

**requirements.txt:**
```
streamlit
pandas
matplotlib
numpy
```

---

## Enlaces de entrega
- **Repositorio GitHub:** https://github.com/JhonatanMonterroza0008/jhonatan_Monterroza_actividad-mineriadedatos/blob/main/app.py
- **App en Streamlit Cloud:** https://jhonatanmonterrozaactividad-mineriadedatos2-apa4hrzbcuyvnaojk7.streamlit.app/

---
