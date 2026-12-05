# De un dataset crudo de 205 coches a cinco conclusiones verificables

**Data Wrangling y EDA · Dataset Automobile (UCI) · Python, pandas y DuckDB**

Los datos de un repositorio público no se analizan tal cual: llegan con nulos y tipos erróneos que falsean cualquier cifra. Este proyecto recorre el proceso completo, de la descarga a las conclusiones, y justifica cada decisión de limpieza.

| 205 × 26 | 7 | 0 | 5 |
| :--- | :--- | :--- | :--- |
| filas y columnas analizadas | columnas con nulos, tratadas una a una | columnas de texto sin tipo definido | conclusiones obtenidas con SQL |

## Qué hice y qué conseguí

- **Qué hice.** Descargué el dataset con `ucimlrepo`, cuantifiqué los nulos antes de actuar, corregí los tipos y decidí variable a variable si imputar. Después consulté la tabla limpia con SQL (`DuckDB`).
- **Qué conseguí.** Una tabla lista para analizar y cinco hallazgos sobre marcas, riesgo asegurado, motores y potencia.
- **Qué demuestra.** Criterio: no imputé lo que habría sesgado el resultado (una variable con 20 % de nulos y la variable objetivo).

---

## Seis variables numéricas llegaban como texto y siete columnas tenían nulos

Los valores `?` obligaban a leer `normalized-losses`, `bore`, `stroke`, `horsepower`, `peak-rpm` y `price` como texto. Al convertirlas con `to_numeric` aparecieron los nulos, que se cuantificaron antes de decidir qué hacer con cada uno.

| Variable | Nulos | Decisión | Motivo |
| :--- | :--- | :--- | :--- |
| `normalized-losses` | 41 (20 %) | **Se conserva el nulo** | Imputar con la media global sesgaría la variable; se excluye solo donde se use |
| `price` | 4 (1,95 %) | **Se conserva el nulo** | Es la variable objetivo; no se inventa. Se aparta solo al analizar precio |
| `bore`, `stroke` | 4 cada una (1,95 %) | **Mediana** (3,31 y 3,29) | Robusta a atípicos; impacto mínimo |
| `horsepower`, `peak-rpm` | 2 cada una (0,98 %) | **Mediana** (95 CV y 5.200 rpm) | Mismo criterio |
| `num-of-doors` | 2 (0,98 %) | **Moda** (4 puertas) | Variable categórica |

**Resultado:** las columnas cualitativas pasan a `category`, `num-of-doors` a entero y no queda ninguna columna `object`. Los únicos nulos que persisten son decisiones deliberadas.

---

## La tabla limpia responde cinco preguntas con SQL

### 1. Tres marcas reúnen un tercio de la muestra

Toyota (32), Nissan (18) y Mazda (17) suman el 32,7 % de los 205 vehículos. Mercury (1) y Renault (2) tienen una representación insuficiente para sacar conclusiones por marca.


### 2. Predomina el riesgo asegurado positivo

El 55,1 % de los coches tiene calificación positiva, el 32,7 % está en 0 y solo el 12,2 % es negativa. No hay vehículos con valor -3.

### 3. El riesgo no se relaciona de forma lineal con el precio ni la potencia

Los niveles +1 y +2 son los más baratos (9.649 y 10.109 USD) y de menor potencia (90 CV). En +3 el precio sube a 17.221 USD y la potencia a 139 CV. La dispersión es alta, sobre todo en +1 (de 5.195 a 45.400 USD). El nivel -2 (n = 3) no es representativo.


### 4. La oferta mecánica es poco diversa

El 90,2 % usa gasolina y el 72,2 % monta motor `ohc`. Solo siete marcas ofrecen también diésel: Mazda, Mercedes-Benz, Nissan, Peugeot, Toyota, Volkswagen y Volvo. Porsche es la que más tipos de motor tiene (3) con solo 5 coches.

### 5. Más de la mitad de los coches de gasolina tiene menos de 100 CV

El 51,9 % de los 185 coches de gasolina queda por debajo de 100 CV. El intervalo más frecuente es 65-70 CV (27 coches). La asimetría positiva deja una cola de pocos coches de alta potencia, hasta el intervalo 285-290 CV.



---

## Con 205 coches, las conclusiones son descriptivas y tienen límites claros

- Varias marcas tienen menos de cinco coches y el nivel de riesgo -2 solo tres, por lo que sus medias son frágiles.
- El 20 % de nulos en `normalized-losses` impide cualquier análisis de siniestralidad con esa variable.
- Los resultados describen asociaciones en esta muestra; no establecen causas.
- Cada conclusión se puede comprobar: las consultas SQL y sus resultados están en el notebook.

---
