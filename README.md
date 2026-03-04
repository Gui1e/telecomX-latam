# 📡 TelecomX Latam — Análisis de Evasión de Clientes (Churn)

Proyecto de análisis de datos desarrollado como parte del **Challenge 2 de Data Science** de Alura Latam. El objetivo es identificar patrones de evasión de clientes (*churn*) en una empresa de telecomunicaciones, a partir del procesamiento y análisis de más de **7,000 registros de clientes**.

---

## 🎯 Propósito del análisis

Comprender **qué factores llevan a los clientes a cancelar sus servicios** mediante:

- Limpieza y transformación de datos jerárquicos en formato JSON
- Análisis descriptivo y visualizaciones interactivas
- Análisis de correlación entre variables y la tasa de evasión
- Generación de insights accionables para retención de clientes y como base para futuros modelos predictivos

---

## 🗂️ Estructura del proyecto

```
📦 telecomx-latam-churn
 ┣ 📓 TelecomX_Latam.ipynb    ← Notebook principal con todo el análisis
 ┗ 📄 README.md               ← Este archivo
```

> El archivo `TelecomX_Data.csv` se genera automáticamente al ejecutar el notebook.

---

## 📊 Contenido del notebook

| Sección | Descripción |
|---|---|
| 1. Extracción | Carga del JSON desde GitHub y aplanamiento con `json_normalize` |
| 2. Transformación y limpieza | Verificación de nulos, vacíos, duplicados y corrección de tipos |
| 3. Ingeniería de características | Columna de cuentas diarias, renombrado y traducción al español |
| 4. Análisis descriptivo | Estadísticas generales con `describe()` |
| 5. Visualizaciones | 6 gráficos interactivos de distribución por variable categórica |
| 6. Análisis de correlación | Matriz de correlación, cuenta diaria vs. churn, servicios vs. churn, dispersión |
| 7. Conclusiones | Tabla de hallazgos y recomendaciones estratégicas |

---

## 📈 Gráficos e insights

### Distribución de evasión
Gráfico de barras con porcentaje de clientes que cancelaron vs. los que permanecen.
> 💡 **Insight:** Aproximadamente el 26% de los clientes abandonaron el servicio, lo que representa un problema significativo de retención.

---

### Evasión por tipo de contrato
Comparación del churn entre contratos mensuales, anuales y bianuales.
> 💡 **Insight:** Los clientes con **contrato mensual** concentran la gran mayoría de las cancelaciones. Los contratos anuales y bianuales muestran tasas de churn notablemente menores, lo que sugiere que la fidelización a largo plazo es efectiva.

---

### Evasión por tiempo de contrato
Distribución del historial de permanencia segmentada por churn.
> 💡 **Insight:** La mayor evasión ocurre en los **primeros 12 meses** de relación con el cliente. La antigüedad es uno de los factores más protectores contra el churn.

---

### Evasión por tipo de internet
Comparación entre usuarios de DSL, fibra óptica y sin servicio de internet.
> 💡 **Insight:** Los usuarios de **fibra óptica** presentan la tasa de churn más alta, a pesar de ser el servicio de mayor valor. Esto puede indicar problemas de calidad-precio percibida o expectativas no satisfechas.

---

### Evasión por método de pago
Distribución del churn según la forma de pago utilizada.
> 💡 **Insight:** El **cheque electrónico** concentra la mayor cantidad de cancelaciones entre los métodos de pago, sugiriendo un perfil de cliente menos comprometido o con menor automatización del pago.

---

### Correlación: cuenta diaria y servicios contratados vs. evasión *(análisis adicional)*
Matriz de correlación, boxplots y gráficos de barras que cruzan variables numéricas con el churn.
> 💡 **Insight 1:** Los clientes que evaden pagan una **cuenta diaria más alta en promedio**, lo que puede indicar que perciben el costo como excesivo en relación al valor recibido.
>
> 💡 **Insight 2:** A mayor cantidad de servicios adicionales contratados (seguridad online, backup, streaming, etc.), **menor es la probabilidad de abandono**. Los clientes más integrados al ecosistema de servicios tienden a ser más leales.

---

> Para agregar capturas de los gráficos, exporta cada figura desde el notebook con `plt.savefig('img/nombre.png', dpi=150, bbox_inches='tight')` y súbelas a una carpeta `/img` en el repositorio.

---

## 🚀 Cómo ejecutar

### Opción A — Google Colab (recomendado)

1. Abre [Google Colab](https://colab.research.google.com/)
2. Ve a **Archivo → Subir notebook** y sube `TelecomX_Latam.ipynb`
3. Ejecuta todas las celdas con **Runtime → Run all**

Los datos se descargan automáticamente desde GitHub. No se requiere configuración adicional.

### Opción B — Ejecución local

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/telecomx-latam-churn.git
cd telecomx-latam-churn

# Instalar dependencias
pip install pandas matplotlib seaborn plotly requests

# Abrir el notebook
jupyter notebook TelecomX_Latam.ipynb
```

---

## 🛠️ Tecnologías utilizadas

| Librería | Uso |
|---|---|
| `pandas` | Manipulación, limpieza y análisis de datos |
| `matplotlib` | Visualizaciones estáticas |
| `seaborn` | Heatmap de correlación y boxplots |
| `plotly` | Gráficos interactivos de distribución |
| `requests` | Carga del dataset desde URL |

---

## 🔍 Conclusión principal

> Los factores con mayor impacto en la evasión son el **tipo de contrato mensual**, la **baja antigüedad**, el uso de **fibra óptica** y el **cheque electrónico** como método de pago. Los clientes con más servicios contratados y mayor permanencia son los más leales.

Estos hallazgos constituyen una base sólida para la construcción de modelos predictivos de churn con algoritmos como Regresión Logística, Random Forest o XGBoost.

---

## 📚 Fuente de datos

Datos provistos por [Alura Latam](https://www.aluracursos.com/) como parte del Challenge 2 de Data Science:  
🔗 [`ingridcristh/challenge2-data-science`](https://github.com/ingridcristh/challenge2-data-science)

---

## 👤 Autor

Desarrollado como parte del programa **Oracle Next Education (ONE) + Alura Latam**.
