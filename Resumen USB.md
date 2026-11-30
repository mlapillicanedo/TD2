# Guía de Estudio: Protocolo USB, Endpoints, Descriptores y Clases

Este documento resume los fundamentos de hardware, arquitectura de comunicación, enumeración, descriptores y clases del estándar **Universal Serial Bus (USB)**, con especial énfasis en el funcionamiento de los **Endpoints** y la clase **HID (Human Interface Device)**, además de su implementación en el microcontrolador **LPC1769**.

---

## 1. Introducción, Componentes y Topología

El **USB** es un estándar industrial que define cables, conectores y protocolos para comunicar y alimentar periféricos desde una computadora. Su característica principal es que es un **protocolo centrado en el Host**: el Host inicia todas las transferencias y administra todo el tráfico del bus.

### Componentes del Bus
* **USB Host:** Administra la comunicación, controla errores, provee alimentación y encuesta (*polling*) a los dispositivos.
* **USB Root Hub:** Integrado en el Host. Detecta la conexión/desconexión de dispositivos y envía/recibe datos hacia y desde el Host.
* **Hubs Externos:** Expanden la capacidad de conexión. El bus soporta un máximo de **127 dispositivos** conectados en total.
* **Dispositivo (Device):** Entidad física o lógica que ejecuta una o más **funciones** (ej. mouse, teclado, disco).

### Diagrama de Bloques: Topología en Árbol (Tiers)

```text
TIER 1          +-----------------------------------------+
                |                  HOST                   |
                |             [ ROOT HUB ]                |
                +----+---------------+---------------+----+
                     |               |               |
TIER 2          +----+----+     +----+----+     +----+----+
                | DEVICE  |     |   HUB   |     |   HUB   |
                +---------+     +--+---+--+     +----+----+
                                   |   |             |
TIER 3                        +----+   +----+   +----+----+
                              | HUB |  |DEV |   | DEVICE  |
                              +--+--+  +----+   +---------+
                                 |
TIER 4                      +----+----+
                            | DEVICE  |  (También existen Compound Devices:
                            +---------+   un Hub + múltiples Devices internos)
```

### Aspectos Eléctricos y Señales (USB 2.0)
La comunicación utiliza un par diferencial ($D+$ y $D-$).
* **SE0 (Single-Ended Zero):** Ambas líneas por debajo de $0.3\text{ V}$. Indica condiciones de **reset**, **fin de paquete** o **desconexión**.
* **Estados de datos (J y K):** Se definen a partir de los estados lógicos diferenciales (0 y 1). Un inicio de paquete se señaliza pasando del estado de reposo *Idle* (**J**) al estado **K**.
* **Detección de conexión y velocidad:** El Hub monitorea la impedancia del puerto. Al conectar un dispositivo, la impedancia cae de $15\text{ k}\Omega$ a $1.5\text{ k}\Omega$. Según cuál línea ($D+$ o $D-$) tenga mayor tensión en estado *Idle*, el Hub determina si el dispositivo es *Full/High Speed* o *Low Speed*.

---

## 2. Modelo de Comunicación: Capas, Endpoints y Pipes

### Modelo de Implementación por Capas
Aunque físicamente todos los datos viajan por el cable en la capa inferior, lógicamente cada capa del Host "cree" comunicarse directamente con su contraparte en el dispositivo.

```text
         HOST                                   DISPOSITIVO FÍSICO
+--------------------+                          +--------------------+
|     Client SW      | <==== Flujo Lógico ====> |      Function      |  <-- Function Layer
+---------+----------+                          +---------+----------+
          ^                                               ^
          | Flujo Real                                    | Flujo Real
          v                                               v
+---------+----------+                          +---------+----------+
|   USB System SW    | <==== Flujo Lógico ====> | USB Logical Device |  <-- USB Device Layer
+---------+----------+                          +---------+----------+
          ^                                               ^
          | Flujo Real                                    | Flujo Real
          v                                               v
+---------+----------+                          +---------+----------+
|USB Host Controller | <===== Flujo Real =====> | USB Bus Interface  |  <-- USB Bus Interface Layer
+--------------------+     (Cable / Señales)    +--------------------+
```

---

### Puntos Terminales (Endpoints) — *Tema Clave*

Un **Endpoint** (punto terminal) es una **localidad específica dentro del dispositivo USB** que actúa como origen o destino de los datos.
* **Implementación física:** Es un **buffer** (un bloque de memoria RAM o un registro interno dentro del microcontrolador) capaz de almacenar múltiples bytes.
* **Direccionamiento:** Cada endpoint tiene una dirección única dentro del dispositivo compuesta por:
  1. Un **número** del `0` al `15`.
  2. Una **dirección de flujo** (`IN` o `OUT`).
* **Regla de oro de la dirección:** La dirección se define **siempre desde el punto de vista del Host**:
  * **Endpoint `IN`:** Lleva datos desde el dispositivo **hacia el Host**.
  * **Endpoint `OUT`:** Lleva datos desde el Host **hacia el dispositivo**.
* **Endpoint 0 (EP0):** Es **obligatorio** en todos los dispositivos USB. Es bidireccional (`EP0 IN` y `EP0 OUT`) y se utiliza exclusivamente para transferencias de **Control** (peticiones de estado, lectura de descriptores y configuración durante la enumeración). No requiere un "Descriptor de Endpoint" propio.

#### Diagrama de Bloques: Endpoints en el Bus USB

```text
+--------+      Bus USB
|  HOST  |-----------------------+------------------------------------+
+--------+                       |                                    |
   | [Addr][Endpoint][Dir]       |                                    |
   v                             v                                    v
                       +-------------------+                +-------------------+
                       |  USB DEVICE       |                |  USB DEVICE       |
                       |   (Addr = 2)      |                |   (Addr = 3)      |
                       |  +-------------+  |                |  +-------------+  |
                       |  |   EP0 IN    |<-+--+             |  |   EP0 IN    |<-+--+
                       |  |   EP0 OUT   |--+->|  Mi         |  |   EP0 OUT   |--+->|  Mi
                       |  |   EP1 IN    |<-+--|  Función    |  |   EP1 IN    |<-+--|  Función
                       |  |   EP1 OUT   |--+->|             |  |   EP1 OUT   |--+->|
                       |  +-------------+  |  |             |  |  EP.. IN/OUT|<--->|
                       +-------------------+  +-------------+  +-------------------+
```

### Tuberías (Pipes)
Un **Pipe** es un **enlace virtual** que conecta el software del Host con un Endpoint específico del dispositivo. Define:
* El ancho de banda asignado.
* El tipo de transferencia (Control, Bulk, Interrupt o Isócrona).
* La dirección del flujo de datos (`IN` o `OUT`).
* El tamaño máximo/mínimo de los paquetes y buffers.

Existen dos tipos de pipes: **Message Pipes** (bidireccionales y con estructura definida, usados en transferencias de Control) y **Stream Pipes** (unidireccionales y sin estructura definida por USB, usados en Bulk, Interrupt e Isócrona).

---

## 3. Tipos de Transferencias y Organización en Frames

El **Host Controller** divide el tiempo del bus en **Frames de $1\text{ ms}$** (en Full/Low Speed). Cada frame comienza con un paquete `START OF FRAME (SOF)` seguido de las transacciones programadas para los distintos dispositivos y endpoints.

```text
|<-------------- Frame de 1 ms -------------->|<-------------- Frame de 1 ms -------------->|
+-----+-------+-------+-------+-------+-------+-----+-------+-------+-------+-------+-------+
| SOF | Dev 1 | Dev 1 | Dev 2 | Dev 6 | Libre | SOF | Dev 1 | Dev 4 | Dev 3 | Dev 2 | Libre |
|     |  EP2  |  EP3  |  EP1  |  EP2  |       |     |  EP3  |  EP1  |  EP2  |  EP2  |       |
+-----+-------+-------+-------+-------+-------+-----+-------+-------+-------+-------+-------+
```

### Tabla Comparativa de Transferencias

| Característica | Control | Bulk | Interrupción (Interrupt) | Isócrona (Isochronous) |
| :--- | :--- | :--- | :--- | :--- |
| **Uso típico** | Configuración y enumeración | Impresoras, escáneres, pendrives | Mouse, teclado, joysticks (HID) | Audio, video en tiempo real |
| **Obligatoria** | **Sí** (en EP0) | No | No | No |
| **Soportada en Low Speed** | Sí | No | Sí | No |
| **Corrección de errores** | Sí | Sí | Sí | **No** (prioriza el tiempo real) |
| **Tipo de Pipe** | Message | Stream | Stream | Stream |
| **Garantiza velocidad / latencia** | No | No | **Sí** | **Sí** |
| **Tamaño máx. (Full Speed)** | 8, 16, 32 o 64 bytes | 8, 16, 32 o 64 bytes | 1 a 64 bytes | Hasta 1023 bytes |
| **Tamaño máx. (Low Speed)** | 8 bytes | No aplica | 8 bytes | No aplica |
| **Ancho de banda reservado** | 10% | Ninguno (usa lo libre) | 90% (combinado entre Interrupt e Isócrona) | 90% (combinado) |

---

## 4. Proceso de Enumeración

La **enumeración** es el proceso mediante el cual el Host detecta un nuevo dispositivo, averigua sus capacidades leyendo sus descriptores, le asigna una dirección única en el bus y carga el driver correspondiente en el Sistema Operativo.

### Diagrama de Estados y Pasos de la Enumeración

```text
[1. ATTACHED]  --> El usuario conecta el dispositivo al Hub.
      |
      v
[2. POWERED]   --> El Hub provee energía (si es Bus Powered) y detecta caída de impedancia.
      |            El Host encuesta al Hub (Get_Port_Status) y ordena Reset (Set_Port_Feature).
      |            El Hub mantiene D+/D- en Reset (SE0) por 10 ms (10 frames) y detecta velocidad.
      v
[3. DEFAULT]   --> Termina el Reset. El dispositivo responde en dirección 0x00, Endpoint 0.
      |            Consume máx. 100 mA. El Host pide el primer Get_Descriptor (Device).
      |            El Host envía Set_Address para asignar una dirección única (≠ 0x00).
      v
[4. ADDRESSED] --> El dispositivo guarda su dirección y responde ACK.
      |            El Host pide todos los descriptores (Device, Configuration, Interface, EP, Strings).
      |            El SO carga el Driver adecuado usando VID (Vendor ID), PID (Product ID) y Clase.
      v
[5. CONFIGURED]--> El Driver envía Set_Configuration para activar una configuración.
                   ¡El dispositivo está listo para operar!
```

---

## 5. Descriptores USB

Los **descriptores** son estructuras de datos almacenadas en el dispositivo que le informan al Host sus características y habilidades. Se organizan de forma jerárquica:

```text
+-------------------------------------------------------+
| Device Descriptor (01h) - Único por dispositivo       |
| (VID, PID, versión USB, MaxPacketSize EP0, #Configs)  |
+---------------------------+---------------------------+
                            |
                            v
+-------------------------------------------------------+
| Configuration Descriptor (02h) - Solo 1 activa a la vez|
| (Alimentación, corriente máx., #Interfaces, wTotalLen)|
+---------------------------+---------------------------+
                            |
                            v
+-------------------------------------------------------+
| Interface Descriptor (04h) - Define una función       |
| (bInterfaceClass, Subclass, Protocol, #Endpoints)     |
+-------------+---------------------------+-------------+
              |                           |
              v                           v
+---------------------------+   +-----------------------+
| Descriptores de Clase     |   | Endpoint Descriptors  |
| (Ej: HID Descriptor,      |   | (05h) - Todos salvo 0 |
|  Report Descriptor)       |   | (Dir, Tipo, Tamaño,   |
+---------------------------+   |  Intervalo de polling)|
                                +-----------------------+
```

### Detalle del Descriptor de Endpoint (`05h`)
Dado que es fundamental para la comunicación, sus campos son:
1. `bLength` (1 byte): Tamaño del descriptor (`07h`).
2. `bDescriptorType` (1 byte): Constante Endpoint (`05h`).
3. `bEndpointAddress` (1 byte): Número de endpoint (bits 0-3) y dirección `IN`/`OUT` (bit 7).
4. `bmAttributes` (1 byte): Tipo de transferencia (Control, Isócrona, Bulk o Interrupción).
5. `wMaxPacketSize` (2 bytes): Cantidad máxima de bytes que soporta por paquete.
6. `bInterval` (1 byte): Intervalo de sondeo (*polling*) o latencia máxima deseada.

---

## 6. Clases USB

Las **clases** agrupan dispositivos con funciones similares para que los Sistemas Operativos puedan usar **drivers genéricos integrados** sin necesidad de desarrollar un driver propio.

### 6.1. Human Interface Device (HID) — *Tema Clave*

La clase **HID** abarca teclados, mouses, joysticks, lectores de código de barras, interfaces de UPS, e incluso dispositivos personalizados de propósito general (usando reportes *Vendor Specific*).

#### Características Principales de HID
* **Soporte nativo:** Soportada por casi todos los Sistemas Operativos (no requiere instalar drivers externos).
* **Reportes (Reports):** Todo intercambio de datos se realiza mediante estructuras de tamaño fijo llamadas **reportes**, cuyo formato se define previamente.
* **Tipos de transferencia permitidos:** Únicamente **Control** (por EP0) e **Interrupción** (por los endpoints de datos).
* **Requerimientos de Endpoints:**
  * **Obligatorio:** Al menos **un Endpoint `IN` de tipo Interrupción** (por donde el Host recibe los reportes del dispositivo).
  * **Opcional:** Puede tener endpoints adicionales `IN` u `OUT`, pero **siempre de tipo Interrupción**.
* **Velocidad limitada:**
  * **Low Speed:** Hasta $800\text{ bytes/s}$.
  * **Full Speed:** Hasta $64\text{ KB/s}$.

#### Descriptores Adicionales de HID
Para identificarse como HID, el dispositivo coloca el valor **`0x03`** en el campo `bInterfaceClass` de su **Descriptor de Interfaz**. Esto le indica al Host que debe solicitar dos descriptores adicionales:
1. **Descriptor de Clase HID:** Especifica la versión de HID, código de país y la cantidad/tamaño de los descriptores de reporte.
2. **Descriptor de Reporte HID (Report Descriptor):** Es una tabla que le explica al Host **qué significa cada bit/byte** que se intercambiará (ej. "los primeros 3 bits son botones, los siguientes 5 son relleno, el siguiente byte es el desplazamiento en X de -127 a 127, etc.").
   * *Herramienta recomendada:* Para crear estas tablas sin errores se utiliza el **HID Descriptor Tool** oficial de `usb.org`.

#### Peticiones Específicas de la Clase HID (vía Endpoint 0)
La clase HID define 6 peticiones de control específicas:
* `Get_Report` (`01h`) — *Obligatoria:* El Host solicita un reporte al dispositivo.
* `Set_Report` (`09h`) — *Opcional:* El Host envía un reporte al dispositivo (ej. encender LEDs de un teclado).
* `Get_Idle` (`02h`) / `Set_Idle` (`0Ah`): Consultan o configuran la frecuencia con la que el dispositivo envía reportes cuando no hubo cambios en los datos.
* `Get_Protocol` (`03h`) / `Set_Protocol` (`0Bh`): Usadas en dispositivos que soportan *Boot Protocol* (para funcionar en el BIOS antes de cargar el SO).

---

### 6.2. Communications Device Class (CDC) y Mass Storage

* **CDC (Código de clase `0x02`):** Orientada a redes y comunicaciones (adaptadores Ethernet, módems, **puertos serie virtuales / Virtual COMs**).
  * **Endpoints requeridos:** 1 `IN` Bulk (recibir datos), 1 `OUT` Bulk (enviar datos) y 1 `IN` Interrupt (notificar estado de la línea/red).
  * **Interfaces:** Suele usar dos interfaces: **ACM** (*Abstraction Control Management* para gestión de estado) y **DIC** (*Data Interface Class* para los datos).
* **Mass Storage:** Orientada a almacenamiento (pendrives, discos externos). Utiliza transferencias Bulk y encapsula comandos del estándar **SCSI** (como `READ(10)`, `WRITE(10)`, `INQUIRY`, `TEST UNIT READY`).

---

## 7. Implementación: USB Device en el Microcontrolador LPC1769

El microcontrolador **LPC1769** integra un bloque de hardware dedicado para funcionar como dispositivo USB con las siguientes características:
* Compatible con **USB 2.0 (Full Speed)**.
* Soporta hasta **32 endpoints físicos** (16 IN y 16 OUT).
* Soporta los 4 tipos de transferencia (**Control, Bulk, Interrupt e Isócrona**).
* Soporta **DMA** (acceso directo a memoria) para todas las transferencias que **no** son de control.
* Cuenta con **doble buffer** para transferencias Bulk e Isócronas (mejora el rendimiento).
* Posee una memoria dedicada **EP_RAM de 4 KB** para almacenar los buffers de los endpoints.

### Diagrama de Bloques: Periférico USB Device en LPC1769

```text
               +------------------------------------------------------------------+
               |                        USB DEVICE BLOCK                          |
               |                                                                  |
  +--------+   |   +--------------+     +------------+                            |
  |        |<=====>|  BUS MASTER  |<--->| DMA ENGINE |<-------------------+       |---> V_BUS
  |        |  DMA  |  INTERFACE   |     +-----+------+                    |       |---> USB_CONNECT
  |        |(AHB M)|              |           ^                           |       |
  |  AHB   |   |   +--------------+           |                           v       |
  |  BUS   |   |                              v                     +-----------+ |     +---------+
  |        |   |   +--------------+     +------------+              |  SERIAL   | |     | USB ATX |<--> USB_D+
  |        |<=====>|   REGISTER   |<--->|  EP_RAM    |<------------>| INTERFACE |<=====>| (Trans- |<--> USB_D-
  |        |  Reg  |  INTERFACE   |     |  ACCESS    |              |  ENGINE   | |     | ceiver) |
  +--------+ (AHB S)+------+-------+     |  CONTROL   |              +-----+-----+ |     +---------+
               |          ^             +-----+------+                    ^       |
               |          |                   |                           |       |---> USB_UP_LED
               |          +-------------------+---------------------------+       |
               |                              |                                   |
               |                              v                                   |
               |                       +-------------+                            |
               |                       |   EP_RAM    |                            |
               |                       |    (4 KB)   |                            |
               |                       +-------------+                            |
               +------------------------------------------------------------------+
```