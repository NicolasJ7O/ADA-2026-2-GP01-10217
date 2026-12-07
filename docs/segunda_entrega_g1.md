# Segunda entrega G1 — informe técnico

La implementación ejecutable está en `segunda_entrega_colab_corregido.ipynb`. La celda 1 ofrece un perfil rápido para depurar y un perfil completo para reproducir los tamaños de aceptación. El perfil rápido no sustituye la evidencia del perfil completo.

## 1. Emparejamiento algoritmo-variante

- Eliminación sucesiva: variante de temperatura con `0.0`, `0.3` y `0.7`.
- Búsqueda local por coordenadas: comparación con recocido simulado.
- Reparto uniforme: comparación con UCB1.
- Backtracking recursivo: referencia exhaustiva del espacio de configuraciones.

## 2. Tamaño de entrada y costo

### 2.1 Eliminación sucesiva

Sea `K_r` el número de configuraciones vivas en la ronda `r`, `n0` el tamaño inicial por configuración y `n` el tope de instancias por ronda. La implementación conserva `floor(K_r/2)` configuraciones y usa `m_r=min(n,n0*2^r)` instancias. Por tanto:

`Q = sum_r K_r * m_r`, con `K_0=K` y `K_{r+1}=floor(K_r/2)` hasta que quede una configuración.

En perfil completo, `K=32768`, `n0=1`, `n=100` da `280376`; el espacio combinado de tres temperaturas tiene `K=98304` y da `841428`. En perfil rápido, se usan 16 configuraciones por temperatura, 48 combinadas, `n=8` y ocho instancias para la búsqueda. Los totales rápidos son distintos.

Los ganadores de ambos controles se evalúan además sobre las 100 instancias reales de búsqueda. Las 87 instancias de validación no participan en la búsqueda.

### 2.2 Búsqueda por coordenadas

Hay cinco ranuras con ocho opciones cada una. La versión corregida evalúa la configuración inicial una vez y luego hasta siete vecinos por ranura y pasada; no repite la evaluación de la configuración actual. Para muestra `s` y `P` pasadas:

`Q <= s * (1 + 35P) = O(sP)`.

El perfil rápido usa `s=4`, `P=1` y presupuesto de 144 consultas; el completo usa `s=20`, `P=4` y presupuesto de 2820. El recocido recibe el mismo presupuesto, con hasta `S=budget/s - 1` pasos y costo `Q <= s(1+S)`.

### 2.3 Reparto uniforme y UCB1

La celda 9 evalúa primero `ARMS` configuraciones sobre las 100 instancias reales de búsqueda y construye una matriz binaria de recompensas para el pool. Esta inferencia real ocurre una vez; las 100 repeticiones de cada presupuesto operan sobre la matriz precalculada.

Con presupuesto `B`, uniforme realiza `B` pulls y selecciona en `O(1)` por paso. UCB1 realiza `B` pulls y calcula los índices de `K` brazos por paso, con costo `O(BK)`. Para las repeticiones, la celda reporta precisión real del brazo recomendado, regret simple y acumulado. Bajo recompensas acotadas e i.i.d. por brazo, UCB1 tiene la garantía clásica de regret sublineal.

En ambos perfiles hay cinco presupuestos y 100 repeticiones. El perfil rápido reduce brazos a 8, pool a 8 y `B` a `[16,32,64,128,256]`; el completo usa 128 brazos, pool de 100 y `[500,1000,2000,4000,8000]`.

### 2.4 Backtracking

El backtracking recorre recursivamente las cinco ranuras. Con `v` opciones por ranura visita `v^5` hojas y `sum_{i=0}^5 v^i` nodos. En perfil completo `v=8`, por tanto evalúa 32768 hojas. El perfil rápido usa `v=2`, 32 hojas. La precisión del ganador se vuelve a medir sobre 100 instancias reales de búsqueda.

### 2.5 Benchmarks

La celda 10 mide cinco tamaños por pieza con caché temporal limpia para el costo en frío. Incluye eliminación base, eliminación con temperatura, coordenadas, recocido y bandits. Para los bandits separa tiempo de oráculo en frío y tiempo algorítmico puro sobre la matriz real precalculada. Los tamaños usados dependen de `FAST_MODE` y se registran en los CSV.

## 3. Garantía y contraejemplo

La búsqueda por coordenadas no garantiza el óptimo global. El control reproducible inicia en `(A1,B1)`: la búsqueda por coordenadas termina en valor `1`, mientras el óptimo global `(A2,B2)` vale `3`. UCB1 cuenta con garantía de regret sublineal bajo las hipótesis de recompensas acotadas e i.i.d. por brazo.

## 4. Evidencias

El notebook escribe JSON de controles, CSV con resultados por repetición de bandits y cinco CSV de benchmarks. Los controles incluyen semilla, resultados, duración y traza. El JSON de bandits conserva las trazas de la primera repetición para cada presupuesto y el CSV conserva los resultados de todas las repeticiones. Cuando aplica, los archivos separan duración total, tiempo dentro del oráculo y tiempo algorítmico.

La carpeta `evidencias/` de esta copia está vacía; no se presentan mediciones ficticias. La ejecución en Colab debe generar los archivos antes de la entrega. Para evidencias que cumplan las escalas completas, ejecutar con `FAST_MODE=False`.

## 5. Ejecución

Abre `segunda_entrega_colab_corregido.ipynb` y ejecuta sus celdas en orden con GPU. La celda 2 instala dependencias, descarga `punkt`, `punkt_tab` y taggers de NLTK, y deja `open-instruct` en `/content/open-instruct`. La celda 12 genera el ZIP de entrega.

`validar_entrega.ipynb` es independiente: carga la configuración de `entrega.json` y la mide en una muestra de validación; no ejecuta búsqueda con ese conjunto.
