
# Ejercicio 8 - Laboratorio Cisco Packet Tracer
## Objetivos
1. Crear Una red funcional ajustada a lo que nos piden
## Consideraciones
 1. En vuestro repositorio `<vuestro nombre>-network-exercises` crear el archivo **Ejercicio-8.md** donde estaran vuestras respuestas.

## Enunciado
- Configurar una red LAN simple en Cisco Packet Tracer que incluya múltiples switches y routers, utilizando VLANs para segmentar la red y RIP como protocolo de enrutamiento para interconectar diferentes segmentos de la red.
 
## Topología de la red
3 Switches: Switch0, Switch1, Switch2
2 Routers: Router0, Router1
6 PCs: PC0, PC1, PC2, PC3, PC4, PC5

## Tarea
- Crear dos VLANs en cada switch:
  - VLAN 10: Red para el departamento de Ventas
  - VLAN 20: Red para el departamento de Soporte Técnico

- Asignar las PCs de manera que:
  - PC0 y PC1 estén en VLAN 10 en Switch0.
  - PC2 y PC3 estén en VLAN 20 en Switch1.
  - PC4 y PC5 estén en VLAN 10 y VLAN 20 respectivamente, en Switch2.

- Configuración de Ruteo Inter-VLAN:
  - Configurar Router-on-a-Stick en Router0 para manejar el ruteo entre VLAN 10 y VLAN 20.
  - Habilitar las subinterfaces en Router0 para las VLANs correspondientes.

- Configuración de Enrutamiento entre Routers:
  - Conectar Router0 y Router1 utilizando un enlace serial.
  - Configurar RIP v2 en ambos routers para permitir el ruteo dinámico entre las diferentes redes (VLANs y segmentos de red).

- Configuración de Switches:
  - Configurar trunking entre los switches para permitir la propagación de VLANs a través de todos los switches.
  - Asegurarse de que el tráfico de cada VLAN se propague correctamente entre los switches.

- Configuración de PCs:
  - Asignar direcciones IP a cada PC de acuerdo con las VLANs configuradas.
  - Configurar las puertas de enlace predeterminadas para cada PC, apuntando a la subinterfaz del router correspondiente.

- Pruebas de Conectividad:
  - Verificar la conectividad entre PCs en la misma VLAN.
  - Verificar la conectividad entre PCs en diferentes VLANs.
  - Verificar la conectividad entre PCs en diferentes redes a través del protocolo RIP.

- Solución de Problemas:
  - Realizar ping entre las diferentes PCs para asegurarse de que la red está correctamente configurada.
  - Usar herramientas como Traceroute para verificar las rutas que sigue el tráfico.
Resolver cualquier problema de conectividad ajustando configuraciones en los routers y switches.





## Resolución de la tarea

Antes de centrarme en la materia, me gustaría dar las gracias a mi compañero David por su ayuda en la explicación de Packet Tracer. Su paciencia y conocimientos me han sido de gran ayuda.

Mi diagrama ha quedado de la siguiente manera. Normalmente las veces que lo he hecho ha sido en vertical, pero en este caso he decidido hacerlo en horizontal:

![Captura sobre el código](../../datos/Ejercicio8/creacion%20de%20digrama.png)

1.- **Configuración de los dispositivos:**

  Añadimos los dispositivos al diagrama y lo unimos con los cables correspondientes. Respecto a los switch y ordenadores, les he añadido el cable automático para que se conecten entre sí. En el caso del router, he añadido el cable DCE. Hay que tener en cuenta los puertos donde se conectan cada dispositivo para ir en orden, es decir, el primer switch se conecta al router, el segundo switch se conecta al primer switch, el tercer switch se conecta al segundo switch en su primer puerto y en caso de conectarse a otro switch en el segundo. Después de esto, se conectan los ordenadores a los switches correspondientes. En los routers hay que añadir el módulo de WIC-2T.
  

2.- **Configuración de las VLAN**

  En cada switch, he añadido las VLANs correspondientes y he configurado el tráfico de cada VLAN para que se propague correctamente entre los switches con estos comandos.

  ```plaintext
    Switch(config)#vlan 10
    Switch(config-vlan)#name Ventas
    Switch(config-vlan)#exit
    Switch(config)#vlan 20
    Switch(config-vlan)#name Soporte-Tecnico
    Switch(config-vlan)#exit
  ```
  Estas VLAN deberán ser configurado en los diversos ordenadores para que se conecten a la red correspondiente.

3.- **Configuración de puertos Trunk y Access**

  En este punto, los puertos donde el switch se conecta a otro switch o router deben ser configurados como puertos Trunk, mientras que los puertos donde se conectan los ordenadores deben ser configurados como puertos Access. En mi caso lo hice desde la interfaz del propio packet tracer. En mi caso, se han modificado puertos FastEthernet.

4.- **Configuración del router para enrutamiento inter-VLAN**

  Configuramos el router para que pueda realizar el enrutamiento entre las diferentes VLAN creando subinterfaz para cada VLAN y configurando el protocolo RIP para que se pueda comunicar entre las diferentes redes. Para las subinterfaces usé estos comandos para la VLAN 10 y 20:

  ```plaintext
    Router(config)#interface FastEthernet 0/0.10
    Router(config-subif)#encapsulation dot1q 10
    Router(config-subif)#ip address 192.168.10.1 255.255.255.0
    Router(config-subif)#exit
  ```

  ```plaintext
    Router(config)#interface FastEthernet 0/0.20
    Router(config-subif)#encapsulation dot1q 20
    Router(config-subif)#ip address 192.168.20.1 255.255.255.0
    Router(config-subif)#exit
  ```

  Además en mi caso el router para que no use una dirección IP:

  ```plaintext
    Router(config)#interface FastEthernet 0/0
    Router(config-if)#no ip address
    Router(config-if)#exit
  ```

5.- **Configuración de la interfaz WAN**

  Para establecer la comunicación con otra red mediante una iterfaz serial, he configurado el Router 0 y Router 1 con la siguiente configuración:

  ```plaintext
  Router 0:
    Router(config)#interface Serial0/2/0
    Router(config-if)#ip address 192.168.100.1 255.255.255.0
    Router(config-if)#exit
  ```
  ```plaintext
  Router 1:
    Router(config)#interface Serial0/2/0
    Router(config-if)#ip address 192.168.100.2 255.255.255.0
    Router(config-if)#exit
  ```

6.- **Configuración del protocolo RIP**

Para que el router pueda comunicarse con otros routers y realizar el enrutamiento, he configurado el protocolo RIP para que se pueda comunicar entre las diferentes redes:

```plaintext
Router 0:
    Router(config)#router rip
    Router(config-router)#version 2
    Router(config-router)#network 192.168.10.0
    Router(config-router)#network 192.168.20.0
    Router(config-router)#network 192.168.100.0
    Router(config-router)#exit
```
```plaintext
Router 1:
    Router(config)#router rip
    Router(config)#router rip
    Router(config-router)#version 2
    Router(config-router)#network 192.168.100.0
    Router(config-router)#exit
```

7.- **Configuración de equipos**

Una vez realizado todo esto pasamos a configurar los equipos uno a uno con la interfaz correspondiente y uniendo los equipos a su VLAN correspondiente. En la VLAN de ventas se empieza por la IP 192.168.10.100, mientras que la VLAN de soporte técnico se empieza por la IP 192.168.20.100.


8.- **Pruebas de funcionamientos**

![Captura sobre el código](../../datos/Ejercicio8/pruebas%20de%20ping.png)

Además de aportar fotos, paso el archivo por si se necesita más información.