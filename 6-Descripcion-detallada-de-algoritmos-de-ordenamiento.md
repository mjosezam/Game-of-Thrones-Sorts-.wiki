Control de disparo: Esta clase genera los proyectiles dependiendo si son enemigos o del jugador, por lo que hay dos métodos: addProyectil que es el del jugador y addProyectilEnemigo; que es el de los enemigos. Además elimina ambos tipos de proyectiles y actualiza la pantalla. 


	Proyectil: Esta clase extiende de entidad, dibuja los proyectiles, control disparo le envía el proyectil a crear con su posición, en donde se creará y un booleano que define si es jugador o enemigo. 


	Creature: Creature extiende de entidad, su función es generar las entidades (dragón, proyectil y jugador), y le define una velocidad base en los ejes x y y.


	Dragón: Dragón extiende de creature, funciona como nodo para que cada dragón sea agregado a una lista o árbol según corresponda. Se define velocidad de disparo, el ID, la salud, la edad, la clase, el padre, el siguiente, hijo derecho, izquierdo y su altura. Además mueve el dragón en un leve movimiento vertical y un movimiento hacia la izquierda definido por una velocidad constante, y los dibuja en pantalla.


	Entidad: De esta clase derivan las creatures. Tiene los métodos definir ubicación en X, ubicación en Y, el ancho y el alto.


	Jugador: Esta clase crea el jugador, los dibuja en pantalla y le define los controles, ya sea el control físico con arduino o el teclado. También le define la puntuación y la salud.


	Estado : Esta clase funciona como una máquina de estados, se llama y se le define el estado requerido; ya sea juego, menú o game over.

	Estado GameOver: Dibuja en la pantalla y finaliza la partida cuando el jugador pierde.

	Estado _Menu: En este estado se genera el menú con los botones para jugar o cerrar el juego.

	Estado_Juego: De este estado se controla todo el juego, el método colisiónProyectil(), que verifica si los proyectiles se salieron de la pantalla para eliminarlos, y también los elimina si colisionan con los proyectiles del jugador. El método colisionJugador() verifica si el jugador colisionó con los enemigos para restarle salud, si la salud es menor o igual a cero se cambia a estado a GameOver. El método disparoDragones() genera los disparos de los enemigos . El método colision() verifica si los proyectiles de los jugadores colisionaron con los enemigos para restarles vida y eliminarlos de ser necesario.

Servidor 
	Servlet: Esta es una clase con la que se hace el post y get de al servidor, en otras palabras es la que comunicación entre cliente y servidor 


	Mensaje: Esta clase maneja el envío de datos al servlet para ser publicados y enviará la respuesta donde fue solicitado, por lo que estará trabajando con un serializador,este cuenta con diferentes métodos para diferentes mensajes, el primero es Generate por lo que ordena todo para realizar la solicitud al servidor que le envíe un nueva oleada. Seguidamente esta Method realiza los cambios necesarios para enviar al servidor una solicitud de ordenamiento de acuerdo a lo que le solicitaron, send_request le envía lo de method y generate al servidor.

La conexión la realiza un método llamado get_connection y la respuesta se obtiene de get_response

	Serializador: En esta parte se encontrará el manejo de archivos, aquí se convertirá de xml a una lista por medio del método deserializerString o de Lista a xml por el método serializerString


	Método: Esta clase cuenta con un método en el cual se encarga de que tipo de ordenamiento escoger para la lista de dragones, así poder pedirselo al servidor y retornar la lista con el método de ordenamiento nuevo, method 

