# Modo de trabajo
A causa de la pandemia, la forma de trabajo ha sido realiza de forma remota mayoritariamente. Para ello hemos utilizado la plataforma discord para compartir la pantalla y los recursos necesarios para desarrollar el proyecto.  
Además, se quedó algún día de forma presencial para probar las raspberry y poder resolver los problemas de una forma más sencilla.

# Motivo Inicial  
Actualmente a causa de la pandemia, el mundo está pasando por una situación la cual está alejando a las personas o no tiene posibilidad de estar en contacto con sus seres queridos tanto como le gustaría. Por ello nuestro dispositivo tiene la idea de ayudar a que las personas puedan estar más unidas y simular el contacto físico el cual no es posible por el peligro de extender más el virus.  

# Idea a implementar  
La idea era realizar un prototipo de guante el cual simulase darse la mano mediante diferentes vibraciones. El emisor tocaría unos sensores hápticos los cuales según cuanto se presionen el receptor recibirá una vibración u otra. También se utilizarían otros sensores para detectar el movimiento de la mano y así hacer vibrar más una parte determinada de la mano.  

# Arquitectura de solución  
## Sensores y actuadores  
* En vez de utilizar sensores resistivos al no disponer de ellos, se utilizaron capacitivos lo cual nos llevó a adaptar el código para que funcionase con estos sensores.    
* Se utilizo un giroscopio para controlar la dirección de la mano.    
* Se utilizo un deslizador para poder controlar la vibración en el receptor.
* Para la vibración se utilizaron unos vibradores.  

## Comunicación
Cuando se escribió el documento sobre el proyecto, se digo de utilizar el AMQP para comunicar las dos raspberrys y transmitir los datos. A final se decidió utilizar MQTT para conectar las raspberrys. Se utilizo este protocolo porque nos fue más sencillo conectarlas.

Al utilizar MQTT, en vez de conectarse mediante Bluetooth como se digo primeramente, se ha utilizado Wifi.

## Panel de supervisión
Cómo panel de supervisión se planteó utilizar Kibana, ya que es una herramienta útil y muy completa. Pero al final decidimos utilizar Infuxdb como BD y Grafana para mostrar los datos. Se utilizo estas tecnologías en vez de las primeras dichas, porque la instalación de Influxdb es más sencilla al tener el programa directamente en Influxdb y por la simpleza de escribir los datos directamente desde programa en Python.

