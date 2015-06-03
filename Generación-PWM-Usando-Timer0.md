**¿QUÉ ES PWM?**

***
La modulación por ancho de pulsos (PWM) de una señal o fuente de energía es una técnica en la que se modifica el ciclo de trabajo de una señal periódica, ya sea para transmitir información a través de un canal de comunicaciones o para controlar la cantidad de energía que se envía a una carga.
***
**¿Cómo se genera?**
***
Para crear una señal de 3V dada una fuente digital que puede ser alta (5V) o baja (0V), usted podría utilizar un PWM con un ciclo de trabajo del 60%. El cual generaría una señal de 5V el 60% del tiempo. Si la señal es conmutada lo suficientemente rápido, el voltaje visto en las terminales del dispositivo parecerá ser el valor promedio de la señal. Si el estado lógico bajo es 0V (que es el caso más común) entonces el voltaje promedio puede ser calculado multiplicando el voltaje que represente el estado lógico alto por el ciclo de trabajo, o 5V x 0.6 = 3V. Seleccionar un ciclo de trabajo del 80% sería equivalente a 4V, un 20% a 1V, y así sucesivamente.

Señales de PWM son utilizadas comunmente en el control de aplicaciones. Su uso principal es el control de motores de corriente continua, aunque también pueden ser utilizadas para controlar válvulas, bombas, sistemas hidráulicos, y algunos otros dispositivos mecánicos. La frecuencia a la cual la señal de PWM se generará, dependerá de la aplicación y del tiempo de respuesta del sistema que está siendo controlado. A continuación se muestran algunas aplicaciones y sus respectivas frecuencias:

    Calentar elementos o sistemas con tiempos de respuesta lentos: 10-100 Hz o superior.
    Motores eléctricos de corriente continua: 5-10 kHz o superior.
    Fuentes de poder o amplificadores de audio: 20-200 kHz o superior.

Nota: Ciertos sistemas pueden requerir frecuencias superiores a las mostradas anteriormente y dependerá del tipo de respuesta requerido.

A continuación se muestran algunos gráficos demostrando señales PWM con diferentes ciclos de trabajo:
***

![Ciclo de trabajo 25%](http://digital.ni.com/public.nsf/$CXIV/ATTACH-AEEE-9FMNCP/$FILE/PWM%20Graph%201%20Modified.png)

![Ciclo de trabajo 50%](http://digital.ni.com/public.nsf/$CXIV/ATTACH-AEEE-9FMNCZ/$FILE/PWM%20Graph%202%20Modified.png)

![Ciclo de trabajo 75%](http://digital.ni.com/public.nsf/$CXIV/ATTACH-AEEE-9FMND4/$FILE/PWM%20Graph%203%20Modified.png)

REFERENCIAS
***
http://digital.ni.com/public.nsf/allkb/AA1BDEA4AA224E3E86257CE400707527
