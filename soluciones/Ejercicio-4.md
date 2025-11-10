# Ejercicio 4 - Subnetting
## Objetivos
1. Diferenciar las partes de una IP.
2. Comprender las diferentes clases de las IPS y para que se utilizan.
3. Poder realizar subnetting a cualquier casuística que nos encontremos.

## Consideraciones
 1. En vuestro repositorio `<vuestro nombre>-network-exercises` crear el archivo **Ejercicio-4.md** donde estaran vuestras respuestas.

## Tarea
1. Tienes la red 10.0.0.0/8 y necesitas dividirla en subredes que soporten 1000 hosts cada una. ¿Cuantas subredes puedes crear?.

    Para la red 10.0.0.0/8, la cantidad de subredes que puedes crear es 16,384 subredes. 
    Cada subred tendrá 1024 direcciones. 
    Cada subred tendrá una máscara de /22 (255.255.252.0). 
    Por lo tanto, puedes crear 16,384 subredes de 1024 direcciones cada una. 

    Esto lo he logrado a través del cálculo de la cantidad de hosts que puedes tener por red. 1000 hosts son 2^10 por lo que necesitamos 10 bits para la parte de hosts. Por lo tanto, necesitamos 22 bits para la parte de red. Por lo tanto, la máscara de subred será /22. Averiguamos la diferencia y obtenemos 16,384 subredes. 
   
2. Tienes la red 172.16.0.0/16. Necesitas crear 20 subredes con el máximo número posible de hosts por subred. ¿Cuantos hosts caben en cada subred?.
    
    Para cada subred podrá albergar 2,046 hosts.

    Esto lo he logrado a través del cálculo de la cantidad de redes que queremos querer. 20 subredes son 2^5 por lo que necesitamos 5 bits para la parte de red. Por lo tanto, necesitamos 21 bits para la parte de red. Por lo tanto, la máscara de subred será /21. Averiguamos la diferencia y obtenemos 2048 (2^11) hosts para cada subred.  

3. Tienes la red 192.168.1.0/24. Debes dividirla en subredes que puedan soportar 6 hosts **utilizables** cada una. ¿Cuantas subredes se pueden crear con esa condición?.
    
    Se pueden crear 32 subredes con un prefijo de /29, cada una con 8 hosts donde 6 son utilizables.

    Esto lo he logrado a través del cálculo de la cantidad de hosts que puedes tener por red. 8 hosts son 2^3 por lo que necesitamos 3 bits para la parte de hosts. Por lo tanto, necesitamos 29 bits para la parte de red. Por lo tanto, la máscara de subred será /29. Averiguamos la diferencia y obtenemos 32 subredes. 





