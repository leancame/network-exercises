# Ejercicio 7 - Balanceador de carga con Nginx y Apache
## Objetivos
1. Entender para que sirve un Balanceador de carga.
2. Comprender que usos puede tener un Balanceador de carga.

## Consideraciones
 1. En vuestro repositorio `<vuestro nombre>-network-exercises` crear el archivo **Ejercicio-7.md** donde estaran vuestro documento resolviendo el laboratorio.

## Consejos
1. Crea una red de docker para que los dos contenedores esten en la misma red
2. Crea una carpeta en local para modificar mas sencillamente el nginx.conf
3. Si has usado una misma red e docker podras referenciarlo en el proxy_pass dentro del nginx.conf

## Tarea
El objetivo de este ejercicio es crear un entorno de balanceo de carga simple utilizando Nginx como balanceador de carga y dos contenedores Apache como servidores web. El balanceador de carga distribuirá el tráfico entre los dos servidores web Apache.

## Instrucciones
1. Desplegar dos contenedores de Apache
2. Desplegar y configurar Nginx como Balanceador de carga
3. Configurar Nginx para que escuche en un puerto específico y redirija las solicitudes a los dos contenedores de Apache
4. Acceder a los dos contenedores Apache a traves del Balanceador de carga de Nginx


## Solución

Al igual que en el ejercicio anterior he querido seguir la misma estructura de la tarea para que sea mas fácil de entender y seguir los pasos. A diferencia del ejercicio 6, se nos pide un balanceador de cargas en ngnix y dos contenedores de apache para servicios web. 

- Primero, he creado la red de docker para que exista una misma red para los dos contenedores. Esto es importante para que el balanceador de carga pueda comunicarse con los dos contenedores de apache. A fin de que los dos contenedores estén en la misma red, he utilizado el siguiente comando: `docker network create balanceador-network` y para observar si existe la red , he utilizado el comando `docker network ls`.

    ![Captura sobre el código](../../datos/Ejercicio7/crear%20red.png)

- A continuación, he creado la configuración de todos los elementos que van a formar parte de este balanceador, es decir, el archivo de configuración de Nginx, el archivo de configuración de Apache y el archivo de configuración de Docker. Seguidamente, se muestra el código de configuración de cada uno.

    Archivo de configuración de Nginx: `ngnix.conf`

    ```bash
    events { } # Sirve para configurar eventos relacionados con las conexiones

    http { # Sirve para configurar el servidor HTTP
        upstream apache_servers { # Grupo de servidores backend
            server apache1:80; # Dirección del primer servidor Apache
            server apache2:80; # Dirección del segundo servidor Apache
        }

        server { # Configura el servidor
            listen 80; # Escucha en el puerto 80

            location / { # Configura la ubicación raíz
                proxy_pass http://apache_servers; # Redirige solicitudes al grupo de servidores Apache
                proxy_set_header Host $host; # Establece el encabezado Host
                proxy_set_header X-Real-IP $remote_addr; # Establece el encabezado X-Real-IP con la dirección IP del cliente real
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; # Establece el encabezado X-Forwarded-For con la lista de direcciones IP
            }
        }
    } 
    ```
    Similar al caso práctico anterior, pero en este caso se ha añadido el grupo de servidores Apache con el nombre `apache_servers` añadiendo por cual puerto escucha y se ha establecido la redirección de solicitudes a este grupo. Además, se han establecido los encabezados `Host`, `X-Real-IP ` y `X-Forwarded-For` para que el servidor Apache pueda identificar la dirección IP del cliente real. 

    Archivo de configuración de Apache : `index.html`

    ```bash
    <!DOCTYPE html>
    <html lang="es">
    <head>
        <meta charset="UTF-8">
        <title>Servidor Apache 2</title>
    </head>
    <body>
        <h1>Este es el Servidor Apache 2</h1>
    </body>
    </html>
    ```
    Simple archivo de configuración de Apache con un mensaje de bienvenida. Dependiendo del servidor Apache que se esté ejecutando, se mostrará el mensaje de bienvenida correspondiente modificando el número del servidor.

    Archivo de configuración de contendores: `docker-compose.yml`

    ```bash
    services:
    apache1: # Define el primer servicio Apache
        image: httpd # Usa la imagen oficial de Apache
        container_name: apache1 # Nombre del contenedor para facilitar su identificación
        networks:
        - balanceador-network # Conecta este contenedor a la red 'balanceador-network'
        volumes:
        - ./apache1/html:/usr/local/apache2/htdocs # Mapea la carpeta local apache1/html al directorio de documentos de Apache

    apache2: # Define el segundo servicio Apache
        image: httpd # Usa la imagen oficial de Apache
        container_name: apache2 # Nombre del contenedor para facilitar su identificación
        networks:
        - balanceador-network # Conecta este contenedor a la red 'balanceador-network'
        volumes:
        - ./apache2/html:/usr/local/apache2/htdocs # Mapea la carpeta local apache2/html al directorio de documentos de Apache

    nginx: # Define el servicio de Nginx (balanceador de carga)
        image: nginx # Usa la imagen oficial de Nginx
        container_name: nginx # Nombre del contenedor para facilitar su identificación
        depends_on: # Especifica que este servicio depende de los contenedores apache1 y apache2
        - apache1
        - apache2
        networks:
        - balanceador-network # Conecta este contenedor a la red 'balanceador-network'
        ports:
        - "8080:80" # Expone el puerto 80 del contenedor en el puerto 8080 del host
        volumes:
        - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro # Mapea el archivo local nginx.conf al archivo de configuración de Nginx (modo solo lectura)

    networks:
    balanceador-network: # Define la red utilizada para conectar los servicios
        external: true # Indica que la red ya está creada y disponible en el sistema
    ```
    Configuración de Docker Compose para crear un entorno de balanceo de carga con Apache y Nginx. Los servicios Apache se ejecutan en contenedores separados y se conectan a la red `balanceador-network`. Nginx actúa como balanceador de carga y se conecta a la misma red. Los puertos expuestos permiten acceder a los servicios desde el host. He añadido el comando `depends_on` para que Nginx se ejecute después de los contenedores Apache. El archivo `nginx.conf` se mapea al archivo de configuración de Nginx para que se utilice en el contenedor. Los archivos de configuración de Apache se mapean a los directorios de documentos de Apache para que se utilicen en los contenedores. Por último, he añadido el comando `external: true` para estipular que la red `balanceador-network` ya esta creada y disponible en el sistema.

- Solo queda ejecutar el comando `docker-compose up -d` para crear los contenedores y ejecutarlos en segundo plano. Si queremos observar su correcta creación, ejecutamos `docker ps`. 

    ![Captura sobre el código](../../datos/Ejercicio7/subida%20del%20contenedor.png)

    ![Captura sobre el código](../../datos/Ejercicio7/docker%20ps.png)
    
    Luego, se puede acceder a los servicios a través de la URL `http://localhost:8080`. Nginx actuará como balanceador de carga y redirigirá la solicitud a uno de los contenedores Apache. Cada vez que se acceda a la URL, Nginx elegirá un contenedor Apache al azar para servir la solicitud. Por lo tanto, es posible que se vea el mensaje de bienvenida del primer contenedor Apache en la primera solicitud, y el mensaje de bienvenida del segundo contenedor Apache en la segunda solicitud. 

    ![Captura sobre el código](../../datos/Ejercicio7/ejecucion.png)