# PCB del mando del headtracker (ESP32)

Diseño en KiCad de una placa de circuito impreso para el **mando** (transmisor) de un sistema de headtracking inalámbrico. La placa reemplaza el montaje en protoboard e integra alimentación por batería LiPo, para que el mando sea autónomo.

Es una etapa posterior y aparte del proyecto original: el firmware y el prototipo están en el repositorio [headtracking-esp32](https://github.com/Leovxr/headtracking-esp32).

**Autor:** Leonardo Vásquez Retamal · **Herramienta:** KiCad 10 · **Estado:** diseño terminado, no fabricado

![Vista 3D de la placa](docs/imagenes/headtracker_mando_3D.png)

## Características

- PCB de **2 capas**, **78 × 70 mm**, componentes de agujero pasante (THT) para soldar a mano.
- **ESP32 DevKit V1 (30 pines)** y **módulo GY-521 (MPU6050)** montados sobre headers hembra, removibles.
- **Alimentación autónoma:** batería LiPo 1S (conector JST-PH) → cargador **TP4056** USB-C con protección → interruptor ON/OFF → elevador **MT3608** a 5 V → VIN del ESP32.
- 3 LEDs de estado (verde, amarillo, rojo) y botón de recentrado, con las mismas conexiones que usa el firmware.
- **Plano de tierra (GND)** en ambas capas y **zona sin cobre bajo la antena** del ESP32.

## Conexiones principales

| Señal | Pin ESP32 | Destino |
|---|---|---|
| SDA / SCL (I2C) | GPIO21 / GPIO22 | GY-521 (MPU6050) |
| Botón de recentrado | GPIO23 | SW1 (a GND, pull-up interno) |
| LED rojo / amarillo / verde | GPIO27 / GPIO26 / GPIO25 | LED + resistencia 330 Ω |
| Alimentación | VIN (5 V) / 3V3 | Salida MT3608 / VCC del GY-521 |

## Proceso de diseño

1. **Esquemático** a partir del montaje en protoboard y del código del transmisor, verificado con ERC (0 errores).
2. **Huellas propias** para los tres módulos (TP4056, MT3608 y GY-521), con su contorno y zona de reserva, en la biblioteca `headtracker_modulos`.
3. **Ubicación de componentes:** alimentación agrupada y separada del sensor, USB-C del cargador en el borde de la placa, nada debajo del DevKit y orientación del MPU igual a la del prototipo, porque el firmware depende de ella.
4. **Ruteo manual** con clases de red: 0,6 mm para alimentación y 0,3 mm para señales.
5. **Verificación:** DRC con 0 errores, sin conexiones pendientes y con la placa coincidiendo con el esquemático. Hay un aviso excluido a propósito: la serigrafía del TP4056 toca el borde porque el módulo va alineado para dejar accesible el USB-C. El reporte está en [`docs/DRC_headtracker_mando_v1.rpt`](docs/DRC_headtracker_mando_v1.rpt).
6. **Archivos de fabricación:** Gerbers y taladrado (Excellon).

## Contenido del repositorio

```
kicad/          Proyecto KiCad (esquemático, placa y biblioteca de huellas propias)
fabricacion/    Gerbers y archivos de taladrado comprimidos, listos para un fabricante
docs/           Esquemático en PDF, reporte DRC e imágenes 3D
```

Para abrir el proyecto, abre `kicad/headtracker_mando.kicad_pro` con KiCad 10 o superior. La biblioteca de huellas propias se carga sola desde la carpeta del proyecto.

## Notas

- La **posición de los pads** de las huellas de los módulos se tomó de planos de referencia y medidas típicas. Las del MT3608 vienen de un plano con cotas; las del TP4056 y el GY-521 son aproximadas, porque varían según el fabricante. Antes de fabricar hay que verificarlas con los módulos reales.
- El MT3608 debe ajustarse a 5 V con su potenciómetro antes de conectar el ESP32.

| Vista superior | Vista inferior |
|---|---|
| ![Vista superior](docs/imagenes/headtracker_mando_top.png) | ![Vista inferior](docs/imagenes/headtracker_mando_bottom.png) |
