# 🛒 VentaExpress: Limpieza y Análisis de Ventas Q4 2024

Análisis de datos de ventas de un trimestre completo para una empresa de ecommerce de tecnología (laptops, teléfonos, auriculares, tablets) con operación en México y Colombia. El dataset llegó sin procesar —con formatos inconsistentes, valores ausentes y columnas sin estructurar— simulando el estado real en que suele llegar la información en el día a día de un analista.

---

## 🎯 Contexto de Negocio

VentaExpress necesitaba un informe ejecutivo estratégico que respondiera de forma ágil a las siguientes interrogantes:
* ¿Qué ciudad presenta el mejor desempeño comercial?
* ¿Cómo evolucionaron las ventas a lo largo del trimestre?
* ¿Qué categoría de producto lidera el mercado?
* ¿Qué acciones concretas se derivan de estos hallazgos?

---

## 🛠️ Herramientas y Tecnologías

* **Software:** Microsoft Excel / Google Sheets
* **Funciones de Limpieza:** `PROPER`, `TEXT TO COLUMNS`, manejo de condicionales y anidados.
* **Procesamiento:** Tablas dinámicas, funciones de agregación (`SUMIFS`, `AVERAGEIFS`) sobre datos filtrados, y validación de duplicados.
* **Visualización:** Gráficos nativos de Excel con formato profesional.

---

## 🧹 Metodología de Limpieza y Transformación

El proyecto se trabajó íntegramente en Excel, separando el flujo de trabajo por pestañas estructuradas para garantizar la trazabilidad del proceso: *Datos Originales (preservados intactos), Datos Limpios, Análisis, Visualizaciones e Informe Ejecutivo.*

| Problema Detectado | Solución Aplicada con Enfoque de Datos |
| :--- | :--- |
| **Formato de fecha inconsistente** | Estandarización a formato cronológico único de fecha. |
| **Nombres de ciudades mal formateados** | Uso de la función `PROPER()` para normalizar mayúsculas y minúsculas mezcladas. |
| **Columna `Producto` combinada** | Separación por delimitadores en `Categoría`, `Tipo` y `Especificaciones`, manteniendo el origen para auditoría. |
| **27 filas nulas en `Precio` / `Monto`** | Derivación matemática precisa a partir de la relación exacta: $Cantidad \times Precio = Monto$. |
| **Errores de digitación manual** | Corrección y homologación manual de categorías tras análisis de valores únicos (ej. "Teléfono", "Cancelación de ruido"). |
| **Validación de duplicados** | Verificación mediante herramientas nativas. Resultado: 0 duplicados exactos. |

---

## 📊 Métricas Clave (Q4 2024)

| Métrica | Rendimiento Cuantificado |
| :--- | :--- |
| 💰 **Ventas Totales del Trimestre** | $2,944,620.61 |
| 🧾 **Transacciones Totales** | 753 |
| 🎫 **Ticket Promedio** | $3,910.52 |
| 📦 **Producto Más Vendido (Unidades)** | Tablet — 672 unidades |
| 📅 **Mes de Mejor Desempeño** | Noviembre — $1,027,372.46 |
| 📍 **Ciudad Líder en Ventas** | Monterrey — $541,137.36 |

> **Precio promedio por categoría:** Laptop $1,300.55 · Tablet $1,271.98 · Teléfono $1,256.09 · Auriculares $1,245.16

---

## 🔎 Hallazgo Estratégico y Recomendación

* **Distribución Geográfica:** México concentra el 55% de los ingresos totales (CDMX, Guadalajara, Monterrey, Tulum) frente al 45% de Colombia (Bogotá, Cali, Medellín). Cabe destacar que el mercado colombiano muestra un comportamiento mucho más equilibrado y homogéneo entre sus ciudades.
* **El Insight Accionable (Tulum):** Se identificó que **Tulum** representa apenas el 2% de las ventas globales ($54,394.73). Al comportarse como un mercado de nicho extremo o de apertura reciente, la recomendación de negocio es **diseñar una estrategia focalizada de reactivación comercial** o, en su defecto, realizar una evaluación financiera de costos operativos para determinar si es viable mantener activa la operación en dicha plaza.

---

## 📈 Visualizaciones de Impacto

El archivo incluye reportes gráficos diseñados bajo principios de analítica visual corporativa (limpieza, títulos descriptivos, ejes formateados y paleta de colores profesional) localizados en la pestaña `Visualizaciones`:
1. **Gráfico de Barras:** Comparativo de ventas totales por ciudad para identificar líderes y rezagados.
2. **Gráfico de Líneas:** Evolución temporal mensual para detectar estacionalidad y picos de demanda en el trimestre.

---

## 📁 Estructura del Repositorio

```text
ventaexpress-analisis-q4/
├── README.md
├── VentaExpress_Analisis_Q4_2024.xlsx     (Archivo maestro con las 6 pestañas integradas)
├── data/
│   └── ventaexpress_datos_limpios.csv     (Dataset anonimizado sin columnas PII)
└── visualizaciones/
    ├── ventas_por_ciudad.png
    └── evolucion_mensual.png
