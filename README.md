# GC FASTA

Programa simple en Python para leer secuencias de ADN desde un archivo FASTA y calcular su contenido de GC.

## Propósito

El objetivo de este proyecto es practicar el uso de funciones en Python para resolver un problema bioinformático básico. El programa lee un archivo FASTA, extrae las secuencias de ADN y calcula el porcentaje de bases G y C.

## Archivos del proyecto

- `main.py`: contiene el programa principal y las funciones.
- `secuencia.fasta`: archivo de prueba con una secuencia de ADN.
- `salida.txt`: evidencia de ejecución del programa.
- `pyproject.toml`: configuración del proyecto creada con `uv`.

## Funciones principales

### `leer_fasta(ruta_archivo)`

Lee un archivo FASTA y devuelve un diccionario con las secuencias encontradas.

### `calcular_gc(secuencia)`

Calcula el porcentaje de GC de una secuencia de ADN.

### `main()`

Coordina el flujo principal del programa: lee el archivo FASTA, calcula el contenido GC y muestra el resultado.

## Uso

Para ejecutar el programa:

```bash
uv run python main.py