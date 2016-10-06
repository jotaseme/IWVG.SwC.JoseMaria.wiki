# Bienvenido a la Wiki del proyecto IWVG.SwC.JoseMaria

## Descripción del proyecto

En la actualidad, el proyecto consta de cuatro clases:

* **Point**, maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades
* **User**, almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones
* **DecimalCollection**, maneja una colección de valores decimales de tipo double
* **Fraction**, maneja fracciones matemáticas

A partir del código facilitado se deberán implementar una serie de mejoras que serán debidamente explicadas en la sección correspondiente. Los programadores encargados de dichas mejoras son:

1. Dan Huang
2. Tie Lin Jiang
3. César Sáez

## Forma de trabajo

Cada tarea será asociada a un programador. Si por alguna causa el programador no puede hacerse cargo de la tarea encomendada, se ruega encarecidamente que avise con rapidez para poder reasignar las tareas de alguna forma.
El programador deberá responsabilizarse de que su código funcione. Para ello tendrá que desarrollar el test asociado a la mejora que le corresponde.
Si se supera el test, el programador podrá fusionar su rama con la rama develop y subir el código mejorado al repositorio remoto. 
Es necesario que el programador fuerce el commit a la hora de llevar a cabo el merge para poder seguir el flujo de las modificaciones con mayor facilidad.

***


### **Pasos a seguir**

1. Hacer un pull del respositorio.
2. Crear una rama local develop a partir de la rama develop remota.
3. Crear una rama local siguiendo la nomenclatura de ramas a partir de la rama local develop.
4. Realizar ampliación.
5. Realizar test de ampliación.
6. Comprobar que pasa los test.
7. Hacer fetch para comprobar si el repositorio remoto ha sufrido cambios.
 8. Si los hay, hacer pull para incorporar los cambios de la rama develop remota.
 9. Si a raiz de hacer el pull surgen conflictos, resolverlos en otro commit. Una vez resuelto el conflicto, volver a       pasar los tests.
10. Hacer un push forzando el commit para que quede constancia de la fusión. 

***


### Ramas

El programador deberá crear una rama local con la cual realizará la modificación que le haya sido encomendada. Dicha rama saldrá desde _DEVELOP_ y deberá tener la siguiente nomenclatura **#FeatureXXNombreProgramador**. 

### Commits

Para una mejor organización se propone una nomenclatura estandarizada también para los commits. La nomenclatura será 
**#C:NombreClase.NombreMetodo**, es decir, una C seguida de dos puntos y posteriormente del nombre de la clase que se ha modificado concatenada con un punto con el nombre del método implementado.

### Tickets

Los tickets seguirán la siguiente nomenclatura **#FeatureXX** y estarán enlazados con el desarrollador que tiene que llevar a cabo la mejora.

## Mejoras a implementar

A continuación se listarán las mejoras a realizar. Si se quiere disponer de una información más amplia, basta con hacer click sobre la mejora.

* [#Feature01](https://github.com/jotaseme/IWVG.SwC.JoseMaria/wiki/%23Feature01): Implementación de un nuevo método en la clase Point recibe un numero entero por parametro y se lo asigna X, la variable privada de la clase Point.
* [#Feature02](https://github.com/jotaseme/IWVG.SwC.JoseMaria/wiki/%23Feature02): Implementación de un nuevo método en la clase DecimalCollection que devuelva un double que será el menor de la colección.
* [#Feature03](https://github.com/jotaseme/IWVG.SwC.JoseMaria/wiki/%23Feature03): Implementación de un nuevo método en la clase User que devuelva en mayúsculas el nombre de un objeto User. 
* [#Feature04](https://github.com/jotaseme/IWVG.SwC.JoseMaria/wiki/%23Feature04): Implementación de un método (isPropia) en la clase Fraction que devuelva true si la fracción es propia y false si no lo es.
* [#Feature05](https://github.com/jotaseme/IWVG.SwC.JoseMaria/wiki/%23Feature05): Implementación de un método (isEquivalente) en la clase Fractión que devuelva true si la fracción sobre la que se invoca el método desarrollado es equivalente a una fracción que se pasa por parámetro.
* [#Feature06](https://github.com/jotaseme/IWVG.SwC.JoseMaria/wiki/%23Feature06): Implementación de un método (isBigger) que devolverá true si la fracción sobre la que se invoca el método es mayor que la fracción que se pasa por parámetro y false si ocurre lo contrario.

**Por último, se recuerda que el programador deberá realizar los tests asociados a sus mejoras. Cuando el resultado del test sea positivo podrá fusionar la mejora a la rama develop**





