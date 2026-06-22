# # Explorando factores de comportamiento en NovaRetail+

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/imjesusgarcia/Student-Version-Project-NovaRetail/blob/main/S8_Student_Version_Project_NovaRetail_1.ipynb)


## Descripción

Análisis exploratorio correlacional realizado para el equipo de **Crecimiento y Retención** de **NovaRetail+**, plataforma de comercio electrónico en Latinoamérica.

**Pregunta central:**
> ¿Qué factores del comportamiento del cliente están más fuertemente asociados con el ingreso anual generado?

Este análisis es de naturaleza **correlacional**. Correlación ≠ causalidad.

---

## Dataset

El dataset contiene **15,000 registros** y **12 columnas** sin valores nulos, correspondientes al cierre de 2024.

| Variable | Tipo | Descripción |
|---|---|---|
| `id_cliente` | Categórica | Identificador único del cliente |
| `edad` | Numérica | Edad del cliente |
| `nivel_ingreso` | Numérica | Ingreso anual estimado del cliente |
| `visitas_mes` | Numérica | Número de visitas al mes a la plataforma |
| `compras_mes` | Numérica | Número de compras realizadas en el mes |
| `gasto_publicidad_dirigida` | Numérica | Gasto en anuncios asignado al usuario |
| `satisfaccion` | Numérica | Calificación de satisfacción (escala 1–5) |
| `miembro_premium` | Binaria | Suscripción premium (1) o no (0) |
| `abandono` | Binaria | Abandonó la plataforma (1) o no (0) |
| `tipo_dispositivo` | Categórica | Móvil, escritorio o tablet |
| `region` | Categórica | Norte, sur, oeste o este |
| `ingreso_anual` | Numérica | **Variable objetivo** — ingreso anual generado por el cliente |

---

## Estructura del notebook

| Sección | Contenido |
|---|---|
| 1 — Carga y exploración | Carga del dataset, revisión de tipos y valores faltantes |
| 2 — Preparación y supuestos | Limpieza, corrección de tipos, diagnóstico por tipo de variable |
| 3 — Visualización | Heatmap de correlaciones y scatterplots para pares clave |
| 4 — Coeficientes de correlación | Pearson, Spearman, Punto-biserial y V de Cramér |
| 5 — Interpretación de negocio | Hallazgos con evidencia visual, numérica e implicaciones |
| 6 — Limitaciones y próximos pasos | Restricciones del análisis y recomendaciones |

---

## Metodología

Se usaron distintos coeficientes según el tipo de variable:

- **Pearson / Spearman** — relaciones entre variables numéricas (lineal y monótona)
- **Punto-biserial** — relaciones entre variable numérica y variable binaria
- **V de Cramér** — asociaciones entre variables categóricas

---

## Principales hallazgos

### Hallazgo 1 — Relación muy fuerte entre `compras_mes` e `ingreso_anual`

- Pearson: **0.967** | Spearman: **0.967**
- La relación es lineal, positiva y de magnitud atípicamente alta.
- Se recomienda validar con el equipo de datos si existe dependencia estructural entre ambas variables antes de usarlas juntas en modelos predictivos.

### Hallazgo 2 — Relación moderada entre `gasto_publicidad_dirigida` y `visitas_mes`

- Pearson: **0.579** | Spearman: **0.559**
- Clientes expuestos a mayor publicidad dirigida tienden a visitar más la plataforma.
- La relación es real pero parcial (R² ≈ 0.34).
- Se recomienda un A/B test para evaluar causalidad antes de escalar la inversión publicitaria.

### Otras asociaciones evaluadas

| Par de variables | Coeficiente | Valor |
|---|---|---|
| `visitas_mes` vs `compras_mes` | Pearson | 0.354 |
| `miembro_premium` vs `ingreso_anual` | Punto-biserial | 0.093 |
| `abandono` vs `ingreso_anual` | Punto-biserial | -0.003 |
| `tipo_dispositivo` vs `region` | V de Cramér | < 0.02 |
| `tipo_dispositivo` vs `abandono` | V de Cramér | < 0.02 |
| `region` vs `abandono` | V de Cramér | < 0.02 |

---

## Limitaciones

- El análisis es correlacional: no permite inferir causalidad.
- Posible colinealidad entre `compras_mes` e `ingreso_anual` no resuelta (coeficiente 0.97 atípico).
- Variables binarias desbalanceadas (~14% premium, ~15% abandono) pueden subestimar relaciones reales.
- No se incluyeron variables externas (estacionalidad, campañas, competencia).
- Análisis transversal (un corte en 2024), no longitudinal.

---

## Próximos pasos

1. **Segmentar clientes** por nivel de `compras_mes` e `ingreso_anual` para identificar perfiles de alto valor.
2. **Validar el origen** de `compras_mes` e `ingreso_anual` con el equipo de datos para descartar colinealidad estructural.
3. **Diseñar un A/B test** sobre `gasto_publicidad_dirigida` para evaluar su efecto causal sobre `visitas_mes`.

---

## Tecnologías utilizadas

- Python 3
- pandas
- numpy
- scipy
- seaborn
- matplotlib
