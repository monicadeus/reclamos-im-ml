# ¿Qué reclamos urbanos se resuelven en una semana? Intendencia de Montevideo

Comparación de siete familias de modelos para anticipar, al momento del ingreso, si un reclamo del
Sistema Único de Reclamos de la Intendencia de Montevideo se resuelve en **7 días o menos**, con
validación temporal y análisis espacial de la ciudad.

> Proyecto en equipo del curso **Machine Learning** (Ingeniería en Análisis de Datos e IA,
> Universidad Católica del Uruguay, 2026). Equipo: Sebastián Bascou, Mónica Deus, Valentino Repetto y Matihas Sastre.

## Datos

[Reclamos registrados en el SUR](https://catalogodatos.gub.uy/dataset/reclamos-registrados-en-el-sistema-unico-de-reclamos-de-la-intendencia-de-montevideo)
(datos abiertos, 1,7 millones de filas). Se trabaja con los ingresos de 2017–2018 para entrenar y **se aparta 2019
como prueba final**, evaluada una sola vez, porque así se usaría el modelo: entrenado con el pasado y aplicado al futuro.

## Resultados sobre 2019

| Familia | AUC | AP |
|---|---|---|
| Línea base: regresión logística sin ubicación | 0,742 | 0,698 |
| k vecinos | 0,695 | 0,620 |
| Árbol de decisión | 0,738 | 0,645 |
| SVM, núcleo RBF | 0,727 | 0,682 |
| Bosque aleatorio | 0,758 | 0,665 |
| **Boosting (XGBoost)** | **0,770** | **0,707** |
| Red neuronal (MLP) | 0,748 | 0,684 |

- **La validación al azar engaña.** El bosque aleatorio era el mejor en validación (AUC 0,811), pero sobre 2019 cae al tercer lugar
  y queda **por debajo de la línea base en AP**. Los modelos que más dependen de la ubicación son los que más caen. Medimos esa brecha
  contra validación temporal y contra *k-fold* con filas mezcladas.
- **Qué determina el plazo:** el tipo de problema es, por lejos, la variable más importante. La ubicación parece importante según la
  impureza de los árboles, pero la importancia por permutación sobre 2019 muestra que aporta mucho menos al generalizar.
- **Recomendación:** XGBoost, que es el mejor en las dos métricas y entrena mucho más rápido que el bosque aleatorio.

## Qué incluye

El [notebook](notebooks/reclamos_im.ipynb) tiene 8 secciones:

1. Datos, respuesta y población: ingesta, contraste con la descripción publicada de los campos, exclusiones y su sesgo
2. Línea base
3. Coordenadas: proyección a metros (UTM 21S) y qué necesita cada familia de modelos
4. Focos espaciales con agrupamiento (k-means, jerárquico, DBSCAN)
5. El agrupamiento como atributo del modelo
6. Seis familias con ajuste de hiperparámetros sobre validación temporal (`TimeSeriesSplit`)
7. Validación y comparación final sobre 2019, con costo de cómputo
8. Importancias (impureza vs. permutación) y conclusiones

## Tecnologías

Python · pandas · scikit-learn · XGBoost · pyproj · matplotlib / seaborn

## Cómo reproducirlo

Descargar el CSV del catálogo, guardarlo como `notebooks/reclamos_im.csv` (no se incluye en el repositorio) y ejecutar:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/reclamos_im.ipynb
```

La ejecución completa tarda varios minutos por el ajuste de hiperparámetros de la SVM, el bosque y la red.
