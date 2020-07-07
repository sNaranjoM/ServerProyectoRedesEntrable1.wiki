# Descripción del trabajo
Por Steven Naranjo Mora El presente fue elaborado en lenguaje JAVA y utilizando SQL Server como motor  de bases de datos utilizados en el proyecto. El proyecto esta compuesto de dos sub proyectos, la parte servidor y la parte cliente. En este repositorio se aloja la parte servidor. La parte cliente se puede encontrar en el siguiente repositorio https://github.com/sNaranjoM/ClienteProyectoIIRedes

 Se utilizan las librerías: 
1.  sqljdbc41 para la conexión con la bases de datos.  Es externa, por lo cual se requiere de su descarga. El enlace se encuentra en el Readme del proyecto
2.  jdom para la transformar la información a xml y ser enviada  entre cliente servidor. El enlace se encuentra en el Readme del proyecto
3.  java.io para la leer y escribir sobre archivos a la hora de mandarlos por sockets. De dicha libreria se utiliza especialmente BufferedInputStream(new FileInputStream,  BufferedOutputStream, DataOutputStreammm y File. 
4.  java.net para crear un canal de conexión o socket. Se utilizan los objetos ServerSocket y Socket

