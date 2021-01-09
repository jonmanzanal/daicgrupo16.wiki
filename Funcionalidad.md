La funcionalidad del proyecto consiste en simular mediante varios sensores y actuadores un apreton de manos.  

Para ello, deberemos iniciar en una Raspberry Pi el programa llamado _receiver-v1.py_ y en la otra Raspberry Pi el programa _sender-v1.py_. Comprobamos que los programas se han iniciado correctamente y tocamos un sensor háptico. 

Al pulsar el sensor se mandará una "H"  que significa HIGH, lo cual significa que esta pulsado. Si no lo pulsamos o lo soltamos mandará una "L" que significa LOW.Por ejemplo, HLH significa que el sensor 1 está tocado, el sensor 2 no tocado, el sensor 3 tocado.  

Según cuanto tiempo pulsemos vibrara el actuador en la raspberry, la vibración sera mayor o menor, aumentando en 8 unidades por cada segundo pulsado. Cada sensor actuará sobre un motor, el sensor de la izquierda actuá sobre el motor de la izquierda, lo mismo con los sensores del centro y de la derecha.

Para probar el giroscopio se deberá mantener pulsado los sensores de los extremos (izquierda y derecha), luego al mover el giroscopio vibrará más un actuador u otro según hacia donde lo movamos. Por ejemplo, si movemos el giroscopio hacia la izquierda vibrara el de la izquierda mas que el de la derecha.

Para controlar la vibración de los actuadores, podemos utilizar el deslizador. Si situamos el deslizador a un valor cercano a 0 (gnd) la vibración será más intensa, si lo movemos hacia el medio la vibración será la mitad y si lo movemos hasta el final (vcc) la vibración se reducirá por cuatro.