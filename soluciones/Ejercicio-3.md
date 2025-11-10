# Ejercicio 3 - Modelos OSI y TCP/IP
## Objetivos
1. Conocer y saber diferenciar las Capas de los dos modelos mas usados.

## Consideraciones
 1. En vuestro repositorio `<vuestro nombre>-network-exercises` crear el archivo **Ejercicio-3.md** donde estaran vuestras respuestas.

## Tarea
1. Indicar de cada ejemplo a que capa de los dos modelos pertenece,justifica tu respuesta.
- Codificación de los datos en bits y manejo de la transmisión física de los datos a través de un cable de red.

    En el Modelo OSI: Capa Física (Capa 1) ya que esta capa física se encarga de la transmisión de bits a través de un medio físico, como cables de red, y de la codificación de los datos en señales eléctricas o ópticas. En el Modelo TCP/IP: Capa de Acceso a la Red incluyendo esta las funciones de la capa física y la capa de enlace de datos del modelo OSI, manejando la transmisión de datos a través del medio físico.

- Aseguramiento de la entrega de mensajes completos entre dos dispositivos, incluyendo la corrección de errores y la retransmisión si es necesario.

    En el Modelo OSI: Capa de Enlace de Datos (Capa 2) ya que esta capa se encarga de la transmisión de datos entre dos dispositivos conectados a la misma red local , incluyendo la corrección de errores y la retransmisión si es necesario. En el Modelo TCP/IP: Capa de Enlace de Datos al ser similar al modelo OSI, esta capa maneja la corrección de errores y la retransmisión de datos.

- Asignación de direcciones IP y encaminamiento de paquetes a través de diferentes redes hasta su destino final.

    En el Modelo OSI: Capa de Red (Capa 3) al asignación de direcciones lógicas (como las direcciones IP) y del encaminamiento de paquetes a través de diferentes redes. En el Modelo TCP/IP: Capa de Internet al ser similar al modelo OSI, esta capa maneja las direcciones IP y el encaminamiento de paquetes, similar a la capa de red del modelo OSI.

- Establecimiento, mantenimiento y finalización de una sesión de comunicación entre dos dispositivos.

    En el Modelo OSI: Capa de Sesión (Capa 5) al centrarse esta capa en establecer, mantener y finalizar sesiones de comunicación entre dispositivos. En el Modelo TCP/IP: Capa de Transporte al ser aquella capa que maneja la comunicación entre dispositivos, similar a la capa de sesión del modelo OSI.

- Conversión de los datos a un formato común para que puedan ser comprendidos por diferentes sistemas (p. ej., codificación de caracteres, cifrado).

    En el Modelo OSI: Capa de Presentación (Capa 6) centrada en la traducción de datos entre el formato de la red y el formato comprensible por las aplicaciones, incluyendo la codificación y el cifrado. En el Modelo TCP/IP: Capa de Aplicación al ser aquella capa que maneja la comunicación entre aplicaciones, similar a la capa de presentación del modelo OSI. 

- Manejo de las conexiones de red, incluyendo el control de flujo y la secuenciación de los datos.

    En el Modelo OSI: Capa de Transporte (Capa 4) al seguir el control de flujo, la secuenciación de datos y la gestión de conexiones de extremo a extremo. Mientras, en el Modelo TCP/IP: Capa de Transporte al ser aquella similar al modelo OSI con la similitudes correspondientes.

- Presentación de la interfaz al usuario final y manejo de la interacción entre aplicaciones (p. ej., navegación web, envío de correos electrónicos).

    En el Modelo OSI: Capa de Aplicación (Capa 7) al centrarse en la presentación de la interfaz al usuario final y el manejo de la interacción entre aplicaciones. En el Modelo TCP/IP: Capa de Aplicación al ser aquella capa que maneja la comunicación entre aplicaciones, similar a la capa daplicación del modelo OSI.
