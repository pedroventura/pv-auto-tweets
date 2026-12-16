# README #
Esta es mi primera aplicación para Twitter usando la API OAuth con PHP.
Se trata de un ejemplo básico de como enviar tweets de manera automática a una cuenta de Twitter específica.
Para saber más sobre el proyecto leer el siguiente artículo:
[Enviar tweets automáticamente en PHP con la API OAuth de Twitter y un Cron job](https://www.pedroventura.com/desarrollo-arquitectura-software/enviar-tweets-autom_ticamente-en-php-con-la-api-oauth-de-twitter-y-un-cron-job/ "Enviar tweets automáticamente en PHP con la API OAuth de Twitter y un Cron job").-

En el artículo explico como implementar completamente el proyecto, otras ideas y la manera en que uso el sistema para publicar automáticamente tweets en Twitter.
 
 
## Sobre los archivos del proyecto ##
 
El proyecto tan sólo incluye un archivo index.php donde hay una pequeña lógica. Como se puede observar es algo super simple, en la que se instancia el objeto TwitterOAuth y llamamos a un método “post” con una serie de atributos.
Para ver el listado completo de métodos y usos de la API, ir a la documentación oficial https://dev.twitter.com/docs/api/1.1.


 
+ index.php
+ OAuth.php
+ twitteroauth.php
+ README

* Fuente: 
La primera versión del código es del siguiente autor: http://www.webinfopedia.com/auto-tweet-with-oauth-in-php.html
 
## TO-DO ##
 Como indico en mi artículo a partir de este ejemplo se puede diversificar mucho los usos que se pueden dar a este proyecto.

