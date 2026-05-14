# Descripción
Para este experimento se pidió construir sobre la simulación del tanque de agua. En este proceso se requiere crear un gemelo digital del diseño ya generado con la capacidad de alterar el diseño físico en la vida real. A su vez, el estado de este diseño fue subido a la plataforma IoT Ubidots.

# Digital Twin
Un gemelo digital, o digital twin, consiste en una recreación idéntica de un sistema físico, este es capaz de generar comunicación bidireccional con el anterior, permitiendo al sistema virtual alterar el estado del sistema físico y vice versa.

# Circuito físico
A la hora de generar el circuito físico, se replicó la esquemática y mapeo de pines de la entrega anterior. Igual que en esta, se hizo uso de una ESP32 como el microprocesador del sistema y se usó una serie de pulsadores para simular los distintos estados del tanque, estos siendo Nivel Bajo, Nivel Medio y Nivel Alto

<img width="723" height="541" alt="Captura de pantalla 2026-04-09 225708" src="https://github.com/user-attachments/assets/fc0f3b33-4d71-48f1-a88a-4a388c543c07"/>

<img width="742" height="554" alt="Captura de pantalla 2026-04-09 233059" src="https://github.com/user-attachments/assets/39e1aeed-5736-4040-a8a9-e2d042185c18" />

## Montaje Físico

<img width="1600" height="738" alt="image" src="https://github.com/user-attachments/assets/96e578ff-26d8-41c0-8261-029733e22d02" />

# Montaje virtual
Para poder conectar la ESP32 a CODESys, se hizo uso del protocolo Modbus, el cual es el actual estándar para la comunicación entre dispositivos industriales. Esto se hace a través de la comunicación Cliente-Servidor, en la cual los dispositivos cliente piden datos y el dispositivo servidor se encarga de proveerlos. Siendo en este caso la ESP32 el cliente y la aplicación CODESys el servidor.

## Configuración ESP32
Para configurar la esp, se hizo uso de un sketch en Arduino IDE diseñado para conectar la esp a modbus usando la biblioteca wifi pre-instalada y la biblioteca de modbus ModbusIP_ESP8266, que habilita la comunicación a través de protocolo TCP. Dentro de este, aparte de diligenciar la red wifi a la que conectar el microprocesador, se llenaron las listas de direcciones de inputs y outputs y sus respectivos pines para habilitar estos pines para PLC.

<img width="930" height="185" alt="image" src="https://github.com/user-attachments/assets/78118fed-e7c6-4274-ba56-bf821e498548" />

## CODESYS y HMI
Las direcciones a las cuales asignar pines se crearon dentro de CODESys. Dentro de este se habilita la operación de Modbus a través de crear un Dispositivo Ethernet dentro del proyecto, el cual se encarga de manejar la conexión a internet, generando un cliente y un servidor. Dentro del servidor, se crearon dos canales, uno para Inputs con código de acceso 2 y uno para Outputs (o Coils), con un código de acceso 15, el cual permite escribir múltiples outputs. La longitud de los canales es la que asigna las direcciones de las señales.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a017b397-e208-4bda-a6a8-681a3558632c" />

Las variables a tratar dentro del sistema físico luego fueron asignadas también dentro del Servidor.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c5e32f24-c467-4ad4-b700-54d6c5b42576" />

## Lógica
La lógica digital se mantuvo igual a la lógica en la versión original del proyecto, la cual se ve a continuación

<img width="1122" height="693" alt="Captura de pantalla 2026-04-09 185039" src="https://github.com/user-attachments/assets/90b1b075-ef57-4739-8845-f32b9f8712b1" />

En la cual las variables globales fueron asociadas a las variables del Servidor Modbus. Además de eso, se generó otra versión de dichas variables con el propósito de ser asociadas a la visualización para poder alterar los actuadores de manera virtual, puesto que las variables globales ya estaban ocupadas. Estos inputs virtuales se añadieron como variables dentro del propio PLC y no como variables globales.

<img width="220" height="326" alt="image" src="https://github.com/user-attachments/assets/e01821ab-1c76-409b-999f-52c1bc7585f1" />

Para evitar la superposición de los leds, los inputs virtuales y físicos del tanque fueron combinados con una lógica de "or".

<img width="1116" height="517" alt="image" src="https://github.com/user-attachments/assets/aa1735dc-ec66-423b-adbd-7b2c5f4ef9ad" />

# Funcionamiento video
Para ver el sistema funcionando, haga click en la siguiente imagen:

[![Modbus prueba](https://img.youtube.com/vi/4pVUBF1LWAE/0.jpg)](https://www.youtube.com/watch?v=4pVUBF1LWAE "Modbus prueba")

# Referencias
* Edirisinghe, E., Wu, G., Maggo, D., Cheng, C. T., Pang, T. Y., Rahman, A., ... & Lora, C. A. (2026). A Digital TwinEnabled Framework for Agrivoltaic System Design, Simulation, Monitoring and Control. Machines, 14(3), 254
* The Modbus Organization. Modbus FAQ: About The Modbus Organization. https://www.modbus.org/faq
* Geeks for Geeks. (2025). Client Server Communication in Operating System. https://www.geeksforgeeks.org/operating-systems/client-server-communication-in-operating-system/