# Reporte Técnico: Sistema de Monitoreo de Nivel para Tanque Químico

Este documento contiene la documentación técnica completa del proyecto de automatización industrial para el monitoreo combinacional del nivel de un tanque químico. Incluye el diseño en **CODESYS v3.5**, la validación con **OpenPLC** en un **Arduino Uno** físico, el análisis de hallazgos en hardware y la guía para la evidencia en video.

---

## 1. Marco Teórico y Fundamentos

### 1.1 ¿Qué es una HMI (Human-Machine Interface)?
Una **Interfaz Hombre-Máquina (HMI)** es un panel local o pantalla de supervisión que permite a los operadores interactuar visualmente con un sistema de control industrial (PLC). Permite visualizar en tiempo real variables del proceso (como niveles, presiones y temperaturas), recibir alarmas de falla y enviar comandos manuales a los actuadores.

### 1.2 ¿Qué es OpenPLC y su rol en la Validación Hardware?
**OpenPLC** es un entorno de automatización de código abierto basado en la norma IEC 61131-3. Permite cargar lógica programada en lenguaje Ladder (LD), Texto Estructurado (ST), entre otros, directamente en microcontroladores y placas embebidas como el **Arduino Uno**. Esto hace posible validar algoritmos industriales en hardware real a un costo mínimo antes de desplegarlo en un PLC de gama industrial.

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

> 📷 **[PEGAR AQUÍ FOTO 1: MONTAJE FÍSICO Y PRUEBA 1 (TANQUE VACÍO - LED H4 ENCENDIDO)]**  
> *(Foto clara mostrando la protoboard con los 3 cables en GND y solo el LED H4 encendido)*

> 📷 **[PEGAR AQUÍ FOTO 2: MONTAJE FÍSICO Y PRUEBA 3 (NIVEL CORRECTO - LED H1 ENCENDIDO)]**  
> *(Foto mostrando los cables B1 y B2 en 5V, B3 en GND y solo el LED H1 encendido)*

> 📷 **[PEGAR AQUÍ FOTO 3: MONTAJE FÍSICO Y PRUEBA 5 (ESTADO DE ERROR - LED H5 ENCENDIDO)]**  
> *(Foto mostrando la condición ilógica de sensores y el LED H5 de alarma activado)*

---

## 5. Estructura para el Video Demostrativo (Tarea 4)

El video de demostración se desarrolló de acuerdo al siguiente guión estructurado:

1. **Introducción (0:00 - 1:00):** Presentación individual, explicación del objetivo del proyecto (monitoreo de nivel para tanque químico) y componentes utilizados (Arduino Uno, protoboard, 5 LEDs y 3 jumpers de simulación).
2. **Explicación Lógica y CODESYS (1:00 - 3:30):** Explicación de la Tabla de Verdad, ecuaciones booleanas y demostración de la simulación HMI en CODESYS forzando variables.
3. **Configuración en OpenPLC (3:30 - 5:30):** Muestra de la tabla de variables (`%IX`, `%QX`), mapa de pines (`Pin Mapping`) y el proceso de compilación y carga (*Upload*) hacia el Arduino Uno.
4. **Demostración Práctica con Hardware Real (5:30 - 9:00):** Enfoque directo a la protoboard mientras se ejecutan los 6 casos de prueba alternando los cables entre 5V y GND, verificando el encendido correcto de los LEDs `H1` a `H5`.
5. **Conclusiones y Cierre (9:00 - 10:00):** Resumen de hallazgos sobre entradas flotantes, direccionamiento físico e integración exitosa entre simulación y hardware real.

* **Enlace al Video Demostrativo:** `[PEGAR AQUÍ EL ENLACE DE YOUTUBE / TEAMS DEL VIDEO]`

---

## 6. Archivos Entregables del Proyecto

Los archivos generados se encuentran comprimidos en la entrega `.zip` adjunta a la plataforma:
* `Tanque_Quimico_CODESYS.project`: Proyecto completo de CODESYS v3.5 con diagrama Ladder e interfaz HMI.
* `Tanque_OpenPLC.json` / `Baremetal.st`: Código fuente y configuración del proyecto en OpenPLC Editor.
* `Wiki_Documentacion.md`: Código Markdown con el reporte técnico completo.