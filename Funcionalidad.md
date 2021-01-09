La funcionalidad del proyecto consiste en simular mediante varios sensores y actuadores un apretón de manos.  

Para ello, deberemos iniciar en una Raspberry Pi el programa llamado _receiver-v1.py_ y en la otra Raspberry Pi el programa _sender-v1.py_. Comprobamos que los programas se han iniciado correctamente y tocamos un sensor háptico. 

Al pulsar el sensor se mandará una "H", que significa HIGH, lo cual significa que esta pulsado. Si no lo pulsamos o lo soltamos mandará una "L" que significa LOW. Por ejemplo, HLH significa que el sensor 1 está tocado, el sensor 2 no tocado, el sensor 3 tocado.  

Según cuanto tiempo pulsemos el sensor, la vibración del actuador relacionado con ese sensor será mayor o menor, aumentando en 8 unidades por cada segundo pulsado. Cada sensor actuará sobre un motor, el sensor de la izquierda actúa sobre el motor de la izquierda, lo mismo con los sensores del centro y de la derecha.

Para probar el giroscopio se deberá mantener pulsado los sensores de los extremos (izquierda y derecha), luego al mover el giroscopio vibrará más un actuador u otro según hacia donde lo movamos. Por ejemplo, si movemos el giroscopio hacia la izquierda vibrara el de la izquierda mas que el de la derecha. El valor del giroscopio también se transmite como "L", en caso de orientación hacia la izquierda sobre el eje y, y como "R" en caso de orientación a la derecha. En función del lado de orientación hará que el motor de vibración de ese lado vibre más.

Por tanto, el estado que se transmite por MQTT se compone de 4 caracteres, los 3 primeros hacen referencia a los sensores y el último al valor del giroscopio. Ejemplos de estados:
LLLN: Estado inicial, ningún sensor se está presionando ni el giroscopio se ha movido.
HHLR: Estado donde el sensor1 y el sensor2 se están presionando y el giroscopio está orientado hacia la derecha.

![estados](https://user-images.githubusercontent.com/43879255/104099114-07415f80-529d-11eb-8744-bd26f8109630.png)

Por otro lado, para controlar la vibración de los actuadores en el lado receptor, podemos utilizar el deslizador. Si situamos el deslizador a un valor cercano a 0 (GND) la vibración será más intensa, si lo movemos hacia el medio la vibración será la mitad y si lo movemos hasta el final (Vcc) la vibración se reducirá por cuatro.