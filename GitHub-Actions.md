## 🤖 Automatización de CI/CD con GitHub Actions

El proyecto **Colegio Mentes Creativas** incorpora un flujo de **Integración Continua (CI)** mediante **GitHub Actions**, asegurando que cada cambio en el código pase por validaciones automáticas antes de ser desplegado en producción.

Este workflow ejecuta:

- 🔍 **Pruebas unitarias**  
- 📦 **Instalación de dependencias**  
- 🏗️ **Build del proyecto**  
- ✅ **Validación del estado final**  

---

## ⚙️ Configuración del Workflow

A continuación se referencia el archivo YAML utilizado para la automatización:

📄 **Workflow YAML (.github/workflows/ci.yml)**  
🔗 https://github.com/davidluna301/Colegio_Mentes_Creativas/blob/main/.github/workflows/unitaria.yml

---

## 📝 Ejemplo de Workflow YAML Propuesto

```yaml
name: CI - Colegio Mentes Creativas

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout del repositorio
        uses: actions/checkout@v3

      - name: Configurar Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"

      - name: Instalar dependencias
        run: npm install

      - name: Ejecutar pruebas unitarias
        run: npm test -- --watchAll=false

      - name: Compilar el proyecto
        run: npm run build
