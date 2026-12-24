# 🎄 Jingle Bells con LEDs en Arduino UNO — NeoBotics

Proyecto didáctico de electrónica y programación con **Arduino UNO** que reproduce una versión extendida de *Jingle Bells* (estrofa, coro y cierre) en un buzzer pasivo, sincronizada con una secuencia visual en **8 LEDs** (pines 11 al 4).

Pensado para que cualquier estudiante o principiante pueda armarlo, entender cómo funciona y modificarlo sin experiencia previa.

---

## 🛠️ Materiales necesarios

| Componente | Cantidad | Notas |
| :--- | :---: | :--- |
| Arduino UNO | 1 | Placa principal (con cable USB de datos) |
| Buzzer pasivo | 1 | **Importante:** debe ser pasivo (no activo) para cambiar de tono |
| LEDs (5 mm) | 8 | Cualquier color; se recorren del pin 11 al 4 |
| Resistencias para LEDs | 8 | `220 Ω` a `330 Ω` (una por cada LED) |
| Resistencia para buzzer | 1 | `100 Ω` a `220 Ω` (opcional, para bajar el volumen) |
| Protoboard y cables jumper | 1 set | Conexiones ordenadas y tierra común (`GND`) |

---

## 🔌 Conexiones

| Componente | Pin del Arduino UNO | Conexión |
| :--- | :---: | :--- |
| Buzzer pasivo | Pin `3` | Pin `3` → resistencia (opcional) → positivo (`+`). Negativo (`-`) → `GND` |
| LED 1 al LED 8 | Pines `11` al `4` | Pin → resistencia (`220 Ω` - `330 Ω`) → pata larga (`+`). Pata corta (`-`) → `GND` |

> **Recorrido de los LEDs:** el código los enciende en orden descendente (`11, 10, 9, 8, 7, 6, 5, 4`).

---

## 🚀 Cómo replicarlo y subir el código

1. Abre el **Arduino IDE** en tu computador.
2. Conecta el Arduino UNO por USB y selecciona:
   * **Placa:** `Arduino Uno`
   * **Puerto:** el puerto `COM` (Windows) o `/dev/ttyUSB*` / `/dev/ttyACM*` (Linux) que corresponda a tu placa.
3. Abre el archivo `.ino` de este repositorio (o pega el código en un sketch nuevo).
4. Haz clic en **Subir (Upload)** y disfruta la música y las luces.

---

## ⚠️ Solución rápida de problemas

* **Error `not in sync: resp=0x00` / `programmer is not responding`:** desconecta cualquier cable de los pines `0` (`RX`) y `1` (`TX`), revisa que el cable USB sea de datos (no solo de carga), verifica el puerto seleccionado y prueba pulsar `RESET` en la placa justo al iniciar la subida.
* **Algún LED no enciende:** revisa la polaridad (la pata más corta va a `GND`), que la resistencia esté bien conectada y que ningún jumper esté suelto.
* **Suena un solo tono fijo:** probablemente estás usando un **buzzer activo** en vez de un **buzzer pasivo**.

---

## 💡 Ideas para mejorar el proyecto

* Agregar un pulsador para pausar la melodía o cambiar de villancico.
* Modificar la variable `bpm` en el código para hacer la canción más rápida o más lenta.
* Invertir el orden del arreglo `ledPins` (`4` al `11`) para cambiar la dirección del efecto visual.

---

**Desarrollado por:** Taller Escolar de Robótica **NeoBotics** — Escuela Algarrobal, Colina.  
**Web:** [neobotics-online.github.io](https://neobotics-online.github.io)
