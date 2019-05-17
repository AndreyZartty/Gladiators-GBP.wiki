## Problemas del path to goal del A*(resuelto)
* El problema era que le pasaba por encima a algunas torres, es decir, se colocaban las torres y no las detectaba, por lo que usaba caminos que no podía usar. Se notó que la primera torre que se colocaba si la detectaba pero las demás no. Se resolvió al determinar que el problema era que los nodos no se reseteaban y en iteraciones siguientes aparecian como parte del pathToGoal, entonces se resolvió reseteando el boolean de cada nodo.

## Problemas del path to goal del Backtracking(resuelto)
* El problema era que se guardaba todo el recorrido que realizaba en el pathToGoal, por lo que no encontraba la ruta deseada. El problema era similar al del A*, ya que al realizar el algoritmo se guardaban todos los nodos analizados en el pathToGoal. Se resolvió agregando condicionales.

## Dibujo de flechas(resuelto)
* No se detecta bien donde deben aparecer las flechas de ataque. 

## Modificación de gladiadores en listas enlazadas para obtener los mejores(resuelto)
* El problema era que si se realizaba una copia de la lista y se modificaba la copia también se modificaba la original. Se resolvió ordenando la lista en vez de modificarla y seteando márgenes.

## Pantalla de evoluvión
* El problema surge de que no se detecta el boolean que desencadena la pantalla de información y de avance genético.

## Problema en el tercer turno
* En la tercera iteración el juego se congela y no continua.