# Introducción

C++ Utiliza la E/S con seguridad de tipos. Cada operación de E/S se ejecuta de una manera sensible al tipo de datos.

Los usuarios pueden especificar como realizar operaciones de E/S para objetos de tipos definidos por el usuario, para lo cual sobrecargan el operador de inserción de flujo (<<) y el operador de extracción de flujo (>>). Esta **extensibilidad** es una de las características mas valiosas de C++.

# Flujos

La forma de E/S en c++ ocurre en forma de **flujos**, que son secuencias de bytes. En las operaciones de entrada, los bytes fluyen de un dispositivo (teclado, unidad de disco, conexión de red, etc.) a la memoria principal. En las operaciones de salida, los bytes fluyen de la memoria principal a un dispositivo (pantalla, impresora, unidad de disco, conexión de red, etc.).

Una aplicación asocia un significado a los bytes. Estos podrían representar caracteres, datos crudos, imágenes de gráficos, voz digital, vídeo digital o cualquier otra información que pueda requerir una aplicación.

C++ proporciona herramientas de E/S de "bajo nivel" y de "alto nivel". Las herramientas de E/S de bajo nivel(E/S sin formato) especifican que se deben transferir cierto número de bytes de un dispositivo a la memoria, o de la memoria a un dispositivo. En dichas transferencia, el byte individual es el tema de interés. Dichas transferencia de bajo nivel proporcionan transferencia de alta velocidad y alto volumen, pero no son especialmente convenientes para los programadores.

Por lo general los programadores prefieren una visión de la E/S a un nivel mas alto (E/S con formato), en donde los bytes se agrupan en unidades significativas como enteros, números de punto flotante, caracteres, cadenas y tipos definidos por el usuario. Estas herramientas orientadas a los tipos son satisfactorias para la mayoría de las operaciones de E/S, exceptuando el procesamiento de archivos de alto volumen.