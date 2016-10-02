# Introducción
La sobrecarga de operadores ofrece una notación concisa para manipular objetos. Se pueden sobrecargar la mayoría de operadores usados con objetos de clases- el compilador genera el código apropiado basado en los tipos de los operandos. El trabajo realizado por la sobrecarga de operadores también puede ser realizado con llamadas explicitas a funciones, pero la notación de los operandos es a menudo mas natural.

#Fundamentos de la sobrecarga de operadores 
Se pueden usar operadores con los tipos definidos por el usuario. Pero C++ no permite que nuevos operadores sean creados, solo permite que operadores existente sean sobrecargados de modo que, cuando son usados con objetos tengan significado. La sobrecarga de operadores no es automática, se deben escribir funciones que sobrecarguen el operador para realizar las operaciones deseadas. Un operador es sobrecargado escribiendo la definición de una función miembro no-estática o la de una función no-miembro no-estática, como se haría normalmente, excepto que el nombre de la función, iniciar con la palabra clave **operator** seguido por el símbolo del operador que se quiere sobrecargar. Cuando los operadores son sobrecargados como funciones miembro, las funciones deber ser no-estáticas, porque la función debe ser llamada con el objeto de la clase y operar sobre ese objeto. Para usar un operador sobre un objeto de una clase, se debe definir la función que sobrecargue al operador para esa clase, con tres excepciones:

-El operador de asignación se puede usar con la mayoría de las clases para realizar asignaciones de miembro a miembro de los datos miembro de la clase, la asignación se realiza desde el objeto fuente(en la derecha del operador) al objeto objetivo(en la izquierda del operador). La asignación miembro a miembro es peligrosa para clases con miembros apuntadores(punteros), por lo que se debería sobrecargar explicitamente el aperador de asignación para estas clases.

-El operador de dirección**(&)** retorna un puntero al objeto; este operador también puede ser sobrecargado.

-El operador coma evalúa la expresión de su izquierda, luego la de su derecha, y retorna el valor de la ultima expresión. Este operador también puede ser sobrecargado. 


##Operadores que no pueden ser sobrecargados
La mayoría de los operadores en C++ pueden ser sobrecargados, a excepción de los siguientes:

-El operador punto**(.)**.

-El operador de in-dirección**(*)**.

-El operador de resolución de ámbito**(::)**.

-El operador de decisión ternario**(?:)**.


##Reglas y restricciones de la sobrecarga de operadores

-La precedencia de un operador no puede ser cambiada con la sobrecarga. Sin embargo, se pueden usar los paréntesis para forzar la evaluación de un operador en una expresión. 

-La asociatividad de un operador no puede ser cambiada por sobrecarga. Si un operador se asocia de izquierda a derecha, todas las versiones de ese operador también lo harán.

-No se puede cambiar la "aridad" de un operador(el numero de operandos que toma el operador). Lo operadores sobrecargados unarios permanecen siendo operadores unarios. Los operadores sobrecargado binarios, permanecen siendo operadores binarios. Los operadores &, *, + y - todos tiene versiones unarias y binarias; ambas versiones unarias y binarias pueden ser sobrecargadas por separado. 

-*No se pueden crear nuevos operadores, solo los operadores existente pueden ser sobrecargados*.

-La manera en como un operador trabaja sobre tipos fundamentales no puede ser cambiada con la sobrecarga de operadores.

-Los operadores relacionados como + y += deben ser sobrecargados por separado.

-Cuando se sobrecargan (),[], -> o cualquiera de los operadores de asignación, la función que sobrecarga el operador debe ser declarado como un miembro de la clase. Para todos los demás operadores las funciones que sobrecargan al operador pueden ser funciones miembro o funciones no-miembro. 
