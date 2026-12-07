# SPIRAM_CTRL

Este espacio está reservado para la especificación de la información relevante del funcionamiento de la memoria RAM mediante protocolo `SPI`. 

![RAM Type Differentiation](../Images/RAM%20type%20description.png)

Con base en esta imagen se puede determinar el tipo de módulo con el que se va a trabajar, y en consecuencia, empezar la creación de su diagrama.
En este sistema la memoria `RAM` va a trabajar como almacenador de información referente a variables de ejecución de algún programa. 

# Consideraciones. 

1. La información relevante del protocolo se encuentra en [Protocolo SPI](../spiram_ctrl/SPI%20Protocol.md)
2. La memoria `RAM` es un dispositivo externo y no es parte de la `FPGA`, sin embargo, el controlador que se desarrolla sí está en la `FPGA`. Se hace necesaria la aclaración para denotar que existen dos dominios; `BUS LOCAL` (lado `CPU`) que trabaja con el reloj del sistema generado por el oscilador de cristal y `BUS EXTERNO` (lado periféricos) que trabaja con un reloj independiente comandado por el protocolo -`SPI` en nuestro caso- con base en la capacidad del periférico en cuestión.
3. El dispositivo que se va a usar consiste en una `RAM` `QUAD-SPI` (para más información respecto a cómo funciona esto remitirse a [Protocolo SPI](/SPI%20Protocol.md). Consiste en un chip [`HCS138`](../Datasheets/SN74HCS138.pdf) (05EG3/M8K3) y 4 memorias [`APS6404L-3SQ`](../Datasheets/APS6404L_3SQR.pdf). Con base en las especificaciones de estos dispositivos el modo de operación SPI seleccionado es el `MODO 0`.

## Especificaciones Técnicas

Un vistazo rápido de los datos presentes en los datasheets pero relevantes para el controlador se muestran en las tablas. 

### Componentes de Memoria

| Componente | Parámetro Técnico | Valor / Especificación | Relevancia para el Controlador Verilog / FPGA |
| :--- | :--- | :--- | :--- |
| **Memoria PSRAM**<br>(`APS6404L-3SQR`)<br>*(4 integrados)* | **Organización / Capacidad** | $64\text{ Mbit}$ ($8\text{ MB}$) por chip.<br>Total conjunto ($4 \times 8\text{ MB}$): **$32\text{ MB}$** ($256\text{ Mbit}$).  | Determina el tamaño total del mapa de memoria ($A[24:0]$) que el decodificador de la CPU debe direccionar. |
| | **Tensión de Trabajo ($V_{DD}$)** | $2.7\text{ V}$ a $3.6\text{ V}$ ($3.3\text{ V}$ nominal). | Define el nivel lógico de los I/O de la FPGA (`LVCMOS33`). Si la FPGA usa $1.8\text{ V}$ o $2.5\text{ V}$, requiere adaptación de nivel (*Level Shifter*). |
| | **Frecuencia de Reloj ($SCLK$)** | **Hasta $84\text{ MHz}$** en modo *Linear Burst* (cruza fronteras de página de $1\text{ KB}$).<br>**Hasta $133\text{ MHz}$** en *32-Byte Wrapped Burst* (a $3.0\text{ V}$). | El divisor de reloj o *Clock Enable* en Verilog debe garantizar que $SCLK \le 84\text{ MHz}$ para operaciones de ráfaga lineal continua.|
| | **Protocolo e Interfaz** | SPI ($1\times \text{I/O}$) / QPI Quad-SPI ($4\times \text{I/O}$, $SIO[3:0]$). | La FSM en Verilog debe manejar transiciones entre $1\text{ bit/ciclo}$ (comando) y $4\text{ bits/ciclo}$ (dirección/datos en QSPI). |
| | **Gestión de Refresco** | Automático e Interno (*Self-Managed PSRAM*).  | **Ventaja crítica:** No se necesita implementar un controlador DRAM con ciclos de refresco periódicos en Verilog; la memoria se comporta como SRAM estática.  |
| | **Límite $t_{CEM}$ (Burst Duration)** | Máximo $\approx 4\mu\text{s}$ a $8\mu\text{s}$ con `CE#` activado continuo.  | La FSM debe desmarcar `CE#` (ponerlo en alto) tras completar un bloque de lectura/escritura para que la PSRAM ejecute su autorrefresco interno. |
| **Decodificador**<br>(`SN74HCS138`) | **Función** | Decodificador / Demultiplexor de 3 a 8 líneas con entradas Schmitt-Trigger. | Actúa como selector de chip (*Chip Select*) enviando la señal `CE#` activa en bajo ($0\text{ V}$) a cada uno de los 4 chips de memoria según las líneas de selección. |
| | **Tensión de Trabajo ($V_{CC}$)** | $2.0\text{ V}$ a $6.0\text{ V}$ ($3.3\text{ V}$ o $5.0\text{ V}$ típicamente). | Garantiza compatibilidad de voltaje directo con los niveles $3.3\text{ V}$ provenientes de los pines de la FPGA y las memorias. |
| | **Tiempo de Propagación ($t_{pd}$)** | $\approx 9\text{ ns}$ a $15\text{ ns}$ (dependiendo de $V_{CC}$). | **Latencia del controlador:** Se debeañadir esta demora en el análisis de tiempos (*Setup/Hold*) de la señal `CE#` que sale de la FPGA antes de iniciar la primera instrucción $SCLK$. |
| | **Entradas Schmitt-Trigger** | Tolerancia e inmunidad al ruido en los flancos de conmutación. | Elimina rebotes o ruidos indeseados en las líneas de control que selecciona la CPU antes de llegar a la PSRAM. |

---

## Mapeo de Selección de Chip (Decodificador `SN74HCS138`)

| Selección Verilog (`SEL[1:0]`) | Salida Activa `SN74HCS138` | Memoria Habilitada | Rango de Direcciones Hexadecimal ($32\text{ MB}$ Total) |
| :---: | :---: | :---: | :---: |
| `2'b00` | $Y_0$ (`0V` / Bajo) | `APS6404L` Chip 0 ($8\text{ MB}$) | `0x0000_0000` — `0x007F_FFFF`  |
| `2'b01` | $Y_1$ (`0V` / Bajo) | `APS6404L` Chip 1 ($8\text{ MB}$) | `0x0080_0000` — `0x00FF_FFFF`  |
| `2'b10` | $Y_2$ (`0V` / Bajo) | `APS6404L` Chip 2 ($8\text{ MB}$) | `0x0100_0000` — `0x017F_FFFF`  |
| `2'b11` | $Y_3$ (`0V` / Bajo) | `APS6404L` Chip 3 ($8\text{ MB}$) | `0x0180_0000` — `0x01FF_FFFF`  | 

## Mapeo físico del periférico

Partiendo del principio mencionado al inicio del documento, el dispositivo que se está trabajando es un periférico existente, por lo que es necesario visualizarlo. A continuación se muestra la imagen del dispositivo físico bajo el cual se está trabajando. 

<p align="center">
  <img src="../Images/Physical_Module.jpg" alt="SPI_RAM">
</p>

Con ello en mente, se aplicó ingeniería inversa para determinar las conexiones de cada uno de los pines tanto de las memorias `APS6404L-3SQ` como del decodificador principal `HCS138`. Para facilitar la visualización de las conexiones se realizó una codificación por colores independiente a la posteriormente expresada para los diagramas. Las flechas en los pines indican el flujo de la señal siendo dual en los canales correspondientes a la comunicación por QSPI y única en las demás líneas de control.

<p align="center">
  <img src="../Images/Diagramas SPI_RAM-Conexión memoria.drawio.svg" alt="SPI_RAM">
</p>


# Diagrama de flujo [IA asistido]

Con base en la información presente en [Protocolo SPI](/SPI#20Protocol.md) y referenciando el hardware disponible se puede establecer el flujo del proceso que debe realizar el controlador durante la comunicación con la `CPU` y la `RAM`.

## 🎨 Especificación del Código de Colores para Diagramas de flujo (Draw.io)

Para garantizar consistencia visual y facilitar la lectura técnica de los diagramas de flujo del controlador QSPI, se aplica la siguiente paleta semántica según el tipo y función de cada bloque:

| Categoría de Bloque | Color Sugerido (HEX) | Muestra | Propósito y Significado Técnico |
| :--- | :---: | :---: | :--- |
| **Inicio / Fin de Flujo** | `#2D3748` | ⬛ | Delimita los puntos de entrada y salida de las funciones, rutinas o sub-diagramas. |
| **Puntos de Decisión** | `#2B6CB0` | 🟦 | Resalta las evaluaciones de condiciones lógicas y bifurcaciones de control (`req == 1`, `WE == 1`, `t_CEM > 4us`). |
| **Acciones del Bus SIO / Protocolo** | `#276749` | 🟩 | Identifica la transmisión activa de comandos, direcciones o datos hacia/desde las PSRAM (`0x35`, `0x03`, `0x02`). |
| **Control Interno y Registros** | `#1A202C` | ⬛ | Indica operaciones internas de la FPGA, como registro de buses, decodificación para `SEL[1:0]` o manejo de $CS$\#. |
| **Pausas de Seguridad / Alertas** | `#C05621` | 🟧 | Reservado exclusivamente para la interrupción de $t_{\text{CEM}}$ (pausa de $50\text{ ns}$ para autorrefresco de memoria). |

<p align="center">
  <img src="../Images/SPI_RAM.svg" alt="SPI_RAM">
</p>

1. **Óvalos (`Inicio / Reset`):** Indican el arranque del hardware desde que la FPGA recibe alimentación o una señal de reset.
2. **Rectángulos (`Procesos`):**
   * **`Configurar / Transmitir QPI`:** Ocurren una sola vez al encender el sistema para pasar las memorias a modo de 4 bits.
   * **`Decodificar bits A[24:23]`:** Transforma la dirección de la CPU en las señales `SEL[1:0]` que van hacia el `SN74HCS138`.
   * **`El SN74HCS138 baja la línea CS#`:** Habilita el chip de memoria correcto *antes* de enviar la dirección y los datos.
3. **Rombos (`Decisiones`):**
   * **`¿CPU solicita acceso?`:** Evalúa si la CPU colocó una dirección válida asignada a la RAM.
   * **`¿Tipo de operación?`:** Divide el camino entre el ciclo de escritura directa o el ciclo de lectura (que requiere *Dummy Cycles* de espera antes de capturar el dato).
   * **`¿Límite t_CEM excedido?`:** Verifica si la transferencia fue demasiado larga para liberar `CE#` y permitir que la memoria se autorrefresque.
  
## Diagramas de funciones 

Puesto que algunas de las funciones requieren de explicación adicional respecto a lo que se indica en el diagrama principal, las versiones ampliadas (con misma codificación de colores) se muestran a continuación).

### Configuración 1-bit SPI

<p align="center">
  <img src="../Images/Configurar%20controlador%20en%20modo%201-bit%20SPI.svg" alt="Configurar controlador en modo 1-bit SPI">
</p>

### Transmisión comando habilitación Q-SPI

<p align="center">
  <img src="../Images/Transmitir%20comando%20de%20habilitación%20Quad-SPI%200x35%20por%20SIO0.svg" alt="Transmitir comando de habilitación Quad-SPI 0x35 por SIO0">
</p>

### Configuración bus interno a 4-bit SPI

<p align="center">
  <img src="../Images/Establecer%20bus%20interno%20en%20modo%204-bits%20_%20QPI.svg" alt="Establecer bus interno en modo 4-bits _ QPI">
</p>

# Diagrama de bloques [IA asistido]

Con base en la información presentada en el diagrama de flujo previo, se hace el diagrama de bloques correspondiente a dicho sistema. 

## Código de Colores diagramas de bloques Draw.io

Igual que en el punto anterior, para facilitar la visualización de los "dominios" presentes en el funcionamiento de este controlador, se dividen entre distintos colores como se muestra a continuación: 


| Dominio / Componente | Color Sugerido (HEX) | Muestra | Descripción y Señales Agrupadas |
| :--- | :---: | :---: | :--- |
| **Núcleo del Controlador (RTL)** | `#2D3748` | ⬛ | Bloque central de la caja negra que representa la lógica secuencial y la FSM dentro de la FPGA. |
| **Dominio del Procesador** | `#2B6CB0` | 🟦 | Agrupa todas las líneas de control y buses hacia la CPU (`clk_i`, `rst_i`, `addr_i [24:0]`, `data_wr_i`, `data_rd_o`, `we_i`, `req_i`, `ack_o`). |
| **Dominio de Memoria Física** | `#276749` | 🟩 | Identifica las líneas de alta velocidad orientadas al bus de las PSRAM (`sclk_o`, `sio_io [3:0]`). |
| **Dominio de Decodificación** | `#DD6B20` | 🟧 | Señala las líneas de selección hacia el exterior para el decodificador `SN74HCS138` (`sel_o [1:0]`, `ce_n_o`). |

Un vistazo inicial de las conexiones del controlador entre los demás elementos de la FPGA se representa con el diagrama a continuación. Cabe aclarar que este diagrama no es detallado, así que requiere la ampliación detallada del controlador.

```mermaid
graph LR
    subgraph CPU [Procesador RISC]
        ADDR_BUS[Bus de Direccion 32 bits]
        DATA_OUT[Bus de Datos Salida]
        DATA_IN[Bus de Datos Entrada]
        CTRL_BUS[Senales de Control WE y STB]
    end

    subgraph DECODER_SYS [Decodificador del Sistema]
        ADDR_DEC[Address Decoder CPU]
    end

    subgraph CTRL_MODULE [Controlador QSPI Verilog en FPGA]
        FSM[FSM Control y Clock Enable]
        DATA_REG[Shift Registers y Tri-State]
        ADDR_SPLIT[Divisor de Direcciones A24-A0]
    end

    subgraph HARDWARE_EXT [Componentes Externos en Tarjeta]
        DECODER_138[SN74HCS138 Decodificador 3 a 8]
        RAM0[APS6404L Chip 0 de 8MB]
        RAM1[APS6404L Chip 1 de 8MB]
        RAM2[APS6404L Chip 2 de 8MB]
        RAM3[APS6404L Chip 3 de 8MB]
    end

    %% Conexiones CPU hacia Decodificador de Direcciones
    ADDR_BUS --> ADDR_DEC
    ADDR_DEC -- Seleccion de Controlador REQ --> FSM

    %% Conexiones CPU hacia Controlador
    ADDR_BUS --> ADDR_SPLIT
    DATA_OUT --> DATA_REG
    DATA_REG --> DATA_IN
    CTRL_BUS --> FSM

    %% Conexiones internas y hacia externos desde el Controlador
    ADDR_SPLIT -- Seleccion de Chip SEL 2 bits --> DECODER_138
    FSM -- Reloj SCLK --> RAM0
    FSM -- Reloj SCLK --> RAM1
    FSM -- Reloj SCLK --> RAM2
    FSM -- Reloj SCLK --> RAM3

    DATA_REG <== Bus Quad SIO 4 bits ==> RAM0
    DATA_REG <== Bus Quad SIO 4 bits ==> RAM1
    DATA_REG <== Bus Quad SIO 4 bits ==> RAM2
    DATA_REG <== Bus Quad SIO 4 bits ==> RAM3

    %% Habilitaciones desde Decodificador SN74HCS138 a cada Memoria
    DECODER_138 -- Habilitacion CE0# --> RAM0
    DECODER_138 -- Habilitacion CE1# --> RAM1
    DECODER_138 -- Habilitacion CE2# --> RAM2
    DECODER_138 -- Habilitacion CE3# --> RAM3
```

Con el diagrama de bloques previo y la representación general de las conexiones que deben existir entre el controlador y los demás componentes del sistema, se hace de forma particular, el denominado diagrama de caja negra del controlador `spiram_ctrl`: 

<p align="center">
  <img src="../Images/Blackbox.svg" alt="Blackbox spiram_ctrl">
</p>

A continuación se detalla la nomenclatura asignada a cada una de las líneas y buses de Entrada/Salida que componen la interfaz externa del controlador QSPI, agrupadas por su dominio funcional:

## 1. Interfaz con el Procesador (Dominio CPU)
| Nombre de Señal | Tipo / Ancho | Dirección | Descripción Funcional |
| :--- | :---: | :---: | :--- |
| `wdata` | 32 bit | Entrada | Bus de datos de escritura enviados por el procesador hacia el controlador. |
| `cs` | 1 bit | Entrada | Bandera de solicitud de acceso (*Strobe* o petición activa de la CPU). |
| `addr` | 25 bits `[24:0]` | Entrada | Bus de direcciones completo de la CPU para direccionar el espacio de memoria. |
| `clk` | 1 bit | Entrada | Reloj maestro del sistema (proveniente de la FPGA). |
| `wr` | 1 bit | Entrada | Bandera para indicar orden de escritura al controlador desde el procesador. |
| `wbusy` | 1 bit | Salida | Bandera para indicar al procesador proceso de ecritura en curso `WAIT`. |
| `rd` | 1 bit | Entrada | Bandera para indicar orden de lectura al controlador desde el procesador `WAIT`. |
| `rbusy` | 1 bit | Salida | Bandera para indicar al procesador proceso de lectura en curso. |
| `reset` | 1 bit | Entrada | Señal de reinicio global (Reset) del sistema. |
| `rdata` | 32 bit | Salida | Señal con los datos ensamblados del controlador hacia CPU. |

## 2. Interfaz con el Decodificador y Selección (Dominio de Direccionamiento)
| Nombre de Señal | Tipo / Ancho | Dirección | Descripción Funcional |
| :--- | :---: | :---: | :--- |
| `sel_o` | 2 bits `[1:0]` | Salida | Bits superiores de dirección ($A[24:23]$) conectados a las entradas de selección del `SN74HCS138`. |
| `ce_n_o` | Líneas de habilitación | Salida | Líneas de selección de chip activas en bajo (`CS#`) habilitadas hacia el banco de memorias PSRAM. |

## 3. Interfaz con las Memorias Físicas (Dominio PSRAM)
| Nombre de Señal | Tipo / Ancho | Dirección | Descripción Funcional |
| :--- | :---: | :---: | :--- |
| `sclk_o` | 1 bit | Salida | Señal de reloj serial generada por el controlador para sincronizar la comunicación con la PSRAM. |
| `sio_io` | 4 bits `[3:0]` | Bidireccional | Bus Quad SIO (`SIO0`, `SIO1`, `SIO2`, `SIO3`) para la transferencia multiplexada de comandos, direcciones y datos. |

Haciendo un desarrollo más avanzado del diagrama de bloques del controlador, se dividen dos subsistemas principales encargados de la mayor parte del proceso y otro bloque adicional encargado de verificar las direcciones. 

<p align="center">
  <img src="../Images/Expanded_Box.svg" alt="Expanded Blackbox spiram_ctrl">
</p>

## 🔌 Explicación de Conexiones (Caja Negra)

La siguiente tabla detalla las líneas de interfaz externa del controlador QSPI, su subsistema interno de destino y la explicación de su interconexión:

| Señal / Bus | Ancho / Tipo | Subsistema de Destino | Justificación Técnica |
| :--- | :---: | :--- | :--- |
| `wdata` | 32 bits  (Entrada) | Camino de Datos (SPI-Datapath) | Recibe la palabra paralela completa de la CPU para ser descompuesta secuencialmente en bloques de 4 bits (nibbles) hacia el bus QPI. |
| `wbusy` | 1 bit  (Salida) | Procesador | Bandera para indicar proceso de escritura en curso al procesador. |
| `wr` | 1 bit (Entrada) | Control (FSM) | Bandera de solicitud de escritura al controlador desde el procesador. |
| `rbusy` | 1 bit  (Salida) | Procesador | Bandera para indicar proceso de lectura en curso al procesador. |
| `rd` | 1 bit (Entrada) | Control (FSM) | Bandera para indicar orden de lectura al controlador desde el procesador. |
| `reset` | 1 bit (Entrada) | Control y Temporización (FSM / Timers) | Permite llevar la FSM y los registros internos a un estado determinista y seguro tras el encendido o reinicio global. |
| `cs` | 1 bit  (Entrada) | Control y Decodificación (FSM/Decodificador) | Actúa como la bandera de solicitud (strobe) que saca a la máquina de estados del reposo (`IDLE`) para atender la petición de acceso. |
| `clk` | 1 bit  (Entrada) | Control (FSM/Temporizadores) | Sincroniza todas las operaciones secuenciales de la máquina de estados y alimenta los contadores de tiempo ( t_CEM y Dummy Cycles). |
| `addr` | 25 bits `[24:0]` (Entrada) | Decodificador | Proporciona el rango completo para direccionar 32 MB; los bits superiores ($A[24:23]$) seleccionan el chip mediante el `SN74HCS138`, y el resto gestiona el offset. |
| `rdata` | 32 bit  (Salida) | CPU | Señal con los datos ensamblados del controlador hacia CPU. |
| `sel_o` | 2 bits `[1:0]` (Salida) | Camino de Datos (Decodificador Interno) | Conecta los bits de selección con el decodificador externo `SN74HCS138` para habilitar físicamente el banco de memoria correcto. |
| `ce_n_o` | Líneas de Habilitación (Salida) | Control y Temporización / FSM | Gobierna la señal de selección activa en bajo ($\text{CS}$) para permitir los ciclos de autorrefresco y cumplir con el límite $t_{\text{CEM}}$. |
| `sclk_o` | 1 bit (Salida) | Protocolo SPI (SCLK Gen) | Genera la señal de reloj serial externa sincronizada para la transferencia de comandos, direcciones y datos en la PSRAM. |
| `sio_io` | 4 bits `[3:0]` (Bidireccional) | Protocolo SPI (Buffers Tri-estado) | Administra el bus Quad SPI de alta velocidad mediante control de alta impedancia (`Hi-Z`) para la transmisión multiplexada de datos. |

Internamente se pueden apreciar algunas señales dentro del controlador, la descripción de cada una se especifica a continuación. 

| Señal del Bus | Ancho / Tipo | Subsistema de Destino | Descripción Funcional / Justificación |
| :--- | :---: | :--- | :--- |
| `ctrl_bus` | 4 bit / {Salida y entrada) | FSM y SPI/Datapath | Bus de control interno que contiene las señales de `shift_en`, `sample_en`, `dummy_en`,  `load_regs`, `byte_done` y `shift_empty`. |
| `load_regs` | 1 bit (Salida FSM) | Registros de Interfaz (Staging) | Ordena la captura y el almacenamiento temporal de la dirección de 25 bits (`addr_i`) y los datos de escritura (`data_wr_i`) provenientes de la CPU al detectarse el requerimiento (`req == 1`). |
| `shift_en` | 1 bit (Salida FSM) | Bloque de Desplazamiento y Serialización | Habilita el desplazamiento sincrónico de los bits o *nibbles* (4 bits) a través del bus QPI físico (`sio_io`) al ritmo del reloj `sclk_o`. |
| `dummy_en` | 1 bit (Salida FSM) | Generador SCLK / Control SPI | Dispara la secuencia de ciclos de reloj de espera (*Dummy Cycles*) requeridos por la PSRAM antes de iniciar la fase de muestreo de lectura. |
| `sample_en` | 1 bit (Salida FSM) | Bloque SIPO / Ensamblador de Datos | Habilita el muestreo y la captura de los *nibbles* entrantes desde la memoria en cada flanco ascendente de `sclk_o` durante las operaciones de lectura. |
| `byte_done` | 1 bit (Salida SPI/Datapath) | FSM | El contador interno del datapath avisa que los $n$ bytes ya terminaron de enviarse o recibirse, permitiendo a la FSM salir del bucle de ráfaga y levantar $\text{CS}$#. |
| `shift_empty` | 1 bit (Salida SPI/Datapath) | FSM | El bloque de desplazamiento avisa que los 4 bits actuales ya completaron su ciclo en el bus SIO y se requiere cargar el siguiente nibble. |
| `t_CEM` | 1 bit (Salida Temporizador y FSM) | FSM y Temporizador | Señal de interrupción indicada desde el temporizador para dar inicio a la secuencia de refresco de la memoria para evitar la corrupción de datos. |
| `t_cph` | 1 bit (Salida FSM) | Registros de interfaz y controlador de buffers tri-estado | Señal de recuperación para la interrupción temporal del avance del registro y forzar CS# a nivel alto durante 50us. |

## Paso a diagramas funcionales y de estados

Del ítem anterior, el único diagrama de bloques totalmente válido sería el de caja negra. Dado que los diagramas funcionales y diagramas de estados no se han llevado a cabo, no se puede considerar el diagrama de bloques como una representación fiel a un proceso de síntesis según lo define Daniel Gajski. El primer paso para obtener el diagrama de bloques es, en esencia, la creación de los diagramas funcionales y de estado derivados del flujo principal planteado. A partir de esta sección se describe el comportamiento esperado del controlador como un conjunto de algoritmos con variables, asignaciones y condiciones. Lo esperado es que la creación de dichos diagramas faciliten la creación de posteriores diagramas de estados y de bloques. 

El comportamiento completo del controlador se divide en métodos (procedimientos comunes reutilizados) y funciones (etapas de funcionamiento del controlador). Para facilitar el entendimiento de esta sección, se describe para cada uno su finalidad y variables presentes. 

### Convenciones
 - **Variables externas**: aparecen entre paréntesis junto al nombre del método o función. Las produce otro método/función o llegan desde la interfaz del controlador (expresado en la caja negra), el método las lee.
 - **Variables internas**: se declaran e inicializan en la primera caja del diagrama. Es su punto de origen y funcionan de forma local.
 - **Constantes y parámetros**: valores fijos que salen de las [hojas de datos de los integrados](../Datasheets) o decisiones de diseño. Se listan en la tabla de constantes y se pasan como externas.
 - **Caja con doble borde**: llamada a un método o función; quien llama queda detenido hasta que haya un retorno.
 - **Rombo con lazo "no" sobre sí mismo**: punto de espera. El diagrama se detiene ahí hasta que otro proceso, que trabaja en paralelo, cambia la variable evaluada. Cada rombo de espera indica entre paréntesis quién asigna esa variable.
 - Cada caja equivale a un ciclo de `clk`. Todo el controlador funciona con un único reloj del sistema (27Mhz, oscilador de la tarjeta de desarrollo usada como referencia: TANG NANO 9K).
### Métodos llamados y métodos concurrentes
El controlador es hardware, así que varios procesos avanzan al mismo tiempo con cada ciclo de reloj. Hay dos tipos: 

| Tipo | Métodos | Cómo funcionan |
|---|---|---|
| Llamados | ESPERA, SERIAL, PAUSA_CEM y las funciones | Empiezan cuando alguien los llama, terminan y devuelven el control. |
| Concurrentes | RELOJ, VIGILANTE_CEM | Nunca terminan y nadie los llama. Funcionan todo el tiempo y se activan con una variable (`en` en RELOJ, `ce_n_o` en VIGILANTE_CEM). Sus resultados (`sclk_tick`, `t_cem`) los leen otros diagramas en sus rombos de espera. |

`SERIAL` es un caso intermedio: es un proceso que espera órdenes todo el tiempo, pero se usa como una llamada. Llamar `SERIAL` significa dar un pulso en `start` (`start=1` durante un ciclo y luego `start=0`) y espera a que `SERIAL` ponga el `DONE=1`. El pulso de un sólo ciclo es necesario por dos razones: 
1. Si `start` queda en 1, `SERIAL` repetiría la transferencia al terminar.
2. El ciclo `start=0` le da a serial el tiempo de borrar el `DONE` de la llamada anterior para que en una llamada posterior no se lea el de un proceso previamente finalizado.

### Supuestos de diseño
- **Cada transacción es de una palabra de 32 bits**. Cada lectura o escritura de la CPU es una transacción independiente: CE# baja, se transfiere una palabra y CE# sube. Una transacción dura entre 40 y 60 ciclos de reloj, menos que el límite `tCEM`. Si en el futuro el controlador hace ráfagas largas, la verificación de `tCEM` debe moverse dentro de `SERIAL`.
- **Las escrituras parciales (byte o media palabra) se resuelven fuera del controlador.** Un adaptador entre la CPU y `spiram_ctrl` recibe la máscara de bytes de la CPU y hace lectura-modificación-escritura. El controlador siempre transfiere palabras completas y alineadas.
- **La liberación de `reset` garantiza VDD ≥ VDD_min.** El controlador no puede medir voltaje. Como la FPGA y las memorias comparten la alimentación de 3.3 V, si la FPGA ya está configurada y ejecutando lógica, la alimentación lleva tiempo estable.
- **`sel_o` solo cambia con `ce_n_o = 1`.** Con G0# en alto, el SN74HCS138 mantiene sus 8 salidas en alto. Cambiar `sel_o` con `ce_n_o = 0` generaría pulsos espurios en el CE# de otra memoria.
- **Orden de bytes.** La CPU (RISC-V) es *little-endian*: el byte de la dirección más baja está en `[7:0]`. La memoria transmite primero el byte de la dirección más baja, con el nibble alto primero. Por eso los datos se reordenan por bytes (`swap`) antes de enviar y después de recibir.

### Constantes y parámetros
 
Todos los tiempos se convierten a ciclos de `clk` (27 MHz, periodo de 37.04 ns), redondeando siempre hacia arriba. Si cambia el reloj, solo hay que recalcular esta tabla: los algoritmos no cambian.
 
| Nombre | Valor | Origen | Significado |
|---|---|---|---|
| `T_PWR` | 4050 ciclos | APS6404L, tPU ≥ 150 µs | Espera de inicialización tras el encendido. |
| `T_DEC` | 2 ciclos | SN74HCS138, tpd ≤ 53 ns; APS6404L, tCSP ≥ 2.5 ns | Espera después de bajar `ce_n_o` para que el CE# llegue a la memoria antes del primer flanco de SCLK. |
| `T_CPH` | 2 ciclos | APS6404L, tCPH ≥ 18 ns, con margen por el 138 | Tiempo mínimo con CE# en alto entre dos ráfagas. |
| `T_RST` | 2 ciclos | APS6404L, tRST ≥ 50 ns | Tiempo después del comando Reset antes del siguiente comando. |
| `T_GAP` | 2 ciclos | máx(`T_CPH`, `T_RST`) | Espera entre comandos durante la inicialización. |
| `T_CEM_LIM` | 88 ciclos | APS6404L, tCEM = 4 µs (108 ciclos), menos la fase más larga (17) y el cierre (3) | Tiempo con CE# en bajo a partir del cual se solicita la pausa de refresco. |
| `DIV_H` | 1 ciclo | APS6404L, tCLK ≥ 11.9 ns | Duración de medio periodo de SCLK. Con 1, SCLK = 13.5 MHz (periodo de 74 ns). |
| `N_DUMMY` | 6 ciclos de SCLK | APS6404L, tabla 8.5 (`0xEB` en QPI) | Ciclos de espera de la lectura. |
| `OP_RD` | `0xEB` | APS6404L, tabla 8.5 | Opcode de lectura en QPI (*Fast Quad Read*). |
| `OP_WR` | `0x38` | APS6404L, tabla 8.5 | Opcode de escritura en QPI. |
| `CMD` | `{0x66, 0x99, 0x35}` | APS6404L, secciones 7, 10.3 y 12 | Comandos de inicialización: Reset Enable, Reset y Enter Quad Mode. |
| `TX`, `RX`, `DUMMY` | `00`, `01`, `10` | decisión de diseño | Operaciones de SERIAL: transmitir, recibir y ciclos de espera. |
 
`tCEM` vale 8 µs en las memorias de grado estándar y 4 µs en las de grado extendido. Se usa 4 µs como valor conservador.
 
### Mapa de pines
 
| Señal del controlador | Destino | Pin |
|---|---|---|
| `sel_o[0]` | SN74HCS138, A0 | 1 |
| `sel_o[1]` | SN74HCS138, A1 | 2 |
| `ce_n_o` | SN74HCS138, G0# | 4 |
| (fijo en la tarjeta) | SN74HCS138, A2 = 0, G1# = 0, G2 = 1 | 3, 5, 6 |
| `sclk_o` | 4 memorias, SCLK | 6 |
| `sio_io[0]` | 4 memorias, SI/SIO0 | 5 |
| `sio_io[1]` | 4 memorias, SO/SIO1 | 2 |
| `sio_io[2]` | 4 memorias, SIO2 | 3 |
| `sio_io[3]` | 4 memorias, SIO3 | 7 |
 
| `sel_o` | Salida del 138 (pin) | Línea | Memoria (CE#, pin 1) | Rango de direcciones |
|---|---|---|---|---|
| `00` | Y0 (15) | CE1 | (1) | `0x000_0000` – `0x07F_FFFF` |
| `01` | Y1 (14) | CE2 | (2) | `0x080_0000` – `0x0FF_FFFF` |
| `10` | Y2 (13) | CE3 | (3) | `0x100_0000` – `0x17F_FFFF` |
| `11` | Y3 (12) | CE4 | (4) | `0x180_0000` – `0x1FF_FFFF` |
 
### Organización general
 
```
INICIALIZACIÓN ──► ACCESO (se repite por cada petición de la CPU)
                     ├── DECODIFICACIÓN
                     ├── DIRECCIONAMIENTO
                     ├── ESCRITURA ──► PAUSA_CEM
                     └── LECTURA ────► PAUSA_CEM
 
Métodos llamados:     ESPERA, SERIAL, PAUSA_CEM
Procesos concurrentes: RELOJ, VIGILANTE_CEM (y SERIAL esperando órdenes)
```
 
---
 
### Métodos
 
#### RELOJ

![RELOJ function diagram](../Images/RELOJ.svg)
 
**Finalidad.** Marca el ritmo del reloj de las memorias (SCLK). Genera un pulso, `sclk_tick`, que dura un ciclo de `clk` y aparece una vez por cada medio periodo de SCLK. SERIAL avanza solo cuando llega ese pulso, y así la velocidad de SCLK se controla cambiando una sola constante (`DIV_H`), sin tocar el algoritmo.
 
No genera SCLK directamente ni es un segundo reloj del circuito: todo el controlador sigue funcionando con `clk`, y SCLK es una salida más que SERIAL pone en 0 o en 1. Así se evita tener dos dominios de reloj.
 
**Tipo:** concurrente. Funciona mientras SERIAL tenga `en = 1`. Con `en = 0`, el contador se mantiene en cero para que cada transferencia arranque alineada.
 
**Diagrama:** `1_RELOJ`
 
| Variable | Ancho | Tipo | Viene de | Va hacia | Significado |
|---|---|---|---|---|---|
| `en` | 1 | externa | SERIAL | — | Activa la generación de pulsos. |
| `DIV_H` | — | externa (parámetro) | tabla de constantes | — | Ciclos de `clk` por medio periodo de SCLK. |
| `div_cnt` | 2 | interna | — | solo RELOJ | Cuenta ciclos de `clk` dentro de cada medio periodo. |
| `sclk_tick` | 1 | interna | — | SERIAL | Pulso que autoriza a SERIAL a avanzar medio periodo. |
 
#### TEMPORIZACIÓN
 
Agrupa los dos métodos que miden tiempo.
 
##### ESPERA

![ESPERA method](../Images/ESPERA.svg)
 
**Finalidad.** Detiene a quien la llama durante `T` ciclos de `clk`. Garantiza los tiempos mínimos que exigen el datasheet de la memoria y el del decodificador.
 
**Tipo:** llamado.
 
**Diagrama:** `2_ESPERA`
 
| Variable | Ancho | Tipo | Viene de | Va hacia | Significado |
|---|---|---|---|---|---|
| `T` | 12 | externa | quien llama | — | Ciclos que se deben esperar. |
| `cnt_t` | 12 | interna | — | solo ESPERA | Contador de ciclos transcurridos. |
| `T_DONE` | 1 | interna | — | quien llama | Indica que la espera terminó. |

**Quién llama a ESPERA y para qué:**
 
| Llamado desde | Llamada | Para qué |
|---|---|---|
| INICIALIZACIÓN | `ESPERA(T_PWR)` | Esperar los 150 µs del encendido. |
| INICIALIZACIÓN | `ESPERA(T_DEC)` | Dejar que el CE# llegue a la memoria. |
| INICIALIZACIÓN | `ESPERA(T_GAP)` | Mantener CE# en alto entre comandos. |
| ACCESO | `ESPERA(T_DEC)` | Dejar que el CE# llegue a la memoria. |
| ACCESO | `ESPERA(T_CPH)` | Mantener CE# en alto antes de la siguiente transacción. |
| PAUSA_CEM | `ESPERA(T_CPH)` | Dar tiempo al refresco de la memoria. |
| PAUSA_CEM | `ESPERA(T_DEC)` | Dejar que el CE# llegue a la memoria al reanudar. |
 
##### VIGILANTE_CEM

![VIGILANTE_CEM](../Images/VIGILANTE_CEM.svg)
 
**Finalidad.** Vigila el límite `tCEM` del datasheet: el CE# de una memoria no puede permanecer en bajo más de 4 µs, porque eso bloquea su refresco interno y corrompe los datos. VIGILANTE_CEM cuenta cuántos ciclos lleva `ce_n_o` en bajo y activa `t_cem` al llegar a `T_CEM_LIM`. Cada vez que `ce_n_o` sube, el contador vuelve a cero.
 
No detiene nada por sí mismo: solo avisa. Quien actúa es PAUSA_CEM.
 
**Tipo:** concurrente. Funciona todo el tiempo.
 
**Diagrama:** `3_VIGILANTE_CEM`
 
| Variable | Ancho | Tipo | Viene de | Va hacia | Significado |
|---|---|---|---|---|---|
| `ce_n_o` | 1 | externa | INICIALIZACIÓN, ACCESO, PAUSA_CEM | — | Estado del CE#: 1 = inactivo, 0 = activo. |
| `T_CEM_LIM` | — | externa (parámetro) | tabla de constantes | — | Límite de ciclos con CE# en bajo. |
| `cem_cnt` | 7 | interna | — | solo VIGILANTE_CEM | Ciclos que lleva CE# en bajo. |
| `t_cem` | 1 | interna | — | PAUSA_CEM (a través de ESCRITURA y LECTURA) | Aviso de que se alcanzó el límite. |
 
#### SERIAL

![SERIAL method](../Images/SERIAL.svg)
 
**Finalidad.** Es el único método que mueve bits por los pines hacia y desde las memorias. Reúne tres tareas:
 
- **Registro y desplazamiento:** guarda el dato en el registro `sr` (32 bits, alineado a la izquierda) y lo desplaza en cada ciclo de SCLK, 1 bit en modo SPI o 4 bits (un nibble) en modo QPI.
- **Transmisión y recepción:** saca por los pines la parte alta de `sr` o mete por la derecha lo que llega desde la memoria. Al terminar una recepción, `sr` contiene la palabra completa.
- **Control del tri-estado:** decide qué pines maneja el controlador (`oe`). Al transmitir los toma; al recibir o en los ciclos de espera, los libera para que la memoria los maneje.
 
Respeta el modo SPI 0 de la memoria: el dato se coloca mientras SCLK está en bajo y se lee en el flanco de subida. El último medio periodo devuelve SCLK a 0, que es su estado de reposo.
 
Las operaciones RX y DUMMY son idénticas dentro de SERIAL (bus libre, desplazar lo que llegue). La diferencia está en quien llama: después de RX se usa `sr`, y después de DUMMY no.
 
Sus valores iniciales (SCLK = 0 y SIO[3:0] en bajo) cumplen lo que exige el datasheet durante los 150 µs del encendido.
 
**Tipo:** proceso que espera órdenes. Se usa como llamado mediante el pulso de `start`.
 
**Diagrama:** `4_SERIAL`
 
| Variable | Ancho | Tipo | Viene de | Va hacia | Significado |
|---|---|---|---|---|---|
| `start` | 1 | externa | la llamada | — | Pulso que inicia una transferencia. |
| `dir` | 2 | externa | la llamada | — | Operación: `TX`, `RX` o `DUMMY`. |
| `dato` | 32 | externa | la llamada | — | Valor que se va a transmitir, alineado a la izquierda. Solo se usa en `TX`. |
| `len` | 4 | externa | la llamada | — | Duración de la transferencia en ciclos de SCLK. |
| `qpi` | 1 | externa | INICIALIZACIÓN | — | Modo del bus: 0 = SPI (1 bit por ciclo), 1 = QPI (4 bits por ciclo). |
| `sclk_tick` | 1 | externa | RELOJ | — | Autoriza avanzar medio periodo de SCLK. |
| `sio_in[3:0]` | 4 | externa | pines `sio_io` | — | Valor presente en el bus. |
| `TX`, `RX`, `DUMMY` | 2 | interna (constante) | — | todos los que llaman a SERIAL | Códigos de operación. |
| `sr` | 32 | interna | — | LECTURA (a través de ACCESO) | Registro de desplazamiento. |
| `cnt` | 4 | interna | — | solo SERIAL | Ciclos de SCLK transcurridos. |
| `en` | 1 | interna | — | RELOJ | Activa la generación de `sclk_tick`. |
| `DONE` | 1 | interna | — | todos los que llaman a SERIAL | Indica que la transferencia terminó. |
| `sclk_o` | 1 | interna (salida) | — | pin SCLK de las memorias | Reloj hacia las memorias. |
| `sio_out[3:0]` | 4 | interna (salida) | — | pines `sio_io` | Valor que el controlador quiere poner en el bus. |
| `oe[3:0]` | 4 | interna (salida) | — | buffers tri-estado de `sio_io` | Por pin: 1 = sale `sio_out`, 0 = alta impedancia. |
 
**Valores de `oe`:**
 
| Situación | `oe[3:0]` |
|---|---|
| Encendido (150 µs) | `1111` con `sio_out = 0000` (pines en bajo) |
| Transmisión en SPI | `0001` (solo SIO0; SIO1 es la salida de la memoria) |
| Transmisión en QPI | `1111` |
| Recepción, ciclos de espera y reposo | `0000` |
 
**Quién llama a SERIAL y para qué:**
 
| Llamado desde | Llamada | Para qué |
|---|---|---|
| INICIALIZACIÓN | `SERIAL(TX, {CMD[k], 24'b0}, 8)` | Enviar Reset Enable, Reset y Enter Quad Mode en modo SPI. |
| ACCESO | `SERIAL(TX, {OP, 24'b0}, 2)` | Enviar el opcode de lectura o escritura. |
| DIRECCIONAMIENTO | `SERIAL(TX, {A, 8'b0}, 6)` | Enviar la dirección de 24 bits. |
| ESCRITURA | `SERIAL(TX, palabra_tx, 8)` | Enviar la palabra de la CPU a la memoria. |
| LECTURA | `SERIAL(DUMMY, 32'b0, N_DUMMY)` | Generar los ciclos de espera de la lectura. |
| LECTURA | `SERIAL(RX, 32'b0, 8)` | Recibir la palabra desde la memoria. |
| PAUSA_CEM | `SERIAL(TX, {OP, 24'b0}, 2)` | Reenviar el opcode después del refresco. |
| PAUSA_CEM | `SERIAL(DUMMY, 32'b0, N_DUMMY)` | Repetir los ciclos de espera después del refresco (solo en lectura). |
 
#### PAUSA_CEM

![PAUSA_CEM method](../Images/PAUSA_CEM.svg)
 
**Finalidad.** Actúa cuando VIGILANTE_CEM avisa que el CE# lleva demasiado tiempo en bajo. Pausa la transacción para que la memoria refresque y luego la deja lista para continuar donde iba.
 
Al subir CE#, la memoria termina el comando activo y olvida el opcode y la dirección (datasheet, sección 8.6). Por eso, después del refresco, PAUSA_CEM vuelve a enviar el encabezado: opcode, dirección y, en lectura, los ciclos de espera. Cuando retorna, quien la llamó continúa con su fase de datos.
 
Pasos:
 
1. Si `t_cem = 0`, retorna de inmediato.
2. Sube CE# y espera `T_CPH`. Mientras CE# está en alto, la memoria refresca y VIGILANTE_CEM se reinicia solo.
3. Baja CE# (la memoria seleccionada no cambia porque `sel_o` no se modificó) y espera `T_DEC`.
4. Reenvía el opcode y la dirección.
5. Si es lectura, repite los ciclos de espera.
 
Se llama justo antes de cada fase de datos, que es la más larga, y nunca a la mitad de una fase. Así no quedan datos a medio enviar.
 
**Tipo:** llamado.
 
**Diagrama:** `11_PAUSA_CEM`
 
| Variable | Ancho | Tipo | Viene de | Va hacia | Significado |
|---|---|---|---|---|---|
| `t_cem` | 1 | externa | VIGILANTE_CEM | — | Aviso de límite de tiempo alcanzado. |
| `OP` | 8 | externa | ACCESO | SERIAL (en la llamada) | Opcode de la transacción en curso. |
| `addr_r` | 25 | externa | ACCESO | DIRECCIONAMIENTO (en la llamada) | Dirección de la transacción en curso. |
| `we_r` | 1 | externa | ACCESO | — | Tipo de operación: 1 = escritura, 0 = lectura. Decide si se repiten los ciclos de espera. |
| `DONE` | 1 | externa | SERIAL | — | Fin de cada transferencia. |
| `T_CPH`, `T_DEC` | — | externas (parámetros) | tabla de constantes | ESPERA (en la llamada) | Esperas de CE# en alto y del decodificador. |
| `N_DUMMY` | — | externa (parámetro) | tabla de constantes | SERIAL (en la llamada) | Ciclos de espera de la lectura. |
| `TX`, `DUMMY` | 2 | externas (constantes) | SERIAL | SERIAL (en la llamada) | Operaciones usadas. |
| `ce_n_o` | 1 | escrita aquí, declarada en ACCESO | ACCESO | SN74HCS138 G0# (pin 4), VIGILANTE_CEM | Habilitación de la memoria seleccionada. |
 
No tiene variables internas.
 
**Quién llama a PAUSA_CEM y para qué:**
 
| Llamado desde | Momento | Para qué |
|---|---|---|
| ESCRITURA | antes de enviar los 8 nibbles de datos | Evitar que la fase de datos exceda `tCEM`. |
| LECTURA | después de los ciclos de espera, antes de recibir los 8 nibbles de datos | Evitar que la fase de datos exceda `tCEM`. |
 
### Funciones
 
#### INICIALIZACIÓN

![INICIALIZACIÓN function](../Images/INICIALIZACION.svg)
 
**Finalidad.** Prepara las cuatro memorias desde el encendido hasta dejarlas en modo QPI y listas para recibir peticiones de la CPU.
 
Las memorias arrancan en modo SPI estándar. Según el datasheet, necesitan 150 µs con CE# en alto, SCLK en bajo y SIO en bajo, y después un reset por software antes de usarse. La secuencia es:
 
1. Esperar a que se libere `reset`, lo que garantiza que la alimentación es estable.
2. Esperar 150 µs una sola vez. Con `ce_n_o = 1`, el decodificador mantiene en alto los CE# de las cuatro memorias, así que las cuatro cumplen esta espera al mismo tiempo.
3. Para cada memoria, una por una (el decodificador solo puede activar una a la vez): enviar Reset Enable (`0x66`), Reset (`0x99`) y Enter Quad Mode (`0x35`), cada uno en su propia ventana de CE# y separados por `T_GAP`.
4. Pasar el bus a modo QPI (`qpi = 1`) y liberar a la CPU (`wbusy = rbusy = 0`).
 
La memoria no confirma la recepción de los comandos. El cambio de modo se asume después de enviar `0x35`.
 
Mientras dura la inicialización, `wbusy` y `rbusy` están en 1, así que la CPU no puede hacer peticiones antes de que las memorias estén listas.
 
**Diagrama:** `5_INICIALIZACION`
 
| Variable | Ancho | Tipo | Viene de | Va hacia | Significado |
|---|---|---|---|---|---|
| `reset` | 1 | externa | caja negra (sistema) | — | Reinicio global. Su liberación indica que VDD es estable. |
| `DONE` | 1 | externa | SERIAL | — | Fin del envío de cada comando. |
| `T_PWR`, `T_DEC`, `T_GAP` | — | externas (parámetros) | tabla de constantes | ESPERA (en la llamada) | Esperas de encendido, del decodificador y entre comandos. |
| `TX` | 2 | externa (constante) | SERIAL | SERIAL (en la llamada) | Operación de envío. |
| `wbusy`, `rbusy` | 1 | interna (salida) | — | caja negra, hacia la CPU | Mantienen a la CPU en espera hasta terminar. |
| `ce_n_o` | 1 | interna (salida) | — | SN74HCS138 G0# (pin 4), VIGILANTE_CEM | Habilitación de la memoria seleccionada. |
| `sel_o` | 2 | interna (salida) | — | SN74HCS138 A1 y A0 (pines 2 y 1) | Memoria seleccionada. |
| `qpi` | 1 | interna | — | SERIAL | Modo del bus: 0 = SPI, 1 = QPI. |
| `chip` | 2 | interna | — | solo INICIALIZACIÓN | Memoria que se está configurando (0 a 3). |
| `k` | 2 | interna | — | solo INICIALIZACIÓN | Índice del comando que se está enviando (0 a 2). |
| `CMD` | 3 × 8 | interna (constante) | — | solo INICIALIZACIÓN | Lista de comandos: `0x66`, `0x99`, `0x35`. |
 
#### ACCESO

![ACCESO function](../Images/ACCESO.svg)
 
**Finalidad.** Atiende las peticiones de la CPU una vez terminada la inicialización. Dirige la transacción completa y delega cada parte en una función:
 
1. Espera una petición válida (`cs` y `rd` o `wr`).
2. Captura la dirección, el dato y el tipo de operación, porque la CPU solo los señala durante un ciclo, y activa el `busy` correspondiente.
3. Calcula la memoria con DECODIFICACIÓN y la selecciona en el decodificador, siempre con CE# en alto.
4. Elige el opcode (`0x38` para escritura, `0xEB` para lectura), baja CE# y lo envía.
5. Envía la dirección con DIRECCIONAMIENTO.
6. Llama a ESCRITURA o a LECTURA según el tipo de operación. En lectura, entrega a la CPU la palabra recibida.
7. Sube CE#, espera `T_CPH` y libera a la CPU.
 
`wbusy` y `rbusy` deben subir en el mismo ciclo en que llega la petición, porque la CPU revisa esas señales en ese mismo ciclo. En la implementación deben ser combinacionales.
 
**Diagrama:** `6_ACCESO`
 
| Variable | Ancho | Tipo | Viene de | Va hacia | Significado |
|---|---|---|---|---|---|
| `cs` | 1 | externa | caja negra (CPU) | — | Petición de acceso a esta memoria. |
| `rd` | 1 | externa | caja negra (CPU) | — | Petición de lectura (pulso de un ciclo). |
| `wr` | 1 | externa | caja negra (CPU) | — | Petición de escritura (pulso de un ciclo). |
| `addr[24:0]` | 25 | externa | caja negra (CPU) | — | Dirección solicitada. |
| `wdata[31:0]` | 32 | externa | caja negra (CPU) | — | Dato que se va a escribir. |
| `DONE` | 1 | externa | SERIAL | — | Fin del envío del opcode. |
| `t_cem` | 1 | externa | VIGILANTE_CEM | ESCRITURA, LECTURA (en la llamada) | Aviso de límite de tiempo. |
| `sr[31:0]` | 32 | externa | SERIAL | LECTURA (en la llamada) | Palabra recibida. |
| `T_DEC`, `T_CPH` | — | externas (parámetros) | tabla de constantes | ESPERA, ESCRITURA, LECTURA | Esperas del decodificador y de CE# en alto. |
| `N_DUMMY` | — | externa (parámetro) | tabla de constantes | ESCRITURA, LECTURA | Ciclos de espera de la lectura. |
| `TX`, `RX`, `DUMMY` | 2 | externas (constantes) | SERIAL | SERIAL y funciones llamadas | Operaciones. |
| `OP_RD`, `OP_WR` | 8 | interna (constante) | — | solo ACCESO | Opcodes `0xEB` y `0x38`. |
| `addr_r` | 25 | interna | — | DECODIFICACIÓN, DIRECCIONAMIENTO, ESCRITURA, LECTURA | Dirección capturada. |
| `wdata_r` | 32 | interna | — | ESCRITURA | Dato capturado. |
| `we_r` | 1 | interna | — | ESCRITURA, LECTURA, PAUSA_CEM | Tipo de operación capturado: 1 = escritura, 0 = lectura. |
| `OP` | 8 | interna | — | SERIAL, ESCRITURA, LECTURA | Opcode de la transacción. |
| `sel` | 2 | interna | — | solo ACCESO | Memoria calculada por DECODIFICACIÓN. |
| `palabra` | 32 | interna | — | solo ACCESO | Palabra devuelta por LECTURA. |
| `ce_n_o` | 1 | interna (salida) | — | SN74HCS138 G0# (pin 4), VIGILANTE_CEM | Habilitación de la memoria seleccionada. |
| `sel_o` | 2 | interna (salida) | — | SN74HCS138 A1 y A0 (pines 2 y 1) | Memoria seleccionada. |
| `rdata` | 32 | interna (salida) | — | caja negra, hacia la CPU | Palabra leída. |
| `wbusy` | 1 | interna (salida) | — | caja negra, hacia la CPU | Escritura en curso. |
| `rbusy` | 1 | interna (salida) | — | caja negra, hacia la CPU | Lectura en curso. |
 
`ce_n_o`, `sel_o`, `wbusy` y `rbusy` también las escribe INICIALIZACIÓN. ACCESO las vuelve a declarar con sus valores de reposo porque toma el control de ellas desde ese punto.
 
#### DECODIFICACIÓN

![DECODIFICACIÓN function](../Images/DECODIFICACION.svg)
 
**Finalidad.** Determina **a cuál de las cuatro memorias** va la transacción. Toma los dos bits más altos de la dirección (`addr_r[24:23]`), que son los que van a las entradas A1 y A0 del SN74HCS138. ACCESO es quien asigna el resultado a `sel_o`, siempre con CE# en alto.
 
**Diagrama:** `7_DECODIFICACION`
 
| Variable | Ancho | Tipo | Viene de | Va hacia | Significado |
|---|---|---|---|---|---|
| `addr_r[24:0]` | 25 | externa | ACCESO | — | Dirección capturada. |
| `sel` | 2 | interna (devuelta) | — | ACCESO (`sel_o = sel`) | Memoria elegida: `sel[1]` → A1 (pin 2), `sel[0]` → A0 (pin 1). |
 
#### DIRECCIONAMIENTO

![DIRECCIONAMIENTO function](../Images/DIRECCIONAMIENTO.svg)
 
**Finalidad.** Indica **en qué posición** dentro de la memoria elegida se lee o escribe, y la envía. Arma la dirección de 24 bits que espera la memoria:
 
- **Bit 23 en 0:** cada memoria solo usa `A[22:0]` (8 MB), pero el protocolo siempre envía 24 bits.
- **`addr_r[22:2]`:** la posición de la palabra dentro de la memoria.
- **Bits 1 y 0 en 0:** las transacciones siempre son de palabra completa y alineada.
 
**Diagrama:** `8_DIRECCIONAMIENTO`
 
| Variable | Ancho | Tipo | Viene de | Va hacia | Significado |
|---|---|---|---|---|---|
| `addr_r[24:0]` | 25 | externa | ACCESO, PAUSA_CEM | — | Dirección capturada. |
| `DONE` | 1 | externa | SERIAL | — | Fin del envío. |
| `TX` | 2 | externa (constante) | SERIAL | SERIAL (en la llamada) | Operación de envío. |
| `A[23:0]` | 24 | interna | — | SERIAL (en la llamada) | Dirección dentro de la memoria. |
 
#### ESCRITURA

![ESCRITURA function](../Images/ESCRITURA.svg)
 
**Finalidad.** Envía la palabra de la CPU a la memoria. Primero reordena los bytes para que salga primero el de la dirección más baja (`wdata_r[7:0]`). Antes de la fase de datos llama a PAUSA_CEM, por si hiciera falta el refresco.
 
**Diagrama:** `9_ESCRITURA`
 
| Variable | Ancho | Tipo | Viene de | Va hacia | Significado |
|---|---|---|---|---|---|
| `wdata_r[31:0]` | 32 | externa | ACCESO | — | Dato capturado. |
| `OP`, `addr_r`, `we_r` | 8, 25, 1 | externas | ACCESO | PAUSA_CEM (en la llamada) | Datos de la transacción, por si hay que reenviar el encabezado. |
| `DONE` | 1 | externa | SERIAL | — | Fin del envío. |
| `t_cem` | 1 | externa | VIGILANTE_CEM | PAUSA_CEM (en la llamada) | Aviso de límite de tiempo. |
| `T_CPH`, `T_DEC`, `N_DUMMY` | — | externas (parámetros) | tabla de constantes | PAUSA_CEM (en la llamada) | Tiempos usados en la pausa. |
| `TX`, `DUMMY` | 2 | externas (constantes) | SERIAL | SERIAL y PAUSA_CEM | Operaciones. |
| `palabra_tx` | 32 | interna | — | SERIAL (en la llamada) | `wdata_r` con los bytes reordenados. |
 
#### LECTURA

![LECTURA function](../Images/LECTURA.svg)
 
**Finalidad.** Recibe una palabra de la memoria y la deja en el orden que espera la CPU:
 
1. Genera los 6 ciclos de espera que exige el comando de lectura `0xEB`. Durante ellos el bus queda libre.
2. Llama a PAUSA_CEM, por si hiciera falta el refresco.
3. Recibe los 8 nibbles de datos en `sr`.
4. Reordena los bytes (`swap`) y devuelve la palabra a ACCESO, que la entrega a la CPU en `rdata`.
 
**Diagrama:** `10_LECTURA`
 
| Variable | Ancho | Tipo | Viene de | Va hacia | Significado |
|---|---|---|---|---|---|
| `OP`, `addr_r`, `we_r` | 8, 25, 1 | externas | ACCESO | PAUSA_CEM (en la llamada) | Datos de la transacción, por si hay que reenviar el encabezado. |
| `DONE` | 1 | externa | SERIAL | — | Fin de cada fase. |
| `t_cem` | 1 | externa | VIGILANTE_CEM | PAUSA_CEM (en la llamada) | Aviso de límite de tiempo. |
| `sr[31:0]` | 32 | externa | SERIAL | — | Palabra recibida, en el orden de llegada. |
| `T_CPH`, `T_DEC`, `N_DUMMY` | — | externas (parámetros) | tabla de constantes | SERIAL y PAUSA_CEM | Tiempos y ciclos de espera. |
| `TX`, `RX`, `DUMMY` | 2 | externas (constantes) | SERIAL | SERIAL y PAUSA_CEM | Operaciones. |
| `palabra` | 32 | interna (devuelta) | — | ACCESO (`rdata = palabra`) | Palabra en el orden de la CPU. |
 
**Quién llama a cada función y para qué:**
 
| Función | Llamada desde | Para qué |
|---|---|---|
| DECODIFICACIÓN | ACCESO | Elegir la memoria antes de bajar CE#. |
| DIRECCIONAMIENTO | ACCESO | Enviar la dirección después del opcode. |
| DIRECCIONAMIENTO | PAUSA_CEM | Reenviar la dirección después del refresco. |
| ESCRITURA | ACCESO | Enviar los datos cuando `we_r = 1`. |
| LECTURA | ACCESO | Recibir los datos cuando `we_r = 0`. |
