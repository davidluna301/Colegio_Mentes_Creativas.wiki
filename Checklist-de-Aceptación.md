## 📋 Checklist de Aceptación

La siguiente tabla resume los criterios de aceptación evaluados para el proyecto **Colegio Mentes Creativas**, junto con su estado de cumplimiento y observaciones relevantes.

---

### ✅ Tabla de Criterios de Aceptación

| **ID** | **Criterio de Aceptación**                                           | **¿Cumple?** | **Observaciones** |
|-------|-----------------------------------------------------------------------|--------------|--------------------|
| **1** | Proyecto desplegado en Vercel y accesible por URL pública.           | Sí ✔️        | El despliegue en Vercel se realizó exitosamente. La aplicación está disponible 24/7. |
| **2** | Carga inicial < **3 s**.                                              | Sí ✔️        | Tiempo de carga inicial: **2.4 s**. |
| **3** | Pruebas unitarias ejecutadas con éxito.                              | Sí ✔️        | Pruebas de componentes ejecutadas correctamente usando **Jest**. |
| **4** | CI/CD ejecuta lint, type-check, test y build.                         | Sí ✔️        | Pipeline de GitHub Actions ejecuta: ESLint, TypeScript, Jest y build sin errores. |
| **5** | Pruebas JMeter: tiempos dentro de los criterios establecidos.        | Sí ✔️        | Tiempo de respuesta: **974 ms**; Connect Time: **874 ms**; Latencia: **974 ms**; Código 200 OK. Cumple ampliamente. |
| **6** | Implantación validada sin errores de consola.                        | Sí ✔️        | Validación completa sin advertencias ni errores en la consola del navegador. |
| **7** | Usabilidad adecuada (≥ 90% de tareas completadas).                    | Sí ✔️        | Prueba con 5 usuarios infantiles: tasa de finalización superior al 90%. |