## 📏 Método de Medición y Criterios de Aceptación

La evaluación del rendimiento del proyecto **Colegio Mentes Creativas** se realizó mediante **pruebas de carga con Apache JMeter**, con el objetivo de validar la estabilidad y tiempos de respuesta bajo diferentes niveles de concurrencia.

---

## 🧪 Pruebas Realizadas con JMeter

### 🎛️ Descripción del Diseño de Pruebas de Carga

- **Escenarios evaluados:**  
  - 20 usuarios concurrentes  
  - 50 usuarios concurrentes  
  - 100 usuarios concurrentes  

- **URL bajo prueba:**  
  - Entorno de producción desplegado en **Vercel**  

- **Métricas registradas:**  
  - ⏱️ **Tiempo de respuesta promedio**  
  - 📊 **Percentil (P90 / P95 / P99)**  
  - ❌ **Tasa de error**  

---

## ✅ Criterios de Aceptación

| Métrica | Criterio | Propósito |
|--------|----------|-----------|
| Tiempo de respuesta promedio | < 500 ms | Garantizar fluidez en la interacción infantil |
| Percentil 95 | < 800 ms | Asegurar que los picos de carga no afecten la experiencia |
| Tasa de error | 0% – 1% máximo | Asegurar estabilidad del servicio |
| Caída o timeout | No permitido | Evitar interrupciones que afecten el aprendizaje |

---

Si deseas, puedo generar una tabla de resultados simulados o una gráfica en formato Markdown/mermaid para incluir en la Wiki.
