# Manual técnico — Segunda entrega G1

## Ejecución y dependencias

La implementación está integrada en `segunda_entrega_colab_corregido.ipynb`, celdas 4–10. No hay módulo Python separado para segunda entrega. El notebook usa la base (`oraculo.py`, `ayudas.py`, `datos_visibles.json`) y prepara las dependencias en la celda 2: paquetes Python, datos de NLTK (`punkt`, `punkt_tab`, taggers) y `open-instruct` en `/content/open-instruct`.

La celda 1 controla el perfil. `FAST_MODE=True` limita la búsqueda a 8 instancias y 16 configuraciones por temperatura; evalúa los ganadores sobre 100 instancias reales. `FAST_MODE=False` restaura los tamaños completos. La evidencia del perfil rápido no equivale al control completo de eliminación ni al backtracking exhaustivo.

## Parámetros de control

| Parte | Perfil rápido | Perfil completo |
|---|---|---|
| Búsqueda de eliminación | `N_SEARCH=8`, `N_CAP=8`, `CONFIG_LIMIT=16` | `N_SEARCH=100`, `N_CAP=100`, `CONFIG_LIMIT=32768` |
| Eliminación con temperaturas | 16 configuraciones por temperatura; 48 total | 32768 por temperatura; 98304 total |
| Evaluación de ganadores | 100 instancias de búsqueda | 100 instancias de búsqueda |
| Coordenadas | muestra 4, una pasada; presupuesto parejo 144 | muestra 20, cuatro pasadas; presupuesto parejo 2820 |
| Recocido simulado | 35 pasos | 140 pasos |
| Bandits | 8 brazos, pool de 8, `B=[16,32,64,128,256]`, 100 repeticiones | 128 brazos, pool de 100, `B=[500,1000,2000,4000,8000]`, 100 repeticiones |
| Backtracking | 2 valores por ranura, 32 hojas; muestra 4 | 8 valores por ranura, 32768 hojas; muestra 20 |

Las 100 repeticiones de bandits reutilizan una matriz de resultados reales calculada en GPU para cada brazo y el pool de instancias. El benchmark mide por separado costo en frío con caché limpia y costo algorítmico sobre la matriz precalculada.

## Costos teóricos

- Eliminación sucesiva: `Q = sum_r K_r * min(n, n0*2^r)`, donde `K_{r+1}=floor(K_r/2)`. En perfil completo da 280376 para `K=32768` y 841428 para `K=98304`, `n0=1`, `n=100`.
- Coordenadas: la versión corregida no vuelve a evaluar la configuración actual. Hace una evaluación inicial y hasta 7 vecinos por ranura y pasada: `Q <= s(1+35P)`. Con `s=4,P=1`, 144 consultas; con `s=20,P=4`, 2820.
- Recocido: `Q <= s(1+S)`. El presupuesto se iguala al de coordenadas en el control comparativo.
- Uniforme: `O(B)` pulls y selección `O(1)` por paso.
- UCB1: `O(B)` pulls y `O(BK)` costo de selección al recorrer `K` brazos por paso. Se mide sobre la matriz real precalculada.
- Backtracking: con `v` valores en cada una de cinco ranuras, visita `v^5` hojas y `sum_{i=0}^5 v^i` nodos recursivos. El perfil completo tiene `v=8`; el rápido usa `v=2`.

La búsqueda local por coordenadas no garantiza el óptimo global. El contraejemplo de la celda 10 inicia en `(A1,B1)`, se queda en valor 1 y el óptimo global tiene valor 3.

## Evidencias y empaquetado

La ejecución crea JSON para controles, un CSV de resultados por repetición de bandits y cinco CSV de benchmark: eliminación, eliminación con temperatura, coordenadas, recocido y bandits. Los registros separan tiempo total, tiempo del oráculo y tiempo del algoritmo cuando corresponde. No se incluyen mediciones reales fabricadas: los archivos se generan al ejecutar el notebook.

La celda 12 empaqueta evidencias, `README.md`, este manual, la guía técnica y `entrega.json`.
