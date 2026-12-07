# Formulacion formal de las Partes 1 y 2, y prueba de NP-dureza

## Parte 1: problema del oraculo exacto

### Entrada

- Un conjunto finito de ranuras `R = {1, ..., m}`.
- Para cada ranura `r`, un conjunto de opciones `A_r` (en este proyecto, `|A_r| = 8`).
- Un conjunto de instancias visibles `I = {i_1, ..., i_n}`.
- Para cada instancia `i_j`, un verificador binario `V_j(y) in {0,1}` sobre la salida textual `y`.
- Un generador (oraculo) `G(x, i_j)` que produce una salida para configuracion `x` e instancia `i_j`.

### Tamano general

Definimos el tamano de entrada como:

`|Entrada| = O(sum_r |A_r| + sum_j |i_j| + sum_j |V_j|)`

mas la codificacion de hiperparametros (por ejemplo temperatura).

### Espacio de configuraciones

Una configuracion es:

`x = (a_1, ..., a_m, t)` con `a_r in A_r` y temperatura `t`.

El espacio total es:

`X = A_1 x ... x A_m x T`.

### Salida y objetivo

Se define la precision en un conjunto `S` como:

`f_S(x) = (1/|S|) * sum_{i in S} 1[ V_i( G(x, i) ) = 1 ]`

Objetivo de optimizacion (Parte 1):

`max_{x in X} f_I(x)`

Version de decision:

Dado un umbral `tau in [0,1]`, decidir si existe `x` tal que `f_I(x) >= tau`.

### Restricciones

- Dominio discreto por ranura: `a_r in A_r`.
- Temperatura en dominio permitido `t in T`.
- Cada instancia se puntua en modo todo-o-nada.

## Parte 2: busqueda con presupuesto de consultas

La Parte 2 agrega costo de consulta y restriccion de presupuesto.

### Entrada adicional

- Presupuesto `B` de consultas elementales configuracion-instancia.

### Variable de asignacion

Sea `q_{x,i} in {0,1}` una variable que indica si se consulta el par `(x,i)`.

Restriccion presupuestal:

`sum_{x in X} sum_{i in I_busqueda} q_{x,i} <= B`

En implementacion con cache, cada par distinto cuenta una sola vez.

### Objetivo formal

Como la busqueda es adaptativa, la formulacion completa se expresa como una politica `pi`:

- `pi` decide la siguiente consulta segun historial.
- Tras consumir presupuesto `B`, retorna una configuracion `x_hat`.

Objetivo:

`max_pi E[ f_{I_val}(x_hat_pi) ]`

En la version determinista usada en el notebook, se aproxima con:

`max f_{I_busqueda}(x)`

sujeto a `consultas_usadas <= B`, y luego se valida `x` en validacion separada.

## Prueba de NP-dureza (reduccion desde 3-SAT)

Probamos NP-dureza de la version de decision del problema.

### Problema fuente

Instancia de 3-SAT con variables `u_1, ..., u_n` y clausulas `C_1, ..., C_k`.

### Transformacion polinomial

Construimos una instancia del problema del oraculo asi:

1. Crear una ranura por variable: `r_j` para `u_j`.
2. Definir dos opciones semanticas por ranura:
   - opcion 0 representa `u_j = False`
   - opcion 1 representa `u_j = True`
3. Si el marco exige 8 opciones por ranura, las opciones 2..7 se hacen dominadas (siempre fallan), sin afectar la reduccion.
4. Crear una instancia-verificador por clausula `C_l`.
5. Definir `V_l` para que acepte si y solo si la asignacion inducida por `x` satisface `C_l`.

Tamano de la transformacion: `O(n + k)` mas codificacion lineal de clausulas.

### Equivalencia (dos implicaciones)

(=>) Si la formula 3-SAT es satisfacible, existe una asignacion booleana `alpha` que satisface todas las clausulas. Tomando la configuracion `x_alpha` que codifica `alpha` en las ranuras, cada `V_l` acepta. Entonces `f_I(x_alpha) = 1`.

(<=) Si existe configuracion `x` con `f_I(x) = 1`, todos los verificadores de clausula aceptan. Por construccion, eso implica que la asignacion booleana inducida por `x` satisface cada clausula. Luego la formula 3-SAT es satisfacible.

Concluimos que decidir si existe `x` con precision 1 es NP-duro. Por extension, maximizar precision bajo presupuesto `B` (Parte 2) es al menos NP-duro.

## Costo de transformacion y tamano

- Construccion de ranuras: lineal en `n`.
- Construccion de verificadores de clausula: lineal en `k`.
- Total: polinomial en el tamano de la instancia 3-SAT.

Por tanto, la reduccion es valida y completa.
