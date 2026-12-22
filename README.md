# P101 · Práctica 4 · Procesamiento de matrices

**Autor** · Ismael Carvajal González

[Ver el cuaderno en GitHub](./Practica_P101.ipynb) · [Abrir en Google Colab](https://colab.research.google.com/github/ismaelc511/Ismael_Carvajal_Gonzalez_P101/blob/main/Practica_P101.ipynb)

La función `average_matrix` suaviza una matriz calculando la media de cada celda con sus vecinos de arriba, abajo, izquierda y derecha. Devuelve una matriz nueva de las mismas dimensiones y conserva los valores originales durante todo el cálculo.

## Ejemplo

Una matriz con un único valor distinto de cero permite ver qué celdas intervienen en el promedio.

```python
entrada = [
    [0.0,  0.0, 0.0],
    [0.0, 20.0, 0.0],
    [0.0,  0.0, 0.0],
]

assert average_matrix(entrada) == [
    [0.0, 5.0, 0.0],
    [5.0, 4.0, 5.0],
    [0.0, 5.0, 0.0],
]
```

El centro vale **4** porque se reparte la suma de 20 entre cinco celdas. Cada borde adyacente vale **5** porque su promedio incluye cuatro celdas. Las esquinas permanecen en **0** porque las diagonales quedan fuera del cálculo.

## Cómo ejecutar la práctica

1. Abre [Practica_P101.ipynb en Colab](https://colab.research.google.com/github/ismaelc511/Ismael_Carvajal_Gonzalez_P101/blob/main/Practica_P101.ipynb).
2. Selecciona **Entorno de ejecución → Ejecutar todas**. Las celdas definen las funciones auxiliares antes de utilizarlas.
3. Comprueba que la última celda muestra **✅ Todas las pruebas de average_matrix fueron superadas.**

También puedes descargar el cuaderno y abrirlo en Jupyter con Python 3.10 o posterior. El código de la práctica utiliza únicamente la biblioteca estándar de Python.

## Cómo se calcula el promedio

| Funciones | Responsabilidad |
| --- | --- |
| `make_constant_matrix`, `make_random_matrix` | Generan matrices para las pruebas. |
| `with_sentinels`, `get_neig` | Añaden `None` en los extremos de cada fila y agrupan cada valor con sus dos vecinos horizontales. |
| `avg_process`, `avg_list` | Calculan los promedios por fila. Los ceros cuentan y los centinelas se excluyen. |
| `get_nths`, `transpose`, `avg_list_columns` | Convierten las columnas en filas para reutilizar el cálculo horizontal. |
| `average_matrix` | Combina los resultados de ambos ejes y construye la matriz de salida. |

Cada promedio parcial incluye la celda central. Para darle el mismo peso que a sus vecinos, se recupera la suma de cada eje multiplicando su media por la cantidad de valores incluidos. Después se descuenta una aparición de la celda central tanto de la suma como del recuento.

```python
total = horizontal_sum + vertical_sum - elements[i][j]
count = horizontal_count + vertical_count - 1
cell = total / count
```

## Qué comprueban las pruebas

El cuaderno incluye pruebas con `assert` para las funciones auxiliares y para el resultado completo.

- Conservación de las dimensiones y de los valores de una matriz constante.
- Cálculo de esquinas, bordes e interiores sin incluir las diagonales.
- Matrices rectangulares, vacías, de una sola fila, de una sola columna y de una única celda.
- Independencia de las filas y conservación de la matriz de entrada.
- Comparación de resultados decimales con `math.isclose` para admitir pequeñas diferencias de representación.
