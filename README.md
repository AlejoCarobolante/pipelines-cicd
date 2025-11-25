# 🐹 Go CI/CD Pipelines

<img src="https://raw.githubusercontent.com/creativetimofficial/public-assets/master/logos/go-logo.png" width="100" align="right" alt="Go Logo" />

**Automatización robusta para proyectos en Golang con GitHub Actions**

[![Go Version](https://img.shields.io/badge/Go-1.21+-00ADD8?style=for-the-badge&logo=go)](https://go.dev/)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)

Una colección de **Workflows reutilizables** optimizados para construir, testear y desplegar aplicaciones Go modernas de forma eficiente.

---

## 📋 Descripción

Este repositorio centraliza las configuraciones de **GitHub Actions** necesarias para mantener la calidad y el despliegue de proyectos escritos en Go.

El objetivo es evitar la repetición de código en la configuración de CI/CD, proporcionando pipelines estandarizados que soportan desde la validación de sintaxis hasta la construcción de binarios y contenedores.

---

## ⚡ Capacidades del Pipeline

Estos workflows están configurados para manejar tareas críticas del ecosistema Go:

* 🧹 **Linting & Calidad**: Análisis estático con **golangci-lint** para asegurar código limpio.
* 🧪 **Testing**: Ejecución de `go test` con reportes de cobertura y detección de race conditions (`-race`).
* 📦 **Gestión de Dependencias**: Verificación y caché de módulos (`go mod tidy`, `go mod verify`).
* 🏗️ **Build Multi-plataforma**: Compilación de binarios para Linux, Windows y macOS.
* 🐳 **Dockerización**: Creación y publicación de imágenes Docker optimizadas para aplicaciones Go.

---

## 🛠️ Tecnologías Integradas

| Tecnología | Propósito |
| :--- | :--- |
| **GitHub Actions** | Motor de orquestación de CI/CD |
| **Go (Golang)** | Lenguaje objetivo (versiones 1.20+) |
| **GolangCI-Lint** | Linter runner para Go |
| **Docker** | Empaquetado de la aplicación |
| **Makefile** | (Opcional) Automatización de tareas locales |

---

## 📂 Estructura del Repositorio

```text
pipelines-cicd/
├── .github/
│   └── workflows/
│       ├── dev-checks.yml           # Test, Linting y Notificación a Discord para Branches "Feature/*", "Fix/*".
│       ├── prod.yml         # Test, Linting, Dockerización y Notificación a Discord para Branches "Main", "Prod".
└── README.md                   # Documentación
```

---

## 🚀 Cómo Implementarlo en tu Proyecto

Para utilizar estos pipelines en tu propio repositorio de Go:

### Opción 1: Copiar y Pegar

Copia los archivos `.yml` de la carpeta `.github/workflows/` de este repositorio y pégalos en la misma ruta de tu proyecto.

### Opción 2: Llamada al repositorio con las Pipelines

Crea archivos `.yml` de la carpeta `.github/workflows/` en la misma ruta de tu proyecto, y llama a las pipelines de la siguiente manera:


```yaml
name: Call Dev Checks Pipeline

on:
  push:
    branches-ignore:
      - main
      - develop
      - master

jobs:
  pipeline-que-deseas-llamar:
    uses: AlejoCarobolante/pipelines-cicd/.github/workflows/pipeline-que-deseas-llamar.yml@main
    secrets: inherit

```

---

## ⚠️ Variables y Secretos

Algunos workflows (especialmente el de Docker o Despliegue) requerirán que configures **Secrets** en tu repositorio:

* `DOCKER_USERNAME`: Tu usuario de Docker Hub.
* `DOCKER_PASSWORD`: Tu token de acceso o contraseña.
* `GH_TOKEN`: (Opcional) Para publicar releases automáticamente.
* `DISCORD_WEBHOOK_(DEV/PROD)`: Para notificar a un canal de Discord determinado dependiendo de la Pipeline llamada.

---

## 🤝 Contribuciones

¿Tienes una mejora para los pipelines de Go?

1. Haz un Fork.
2. Crea una rama (`git checkout -b feature/mejora`).
3. Envía un Pull Request.

---

Hecho con ☕ y Go por [AlejoCarobolante](https://github.com/AlejoCarobolante)
