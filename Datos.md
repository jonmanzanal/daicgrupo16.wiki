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


InfluxDB también tiene una herramienta que permite ver los datos en modo gráfico en lugar de modo tabla. La siguiente imagen se puede visualizar los datos de cada uno de los 3 sensores a lo largo del tiempo en un gráfico de líneas.

![sensores](https://user-images.githubusercontent.com/43879255/104094672-9b59f980-5292-11eb-9a88-19289d104696.JPG)

# Visualización en Grafana

Para poder vincular Grafana con nuestra base de datos de InfluxDB, desde Grafana hay una opción de "Data sources" donde se puede indicar que el origen de los datos proviene de InfluxDB, luego hay que introducir las variables mencionadas en el procedimiento anterior (bucket, org, token).

Una vez vinculado, se crea el primer Dashboard en Grafana y se le añade un panel, el cual se puede definir a partir de una query en código de Flux.
En este caso, realizamos un panel por cada sensor, se indica en r._field si queremos los valores del campo "sensor1", "sensor2" o "sensor3".
``` 
from(bucket:"grupodaic16's Bucket")
  |> range(start:-1h)  //Aquí se indica la hora o fecha de inicio desde la que se desea extraer los datos.
  |> filter(fn:(r) =>
    r._measurement == "mem" and
    r._field == "sensor1"
  )
  |> aggregateWindow(every: 1m, fn: mean)

``` 
En la siguiente imagen se muestra el panel de Grafana filtrando por los datos de los últimos 15 minutos.

![grafanasens](https://user-images.githubusercontent.com/43879255/104095930-d7dd2380-5299-11eb-8676-392e8fff40f5.png)