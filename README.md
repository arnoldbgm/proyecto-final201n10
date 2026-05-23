
## 🗣️ Guión Detallado

### 1. Contexto (30 seg)

> "Buenos días. Vamos a presentar nuestro trabajo de clasificación aplicado a marketing.

El dataset tiene información de **2200 clientes** de una empresa: su edad, ingreso, estado civil, historial de compras, y si aceptaron o no ofertas de campañas anteriores."

---

### 2. Objetivo (30 seg)

> "Nuestro objetivo es **predecir qué clientes aceptarán la próxima oferta de marketing**.

¿Por qué esto importa? Porque si la empresa tiene presupuesto para contactar a 1000 clientes, no quiere gastar en quienes seguro van a decir que no. Quiere optimizar su ROI."

---

### 3. Problema Clave: Desbalance (30 seg) ⚠️

> "Pero nos encontramos con un problema **muy común** pero que muchos ignoran: el dataset está **desbalanceado**.

Miren esto:
- **85% de los clientes NO aceptan** las ofertas
- Solo **15% SÍ aceptan**

Un modelo tonto que prediga siempre 'NO' tendría 85% de accuracy... pero sería inútil. Por esto no podemos confiar solo en accuracy."

---

### 4. Cómo lo Solucionamos (30 seg)

> "Usamos dos estrategias:

**Primero**: Para Regresión Logística, usamos `class_weight='balanced'` — esto le da más peso a los errores de la clase minoritaria.

**Segundo**: Evaluamos con métricas que sí importan para desbalance:
- **Recall**: De los que SÍ aceptarían, ¿cuántos encontramos?
- **Precision**: De los que decimos que aceptarán, ¿cuántos realmente lo hacen?
- **F1-Score**: El balance entre ambas."

---

### 5. Resultados (1 min) 📊


### Regresión Logística

| Métrica | Valor |
|---------|-------|
| Accuracy | 82.49% |
| Precision (macro) | 70% |
| Recall (macro) | 80% |
| F1-Score (macro) | 73% |

**Recall de clase 1: 77%** — encuentra al 77% de los clientes que realmente aceptarían.

Es el modelo más equilibrado. Gracias a `class_weight='balanced'`, compensa el desbalance y logra el mejor Recall de la clase que nos importa. Ideal cuando **no queremos perder clientes valiosos**.

### K-Nearest Neighbors (K-NN)

| Métrica | Valor |
|---------|-------|
| Accuracy | 87.91% |
| Precision (macro) | 81% |
| Recall (macro) | 65% |
| F1-Score (macro) | 68% |

**Precision de clase 1: 72%** — cuando predice que alguien va a aceptar, acierta mucho más que los otros modelos.

Es el modelo más **conservador**: prefiere no arriesgarse, así que cuando dice "Sí" suele acertar, pero se pierde muchos clientes que sí aceptarían (Recall de clase 1: solo 31%). Mejor K encontrado: K=9.

### Naive Bayes (GaussianNB)

| Métrica | Valor |
|---------|-------|
| Accuracy | 79.96% |
| Precision (macro) | 64% |
| Recall (macro) | 67% |
| F1-Score (macro) | 65% |

Es el de **peor rendimiento general**. Asume independencia entre variables, algo que no se cumple en este dataset (gasto en vinos y visitas web, por ejemplo, están correlacionados). No recomendado para este problema.

## Conclusión

**Para este caso de negocio, Regresión Logística es el modelo recomendado.** Si bien K-NN tiene mayor accuracy y precisión, la Logística encuentra más clientes que realmente aceptarán (Recall 77%), que es exactamente lo que buscamos en una campaña de marketing: no dejar plata sobre la mesa.
