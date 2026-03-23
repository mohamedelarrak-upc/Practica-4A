# Práctica 4A — Introducción a Multitarea con FreeRTOS en ESP32

## Descripción

Esta práctica introduce el concepto de **sistemas operativos en tiempo real (RTOS)** mediante la implementación de multitarea en un ESP32 usando **FreeRTOS**.

El objetivo es comprender cómo el planificador de FreeRTOS divide el tiempo de CPU entre varias tareas que se ejecutan de forma concurrente.

---

## Ejercicio 1 — Dos tareas imprimiendo por puerto serie

Se crean dos tareas independientes que imprimen mensajes por el puerto serie cada segundo:

- `loopTask` (la función `loop()` de Arduino): imprime `"this is ESP32 Task"`
- `anotherTask` (creada manualmente): imprime `"this is another Task"`

Ambas tareas tienen la misma prioridad y comparten el tiempo de CPU. Cuando una llama a `delay()`, cede el control al planificador, que ejecuta la otra.

### Salida esperada por el puerto serie

```
this is ESP32 Task
this is another Task
this is ESP32 Task
this is another Task
...
```

---

## Ejercicio 2 — Dos tareas sincronizadas con semáforo (para casa)

Se implementan dos tareas que controlan un LED de forma sincronizada:

- `TaskEncender`: enciende el LED y libera el semáforo
- `TaskApagar`: apaga el LED y libera el semáforo

El **semáforo binario** garantiza que las tareas se turnen en orden estricto, evitando que ambas actúen al mismo tiempo.

### Salida esperada

```
>> LED ENCENDIDO
>> LED APAGADO
>> LED ENCENDIDO
>> LED APAGADO
...
```

---

## Hardware necesario

| Componente | Cantidad |
|---|---|
| ESP32-S3 | 1 |
| LED | 1 |
| Resistencia 220Ω | 1 |
| Cables | varios |
| Protoboard | 1 |

## Conexiones

| ESP32-S3 | Componente |
|---|---|
| GPIO 2 | LED (con resistencia 220Ω) |
| GND | PIN corto del LED |

---

## Configuración PlatformIO

```ini
[env:esp32-s3-devkitc-1]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
monitor_speed = 115200
```

---

## Conceptos aprendidos

- Creación de tareas con `xTaskCreate()`
- Uso de `vTaskDelay()` para ceder la CPU
- Semáforos binarios con `xSemaphoreCreateBinary()`
- Sincronización entre tareas con `xSemaphoreTake()` y `xSemaphoreGive()`
- Diferencia entre `delay()` y `vTaskDelay()`

---

## Referencias

- [FreeRTOS Official Docs](https://www.freertos.org/)
- [ESP32 FreeRTOS GitHub](https://github.com/uagaviria/ESP32_FreeRtos)