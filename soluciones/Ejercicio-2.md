# Ejercicio 2 - Topologías
## Objetivos
1. Conocer y saber diferenciar las diferentes formas en las que podemos gestionar una red.
2. Ver las ventajas y desventajas de cada Topología.

## Consideraciones
 1. En vuestro repositorio `<vuestro nombre>-network-exercises` crear el archivo **Ejercicio-2.md** donde estaran vuestras respuestas.

## Tarea
1.- Dar una ventaja y una desventaja de cada topologia que hemos visto.

| Topología | Imagen | Ventaja | Desventaja |
| --- | --- | --- | --- |
| Bus | ![Captura sobre el código](../datos/Ejercicio2/bus.png) | Es la más sencilla de configurar y mantener requiriendo menos dispositivos y materiales de montajes como cables a diferencia de otras. Esto se debe al montaje de todos los dispositivos a un único cable conductor | No es escalable o suele ser muy díficil al intentarlo y al fallar el enlace (al ser un simple cable de conexción), la red se cae. |
| Estrella | ![Captura sobre el código](../datos/Ejercicio2/estrella.png) | Los dispositivos se suelen conectarse a un nodo central (un router o switch) permitiendo un acceso más rápido a los dispositivos y una mayor seguridad. Además, en caso de fallo de algún cable de un dispositivo conectado solo se cae ese dispositivo y no toda la red. También es fácil detectar fallos al tener cada dispositivo su propio enlace | El nodo central puede ser un punto de fallo, y si se cae la red se cae con este. Además, suele ser algo costosa de operar al estar todos los equipos conectados a un nodo central. |
| Mixta | ![Captura sobre el código](../datos/Ejercicio2/Mixta.png) | Al mezclar algunos de las topologías vistas anteriormente se nos aporta mayor flexibilidad respecto a sus individuales otorgando soluciones al diagnostico de problemas o aun crecimiento de la red permitiendo la escalabilidad | Por otro lado, cuando se de una complejidad alta a la red pueden surgir errores o problemáticas de configuración que pueden ser difíciles de solucionar, además de ser más costosa en general |
| Anillo | ![Captura sobre el código](../datos/Ejercicio2/anillo.png) | Posee un sistema de acceso equitativo para los dispositivos siendo bastante económica y facilmente gestionable operando con altas cargas de tráfico | Si un dispositivo se cae, los nodos adyacente a este pueden ser afectados fallando también. Además, si se quiere agregar o elimar algún dispositivo la red se puede ver afectada ocasionando problemas de conectividad. | 
| Doble Anillo | ![Captura sobre el código](../datos/Ejercicio2/doble%20anilli.png) | Aporta mayor estabilidad que el anillo normal al ser dos anillos por el que los datos se pasan en ambas direcciones sin ninguna colisión  | Puede existir bucles de datos y dañar el propio rendimiento y gestión de la red, añadiendo además un coste doble que el anillo normal por su doble dirección |
| Árbol | ![Captura sobre el código](../datos/Ejercicio2/arbol.png) | Destaca por su fácil gestión y escalabilidad al otorgar un nodo central y partiendo de ese ir creando otros nodos centrales en diferentes segmentos aislando estos en caso de error | Si es verdad que en caso de error del nodo central puro en el que se basa todo el árbol, la red se cae. Además, puede ser costosa de configurar y mantener al necesitar continua conexión|
| Malla | ![Captura sobre el código](../datos/Ejercicio2/malla.png)  | Al conectarse cada dispositivo a varios dispositivos nos entrega una gran disponibilidad y redundancia los que permite en caso de error de un dispositivo ir a otra ruta | Al ser demasiadas conexiones puede ser difícil de configurar y mantener, además de ser costosa.|
| Totalmente Conexa | ![Captura sobre el código](../datos/Ejercicio2/totalmente%20conexa.png) | Es una conexión completa entre todos los dispositivos aportando seguridad, flexibilidad y escabilidad | Requiere de muchos recursos ya sea cableado, hardware o software, lo que puede ser costoso y complicado de configurar y mantener. |


2.- Analizar la red de vuestra oficina y justificar que topología es.

Cuando se nos fue la luz, pudimos observar claramente que la red de nuestra oficina es una red de un tipo que necesite un nodo central para poder funcionar correctamente, por lo que podemos concluir que nuestra red es una red de tipo **Estrella** o incluso **Árbol** inclinando más la balanza a la primera. Esto se debe a que todos los dispositivos se conectan a un router o switch central, lo que permite un acceso más rápido a los dispositivos y una mayor seguridad . Además, en caso de fallo de algún cable de un dispositivo conectado solo se cae ese dispositivo y no toda la red. También es fácil detectar fallos al tener cada dispositivo su propio enlace. 


