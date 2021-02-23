El contenido de cada módulo puede ser utilizado por otros módulos, mediante la importación.

Para importar un módulo, se utiliza la instrucción import, seguida del nombre del paquete (si aplica) más el nombre del módulo (sin el .py) que se desee importar. 

Ejemplos:

import modulo          # importar un módulo que no pertenece a un paquete

import paquete.modulo1      # importar un módulo que está dentro de un paquete 

import paquete.subpaquete.modulo1

El import no solo hace que tengamos disponible todo lo definido dentro del módulo, sino que también ejecuta el código del módulo.

La importación de módulos se realiza al comienzo, en orden alfabético de paquetes y módulos.


**Ejercicio 2**  (From…import…):
En Python, es posible también, importar de un módulo solo los elementos que se desee utilizar. 

Para ello se utiliza la instrucción from seguida del namespace, más la instrucción import seguida del elemento que se desee importar (ej. from paquete.modulo1 import CONSTANTE_1).

Tomar el archivo prueba_8a.py del ejercicio anterior e incorporarle la siguiente definición de función:


`def saludar():`
    `print('Saludos!')`

**CONSIDERAR**:

Cuando el import se hace con el formato del Ejercicio 1 (import prueba_8a), si se quisiera acceder a algún elemento del mismo, es necesario indicar el namespace, seguido de un punto (.) y el nombre del elemento que se desee obtener (ej. prueba_8a.saludar() ).

Cuando el import se hace con el formato from… import… no es necesario indicar el namespace (simplemente alcanzó con indicar el nombre de la función - saludar()).


Ejercicio 3 - (From…import *):