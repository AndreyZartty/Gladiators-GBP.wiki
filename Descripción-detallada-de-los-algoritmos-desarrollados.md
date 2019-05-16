# Algoritmo Genético
El algoritmo genético desarrollado consiste en la creación de una población inicial de 10 gladiadores, misma que irá aumentando cada vez que se llame al método nuevaGeneracion(). Este método automáticamente obtiene a los mejores 8 gladiadores de la población, luego cruza dos veces a los padres en orden diferente, de modo que por cada 2 padres se obtengan 2 gladiadores diferentes a partir de las mismas características. Además también se incluyen mutaciones que tienen una probabilidad de 5% de ocurrir y cambiar un bit aleatorio en un gen aleatorio,luego se le suman 20 años de edad a cada gladiador.
Por otro lado, se realiza el manejo de la resistencia con respecto a los demás atributos del gladiador. 

# A* Pathfinding
El algoritmo A* Pathfinding es un algoritmo utilizado para encontrar el camino entre dos puntos. En este proyecto se utiliza para que uno de los gladiadores escoja el camino que debe tomar desde el punto de inicio hasta la salida de la zona de intimidación. Se le setea un valor mayor al movimiento en diagonal, sin embargo va a ser el preferido por el algoritmo. Este algoritmo también es utilizado por la función de colocación de torres en el laberinto, ya que es necesario verificar que exista mínimo un camino por el cuál el gladiador pueda cruzar. 

# Backtracking Pathfinding
Este algoritmo se utiliza para buscar una posible solución a un problema en concreto, en este caso se requiere encontrar un camino de un punto a otro. Mediante prueba y error se encuentra un camino que puede ser el más óptimo o no. Se utilizaron booleanos para encontrar los caminos, mientras el camino permanezca en "True" y consiga llegar al final de esa manera, el camino final será trazado. En caso de encontrar un "False", este se devuelve una casilla hasta encontrar un camino completamente "True".

# BubbleSort
Este algoritmo de ordenamiento es implementado en la clase List, es utilizado para ordenar los gladiadores de una lista de mayor a menor, según la cantidad de resistencia de los gladiadores dentro de la lista de población.