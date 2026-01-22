# Practica-Cluster-JavierGarcia

## 1. Configuraciones Previas de la Máquina.

Creamos el repositorio de Github y lo clonamos mediante **git clone**.

Una vez hemos clonado el repositorio, entramos dentro de lo que sería el proyecto y hacemos un **vagrant init debian/bullseye64**, con esto se nos creará de manera automática el **Vagrantfile**, pero nosotros lo vamos a editar de la siguiente manera:

![Vagrantfile](/capturas/1.png)

Con esa edición ya si podemos hacer el vagrant up y el vagrant ssh correspondientes.

![vagrantSsh](/capturas/2.png)

## 2. Preparar el entorno de Node.js y npm.

Instalamos los paquetes necesarios para node y npm, usando el comando **sudo apt install nodejs npm -y**:

![instalarPaquetes](/capturas/3.png)

## 3. Aplicación sin Cluster.

Una vez teniendo los paquetes instalados ahora vamos a crear la aplicación sin cluster y entramos en el directorio.

![crear](/capturas/4.png)

Una vez creado, inicializamos npm mediante un **npm init** y dejamos todos los valores por defecto dandole en todas las opciones al Enter.

![init](/capturas/5.png)

Una vez hecho esto vamos a instalar *Express* mediante un **npm install express**

![express](/capturas/6.png)

Ya con todo esto iniciado e instalado pasamos a crear la aplicación mediante un **nano app.js** y editamos el fichero de la siguiente manera:

![app.js](/capturas/7.png)

Ya con el fichero editado, ejecutamos la aplicación con un **node app.js**, que nos dirá que la app se está escuchando en el puerto 3000.

![node](/capturas/8.png)

Y como podemos comprobar en la siguiente captura, todo ha funcionado correctamente.

![comprobacion](/capturas/9.png)

## 4. Aplicación con Cluster.

Una vez que nos funciona la app sin el cluster, pasamos a crear otra con cluster.

![crear-cluster](/capturas/10.png)

Repetimos el mismo proceso del **npm init** y el **npm install express**

![init](/capturas/11.png)

![express](/capturas/12.png)

Ahora pasamos a crear la app con cluster, mediante un **nano app-cluster.js** y editándolo de la siguiente manera:

![app-cluster](/capturas/13.png)

Como hemos hecho con la otra app, una vez editado este fichero, lo inicializamos con un **node app-cluster.js** y nos pondrá lo mismo de que está escuchando en el puerto 3000.

![node-cluster](/capturas/14.png)

Y sigue funcionando correctamente.

![comprobacion](/capturas/15.png)

## 5. Pruebas con loadtest.

Primeramente debemos de instalarnos el paquete de loadtest, mediante un **sudo npm install -g loadtest**.

![instalar-loadtest](/capturas/16.png)

Una vez instalado vamos a hacerle el loadtest primeramente a la aplicación sin cluster:

![sin-cluster](/capturas/17.png)

Y posteriormente a la que tiene el cluster.

![con-cluster](/capturas/18.png)

Y como vemos nos devuelve todo de forma correcta, con unos parámetros normales para una app con correcto funcionamiento.

## 6. Uso de PM2.

Para poder usar este servicio primeramente debemos de instalarlo mediante un **sudo npm install pm2 -g**

![pm2-install](/capturas/19.png)

Ahora vamos a ejecurtar la aplicación sin cluster en modo cluster entrando en el directorio de esa app y ejecutando el siguiente comando **pm2 start app.js -i 0**.

![pm2-start](/capturas/20.png)

Y volvemos a hacer las pruebas con el loadtest:

![loadtest1](/capturas/21.png)

![loadtest2](/capturas/22.png)

Ahora vamos a crear un ecosistema mediante un **pm2 ecosystem** y creamos y editamos el fichero **ecosystem.config.js** de la siguiente forma:

![ecosystem](/capturas/23.png)

Y por último inicializamos el proceso.

![proceso](/capturas/24.png)

Y con esto habríamos terminado la práctica de Cluster.

## Javier García Santiago

