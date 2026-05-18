# PySpark & Delta Lake Data Environment

Este repositorio contiene un entorno de desarrollo preconfigurado para el procesamiento y análisis de datos utilizando Apache Spark, Delta Lake y JupyterLab. La gestión de dependencias se realiza mediante Conda/Micromamba y la activación del entorno se automatiza con `direnv`.

## 📁 Estructura del Proyecto

* **`data/`**: Directorio para almacenar conjuntos de datos locales. (El contenido de esta carpeta está ignorado por Git para evitar subir archivos pesados o confidenciales, a excepción de `.gitkeep`).
* **`notebooks/`**: Carpeta destinada a los Jupyter Notebooks para la exploración interactiva y el análisis de datos.
* **`scripts/`**: Carpeta para almacenar los scripts de Python de producción, procesos ETL y pipelines.
* **`environment.yml`**: Archivo de configuración que contiene todas las dependencias del proyecto (Python 3.12, PySpark 3.5.5, Delta Spark 3.0, PyArrow, Pandas, etc.).
* **`.envrc`**: Archivo de configuración de `direnv` para activar automáticamente el entorno `spark_env` al entrar al directorio.

> 💡 **Nota:** El archivo `pyrightconfig.json` está excluido del repositorio (`.gitignore`) ya que se genera dinámicamente en cada máquina para evitar conflictos con las rutas absolutas del sistema de cada desarrollador.

## 🚀 Requisitos Previos

Para ejecutar este proyecto de forma fluida, asegúrate de tener instalado:

1.  [Micromamba](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html) (recomendado) o Conda/Miniconda.
2.  [direnv](https://direnv.net/) para la gestión automática de variables de entorno.
3.  Git.

## 🛠️ Instalación y Configuración

**1. Clonar el repositorio:**
```bash
git clone [https://github.com/dqdatasci/nombre-del-repo.git](https://github.com/dqdatasci/nombre-del-repo.git)
cd nombre-del-repo
```

**2. Crear el entorno virtual:**
Ejecuta el siguiente comando para leer el archivo environment.yml y compilar el entorno con todas las herramientas necesarias:
```bash
micromamba env create -f environment.yml
```
(Si utilizas Conda tradicional, reemplaza micromamba por conda).

**3. Activar el entorno:**
Si ya tienes direnv integrado en tu terminal (como Zsh), simplemente aprueba la ejecución del archivo .envrc local:
```bash
direnv allow
```
## Automatización Local (LSP & Entorno)
Para que tu entorno reconozca automáticamente las rutas de Spark y configure tu linter/LSP (como Pyright en Neovim o VS Code) sin escribir configuraciones manuales, añade la siguiente función a tu archivo de configuración global de direnv (~/.config/direnv/direnvrc):
```bash
layout_anaconda() {
  local name=$1
  local conda_path="$HOME/micromamba"  # Ajusta a $HOME/miniconda3 si usas Conda
  local env_path="$conda_path/envs/$name"

  if [ -d "$env_path" ]; then
    # 1. Cargar variables de entorno críticas para PySpark
    export CONDA_PREFIX="$env_path"
    export PATH="$env_path/bin:$PATH"
    export PYSPARK_PYTHON="$env_path/bin/python"
    export JAVA_HOME="$env_path"
    export SPARK_LOCAL_IP="127.0.0.1"

    # 2. Generar dinámicamente el archivo para el linter/IDE
    cat <<EOF > pyrightconfig.json
{
  "venvPath": "$conda_path/envs",
  "venv": "$name"
}
EOF

    echo "direnv: 🚀 Entorno '$name' cargado y pyrightconfig.json generado con éxito"
  else
    echo "direnv: ❌ Error: No se encontró el entorno en $env_path"
  fi
}
```
Al entrar a la carpeta del proyecto, direnv ejecutará el .envrc, llamará a esta función y creará tu pyrightconfig.json adaptado perfectamente a tu ruta de usuario local.


## 💻 Entorno de Desarrollo
JupyterLab: Una vez activado el entorno, puedes iniciar Jupyter ejecutando:
```bash
jupyter lab
```
IntelliSense y Type Checking: El archivo pyrightconfig.json ya está configurado para apuntar al entorno virtual spark_env. Si utilizas editores como Neovim o VS Code con Pyright, el autocompletado y la validación de tipos funcionarán automáticamente (asumiendo la ruta base definida en el JSON).

## Notas Importantes
Archivos Generados por Spark: Cualquier carpeta generada localmente durante la ejecución de procesos de Spark, como spark-warehouse/, metastore_db/ o archivos .crc, será ignorada automáticamente por Git gracias al archivo .gitignore.

Datos: Recuerda que cualquier archivo que coloques dentro de data/ se mantendrá estrictamente local.
