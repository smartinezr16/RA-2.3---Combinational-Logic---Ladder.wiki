# Reporte Técnico: Sistema de Monitoreo de Nivel para Tanque Químico

Este documento contiene la documentación técnica completa del proyecto de automatización industrial para el monitoreo combinacional del nivel de un tanque químico. Incluye el diseño en **CODESYS v3.5**, la validación con **OpenPLC** en un **Arduino Uno** físico, el análisis de hallazgos en hardware y la guía para la evidencia en video.

---

## 1. Marco Teórico y Fundamentos

### 1.1 ¿Qué es una HMI (Human-Machine Interface)?
Una **Interfaz Hombre-Máquina (HMI)** es un sistema que permite a los operadores interactuar de manera sencilla, segura e intuitiva con los procesos industriales o máquinas. Su función principal consiste en traducir grandes volúmenes de datos técnicos complejos en representaciones visuales claras y gráficas, facilitando que el usuario comprenda el estado de la instalación de un solo vistazo. A través de esta pantalla, el operario puede supervisar variables en tiempo real, recibir alarmas y modificar parámetros básicos; cuando se ejecuta una orden desde la HMI, esta se comunica directamente con el PLC para que actúe sobre los equipos correspondientes [1]. Una HMI bien diseñada no solo agiliza las intervenciones y reduce el tiempo de formación, sino que minimiza el riesgo de errores humanos, convirtiéndose en una herramienta estratégica para una automatización industrial más eficiente y segura [1].

### 1.2 ¿Qué es OpenPLC y su rol en la Validación Hardware?
**OpenPLC** es un controlador lógico programable de código abierto que se basa en un software de fácil uso, creado en conformidad con el estándar IEC 61131-3, el cual define la arquitectura de software básica y los lenguajes de programación para PLC. El ecosistema de este proyecto consta fundamentalmente de dos partes:

* **Editor de OpenPLC:** Es el software de escritorio que se ejecuta en la computadora y se utiliza para crear los programas de PLC, admitiendo los cinco lenguajes de programación definidos en el estándar (incluyendo *Ladder Logic* y *Structured Text*).
* **Runtime de OpenPLC:** Es un software portátil diseñado específicamente para ejecutar los programas creados en el Editor. Su gran ventaja es la flexibilidad, ya que puede operar desde potentes servidores en la nube hasta los microcontroladores más pequeños, siendo plenamente compatible con la familia Arduino[2].

El rol de OpenPLC en la validación de hardware es fundamental, ya que cierra la brecha entre la simulación y el entorno físico real. Al cargar el *Runtime* en un microcontrolador económico (como un Arduino Uno), permite validar la lógica de automatización con componentes de bajo costo antes de pasar a un equipo industrial. Gracias a su versatilidad y apertura, OpenPLC se utiliza principalmente en la automatización industrial y doméstica, el Internet de las Cosas (IoT) y la investigación de sistemas SCADA[2].

### 1.3 Control Combinacional
El control combinacional establece que las salidas del sistema dependen **únicamente del estado presente de las entradas** en un instante dado, sin depender de eventos pasados ni requerir elementos de memoria (mantenimiento de estado o enclavamiento).

---

## 2. Diseño del Sistema Lógico (Tarea 1: CODESYS)

### 2.1 Especificaciones de Entrada y Salida

* **Sensores de Nivel (Entradas Digitales):**
  * `B1`: Sensor de Nivel Mínimo (Fondo del tanque)
  * `B2`: Sensor de Nivel Medio
  * `B3`: Sensor de Nivel Alto / Rebose (Parte superior)
* **Indicadores Luminosos (Salidas Digitales):**
  * `H1`: Nivel Correcto (Verde)
  * `H2`: Nivel Bajo (Amarillo)
  * `H3`: Nivel Alto / Rebose (Rojo)
  * `H4`: Tanque Vacío (Naranja)
  * `H5`: Alarma de Error / Inconsistencia de Sensores (Rojo/Parpadeo)

---

### 2.2 Tabla de Verdad del Sistema

| Caso | Sensor B3 (Alto) | Sensor B2 (Medio) | Sensor B1 (Mínimo) | Estado del Tanque | Salida Activa |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | 0 | 0 | 0 | Tanque Vacío | **H4** |
| **2** | 0 | 0 | 1 | Nivel Bajo | **H2** |
| **3** | 0 | 1 | 1 | Nivel Correcto | **H1** |
| **4** | 1 | 1 | 1 | Nivel Alto / Rebose | **H3** |
| **5** | 0 | 1 | 0 | Error (B2 sin B1) | **H5** |
| **6** | 1 | 0 | 0 | Error (B3 sin B1 y B2) | **H5** |
| **7** | 1 | 0 | 1 | Error (B3 sin B2) | **H5** |
| **8** | 1 | 1 | 0 | Error (B3 y B2 sin B1) | **H5** |

---

### 2.3 Ecuaciones Lógicas Booleanas

A partir de la tabla de verdad, se obtienen las siguientes ecuaciones algebraicas simplificadas:

* **Tanque Vacío ($H4$):**
  $$H4 = \bar{B3} \cdot \bar{B2} \cdot \bar{B1}$$
* **Nivel Bajo ($H2$):**
  $$H2 = \bar{B3} \cdot \bar{B2} \cdot B1$$
* **Nivel Correcto ($H1$):**
  $$H1 = \bar{B3} \cdot B2 \cdot B1$$
* **Nivel Alto ($H3$):**
  $$H3 = B3 \cdot B2 \cdot B1$$
* **Alarma de Error ($H5$):**
  $$H5 = (B3 \cdot \bar{B2}) + (B2 \cdot \bar{B1})$$

---

### 2.4 Diagrama de Escalera (Ladder Diagram) e Interfaz HMI

La lógica de control se estructuró en 5 Rungs independientes:
1. **Rung 0:** Contactos NC de `B3, B2, B1` en serie hacia la bobina `H4`.
2. **Rung 1:** Contactos NC de `B3, B2` y contacto NO de `B1` hacia la bobina `H2`.
3. **Rung 2:** Contacto NC de `B3` y contactos NO de `B2, B1` hacia la bobina `H1`.
4. **Rung 3:** Contactos NO de `B3, B2, B1` en serie hacia la bobina `H3`.
5. **Rung 4:** Rama en paralelo de `(B3 AND NOT B2)` y `(B2 AND NOT B1)` hacia la bobina `H5`.

### DIAGRAMA LADDER COMPLETO EN CODESYS
<img width="1255" height="563" alt="image" src="https://github.com/user-attachments/assets/c3e90643-0c6c-40d1-bb50-1123f19ef513" />

### SIMULACIÓN DE INTERFAZ HMI EN CODESYS
<img width="601" height="510" alt="image" src="https://github.com/user-attachments/assets/4ee3dea5-395b-4cbd-bf8f-b4f8c488b6ee" />


---

## 3. Implementación Hardware y Validación (Tarea 2: OpenPLC + Arduino Uno)

### 3.1 Asignación de Memoria y Mapeo de Pines

Para trasladar el programa desde el entorno virtual hacia el **Arduino Uno**, se definieron las variables físicas asociadas a las direcciones de memoria de OpenPLC:

| Variable | Descripción | Tipo de Señal | Dirección OpenPLC | Pin Físico Arduino Uno |
| :---: | :--- | :---: | :---: | :---: |
| **B1** | Sensor Nivel Mínimo | Entrada Digital | `%IX0.0` | Pin Digital **2 (D2)** |
| **B2** | Sensor Nivel Medio | Entrada Digital | `%IX0.1` | Pin Digital **3 (D3)** |
| **B3** | Sensor Nivel Alto | Entrada Digital | `%IX0.2` | Pin Digital **4 (D4)** |
| **H1** | LED Nivel Correcto | Salida Digital | `%QX0.0` | Pin Digital **7 (D7)** |
| **H2** | LED Nivel Bajo | Salida Digital | `%QX0.1` | Pin Digital **8 (D8)** |
| **H3** | LED Nivel Alto | Salida Digital | `%QX0.2` | Pin Digital **9 (D9)** |
| **H4** | LED Tanque Vacío | Salida Digital | `%QX0.3` | Pin Digital **10 (D10)** |
| **H5** | LED Alarma / Error | Salida Digital | `%QX0.4` | Pin Digital **11 (D11)** |

### TABLA DE DECLARACIÓN DE VARIABLES EN OPENPLC
<img width="1477" height="459" alt="image" src="https://github.com/user-attachments/assets/47c051a7-1d9d-4e5d-8961-bd638c3d5e6f" />


### CONFIGURACIÓN DE PIN MAPPING EN OPENPLC
<img width="1478" height="751" alt="image" src="https://github.com/user-attachments/assets/942556a2-0ead-4735-b1b3-cb73dcbb2a59" />

---

### 3.2 Hallazgos Técnicos y Solución de Problemas (Troubleshooting Log)

Durante la integración física en protoboard se identificaron tres desafíos técnicos relevantes:

#### Hallazgo 1: Configuración de Tipos de Pines en OpenPLC (`%IX` vs `%QX`)
* **Problema:** Inicialmente la compilación era exitosa pero los LEDs físicos no reaccionaban a los cambios en las entradas. Al revisar la pestaña *Pin Mapping*, todos los pines figuraban por defecto como `Digital Input`, asignando automáticamente direcciones `%IX` a las salidas.
* **Causa:** OpenPLC no enviaba voltaje a los pines de salida porque los interpretaba como canales de lectura.
* **Solución:** Se modificó manualmente la columna **Type** de los pines 7 al 11 a **`Digital Output`**, forzando la asignación de las direcciones de salida **`%QX0.0` a `%QX0.4`**, logrando la comunicación binaria correcta con los LEDs.

#### Hallazgo 2: Cortocircuito de LEDs y Mecánica de Conexión en Protoboard
* **Problema:** En el primer intento de cableado, los LEDs permanecían apagados pese a tener la señal activa desde el Arduino.
* **Causa:** Se conectaron ambas patas del LED, la resistencia de 220 $\Omega$ y el cable del Arduino dentro de la **misma columna vertical (A-E)** de la protoboard. En las protoboards, los 5 orificios de una misma columna están unidos internamente por una lámina de metal, cortocircuitando el LED y derivando la corriente directamente a GND sin iluminar el diodo.
* **Solución:** Se separó la conexión puenteando dos columnas independientes por cada LED:
  * **Columna A (ej. Columna 5):** Cable del Pin de Arduino + Patita Larga (Ánodo / +) del LED.
  * **Columna B (ej. Columna 6):** Patita Corta (Cátodo / -) del LED + Pata de la Resistencia.
  * **Riel de Tierra:** Extremo opuesto de la resistencia conectado a la línea azul horizontal (**GND**).

#### Hallazgo 3: Entradas "Flotantes" e Interferencia Electromagnética (Parpadeo de LEDs)
* **Problema:** Al energizar el Arduino, dos LEDs parpadeaban aleatoriamente a alta velocidad.
* **Causa:** Los cables de los sensores (`B1, B2, B3`) estaban desconectados o en falso contacto. Los pines de entrada digital de los microcontroladores en alta impedancia captan el ruido electromagnético ambiental, provocando que el ciclo de escaneo (*Scan Cycle*) del PLC alterne miles de veces por segundo entre 0V y 5V.
* **Solución:** Se estableció la regla de cableado físico: los jumpers de entrada **nunca deben quedar flotando**. Deben conectarse firmemente al **Riel Azul (GND)** para garantizar un `0` lógico o al **Riel Rojo (+5V)** para garantizar un `1` lógico.

---

## 4. Matriz de Pruebas y Verificación del Sistema (Tarea 3)

Se ejecutaron las 6 pruebas físicas en la protoboard cambiando manualmente las puntas de los jumpers de entrada (`B1` en Pin 2, `B2` en Pin 3, `B3` en Pin 4) para validar la respuesta del autómata:

| N° | Sensor B1 (D2) | Sensor B2 (D3) | Sensor B3 (D4) | Salida Esperada | Salida Real en Hardware | Estado del Proceso | Resultado |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | GND (0) | GND (0) | GND (0) | **H4** | LED H4 Encendido (Pin 10) | Tanque Vacío | **PASÓ** |
| **2** | 5V (1) | GND (0) | GND (0) | **H2** | LED H2 Encendido (Pin 8) | Nivel Bajo | **PASÓ** |
| **3** | 5V (1) | 5V (1) | GND (0) | **H1** | LED H1 Encendido (Pin 7) | Nivel Correcto | **PASÓ** |
| **4** | 5V (1) | 5V (1) | 5V (1) | **H3** | LED H3 Encendido (Pin 9) | Nivel Alto / Rebose | **PASÓ** |
| **5** | GND (0) | 5V (1) | GND (0) | **H5** | LED H5 Encendido (Pin 11) | Error: Sensor B2 activo sin B1 | **PASÓ** |
| **6** | 5V (1) | GND (0) | 5V (1) | **H5** | LED H5 Encendido (Pin 11) | Error: Sensor B3 activo sin B2 | **PASÓ** |

## 5. Declaracion y uso de Inteligencia Artificial

En el desarrollo de este proyecto técnico y la documentación de esta Wiki, se utilizó la herramienta de Inteligencia Artificial *Gemini* de Google como un asistente de apoyo educativo y técnico. 

Es importante declarar que la IA *no realizó el proyecto de manera autónoma ni resolvió los problemas críticos de implementación por sí sola*. Su uso se delimitó estrictamente a las siguientes tareas:
* *Soporte conceptual y aclaración de dudas complejas:* Explicación de conceptos teóricos específicos (como el funcionamiento detallado de las HMIs y la arquitectura de OpenPLC).
* *Verificación de sintaxis y referencias:* Estructuración del formato bibliográfico.
* *Depuración técnica (Troubleshooting):* Consulta sobre mensajes de advertencia del entorno CODESYS y apoyo en el entendimiento del mapeo de memoria (%IX y %QX).

---

## Cuestionario de Evaluación y Defensa del Proyecto (FAQ)

### Bloque 1: Teóricas y Fundamentos
1. *¿Qué es un sistema de control combinacional y en qué se diferencia de un sistema secuencial?*
   * *Respuesta:* El sistema combinacional depende *únicamente* del estado presente de sus entradas ($B1, B2, B3$) en ese instante, sin depender de eventos pasados ni requerir memoria. El sistema secuencial sí requiere memoria o registros de estado previo.
2. *¿Por qué se eligió la norma IEC 61131-3 para la programación de este proyecto?*
   * *Respuesta:* Porque es el estándar internacional que define los lenguajes de programación de PLC (como Ladder Diagram y Structured Text), garantizando la portabilidad del algoritmo entre entornos como CODESYS y OpenPLC.
3. *¿Cuál es el rol principal de una HMI en un proceso de monitoreo de tanques industriales?*
   * *Respuesta:* Traducir variables técnicas en representaciones visuales claras y en tiempo real, permitiendo al operador visualizar el estado del nivel (vacío, bajo, correcto, alto, falla) de forma intuitiva para prevenir errores humanos.

### Bloque 2: Lógica Ladder y CODESYS
4. *¿Por qué la salida $H4$ (Tanque Vacío) requiere tres contactos normalmente cerrados en serie?*
   * *Respuesta:* Porque para indicar que el tanque está vacío, ninguno de los tres sensores debe estar activo ($\overline{B3} \cdot \overline{B2} \cdot \overline{B1}$). El circuito en serie asegura que solo se active $H4$ si los tres están desactivados.
5. *¿Cómo funciona la rama en paralelo del Rung 5 (Salida $H5$) para la Alarma de Error?*
   * *Respuesta:* Evalúa inconsistencias físicas: la rama superior detecta si el sensor alto está activo sin el medio ($B3 \cdot \overline{B2}$), y la inferior detecta si el sensor medio está activo sin el de fondo ($B2 \cdot \overline{B1}$). Al estar en paralelo, cualquiera de las dos fallas activará $H5$.
6. *¿Qué diferencia existe entre probar la lógica en la simulación virtual de CODESYS y ejecutarla en un hardware real?*
   * *Respuesta:* En simulación, las variables responden a estados lógicos ideales en memoria. En hardware real se deben considerar factores físicos como niveles de voltaje reales ($0\text{ V}$ y $5\text{ V}$), rebotes eléctricos y la asignación física de pines.
7. *¿Cómo se vinculan las variables del programa PLC_PRG con los elementos visuales de la HMI en CODESYS?*
   * *Respuesta:* Asignando directamente el nombre de la variable (B1, B2, B3, H1, etc.) en la propiedad Variable de los componentes de la biblioteca gráfica (switches e indicadores luminosos).

### Bloque 3: OpenPLC y Mapeo de Hardware
8. *¿Qué representan los prefijos %IX y %QX en el entorno OpenPLC?*
   * *Respuesta:* %IX identifica las entradas digitales físicas (Input Digital), y %QX identifica las salidas digitales físicas (Output Digital).
9. *¿Por qué fue crucial configurar el tipo de pin explícitamente como Digital Output en la pestaña Configuration de OpenPLC?*
   * *Respuesta:* Para asegurar que el firmware de OpenPLC configure esos pines del Arduino Uno como salidas que entregan $5\text{ V}$ activos a la protoboard cuando la lógica asignada tome valor verdadero.
10. *¿A qué pines del Arduino Uno se mapearon las entradas $B1, B2, B3$ y las salidas $H1-H5$?*
    * *Respuesta:* Entradas en los pines digitales D2, D3 y D4. Salidas en los pines digitales D7, D8, D9, D10 y D11.

### Bloque 4: Montaje Físico y Pruebas
11. *¿Qué es una entrada flotante en microcontroladores y cómo se evitó en la protoboard?*
    * *Respuesta:* Es un estado de incertidumbre donde un pin no está conectado ni a $5\text{ V}$ ni a $\text{GND}$, captando ruido ambiental. Se evitó conectando los cables jumpers de forma fija a la línea de $5\text{ V}$ o $\text{GND}$.
12. *¿Por qué es indispensable colocar resistencias en serie con los LEDs en la protoboard?*
    * *Respuesta:* Para limitar la corriente que circula desde el pin de salida del Arduino Uno, protegiendo tanto el LED como el puerto del microcontrolador contra sobrecorrientes.
13. *¿Qué ocurre si el sensor $B1$ falla y se desconecta mientras el tanque se está llenando?*
    * *Respuesta:* El sistema detecta que $B2$ está activo sin $B1$, activando automáticamente el Rung 5 y encendiendo el LED $H5$ de Alarma de Error.
14. *¿Cuál fue la principal dificultad técnica encontrada durante el despliegue del proyecto y cómo se solucionó?*
    * *Respuesta:* Mapear correctamente la tabla de memoria %QX para evitar conflictos con lecturas de entrada y verificar los niveles de conmutación de voltaje en el circuito físico.
15. *¿Cómo se verificó que la respuesta del hardware fuera coherente con la tabla de verdad teórica?*
    * *Respuesta:* Probando en orden las 6 combinaciones de entrada en la protoboard y verificando que en cada caso encendiera únicamente el LED correspondiente según la lógica calculada.

## 6. Referencias

[1] SICMA21. (2026). *HMI: qué es, cómo funciona y principales ventajas*. Recuperado de https://www.sicma21.com/que-es-un-hmi-y-como-funciona/

[2] Solo Con Linux. (2024). *OpenPLC*. Recuperado de https://soloconlinux.org.es/openplc/