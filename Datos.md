# InfluxDB y posteo de los datos

El script de la parte receptora o "servidora" va publicando los datos a la base de datos. En este caso, se ha decidido usar como base de datos InfluxDB Cloud2.0. Para crear una BD en InfluxDB se debe generar un token con un período de vida determinado, 1 año mismamente.

Una vez generado el token, InfluDB nos indica el valor de las variables que aparecen abajo. Estas variables son necesarias para que poder conectarse a la BD en InfluxDB. El token es necesario para especificar que BD especifica es. Se crea un cliente InfluxDB con la url donde se sitúa la BD y el token especificado anteriormente. 
```
token = "svvTGy8YYtsWjVtv8scOjs5fV9G_q-QDxR19poY90TYuPBrzUxvxZ-pLyiqDhs9dA1RT33PGRKNFe9w7rncNJw=="
org = "grupodaic16@gmail.com"
bucket = "grupodaic16's Bucket"  

inFluxclient = InfluxDBClient(url="https://eu-central-1-1.aws.cloud2.influxdata.com", token=token)
write_api = inFluxclient.write_api(write_options=SYNCHRONOUS)

```  

La siguiente función es la que nos permite acceder a la BD de InfluxDB para postear los dato que necesitemos.
``` 
    write_api.write(bucket, org, data)
``` 

La sintaxis para postear los datos con la estructura que necesitamos en nuestro caso es la siguiente. Hace referencia al parámetro data de la función anterior, donde se inidica el valor para cada sensor, el tag mem y el host, que en este caso como sólo posteamos desde un terminal será siempre host1.
``` 
     data = "mem,host=host1 sensor1="+str(count_for_vibrator[0])+",sensor2="+str(count_for_vibrator[1])+",sensor3="+str(count_for_vibrator[2])
     print(data)
``` 

# Estructura de los datos en InfluxDB

En la siguiente imagen se muestra la estructura y los campos que se almacenan, en este caso para el sensor3.

![Sens3](https://user-images.githubusercontent.com/43879255/104035405-61c1b980-51d2-11eb-9170-50745e36e413.JPG)

Los campos que se almacenan son los siguientes:
* **Start_time,stop_time y time**: Son variables autogeneradas por influxDB, la única relevante en nuestro caso es time, indica la hora de la publicación a la BD.
* **Field**: Nombre de la variable, en este caso hace referencia a los sensores (sensor1, sensor2, sensor3)
* **Value**: Tiempo de pulsación del sensor.