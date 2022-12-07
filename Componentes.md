# Componentes
A continuación se listan los componentes usados para el desarrollo del proyecto con una breve descripción y características principales de cada uno de los elementos.

## ESP32-WROOM-32
El microcontrolador elegido para el desarrollo del proyecto fue la ESP32, ya que es una placa de bajo costo cuyo precio esta alrededor de los 30.000 COP y brinda muy buenas especificaciones en memoria y velocidad de procesamiento para nuestro proyecto. Algunas de las características mas importantes de esta placa son:
* CPU: microprocesador de 32-bit Xtensa LX6 de doble núcleo (o de un solo núcleo), operando a 160 o 240 MHz y rindiendo hasta 600 [DMIPS](https://es.wikipedia.org/wiki/Dhrystone)
* Co-procesador de ultra baja energía (ULP)
* Memoria: 520 KiB SRAM
* Wi-Fi: 802.11 b/g/n
* Bluetooth: v4.2 BR/EDR y BLE
* 10 × sensores de tacto (sensores capacitivos GPIOs)
* 4 x SPI
* 2 x I2C
* 2 x I2S
* 3 x UART
![](https://cdn.shopify.com/s/files/1/0069/0028/5529/products/esp32-1_grande.jpg?v=1558320955)
En el siguiente link se puede obtener la información completa de la placa: [Datasheet ESP-32-WROOM-32](https://octopart.com/datasheet/esp32-wroom-32-espressif+systems-91025511)

## Sensor de movimiento 
Para la detección de movimiento de nuestro proyecto se eligió el modulo PIR modelo [HC-SR501](https://dynamoelectronics.com/tienda/sensor-infrarrojo-de-movimiento-pir-hc-sr501/), ya que es un sensor pequeño de bajo costo que se puede graduar a las necesidades de la aplicación correspondiente a partir de dos potenciómetros que permiten variar parámetros como la sensitividad de detección o el tiempo de activación. Algunas de sus características son:
* Voltaje de alimentación: 5 a 12 VDC 
* Consumo promedio: 1 mA
* Rango de distancia: 3 a 7 mts ajustable 
* Angulo de detección: 110°
* Tensión de salida en alto: 3.3 VDC
* Dimensiones: 3.2 x 2.4 x 1.8 cms 
![PIR HC-SR501](https://dynamoelectronics.com/wp-content/uploads/2017/09/irmodule_3.jpg)
En el siguiente link se puede obtener la información completa del modulo: [https://components101.com/sensors/hc-sr501-pir-sensor](HC-SR501 )

## Sensor de humedad
Para leer la humedad de la tierra se eligió el sensor capacitivo para humedad en suelos [SEN0193](https://www.sigmaelectronica.net/producto/sen0193/), el cual integra una sonda hecha de un material anticorrosivo que garantiza un largo periodo de vida útil, realiza la lectura a partir de la variación de capacitancia y gracias a un regulador de voltaje incluido en la tarjeta, permite trabajar en un rango de 3.3V - 5V en aplicaciones como jardinería y agricultura. Sus principales características son:
* Voltaje de Operación 3.3-5VDC
* Voltaje de salida 0~3VDC
* Dimensión 98mm x 23 mm
![](https://media.digikey.com/Photos/DFRobot/SEN0193.JPG)
En el siguiente link se puede ver la información completa sobre este sensor: [Datasheet SEN0193](https://drive.google.com/file/d/1QKo8_WA9o6gvB5if4OE23_J2GibgCROu/view?usp=sharing)

## Sensor de temperatura
Para la parte de temperatura se eligió el sensor [DS18B20](https://ferretronica.com/products/sensor-de-temperatura-ds18b20?variant=50440109844&currency=COP&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&utm_campaign=gs-2021-10-19&utm_source=google&utm_medium=smart_campaign&gclid=Cj0KCQiA7bucBhCeARIsAIOwr--xRPg4C7uEE53hlG-hNHofVZCioe0LZz8PUHgD26b4OfnXXnf9aDoaAlLBEALw_wcB) que es usado comúnmente para la medición de temperatura ambiente, soportando lecturas multipunto. Sus principales características son:
* Interface: 1 wire
* Rango de Medición: -55°C ~ +125°C
* Rango de alimentación: 3V ~ 5.5V
* Precisión: +/- 0.5°C de -10°C a +85°C
![](https://http2.mlstatic.com/D_NQ_NP_2X_751224-MCO43992605040_112020-F.webp)
Para información completa sobre este sensor, se puede visitar la siguiente pagina: [Datasheet DS18B20](https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf)

## Sensor nivel de luz
El sensor [APDS9960](https://www.mactronica.com.co/sensor-de-color-rgb-gestos-y-luz-ambiente-apds-9960) se escogió para la detección del nivel de luz al que esta expuesta la planta, ya que es compatible con cualquier microprocesador con I2C y tiene un precio asequible. Sus principales características son:
* Voltaje de funcionamiento: 3.3V
* Interface: I2C, dirección = 0x39
* Rango de distancia de detección: 10cm ~ 20cm
![](https://innovatronics.com.co/store/img/p/6/7/6/676-thickbox_default.jpg)
Para mas información sobre este modulo visitar: [Datasheet APDS-9960](https://drive.google.com/file/d/1xPWbNGyhyyKW6RUr7PWC0UiaTA1wyfNv/view?usp=sharing)
 
## Pantalla LCD 
Es un modulo display [LCD OLED 128x64](https://ferretronica.com/products/modulo-display-lcd-oled-128x64-1-3-i2c-azul-4-pines?variant=27904666632285&currency=COP&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&utm_campaign=gs-2021-10-19&utm_source=google&utm_medium=smart_campaign&gclid=Cj0KCQiA7bucBhCeARIsAIOwr-8o-W6bRpyvlFH3It2JT4FXv2isNXv0NNfhAGPJx-9NaaS0setBnwQaAqq9EALw_wcB) de 1.3" compatible con Arduino y  cualquier otro microprocesador que posea I2C, gracias a su reducido tamaño, tiene aplicaciones en dispositivos médicos, reproductores portátiles y productos como SmartWatch entre otros. Sus principales características son:
* Voltaje de Operación DC: 3V ~ 5V
* Resolución: 128 x 64
* Ángulo de visión: > 160°
* Tipo de Comunicación: I2C
* Ultra bajo consumo de energía: Pantalla Completa iluminada 0.08 W (Muy por debajo de una Pantalla TFT)
* Temperatura de trabajo: -30 °C ~ 70 °C
* Tamaño del módulo: 35.4 mm x 33.5 mm x 4.3 mm
![](https://http2.mlstatic.com/D_NQ_NP_653988-MCO41536634098_042020-O.jpg)
La información completa sobre la pantalla se puede ver en: [LCD OLED 128x64](https://pdf1.alldatasheet.com/datasheet-pdf/view/196334/ETC2/12864-12.html)