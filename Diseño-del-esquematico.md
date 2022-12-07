# Esquematico por bloques
A continuación se muestra el resultado final del circuito esquemático del proyecto realizado en la plataforma KiCad.

![General](https://user-images.githubusercontent.com/31490000/206098320-3618c119-5136-4908-9afe-056a382008b3.PNG)

## Bloque ESP32 
El primer paso para el desarrollo del esquemático fue la verificación de las especificaciones técnicas incluidas en el datasheet del ESP32, donde se indica que deben ser colocadas algunas resistencias Pull-up y dos botones a tierra desde los pines IO0 y EN, además de los pines para la programación de la placa RX y TX. Teniendo entonces 4 subcircuitos (Enable, Reset, Bootloader y Alimentación)

![ESP32](https://user-images.githubusercontent.com/31490000/206097240-4b28fca0-a638-4460-ac19-11e56104e3d6.PNG)

## Bloque Power
Para la parte de alimentación del circuito se pensó en dos opciones principales y un switch de selección de fuente y apagado, además de un led de verificación de encendido.

![P3](https://user-images.githubusercontent.com/31490000/206098530-8c7a702c-431c-4a60-813c-72d3ec85b64c.PNG)
### Alimentación por tomacorriente
Con un conector tipo jack, el cual esta conectado a una fuente de 5 voltios que puede ser un cargador de celular conectado a un tomacorriente.

![P1](https://user-images.githubusercontent.com/31490000/206098525-f55663cc-c4e6-4ed3-a7e3-cf86d2a283e9.PNG)
### Alimentación por USB
Como segunda opción para alimentar el circuito, se plantea mediante un conector micro USB que posee un diodo de protección frente a las corrientes de retorno que puede generar el computador al que se este conectando.

![USB](https://user-images.githubusercontent.com/31490000/206100245-d8df0734-910e-4694-9dcb-6fbac6749c47.PNG)
### Regulador de Voltaje
Ya que algunos de los módulos a usar funcionan a 3.3V, se incluye un regulador a esta tensión, teniendo en cuenta las instrucciones de conexión puestas por el fabricante en el datasheet, se conectan dos capacitores a cada una de las entradas del regulador.

![p2](https://user-images.githubusercontent.com/31490000/206098526-206eb00f-a227-4001-9d65-51b1b9f0be9e.PNG)

## Bloque Bootloader

![Boot](https://user-images.githubusercontent.com/31490000/206098521-7d45c407-adf9-4abc-8107-163f63a58ac7.PNG)

## Bloque PantallaOled
Se incluye un modulo con los pines de conexión de la pantalla Oled tanto para la alimentación (Vcc y GND), como para la comunicación I2C (SCL y SDA), los cuales van conectados a la ESP32.

![Oled](https://user-images.githubusercontent.com/31490000/206098524-120e3ff9-27da-414f-b30f-2116db1ceacf.PNG)

## Bloque Sensores
Dentro de este bloque se conectan los sensores de movimiento (GPIO) , humedad (GPIO), luz (I2C), temperatura (GPIO) y amplificador de sonido (GPIO), los cuales siguiendo las respectivas recomendaciones de los datasheets a la hora de su montaje, como lo es los capacitores en la alimentación del amplificador de sonido  o la resistencia de 4.7K Ohmios en el sensor de temperatura.

![Sensores](https://user-images.githubusercontent.com/31490000/206098531-5d2b48a6-c16a-4cd1-9dff-4775bff81427.PNG)
