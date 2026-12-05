# Entorno de estudio en Python con `uv` y Jupyter

Guía rápida para configurar o clonar un entorno aislado de trabajo en Windows usando `uv` y ejecutar notebooks de Jupyter sin afectar otras instalaciones de Python en tu sistema.

---

## Inicio rápido (si ya clonaste este proyecto)

Si ya tienes `uv` instalado y acabas de descargar o clonar este repositorio, **no necesitas configurar nada manualmente**. Abre una terminal dentro de la carpeta del proyecto y ejecuta:

```powershell
uv sync
```

`uv` leerá automáticamente los archivos `pyproject.toml`, `uv.lock` y `.python-version`, descargará la versión exacta de Python si hace falta y creará el entorno virtual (`.venv`) con todas las librerías listas para usar.

Una vez terminado, abre Jupyter directamente con:

```powershell
uv run jupyter lab
```

---

## Guía desde cero (si estás creando el proyecto por primera vez)

### 1. Instalar `uv` en Windows

Abre **PowerShell** y ejecuta el instalador oficial. `irm` descarga el script y `iex` lo ejecuta; `-ExecutionPolicy ByPass` permite ejecutar el instalador solo durante esta sesión:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Si requieres una versión específica de `uv`, inclúyela en la URL:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/0.11.28/install.ps1 | iex"
```

> **Nota:** Si PowerShell no reconoce `uv` al terminar, cierra y vuelve a abrir la terminal.

---

### 2. Crear la carpeta del proyecto e inicializar

Crea el directorio de estudio y entra en él. La bandera `--bare` genera una inicialización mínima y limpia (solo crea `pyproject.toml`, sin archivos extra de paquete):

```powershell
mkdir repaso-python
cd repaso-python
uv init --bare
```

Si ya sabes qué versión de Python quieres usar desde el inicio:

```powershell
uv init --bare --python 3.11
```

---

### 3. Fijar la versión de Python del proyecto

Este comando crea el archivo `.python-version` dentro de la carpeta para que `uv` utilice siempre esa versión de Python en este proyecto, sin importar qué otras versiones tengas instaladas en tu equipo:

```powershell
uv python pin 3.11
```

> *Si ya indicaste `--python 3.11` en el paso 2, este comando es opcional o sirve para cambiar la versión fijada más adelante.*

---

### 4. Instalar Jupyter y librerías de trabajo

`uv add` crea automáticamente el entorno virtual (`.venv`), instala las librerías dentro de él, las registra en `pyproject.toml` y guarda las versiones exactas en `uv.lock`:

```powershell
uv add jupyter pandas matplotlib scikit-learn
```

---

### 5. Flujo recomendado para tus notebooks

Ejecuta Jupyter a través de `uv run` para usar el entorno aislado del proyecto sin necesidad de activarlo manualmente:

```powershell
# Iniciar JupyterLab (recomendado para trabajar con pestañas y explorador de archivos)
uv run jupyter lab

# Alternativa: iniciar Jupyter Notebook clásico
uv run jupyter notebook
```

#### Rutina diaria de estudio

1. Abre una terminal dentro de la carpeta `repaso-python`.
2. Si necesitas una librería nueva, instálala con `uv add <nombre-paquete>`.
3. Inicia tu sesión con `uv run jupyter lab`.
4. Organiza tus notebooks (`.ipynb`) en subcarpetas por tema o módulo.