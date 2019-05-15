**Lista enlazada simple**

 * Se implementarán listas enlazadas para almacenar de forma ordenada los gladiadores de una generación. En estas, cada gladiador está contenido dentro de un nodo dentro de la lista, con esto se puede acceder a cada uno para obtener su nombre y sus caracteristicas tales como resistencia, edad, etc. Estos gladiadores se podrán eliminar o sacar de las listas dependiendo de sus estados de vida. 


**Nodo**

 * Existirán dos tipos de nodos, los utilizados en las listas de almacenamiento de gladiadores, y los que utiliza el laberinto. El laberinto utilizará nodos tipo Node, los cuales servirán como guía gráfica, ya que tendrán atributos como el X y Y del nodo en la pantalla del cliente, si tiene torre(para graficarla) y demás atributos, algunos utilizados por los algoritmos A* y Backtracking. Las listas utilizarán NodosG los cuáles solo almacenan gladiadores. 

**Punteros**

 * Se utilizan para referencias en la mayoria de manejo de datos. Se utiliza la función delete en el destructor del MainWindow para eliminar todos los punteros utilizados.  
