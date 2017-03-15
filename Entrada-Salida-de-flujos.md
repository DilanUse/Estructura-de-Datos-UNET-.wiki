# Introducción

C++ Utiliza la E/S con seguridad de tipos. Cada operación de E/S se ejecuta de una manera sensible al tipo de datos.

Los usuarios pueden especificar como realizar operaciones de E/S para objetos de tipos definidos por el usuario, para lo cual sobrecargan el operador de inserción de flujo (<<) y el operador de extracción de flujo (>>). Esta **extensibilidad** es una de las características mas valiosas de C++.

# Flujos

La forma de E/S en c++ ocurre en forma de **flujos**, que son secuencias de bytes. En las operaciones de entrada, los bytes fluyen de un dispositivo (teclado, unidad de disco, conexión de red, etc.) a la memoria principal. En las operaciones de salida, los bytes fluyen de la memoria principal a un dispositivo (pantalla, impresora, unidad de disco, conexión de red, etc.).

Una aplicación asocia un significado a los bytes. Estos podrían representar caracteres, datos crudos, imágenes de gráficos, voz digital, vídeo digital o cualquier otra información que pueda requerir una aplicación.

C++ proporciona herramientas de E/S de "bajo nivel" y de "alto nivel". Las herramientas de E/S de bajo nivel(**E/S sin formato**) especifican que se deben transferir cierto número de bytes de un dispositivo a la memoria, o de la memoria a un dispositivo. En dichas transferencia, el byte individual es el tema de interés. Dichas transferencia de bajo nivel proporcionan transferencia de alta velocidad y alto volumen, pero no son especialmente convenientes para los programadores.

Por lo general los programadores prefieren una visión de la E/S a un nivel mas alto (**E/S con formato**), en donde los bytes se agrupan en unidades significativas como enteros, números de punto flotante, caracteres, cadenas y tipos definidos por el usuario. Estas herramientas orientadas a los tipos son satisfactorias para la mayoría de las operaciones de E/S, exceptuando el procesamiento de archivos de alto volumen.

## Comparación entre flujos clásicos y flujos estándar
En el pasado, **las bibliotecas de flujos clásicos** de C++ permitían la entrada y salida de objetos char. Como por lo general un char ocupa un byte, sólo se puede representar un conjunto limitado de caracteres (como los del conjunto de caracteres ASCII). Sin embargo, muchos lenguajes utilizan alfabetos que contienen mas caracteres de los que puede representar un solo byte. El conjunto de caracteres ASCII no proporciona estos caracteres; el conjunto de caracteres Unicode si. Unicode es un conjunto de caracteres internacional extenso.

C++ incluye las **bibliotecas de flujo estándar**, que permiten a los des arrolladores crear sistemas capaces de realizar operaciones de E/S con caracteres Unicode. para este propósito C++ incluye un tipo de carácter adicional llamado **wchart_t**, que entre otras cosas puede almacenar caracteres Unicode. el tamaño del tipo wchar_t no esta especificado por el estándar. los nuevos tipos char16_t y char32_t de C++11 para representar caracteres Unicode se agregaron para proporcionar tipos de caracteres con tamaños especificados de manera explicita.

##Encabezados de la biblioteca iostream
La biblioteca iostream de C++ proporciona cientos de herramientas de E/S. Varios encabezados contienen porciones de la interfaz de la biblioteca. 

La mayoria de los programas de C++ incluyen el encabezado \<iostream\>, el cual declara los servicios básicos requeridos para todas las operaciones de E/S de flujos. El encabezado iostream define los objetos cin, cout, cerr y clog, que corresponden al flujo de entrada estándar, el flujo de salida estándar, el flujo de error estándar sin buffer y el flujo de error estándar con buffer, respectivamente.

El encabezado \<iomanip\> declara servicios útiles para realizar E/S con formato, con los denominados **manipuladores de flujos parametrizados**, tales como setw y setprecision.

El encabezado \<fstream\> declara servicios para el procesamiento de archivos.