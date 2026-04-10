# Descripción
Para este experimento se pidió simular un proceso de monitoreo de un tanque de agua. En este proceso se requiere simular a los tres sensores que indican el nivel del agua del tanque, siendo estos:
* Sensor 1: Nivel Bajo
* Sensor 2: Nivel Medio
* Sensor 3: Nivel Alto
Los cuales se interpretan como inputs dentro del sistema.

Al mismo tiempo, los outputs son las 5 señales que se generan dependiendo de cuantos sensores sean activados, siendo estas:
* H1: Tanque vacío
* H2: Nivel de agua muy bajo
* H3: Nivel de agua normal
* H4: Tanque muy lleno
* H5: Error
# Lógica
Con esto en mente se creó la siguiente tabla de verdad, en el cual, cualquier caso no planteado dentro del problema se cataloga como un error, y por lo tanto un H5
## Tabla de verdad
| Sensor 1  | Sensor 2 | Sensor 3 | Señal |
| ------------- | ------------- | ------------- | ------------- |
| 0   | 0  | 0  | H1 |
| 0   | 0  | 1  | H5 |
| 0   | 1  | 0  | H5 |
| 0   | 1  | 1  | H5 |
| 1   | 0  | 0  | H2 |
| 1   | 0  | 1  | H5 |
| 1   | 1  | 0  | H3 |
| 1   | 1  | 1  | H4 |

## Diagrama Ladder
Después de ver la tabla de verdad, se notó que los errores solo ocurren cuando un sensor superior se activa sin que los sensores anteriores se activen, por lo cual se generó el siguiente diagrama ladder:
<img width="1122" height="693" alt="Captura de pantalla 2026-04-09 185039" src="https://github.com/user-attachments/assets/90b1b075-ef57-4739-8845-f32b9f8712b1" />

En donde la Alarma (es decir, el error) se activa cuando el Sensor 3 se activa sin estar activado el 2, o cuando el 2 se activa sin estar activado el 1. También se generó un latch al inicio del diagrama para simular el inicio y final del proceso.
| S1  | S2 | S3 | Alarma |
| ------------- | ------------- | ------------- | ------------- |
| 0   | 0  | 0  | 0 |
| 0   | 0  | 1  | 1 |
| 0   | 1  | 0  | 1 |
| 0   | 1  | 1  | 1 |
| 1   | 0  | 0  | 0 |
| 1   | 0  | 1  | 1 |
| 1   | 1  | 0  | 0 |
| 1   | 1  | 1  | 0 |

# CODESYS y HMI
Primero se implementó una simulación en CODESYS a través de su aspecto de visualización. Para esto se generaron las siguientes variables globales, End donde las variables "_L" representan los sensores (Low level, Medium level, High level), las variables "T_" representan las señales del tanque (Tank at zero, Tank low, Tank normal, Tank full):

<img width="257" height="613" alt="Captura de pantalla 2026-04-09 230519" src="https://github.com/user-attachments/assets/0ee7670d-f8a2-4e37-a42a-dbeb804a8653" />

Los sensores se ven representados por un trio de switches, con los cuales podremos activar la combinación que se quiere para comprobar si su respectiva señal se activa acordemente.
También se añadieron unas variables tipo NOT. Estas sirven su propósito exclusivamente en la visualización, puesto que esta se animó con una serie de rectángulos que representan el nivel del tanque, con estos permaneciendo invisibles con la homónima propiedad de CODESYS hasta que su señal correspondiente se active.

<img width="1119" height="454" alt="Captura de pantalla 2026-04-09 232337" src="https://github.com/user-attachments/assets/6b4106d2-7c0e-4ba5-93d3-7a9f1d658bf7" />

<img width="1158" height="508" alt="image" src="https://github.com/user-attachments/assets/7aa56db2-b41c-4128-b6dc-b67d6239912a" />

# OpenPLC
Para OpenPLC se transfirió la mayoría del Ladder diagram (menos las variables de visualización) a este programa para ser probado usando hardware de verdad. Para procesar los "sensores" se implemento un microprocesador ESP32, el cual se mapeó de la siguiente manera:

<img width="1519" height="566" alt="Captura de pantalla 2026-04-09 232908" src="https://github.com/user-attachments/assets/a04f9472-8464-438b-a6b4-d2cb80d7643c" />

<img width="742" height="554" alt="Captura de pantalla 2026-04-09 233059" src="https://github.com/user-attachments/assets/39e1aeed-5736-4040-a8a9-e2d042185c18" />

## Esquemáticas
A la hora de esquematizar el circuito de verdad, se empleó por usar pulsadores para representar a los sensores debido a su tamaño ergonómico y para las señales se implementó una serie de leds, con los cuales cada color representando lo que quiere decir la señal.

<img width="723" height="541" alt="Captura de pantalla 2026-04-09 225708" src="https://github.com/user-attachments/assets/fc0f3b33-4d71-48f1-a88a-4a388c543c07"/>

# Hardware de verdad
A la hora de probar el circuito, primero se decidió no implementar el sistema de inicio del sistema para comprobar que las combinaciones generaban la señal respectiva. Desafortunadamente, aunque el propio latch mostraba funcionar normalmente, este generaba ruido que irrumpía con la señal de los pulsadores, haciendo que esto parpadeen rápidamente o que se activen dos o mas leds a la vez.

<img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/ebbea295-d641-451e-b8d7-0a28f7116e61" />

<img width="1600" height="738" alt="image" src="https://github.com/user-attachments/assets/62201924-6d2c-4127-969e-0f360a867568" />

<img width="1600" height="738" alt="image" src="https://github.com/user-attachments/assets/3acf0b50-e940-483d-8603-757eccc89f2f" />

<img width="1600" height="738" alt="image" src="https://github.com/user-attachments/assets/c801f95b-2cce-4bcb-a9e9-ca700cbe11bf" />
