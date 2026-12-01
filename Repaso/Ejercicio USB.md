# Resolución Parte II – USB HID (Descriptor de Reporte de Mouse)

## 1. Objetivo del ejercicio

Modificar el **Descriptor de Reporte (Report Descriptor)** generado por defecto en STM32CubeIDE para un Mouse USB HID, de manera que el orden de los datos enviados al Host cambie sin alterar el tamaño total del descriptor (`HID_MOUSE_REPORT_DESC_SIZE`).

### Comparación de tramas (4 bytes en total)

* **Orden original:**
  | Byte 0 | Byte 1 | Byte 2 | Byte 3 |
  | :---: | :---: | :---: | :---: |
  | Botones (`XXXXX B3 B2 B1`) | Movimiento X | Movimiento Y | Rueda (Wheel) |

* **Orden deseado:**
  | Byte 0 | Byte 1 | Byte 2 | Byte 3 |
  | :---: | :---: | :---: | :---: |
  | Movimiento Y | Movimiento X | Rueda (Wheel) | Botones (`B3 B2 B1 XXXXX`) |

---

## 2. Conceptos clave de USB HID

Para entender las modificaciones, hay que tener en cuenta dos reglas fundamentales de la especificación **Device Class Definition for HID 1.11**:

1. **Orden secuencial de los ítems `Input`:** El Host interpreta los bytes del reporte exactamente en el mismo orden en que aparecen los ítems principales (`0x81`, *Input*) dentro del descriptor.
2. **Orden de bits dentro de un byte (LSB primero):** Cuando un byte se compone de varios campos de menor tamaño (como los 3 bits de botones y los 5 bits de relleno), los primeros campos declarados ocupan los **bits menos significativos (LSB)** y los siguientes ocupan los **bits más significativos (MSB)**.
   * Si primero se declaran 3 bits de botones y luego 5 de relleno: `X X X X X B3 B2 B1` (Botones en bits 0..2, relleno en bits 3..7).
   * Si primero se declaran 5 bits de relleno y luego 3 de botones: `B3 B2 B1 X X X X X` (Relleno en bits 0..4, botones en bits 5..7).

---

## 3. Cambios realizados paso a paso

### Paso 1: Mover el bloque de ejes antes del bloque de botones
En el descriptor original, el bloque de botones aparece primero (Byte 0) y el bloque de ejes después (Bytes 1, 2 y 3). Para que los ejes ocupen los **Bytes 0, 1 y 2**, simplemente trasladamos todo el bloque de `Generic Desktop` (ejes y rueda) al principio de la colección física (`Collection (Physical)`).

> **Nota sobre el tamaño:** Aunque `Usage Page (Generic Desktop)` (`0x05, 0x01`) ya fue declarado al inicio del descriptor, se mantiene al comienzo del bloque de ejes para conservar exactamente la misma cantidad de bytes que el descriptor original (`HID_MOUSE_REPORT_DESC_SIZE`).

### Paso 2: Invertir el orden de los ejes X e Y
Dentro del bloque de ejes, cada `Usage` se corresponde secuencialmente con los 3 campos de 8 bits definidos por `Report Size (8)` y `Report Count (3)`.
* **Original:**
  ```c
  0x09, 0x30, // Usage (X)
  0x09, 0x31, // Usage (Y)
  0x09, 0x38, // Usage (Wheel)
  ```
* **Modificado:**
  ```c
  0x09, 0x31, // Usage (Y)     -> Byte 0
  0x09, 0x30, // Usage (X)     -> Byte 1
  0x09, 0x38, // Usage (Wheel) -> Byte 2
  ```

### Paso 3: Invertir el relleno y los botones en el Byte 3
Para pasar de `XXXXX B3 B2 B1` a `B3 B2 B1 XXXXX`, debemos colocar primero los 5 bits de relleno (*Constant*) para que ocupen los bits 0 a 4 (LSB), y luego los 3 bits de los botones (*Data, Variable, Absolute*) para que ocupen los bits 5 a 7 (MSB).

* **Primero el relleno (bits 0 a 4):**
  ```c
  0x95, 0x01, // Report Count (1)
  0x75, 0x05, // Report Size (5)
  0x81, 0x01, // Input (Constant)
  ```
* **Luego los botones (bits 5 a 7):**
  ```c
  0x05, 0x09, // Usage Page (Buttons)
  0x19, 0x01, // Usage Minimum (1)
  0x29, 0x03, // Usage Maximum (3)
  0x15, 0x00, // Logical Minimum (0)
  0x25, 0x01, // Logical Maximum (1)
  0x95, 0x03, // Report Count (3)
  0x75, 0x01, // Report Size (1)
  0x81, 0x02, // Input (Data, Variable, Absolute)
  ```

---

## 4. Código final del Descriptor de Reporte

```c
__ALIGN_BEGIN static uint8_t HID_MOUSE_ReportDesc[HID_MOUSE_REPORT_DESC_SIZE] __ALIGN_END =
{
    0x05, 0x01,        // Usage Page (Generic Desktop)
    0x09, 0x02,        // Usage (Mouse)
    0xA1, 0x01,        // Collection (Application)
    0x09, 0x01,        //   Usage (Pointer)
    0xA1, 0x00,        //   Collection (Physical)

    /* --- Bytes 0, 1 y 2: Movimiento Y, Movimiento X, Rueda --- */
    0x05, 0x01,        //     Usage Page (Generic Desktop)
    0x09, 0x31,        //     Usage (Y)             <-- Byte 0
    0x09, 0x30,        //     Usage (X)             <-- Byte 1
    0x09, 0x38,        //     Usage (Wheel)         <-- Byte 2
    0x15, 0x81,        //     Logical Minimum (-127)
    0x25, 0x7F,        //     Logical Maximum (127)
    0x75, 0x08,        //     Report Size (8)
    0x95, 0x03,        //     Report Count (3)
    0x81, 0x06,        //     Input (Data, Variable, Relative)

    /* --- Byte 3: Botones (B3 B2 B1 X X X X X) --- */
    // 5 bits de relleno en los bits menos significativos (bits 0..4)
    0x95, 0x01,        //     Report Count (1)
    0x75, 0x05,        //     Report Size (5)
    0x81, 0x01,        //     Input (Constant)

    // 3 bits de botones en los bits más significativos (bits 5..7)
    0x05, 0x09,        //     Usage Page (Buttons)
    0x19, 0x01,        //     Usage Minimum (1)
    0x29, 0x03,        //     Usage Maximum (3)
    0x15, 0x00,        //     Logical Minimum (0)
    0x25, 0x01,        //     Logical Maximum (1)
    0x95, 0x03,        //     Report Count (3)
    0x75, 0x01,        //     Report Size (1)
    0x81, 0x02,        //     Input (Data, Variable, Absolute)

    0xC0,              //   End Collection (Physical)
    0xC0               // End Collection (Application)
};
```

---

## 5. Verificación de la trama resultante

| Byte | Bits | Contenido | Tipo |
| :---: | :---: | :--- | :--- |
| **Byte 0** | `7..0` | Movimiento en **Y** (`-127` a `127`) | Data, Variable, Relative |
| **Byte 1** | `7..0` | Movimiento en **X** (`-127` a `127`) | Data, Variable, Relative |
| **Byte 2** | `7..0` | Movimiento de **Rueda** (`-127` a `127`) | Data, Variable, Relative |
| **Byte 3** | `4..0` | Relleno (`XXXXX`) | Constant (Padding) |
| **Byte 3** | `7..5` | Botones (`B3`, `B2`, `B1`) | Data, Variable, Absolute |

* **Tamaño del descriptor:** Sin cambios (se mantiene idéntico a `HID_MOUSE_REPORT_DESC_SIZE`).