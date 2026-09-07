
<img width="1448" height="1086" alt="ChatGPT Image 7 sept 2026, 12_22_32 p m" src="https://github.com/user-attachments/assets/97f2d599-3b35-4c79-8645-a355f3c50ad1" />


# 🏗️ Enmaquetado del proyecto

La maqueta fue diseñada para representar visualmente distintos sectores que pueden encontrarse en un ambiente.

### 🏭 Zona Petroquímica — Aire

En el lado izquierdo se encuentra la **zona petroquímica**, representada mediante una pequeña planta industrial con chimeneas, tuberías y estructuras.

Esta zona representa una posible fuente de **emisión de gases y contaminación del aire**. El sensor **MQ-2** permite detectar la presencia de determinados gases y humo en el ambiente.

También se incorporó un indicador correspondiente al **estado del gas/aire**, permitiendo visualizar el resultado del monitoreo.

---

### 🌊 Zona Río — Agua

En la parte central de la maqueta se encuentra la representación de un **río**, construido utilizando un recipiente con agua y piedras.

Esta zona representa el sector relacionado con el **agua dentro del ambiente**.

Además, se incorporó un indicador luminoso para representar el estado o nivel del agua dentro del sistema de monitoreo.

---

### 🌳 Zona Patio — Campo

En el lado derecho se encuentra la representación de un **patio o campo**, con césped, árboles y un banco.

Esta zona representa un espacio natural donde pueden observarse las condiciones ambientales y meteorológicas.

La temperatura y humedad obtenidas mediante el **DHT11** permiten conocer las condiciones del ambiente.

---

# 🖥️ Sistema de monitoreo

En la parte frontal de la estación se encuentra una **pantalla LCD 16x2**, donde se muestran los datos obtenidos por los sensores.

La pantalla permite visualizar información como:

🌡️ Temperatura
💧 Humedad
💨 Estado del aire
⚠️ Alertas
🕐 Información del sistema

En la maqueta también se encuentran diferentes **LED indicadores**, que permiten identificar rápidamente el estado de las variables monitoreadas.

---

# 🚨 Sistema de alertas

El proyecto cuenta con un sistema de alertas visuales y sonoras.

Los LED permiten identificar diferentes situaciones, mientras que el **buzzer piezoeléctrico** puede emitir una señal sonora cuando se alcanza un determinado umbral.

Por ejemplo:

🔴 **Temperatura alta:** se activa la alerta de calor.
🔵 **Temperatura baja:** se activa el indicador de frío.
🟢 **Estado del río/agua:** indica el estado correspondiente.
🟡 **Nivel de agua:** representa el nivel detectado.
⚪ **Estado del gas/aire:** indica el estado de la calidad del aire.

---

# 🔌 Electrónica y conexiones

Todos los componentes electrónicos se encuentran conectados al **Arduino Uno**.

La conexión se realiza utilizando una **protoboard y diferentes tipos de cables**, permitiendo organizar las conexiones entre los sensores, indicadores, pantalla y sistema de alarma.

El Arduino recibe la información de los sensores, procesa los valores obtenidos y posteriormente controla la pantalla LCD, los LED y el buzzer.

---

# 🔄 Funcionamiento general

El funcionamiento del sistema puede resumirse de la siguiente manera:

**Sensores → Arduino Uno → Procesamiento de datos → LCD + LED + Buzzer**

1. Los sensores captan información del ambiente.
2. El Arduino Uno recibe los datos.
3. El programa procesa los valores obtenidos.
4. Los resultados se muestran en la pantalla LCD.
5. Los LED indican diferentes estados.
6. Si se supera un determinado límite, se activa la alerta correspondiente.

---

# 🎯 Objetivo

El objetivo principal del proyecto es desarrollar una **estación de monitoreo ambiental didáctica**, combinando programación, electrónica y una representación física del ambiente.

De esta manera, podemos observar cómo los sensores permiten obtener información del entorno y cómo un sistema electrónico puede procesarla y mostrarla de forma sencilla.

---

## 👥 Proyecto escolar

Este proyecto fue realizado como una propuesta educativa para aplicar conocimientos de:

💻 Programación
🔌 Electrónica
🌡️ Sensores
🌱 Medio ambiente
🤖 Arduino
🏗️ Diseño y construcción de maquetas![alt](url)
