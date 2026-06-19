# DemoBlaze Cypress Automation

Automatizacion de pruebas para [DemoBlaze](https://www.demoblaze.com) con Cypress. El proyecto cubre pruebas API y E2E, usa Page Object Model y genera reportes con Allure.

## Resumen

| Area | Detalle |
|------|---------|
| Framework | Cypress 12.17.4 |
| Runtime | Node.js 20.x |
| Reportes | Allure |
| Patron | Page Object Model |
| Cobertura | 4 pruebas API + 3 pruebas E2E |

## Instalacion

```bash
git clone https://github.com/sandoval1996/testDemoblaze.git
cd testDemoblaze
npm install
```

## Comandos principales

```bash
npm run test:all          # Ejecuta API + E2E
npm run test:api          # Ejecuta pruebas API
npm run test:e2e          # Ejecuta pruebas E2E
npm run test:all:report   # Ejecuta pruebas y genera reporte Allure
npm run test:open         # Abre Cypress en modo interactivo
```

En Windows tambien se pueden usar:

```powershell
.\quick-start.ps1
.\run-all-tests.ps1
```

## Pruebas incluidas

| Tipo | Casos | Alcance |
|------|-------|---------|
| API | 4 | Signup, usuario duplicado, login valido y login invalido |
| E2E | 3 | Compra completa, validacion de carrito y modal de checkout |

## Estructura

```text
cypress/
  e2e/
    api/                  # Pruebas API
    e2e/                  # Pruebas end-to-end
  fixtures/               # Datos de prueba
  page-objects/           # Page Object Model
  support/                # Configuracion y comandos custom
cypress.config.js
package.json
README_API.md
README_E2E.md
ARCHITECTURE.md
CONCLUSIONES.txt
CONCLUSIONES_API.txt
```

## Hallazgos principales

- La API de DemoBlaze responde texto plano en algunos flujos, no JSON.
- La API devuelve HTTP 200 incluso para errores funcionales.
- Las pruebas E2E validan el flujo principal de compra y reducen fallos usando interceptaciones de API.
- Allure permite revisar ejecuciones, pasos y evidencias.

## Documentacion relacionada

| Archivo | Contenido |
|---------|-----------|
| [README_API.md](README_API.md) | Detalle de pruebas API |
| [README_E2E.md](README_E2E.md) | Detalle de pruebas E2E |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Arquitectura del proyecto |
| [CONCLUSIONES.txt](CONCLUSIONES.txt) | Resumen E2E |
| [CONCLUSIONES_API.txt](CONCLUSIONES_API.txt) | Resumen API |

## Autor

**Jhon Sandoval** - [@sandoval1996](https://github.com/sandoval1996/)

## Enlaces

- Aplicacion: [DemoBlaze](https://www.demoblaze.com)
- Cypress: [docs.cypress.io](https://docs.cypress.io)
- Allure: [allurereport.org](https://allurereport.org/)
- Repositorio: [github.com/sandoval1996/testDemoblaze](https://github.com/sandoval1996/testDemoblaze)
