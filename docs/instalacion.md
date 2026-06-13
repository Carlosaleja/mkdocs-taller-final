# Instalación del proyecto

Esta página explica cómo instalar las herramientas necesarias para trabajar con MkDocs.

## Requisitos previos

Antes de iniciar, se recomienda tener instalado:

- Python
- pip
- Git
- Un editor de código como Visual Studio Code

!!! tip "Recomendación"
    Es recomendable utilizar un entorno virtual para mantener separadas las dependencias del proyecto.

## Crear entorno virtual

=== "Windows Git Bash"

    ```bash
    python -m venv .venv
    source .venv/Scripts/activate
    ```

=== "Windows PowerShell"

    ```powershell
    python -m venv .venv
    .venv\Scripts\activate
    ```

=== "Linux / macOS"

    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```

## Instalar dependencias

```bash
pip install mkdocs mkdocs-material pymdown-extensions