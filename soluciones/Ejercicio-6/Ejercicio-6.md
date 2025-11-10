# Ejercicio 6 - Proxy inverso con Nginx y Apache
## Objetivos
1. Entender para que sirve un proxy reverso.
2. Comprender que usos puede tener un proxy reverso.

## Consideraciones
 1. En vuestro repositorio `<vuestro nombre>-network-exercises` crear el archivo **Ejercicio-6.md** donde estaran vuestro documento resolviendo el laboratorio.

## Consejos
1. Crea una red de docker para que los dos contenedores esten en la misma red
2. Crea una carpeta en local para modificar mas sencillamente el nginx.conf
3. Si has usado una misma red e docker podras referenciarlo en el proxy_pass dentro del nginx.conf

## Tarea
- Configurar un entorno de proxy reverso utilizando Nginx como proxy inverso y Apache como servidor web backend, todo implementado dentro de contenedores Docker. Al finalizar el ejercicio, el usuario deberá ser capaz de acceder al contenido servido por Apache a través de Nginx, que actuará como intermediario y redireccionador de las solicitudes HTTP

## Instrucciones
1. Desplegar un contenedor de Apache
2. Desplegar y configurar Nginx como proxy reverso
3. Configurar Nginx para que escuche en un puerto específico y redirija las solicitudes al contenedor de Apache
4. Acceder a Apache a traves de Nginx


## Solución

En este ejercicio voy a desarrollarlo completo para que se observe en detalle : 

- Comenzamos creando la red de docker que vamos a usar para unir los contenedores correspondientes. Para ello ejecutamos el siguiente comando en la terminal `docker network create proxyinverso-network` mostrando el siguiente resultado:

    ![Captura sobre el código](../../datos/Ejercicio6/red%20de%20contenedores.png)

- Seguimos con la creación de los archivos que van a configurar los contenedores de Apache y Nginx. La estrucutura seguida ha sido: ./apache/html/index.html y ./nginx/nginx.conf. El contenido de ambos es:

    ```bash
    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Proxy Reverso con Nginx</title>
    </head>
    <body>
        <h1>¡Hola! Este contenido viene del servidor Apache.</h1>
    </body>
    </html>
    ```
    En el supuesto del servidor de Apache lo que he hecho ha sido crear un archivo llamado index.html dentro de la carpeta html, donde se encuentra el contenido que se va a mostrar en la página web siendo simplemente un mensaje de bienvenida con un título.

    ```bash
    events { } # Sirve para configurar eventos relacionados con las conexiones

    http { # Sirve para configurar el servidor HTTP
        server { # Configura el servidor
            listen 80; # Escucha en el puerto 80

            location / { # Configura la ubicación raíz
                proxy_pass http://apache-server:80; # Redirige solicitudes a Apache
                proxy_set_header Host $host; # Establece el encabezado Host
                proxy_set_header X-Real-IP $remote_addr; # Establece el encabezado X-Real-IP que contiene la dirección IP del cliente real
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; # Establece el encabezado X-Forwarded-For que contiene una lista de todas las direcciones IP que han manejado la solicitud
            }
        }
    }
    ```
    En el caso del archivo de configuración de Nginx, he configurado el servidor para que escuche en el puerto 80 y redirija las solicitudes a Apache. Para ello he utilizado la directiva `proxy_pass` que redirige las solicitudes a un servidor backend. Además, he establecido los encabezado `Host`, `X-Real-IP` y `X-Forwarded-For` para que se puedan obtener la información de la solicitud original. 

- Una vez configurado los archivos de configuración de ambos servicios, podemos crear los contenedores de Apache y Nginx realizando esta acción a través de un docker compose. Creamos un archivo llamado `docker-compose.yml` con el siguiente contenido:

    ```bash
    version: '3.8'
    services:
    apache:
        image: httpd:latest # Uso de imagen oficial de Apache server
        container_name: apache-server # Nombre del contenedor
        networks: # Redes a las que pertenece el contenedor
        - proxyinverso-network # Red definida en docker-compose.yml
        ports: # Puertos expuestos en el contenedor
        - "8080:80" # Mapear el puerto 80 del contenedor a puerto 8080 del host
        volumes:
        - ./apache/html:/usr/local/apache2/htdocs/ # Mapear el directorio html del contenedor con el directorio html del host

    nginx:
        image: nginx:latest # Uso de la imagen oficial de Nginx
        container_name: nginx-proxy # Nombre del contenedor
        networks: # Redes a las que pertenece el contenedor
        - proxyinverso-network # Red definida en docker-compose.yml
        ports: # Puertos expuestos en el contenedor
        - "8081:80" # Mapear el puerto 80 del contenedor a puerto 8081 del host
        volumes:
        - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro # Mapear el archivo de configuración de Nginx con el archivo del host

    networks:
    proxyinverso-network:
        external: true # Indicar que la red ya existe en el sistema
    ```
    En el archivo `docker-compose.yml` he configurado dos servicios: `apache` y `nginx`. El servicio `apache` utiliza la imagen oficial de Apache server y mapea el puerto 80 del contenedor a puerto 8080 del host. Además, mapea el directorio `html` del contenedor con el directorio `html` del host. El servicio `nginx` utiliza la imagen oficial de Nginx y mapea el puerto 80 del contenedor a puerto 8081 del host. Además, mapea el archivo de configuración de Nginx con el archivo del host. Por último, he definido una red llamada `proxyinverso-network` que se utiliza por ambos servicios ya creada anteriormente. 

- Para creación de los contenedores en la misma red y su ejecución usamos el comando `docker-compose up -d` para crear los contenedores y ejecutarlos en segundo plano, observando su creación con el comando `docker ps`.

    ![Captura sobre el código](../../datos/Ejercicio6/compose.png)
    ![Captura sobre el código](../../datos/Ejercicio6/docker%20ps.png)

- Finalizamos con la ejecución de ambos contenedores usando sus rutas respectivas. Personalmente los he ejecutado desde la interfaz de docker desktop debido a que Google Chrome no me ha permitido acceder por la red local. Por lo tanto, he accedido a la ruta `http://localhost:8081` para que me redirija a la ruta `http://localhost:8080` y poder ver el contenido de la carpeta `html` del contenedor de Apache desde el navegador Microsoft Edge. Este es el resultado.

    ![Captura sobre el código](../../datos/Ejercicio6/inverso.png)

    Ambas rutas muestran el contenido de la carpeta `html` del contenedor de Apache. Por lo tanto, hemos logrado configurar un proxy inverso con Nginx y Apache.