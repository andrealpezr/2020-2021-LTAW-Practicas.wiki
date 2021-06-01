![PortadaWiki](https://github.com/andrealpezr/2020-2021-LTAW-Practicas/raw/main/P0/Wiki/fondoNea.gif)

# ÍNDICE DE CONTENIDOS
* [Puesta en marcha](#Puestaenmarcha)
* [Funcionamiento](#Funcionamiento)
* [Extras](#Extras)



## Puesta en marcha  

En primer lugar, asegúrate de tener instalado *node.js* junto con varios paquetes de node: npm i websocket, npm i colors, npm i express y npm i socket.io.  

También en necesario descargar los archivos de la P3 que están dentro de la carpeta *Chat*.  
 
Para iniciar el servidor, hay que ejecutar en la línea de comandos *node chat-server.js*, antes de ejecutarlo hay que ver si estamos en la carpeta adecuada (en nuestro caso es la carpeta P3/Chat).  

Posteriormente hay que abrir un navegador y poner *localhost:9000* (recomiendo Firefox). 


## Funcionamiento   
* Al iniciar el chat, el servidor envía un mensaje de bienvenida al usuario y envía otro mensaje al resto de usuarios, informando sobre que otro usuario se ha unido al chat. 
* Todos los mensajes que escriban los clientes, el servidor los reenvía indicando el nick del cliente.  
* Hay unos comandos especiales que se podrán solicitar en todo momento durante el chat, y solo el usuario que los solicite los verá:
   * /help -> Muestra la lista de todos los comando especiales disponibles.
   * /list -> El número de usuarios conectados.
   * /hello -> El servidor nos devuelve un saludo.
   * /date -> El servidor nos devuelve la fecha y la hora actual.
* El servidor indica a todos los usuarios cuando un usuario se ha salido del chat.  

## Extras  
Como mejoras implementadas son:
* nick: se solicitará el nick nada más entrar al chat. Cuando un usuario mande un mensaje se pondrá su nick junto con el mensaje escrito.  
* sonidos: se han incorporado sonidos cuando se recibe un mensaje en el chat, he puesto el sonido de las típicas notificaciones de iPhone.  
* usuario escribiendo: cada vez que un usuario esté escribiendo, se notificará al resto quién está escribiendo en ese momento.  

* Si el usuario introdujera una dirección no válida en el navegador, se le mostraría la página de error.  
   
* Además se han controlado los errores que generaba favicon.io.  


 
