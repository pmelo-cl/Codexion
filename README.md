<div align="center">

# Codexion

**Simulador concurrente de programadores y dongles USB con planificación FIFO/EDF**

![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black) ![42 Madrid](https://img.shields.io/badge/42-Madrid-000000?logo=42&logoColor=white) ![Nota 42](https://img.shields.io/badge/Nota-100%2F100-success)

</div>

> *Este proyecto ha sido creado como parte del currículo de 42 por pmelo-cl.*

| | |
|:--|:--|
| **Tipo** | Proyecto del Common Core · Milestone 3 |
| **Lenguaje** | C (`-Wall -Wextra -Werror -pthread`) |
| **Concurrencia** | Hilos POSIX · mutexes · variables de condición |
| **Nota** | 100/100 |

## Índice

- [Descripción](#descripción)
- [Instrucciones](#instrucciones)
- [Sincronización](#mecanismos-de-sincronización)
- [Casos de bloqueo](#casos-de-bloqueo-resueltos)
- [Recursos](#recursos)

## Descripción

Simulación de programadores que comparten un espacio de trabajo y necesitan **dos dongles USB adyacentes** para compilar. Cada programador es un hilo y alterna tres fases:

1. **Compilación**: toma sus dos dongles adyacentes.
2. **Depuración**: descanso sin dongles.
3. **Refactorización**: otra fase sin dongles antes de volver a compilar.

La simulación termina con éxito cuando todos completan el número de compilaciones requerido, o con fracaso si alguno no empieza a compilar antes de su *deadline* personal (*burnout*). Los dongles se asignan con una política **FIFO** (orden de llegada) o **EDF** (*Earliest Deadline First*: gana quien tenga el plazo de burnout más cercano).

## Instrucciones

```bash
make        # genera ./codexion (reglas: all, clean, fclean, re)

./codexion number_of_coders time_to_burnout time_to_compile time_to_debug \
           time_to_refactor number_of_compiles_required dongle_cooldown scheduler
```

| Parámetro | Descripción | Rango |
|:--|:--|:--|
| `number_of_coders` | Programadores (y dongles) | ≥ 2 |
| `time_to_burnout` | Ms máximos sin empezar a compilar | ≥ 1 |
| `time_to_compile` / `time_to_debug` / `time_to_refactor` | Duración de cada fase (ms) | ≥ 1 |
| `number_of_compiles_required` | Compilaciones por programador para terminar | ≥ 1 |
| `dongle_cooldown` | Enfriamiento de un dongle tras liberarse (ms) | ≥ 0 |
| `scheduler` | `fifo` o `edf` | — |

```bash
./codexion 3 500 200 100 100 2 0 edf
```

**Salida** (protegida por un mutex, nunca se mezclan líneas):

```text
<timestamp_ms> <coder_id> has taken a dongle
<timestamp_ms> <coder_id> is compiling | is debugging | is refactoring
<timestamp_ms> <coder_id> burned out
```

## Mecanismos de sincronización

| Primitiva | Uso |
|:--|:--|
| `pthread_mutex_t` | Protege cada dongle, el estado de cada programador (`state_mutex`), la bandera global `running` y la salida (`print_mutex`) |
| `pthread_cond_t` | Cada dongle tiene su variable de condición; el monitor tiene la suya |
| `pthread_cond_wait` / `timedwait` | Los programadores esperan en la cola del dongle; el monitor despierta justo en el siguiente deadline |
| `pthread_cond_broadcast` | Al liberar un dongle se despierta a toda la cola, que reevalúa quién va primero y si pasó el cooldown |

**Sin condiciones de carrera**: `occupied` y `cooldown_end` solo cambian bajo el mutex del dongle (igual que sus colas); `state` y `deadline`, bajo `state_mutex`; `running`, bajo `running_mutex`.

## Casos de bloqueo resueltos

- **Deadlock**: los dongles se adquieren siempre en orden ascendente de dirección de memoria, lo que elimina la espera circular (condición de Coffman).
- **Inanición**: FIFO atiende al que más lleva esperando; EDF prioriza al plazo más próximo.
- **Cooldown**: los hilos en cola reciben `broadcast` y comprueban si el dongle ya está disponible.
- **Burnout preciso**: un hilo monitor independiente vigila los deadlines (solo de quienes aún no han terminado) y emite el mensaje dentro de los 10 ms posteriores al evento real. Cuando un programador pasa a *idle* avisa al monitor con `pthread_cond_signal`.
- **Fin ordenado**: una bandera `running` bajo mutex y un `broadcast` final permiten a todos los hilos terminar y liberar recursos.

## Recursos

- `man pthreads` · *Programming with POSIX Threads*, David R. Butenhof.

### Uso de IA

Se usó IA para generar ejemplos de estructuras de datos para las colas de espera, revisar la lógica de prevención de deadlocks en la adquisición ordenada de dongles y obtener sugerencias sobre `pthread_cond_timedwait` con tiempos absolutos.

## Autoría

**Pau Meló Climent** · [@pmelo-cl](https://github.com/pmelo-cl) · [LinkedIn](https://linkedin.com/in/pau-mel%C3%B3-climent-b6b42b254)

Progreso completo del Common Core: [42Cursus](https://github.com/pmelo-cl/42Cursus)
