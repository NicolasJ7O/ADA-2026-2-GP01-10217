# Proyecto Oráculo — Segunda entrega G1

La solución de la primera entrega se conserva. El flujo actualizado de segunda entrega está en `segunda_entrega_colab_corregido.ipynb`; no depende de un módulo Python nuevo. Usa `oraculo.py`, `ayudas.py` y `datos_visibles.json` de la primera entrega.

## Colab y perfiles

Abre `segunda_entrega_colab_corregido.ipynb`, selecciona una T4 y ejecuta las celdas en orden. La celda 2 instala las dependencias, prepara los datos NLTK (`punkt`, `punkt_tab` y taggers) y clona `open-instruct` en `/content/open-instruct`, que es la ruta que espera `oraculo.py`.

La celda 1 inicia con `FAST_MODE = True`:

- usa 8 instancias para la búsqueda rápida y 16 configuraciones por temperatura (48 en el espacio combinado);
- evalúa los configuraciones ganadoras en 100 instancias reales de búsqueda;
- conserva los 100 ensayos por presupuesto de bandits. Precalcula una matriz real de recompensas en GPU y corre los ensayos sobre esa matriz;
- reduce el backtracking a 2 valores por ranura (32 hojas), coordenadas a una pasada y recocido a 35 pasos;
- genera cinco tamaños por pieza en benchmarks, con caché aislada para medir el costo en frío.

El perfil rápido facilita comprobar el flujo, pero sus tamaños de eliminación y backtracking no satisfacen los controles completos de la guía. En `FAST_MODE = False` se recuperan 100 instancias de búsqueda, 32768 configuraciones base, 98304 configuraciones con temperaturas y backtracking de 32768 hojas. El control de eliminación debe contabilizar 280376 y 841428 consultas, respectivamente. La ejecución completa puede exceder dos horas en una T4.

El tiempo de `FAST_MODE` depende del rendimiento de Colab, las descargas y las respuestas generadas; el notebook no puede garantizar un límite de duración.

## Casos y evidencias

| Caso | Celda | Archivos principales |
|---|---:|---|
| Eliminación sucesiva y evaluación real del ganador | 6 | `control_eliminacion.json` |
| Eliminación con tres temperaturas | 7 | `control_eliminacion_temperatura.json` |
| Coordenadas frente a recocido, presupuesto parejo y evaluación real | 8 | `control_coordenadas.json`, `control_sa_vs_coordenadas.json` |
| Uniforme frente a UCB1, matriz real, presupuestos y 100 repeticiones | 9 | `control_uniforme_vs_ucb1.json`, `control_uniforme_vs_ucb1_reps.csv` |
| Backtracking recursivo, contraejemplo y benchmarks | 10 | JSON de controles y cinco CSV de benchmarks |

Los JSON guardan semilla, tiempos del algoritmo/oráculo, resultados y trazas de controles. El JSON de bandits incluye traza de la primera repetición por presupuesto; el CSV guarda métricas de las 100 repeticiones. La celda 12 empaqueta evidencias y documentos en `entrega_segunda_g1.zip`. Adjunta también `segunda_entrega_colab_corregido.ipynb` al entregar: el ZIP no contiene el notebook.

## Validación y documentos

`validar_entrega.ipynb` carga `entrega.json` y valida su configuración sobre una muestra de datos de validación. No usa ese conjunto para buscar. La formalización y análisis están en `docs/segunda_entrega_g1.md`; los parámetros y formatos de los archivos nuevos están en `MANUAL_TECNICO.md`.
