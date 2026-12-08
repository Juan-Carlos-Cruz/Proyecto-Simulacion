# Proyecto de simulación numérica — Grupo 9

Notebook de simulación numérica de un flujo bidimensional en un canal, con discretización por diferencias finitas, solución por Newton por bloques alternados, métodos iterativos implementados manualmente y reconstrucción del campo mediante spline cúbico natural.

## Ejecutar en Google Colab

[![Abrir el notebook en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Juan-Carlos-Cruz/Proyecto-Simulacion/blob/main/Proyecto-GR09.ipynb)

1. Abre el notebook con el botón de Colab.
2. Si Colab solicita iniciar sesión, entra con tu cuenta de Google.
3. En el menú **Entorno de ejecución**, selecciona **Ejecutar todas**. También puedes ejecutar las celdas en orden con el botón de reproducción.
4. Si aparece una solicitud de acceso al entorno, autorízala. El notebook no necesita montar Google Drive ni cargar archivos adicionales.
5. Al terminar, las tablas y gráficas aparecerán debajo de las celdas correspondientes. Para guardar una copia con tus resultados, selecciona **Archivo → Guardar una copia en Drive**.

## Entorno y dependencias

El notebook está preparado para Python 3 en Google Colab. Requiere:

- NumPy
- SciPy
- pandas
- Matplotlib
- IPython (incluido en Colab)

Colab normalmente ya incluye estas bibliotecas. Si el entorno indica que alguna falta, ejecuta esta celda al inicio del notebook y luego selecciona **Entorno de ejecución → Reiniciar y ejecutar todo**:

```python
%pip install numpy scipy pandas matplotlib
```

La ejecución completa puede tardar unos minutos debido a las iteraciones numéricas y a los diagnósticos de convergencia y refinamiento de malla.

## Archivo principal

- [`Proyecto-GR09.ipynb`](Proyecto-GR09.ipynb): desarrollo, cálculos, diagnósticos, visualizaciones y conclusiones del proyecto.

## Alcance del modelo

El notebook documenta las hipótesis, condiciones de frontera, métodos numéricos y limitaciones del modelo adoptado. En particular, advierte que no se impone la ecuación de continuidad y que la salida nula es una hipótesis académica simplificada. Consulta las secciones finales del notebook al interpretar los resultados.
