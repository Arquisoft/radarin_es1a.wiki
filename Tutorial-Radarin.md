# ¿Cómo funciona Radarin?
Nuestra aplicación se encuentra alojada en el servidor web Heroku, por lo que para acceder a ella simplemente nos dirigiremos a la dirección web : [https://radarines1awebapp.herokuapp.com](https://radarines1awebapp.herokuapp.com) mediante un navegador desde cualquier dispositivo.
## Página de inicio
Al acceder, nos encontraremos con una página de bienvenida dónde se explica qué es Radarin, sus características y funcionalidades.

Si desplegamos el menú lateral podremos ver tres opciones: 
* **Welcome**: dónde nos encontramos ahora
* **Creators**: una página de información sobre nosotros, con algunos links al repositorio y a nuestras respectivas cuentas de GitHub y Solid
* **Sign in**: nos redirige a la pantalla de inicio de sesión, también nos permite crear una cuenta si no tenemos. Una vez que iniciemos sesión nos redirige automáticamente a Radarin.


![Página de inicio](https://github.com/Arquisoft/radarin_es1a/blob/master/img/Welcome.PNG) ![Menú Lateral](https://github.com/Arquisoft/radarin_es1a/blob/master/img/WelcomeMenu.PNG) ![Creators](https://github.com/Arquisoft/radarin_es1a/blob/master/img/Creators.PNG)


## Iniciar Sesión
Ya que nuestra aplicación se basa en el almacenamiento de datos en Solid, deberemos iniciar sesión utilizando una cuenta de un Proveedor de PODs. En este caso ofrecemos la posibilidad de usar Inrupt o Solid Community. Podemos iniciar sesión introduciendo la url de nuestro webId en dicho proveedor, o si hacemos click en _Log in with Provider_ podremos escoger el proveedor y nos redirigirá su página de log in correspondiente.

![Inicio de Sesión](https://github.com/Arquisoft/radarin_es1a/blob/master/img/Login.PNG)

## Mapa
Esta es la pantalla principal de la aplicación. Al entrar por primera vez nos pedirá permiso para utilizar la ubicación del dispositivo. Podemos ver nuestra ubicación y un radio marcado en rojo a nuestro alrededor en el que se mostrarán también nuestros amigos. 
En el caso de que aparezcan nuevos amigos en nuestro radio, la aplicación nos avisará enviándonos una notificación diciendo: _There are friends near you!_
Si hacemos click en el marcador nos aparecerá: El nombre de usuario, la fecha de su última conexión, y el estado en el que se encuentra.

![Permisos de ubicación](https://github.com/Arquisoft/radarin_es1a/blob/master/img/MapPermission.PNG) ![Mapa](https://github.com/Arquisoft/radarin_es1a/blob/master/img/Map.PNG) ![Marcador de un usuario](https://github.com/Arquisoft/radarin_es1a/blob/master/img/MapMarker.PNG)

Si desplegamos el menú lateral nos aparecen las siguientes opciones:
* **Home**: La pantalla del mapa
* **Profile**: Nos muestra nuestro perfil y las opciones para cambiar nuestro estado
* **Friends**: La lista de nuestros amigos de Solid
* **Settings**: Ajustes de la aplicación, desde aquí podemos ajustar el radio de búsqueda de amigos.
* **Logout**: Para cerrar sesión

![Menú principal](https://github.com/Arquisoft/radarin_es1a/blob/master/img/MapMenu.PNG)

## Perfil
Desde este menú podemos acceder a nuestro perfil si hacemos click en nuestra foto o cambiar el estado que mostramos a nuestros amigos. Tenemos tres opciones: Deporte, Comer o Cita.
Debido a la pandemia actual hemos introducido una opción dónde se le permite al usuario avisar de si sufre síntomas de Covid-19 o si es positivo, activando esta opción se le envía automáticamente a todos sus amigos cercanos una notificación de alerta. 

![Perfil de usuario](https://github.com/Arquisoft/radarin_es1a/blob/master/img/Profile.PNG)

## Amigos
En esta vista se visualizan todos aquellos amigos que tengamos agregados en nuestro Servidor de POD. En esta versión de la aplicación aún no esta implementado el poder añadir y borrar amigos directamente desde Radarin, por lo que para ello tendríamos que acceder al servidor en el que estemos registrados, ya sea Inrupt o Solid. Además si hacemos click en el botón _go to map_ nos muestra la ubicación de dicho amigo en el mapa.

![Lista de Amigos](https://github.com/Arquisoft/radarin_es1a/blob/master/img/Friends.PNG)

## Ajustes
En este menú tenemos la opción de cambiar los km de radio de búsqueda del mapa, es decir, sólo nos mostrará aquellos amigos que se encuentren dentro de este radio.

![Ajustes](https://github.com/Arquisoft/radarin_es1a/blob/master/img/Settings.PNG)
