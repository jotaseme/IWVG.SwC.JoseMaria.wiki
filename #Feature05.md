Esta mejora se implementará sobre la clase Fraction y consiste en desarrollar un método que devolverá true si la fraccion de la clase sobre la que se invoca el método es equivalente a otra fracción que se pase por parámetro.

Dos fracciones son equivalentes cuando el producto de extremos (numerador de la primera por denominador de la segunda) es igual al producto de medios (denominador de la primera por el numerador de la segunda). Como se menciona en el párrafo anterior, este método recibe como parámetro un objeto de tipo Fraction y devuelve en un boolean el valor true si la fracción a la que se le invoca el método isEquivalente y la que se pasa como parámetro en la invocación son equivalentes.

> public boolean isEquivalente(Fraction f)

De igual manera el programador encargado de llevar a cabo esta mejora deberá realizar el test correspondiente en la clase FractionTest. Una vez haya superado los tests, puede fusionar la rama con develop y hacer un push al repositorio remoto.

**Importante:** Esta clase va a ser modificada por varios programadores, es importante hacer fetch y pull antes de subir vuestro código para evitar problemas a la hora de fusionar el código.

