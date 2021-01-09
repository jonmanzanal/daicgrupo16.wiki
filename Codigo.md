En este apartado explicaremos más detalladamente el código.
# Receiver-v1.py
## Librerías  

```
import time
from grove.grove_slide_potentiometer import GroveSlidePotentiometer
import RPi.GPIO as GPIO
import paho.mqtt.client as mqtt
from datetime import datetime
from influxdb_client import InfluxDBClient, Point, WritePrecision
from influxdb_client.client.write_api import SYNCHRONOUS
import threading
```   

## Variables.   
Estas variables son necesarias para que poder conectarse a la BD en Influxdb. El token es necesario para especificar que BD especifica es. Se crea un cliente Influxdb con la url donde se sitúa la BD y el token especificado anteriormente. 
```
token = "svvTGy8YYtsWjVtv8scOjs5fV9G_q-QDxR19poY90TYuPBrzUxvxZ-pLyiqDhs9dA1RT33PGRKNFe9w7rncNJw=="
org = "grupodaic16@gmail.com"
bucket = "grupodaic16's Bucket"  

inFluxclient = InfluxDBClient(url="https://eu-central-1-1.aws.cloud2.influxdata.com", token=token)
write_api = inFluxclient.write_api(write_options=SYNCHRONOUS)

```  
Especificamos una variable para el deslizador introduciendo su número de gpio
```
sensor = GroveSlidePotentiometer(0)
```
Estos gpios son los pines de pi que se utilizan para motores de vibración.  
```
gpio1 = 22
gpio2 = 24
gpio3 = 26
```

Ahora definimos el modo de cómo van a funcionar los gpios, la función que va a realizar que en este caso van a ser de salida los tres y la frecuencia máxima a la cual van a funcionar.
```
GPIO.setmode(GPIO.BCM)
GPIO.setwarnings(False)
GPIO.setup(gpio1,GPIO.OUT)
GPIO.setup(gpio2,GPIO.OUT)
GPIO.setup(gpio3,GPIO.OUT)
vibrator1 = GPIO.PWM(gpio1, 100)
vibrator2 = GPIO.PWM(gpio2, 100)
vibrator3 = GPIO.PWM(gpio3, 100)
```
Como estamos tomando el tiempo como presión, tenemos que registrar el tiempo desde que se presiona el sensor táctil. Tenemos 3 sensores, por lo que creamos una array de tamaño 3 para cada sensor.  
```count_for_vibrator = [0,0,0]```  
 
Iniciamos los vibradores con frecuencia 0.  
```
vibrator1.start(0)
vibrator2.start(0)
vibrator3.start(0)
``` 
## Funciones 
Esta función según la posición del deslizador reduce la vibración de los vibradores. Si se encuentra por la mitad entre 2 y si esta al final entre 4.  
``` 
def control(v):
    count=1
    if v < 333:
        count=1
    elif v > 333 and v < 666:
        count=2
    elif v > 666:
        count=4
    return count
```  
La siguiente función controla la vibración de los vibradores. La función recibe un valor count del array con los count de los diferentes sensores. Según el valor se dará un frecuencia mayor a la vibración. La vibración aumenta en 8 durante los 10 primeros segundos luego se reduce a 5 por seguridad.  
``` 
def power (i):
    switcher={
        1: 8,
        2: 16,
        3: 24,
        4: 32, 
        5: 40,
        6: 48,
        7: 56,
        8: 64,
        9: 72,
        10: 80
    }
    return switcher.get(i,5)
```  
Esta función se llama para publicar / actualizar el estado de cada sensor cada segundo para influxdb.
``` 
def post_to_influxDB ():
    global count_for_vibrator
    global write_api
``` 
Esta función se llama en un hilo separado, por eso tenemos que decir qué variable se declara fuera de esta función. Si no mencionamos la palabra clave global, mostrará un error.
``` 
     data = "mem,host=host1 sensor1="+str(count_for_vibrator[0])+",sensor2="+str(count_for_vibrator[1])+",sensor3="+str(count_for_vibrator[2])
     print(data)
``` 
Esta es la consulta de la base de datos.
``` 
    write_api.write(bucket, org, data)
``` 
En lugar de manejar 3 gpios en una sola función, ya que es un desastre debido a los diferentes tiempos de retraso para cada gpio. Entonces, en lugar de manejar los 3 gpios en una sola función, podemos iniciar 3 subprocesos diferentes, 1 para cada gpio. Este hilo enciende / apaga los motores a diferentes velocidad según el tiempo de contacto. Si se toca el sensor durante más de 10 segundos, vuelve a la velocidad más baja. Esta velocidad se basa en cambiar la frecuencia de los vibradores mediante la función _ChangeDutyCycle_ y llamando a la función _power_ para obtener la frecuencia a la que debe vibrar. También se llama a la función _control_ para reducir la vibración.
```
def thread_function(vibrator,n):
    global count_for_vibrator
    global sensor
    while True:
        d=control(sensor.value)
        if count_for_vibrator[n]==0:
            vibrator.ChangeDutyCycle(0)
        elif count_for_vibrator[n]<=10:
            count = count_for_vibrator[n]
            p = power(count)
            vibrator.ChangeDutyCycle(p/d)
        else:
            vibrator.ChangeDutyCycle(8/d)
```  
Esta función a continuación se llama automáticamente cuando este código se conecta al broker mqtt.  
``` 
def on_connect(client, userdata, flags, rc):
    print("Connected with result code "+str(rc))
```  
Se subscribe al tema "estado" porque el código del remitente envía mensajes en el tema "estado". 
```
    client.subscribe('status')
```  
La función se llama automáticamente cuando se recibe un mensaje. Según el comando, agrega 1 a cada vez en el array.
```  
def on_message(client, userdata, msg):
    status=str(msg.payload)[2:-1]
    global count_for_vibrator
    t=threading.Thread(target=post_to_influxDB, args=())
```  
Cuando se recibe el estado, se inicia un hilo para enviar la última actualización a la base de datos influxdb.
```
    t.start()
```
Verifica el estado de 3 sensores y el tiempo de actualización.
```
    for i in range(0,3):
        if status[i]=='H':
            count_for_vibrator[i]+=1
        else:
            count_for_vibrator[i]=0
```
Ahora verifica el estado del giroscopio y cambia la velocidad de los motores si se tocan ambos sensores.
```
     if status[3]=='L' and count_for_vibrator[0]>0 and count_for_vibrator[2]>0:
        count_for_vibrator[0]=8
        count_for_vibrator[2]=4
     elif status[3]=='R' and count_for_vibrator[0]>0 and count_for_vibrator[2]>0:
        count_for_vibrator[0]=4
        count_for_vibrator[2]=8    
```
## Hilos y envío Infuxdb
Llame a la función "on_message" cuando llegue el mensaje y la función "on_connect" para poder conectarse.
```
client = mqtt.Client()
client.on_connect = on_connect
client.on_message = on_message
client.connect("192.168.1.105", 1883, 60)
client.loop_start()
```
Aquí comenzamos los 3 hilos. 1 por cada gpio. Para encender o apagar motores.
```
t1 = threading.Thread(target=thread_function, args=(vibrator1,0,))
t2 = threading.Thread(target=thread_function, args=(vibrator2,1,))
t3 = threading.Thread(target=thread_function, args=(vibrator3,2,))

t1.start()
t2.start()
t3.start()
```
Espere a que los hilos terminen antes de terminar el programa. Los hilos tienen un bucle infinito, por lo que nunca terminan. Y por último limpiamos los GPIO.
```
t1.join()
t2.join()
t3.join()
GPIO.cleanup()
```
# Sender-v1.py
## Librerías
El tiempo se usa para retrasar.  
```import time```  
Grove.gpio se está utilizando para leer el estado de gpios.  
```from grove.gpio import GPIO```  
Paho mqtt se utiliza para publicar mensajes mqtt.  
```import paho.mqtt.client as mqtt```  
Escribimos esta biblioteca gyro.py para leer el sensor giroscópico.  
```from gyro import SensorITG3200```  

## Funciones
Esta función se llama automáticamente cuando el código se conecta al broker.
```
def on_connect(client, userdata, flags, rc):
    print("Connected with result code "+str(rc))
```
## Variables  
Estos gpios son números de pin de raspberry pi donde están conectados los sensores táctiles.
```
gpio1 = 5
gpio2 = 16
gpio3 = 18
```  
Estos 3 son los objetos de grove.gpio. Podemos leer el estado de los pines usando estos objetos.
```
sensor1 = GPIO(gpio1, GPIO.IN)
sensor2 = GPIO(gpio2, GPIO.IN)
sensor3 = GPIO(gpio3, GPIO.IN)
```
Creamos un objeto de sensor giroscópico. La función de inicio configura el encendido del sensor giroscópico y también se inicializa para el filtro de paso bajo predeterminado y establece la frecuencia del sensor.
```
sensor = SensorITG3200(1, 0x68)
sensor.default_init()
```  
## Envío MQTT
Creó un objeto de cliente mqtt.  
```client = mqtt.Client()```  
Aquí configuramos la callback. P.ej. llamar a la función on_connect cuando el cliente se conecta al servidor.  
```client.on_connect = on_connect```  
Conecte el cliente al servidor. Nuestro servidor está instalado en esta IP, que en realidad es nuestro receptor pi. Si cambiamos la conexión wifi, actualizaremos la dirección IP aquí para conectarnos a través de mqtt.  
```client.connect("192.168.1.105", 1883, 60)```  
Esto inicia un bucle infinito en segundo plano que sincroniza el cliente mqtt con el servidor. P.ej. envía mensajes y verifica los mensajes entrantes y envía paquetes de ping al servidor para notificar que este cliente está conectado.  
```client.loop_start ()```  

## Codigo principal
Ahora comenzamos nuestro código principal a continuación. Leeremos 3 gpios con los sensores hápticos y generaremos un comando para enviar al receptor. H significa HIGH, lo que significa que el sensor está tocado y L significa LOW, lo que significa que el sensor no se toca.  

Tenemos 3 sensores por lo que nuestro estado tendrá 3 caracteres XXX. Por ejemplo, HLH significa que el sensor 1 está tocado, el sensor 2 no tocado, el sensor 3 tocado. De la misma manera, HHH significa que se tocan los 3 sensores y LLL significa que no se toca ninguno de los 3 sensores. 

El cuarto carácter indica el estado del sensor giroscópico. Hay 3 posibilidades para el estado del giróscopo. Si el eje Y está por encima de 100, será "R". Si Y está por debajo de –100, entonces será "L" y si está entre 100 y –100, entonces "N".  
Entonces, nuestro mensaje completo ahora tiene 4 caracteres. Los primeros 3 caracteres son el estado de los GPIO y el cuarto es el estado del giroscopio.

Inicialmente nada en la cadena de estado, crearemos esta cadena a continuación para que se envíe nuestro comando final.
```
while True:
    status=""
```
Verifica cada gpio y agrega H o L según el estado de gpio y escribe en el string de status.
```
     if sensor1.read():
        status+="H"
     else:
        status+="L"
     if sensor2.read():
        status+="H"
     else:
        status+="L"
     if sensor3.read():
        status+="H"
     else:
        status+="L"
```
Leemos los datos del sensor giroscópico para x, y , z. Según los valores del sensor giroscópico, escribe en el string de status.  
```
      gx, gy, gz = sensor.read_data()
      if int(gy)>100:
        status+="R"
      elif int(gy)<-100:
        status+="L"
      else:
        status+="N"
```
Se muestra el estado en la terminal.  
```   print(status) ```  
Envía este string al broker de MQTT sobre el tema "status" porque nuestro receptor está suscrito al tema "status". El mismo procedimiento se repite cada 2 segundos. Podemos cambiar este tiempo para hacerlo más rápido.  
```
      client.publish("status",status)
      time.sleep(2)
```

