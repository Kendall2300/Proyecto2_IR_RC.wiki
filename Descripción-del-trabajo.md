Para este proyecto se desean desarrollar dos diferentes  componentes el primero de ellos es

## **Image Recovery**

Este componente busca aplicar un algoritmo genético para reconstruir partes faltantes de ciertos tipos de imágenes. Para llevar esto a cabo se desea desarrollar una función que determine figuras y colores para de esta forma intentar recrear el bloque faltante de dicha imagen. 
Por otro lado se espera que se muestre de forma gráfica la mejor solución de después de que hayan transcurrido cierta cantidad de generaciones específicadas por el usuario, así como también se espera que el usuario pueda decidir cuando avanzar al individuo con mejor resultado (fitness) de cada generación.

### **Partes del algoritmo a desarrollar**
1. Representación genética de los individuos.
2. Una función fitness, que permita elegir al mejor individuo de la generación.
3. Un metódo que permite la selección de dos individuos que se van a cruzar para formar a otro.
4. Una función que se encarge de cruzar a los individuos entre generaciones.
5. Otra función que permita una posibilidad de mutar, de esta forma los individuos varian sus patrones y ayuda al desarrollo de nuevos individuos con mejor fitness.
6. Otra función que sea menos probable que la mutación y permita la inversión de los individuos, esto permite cambiar las cadenas de genes que se posee entre diferentes generaciones de individuos.

## Rent A Car

Este componente del programa busca dar la mejor opción al alquilar un vehiculo el cual su costo aumenta según sea mayor su tanque de gasolina, por ello se encarga de calcular el camino de la ciudad inicio a la objetivo usando un algoritmo de Bactraking. 

Según lo anterior, se desea desarrollar una aplicación que genere un grafo con una cantidad de vertices especificadas por el usuario, donde cada vértice corresponde a una ciudad y el valor de sus aristas corresponde al consumo de combustible que es requerido para circualr de una ciudad a 
otra, donde la ubicación y valor entre se genera de forma aleatoria. Debe de considerar que entre cada ciudad se puede recargar el tanque de gasolina.
Además de lo anterior se debe mostrar el grafo en pantalla y el usuario debe escoger los dos puntos desde donde desea partir a donde desea llegar, seguidamente es cuando el programa procede a calcular  cual es la ruta que ocupa el menor tanque de gasolina para el viaje en cuestión.


