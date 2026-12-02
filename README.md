# Cálculo del Máximo Común Divisor (MCD) en Python

Cuaderno de Jupyter (`Python 3`) que solicita dos valores enteros por entrada estándar, ordena los valores para colocar el mayor primero e intenta calcular su máximo común divisor mediante residuos sucesivos.

## Tecnologías
- Python 3 (Jupyter Notebook / IPython)

## Estructura del proyecto
```text
├── mcd.ipynb
└── README.md
```
## Funcionamiento
- Lectura y ordenamiento incial: Lee a y b con input(), los convierte a int e intercambia sus valores usando una variable aux si a < b para que a quede con el valor mayor.
- Bucle de residuos: Calcula el residuo inicial r = a % b y, mientras r != 0, actualiza variables y vuelve a evaluar a % b para finalmente imprimir el resultado asociado a b y el valor de r.

## Ejecución
- Clona o descarga MCD.ipynb en un directorio.
- Abre el cuaderno en Jupyter Notebook, JupyterLab o Visual Studio Code con un kernel de Python 3.
- Ejecuta las celdas de código e ingresa los números enteros cuando lo solicite el programa.

## Autor
Angel Kenneth Sánchez Sandoval
