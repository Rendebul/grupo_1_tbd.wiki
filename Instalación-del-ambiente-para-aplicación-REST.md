# 1. Instalación de MySQL

* Descargar [Mysql Server](http://dev.mysql.com/downloads/mysql/), seguir las instrucciones de instalación y asegurarse de conocer la contraseña del usuario “root”.
* Descargar e instalar [Mysql Workbench](https://www.mysql.com/products/workbench/) y configurar una conexion al Mysql Server Local.
* Descargar e instalar la base de datos relacional de este [repositorio](https://github.com/Rendebul/grupo_1_tbd/blob/master/Dump20161104.sql), copiando y añadiendo el script SQL en MySQL Workbench.

(NOTA: Si no pueden ejecutar mysql en la línea de comandos asegurarse que la carpeta bin de mysql este exportada en las variables del PATH.)

`MYSQL_HOME=/usr/local/mysql-5.6.27-osx10.8-x86_64`  
`export PATH=$PATH:$MYSQL_HOME/bin`

# 2. Instalación de JDK 8

* [Descargar JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) y descomprimir en la ubicación de su preferencia.
* Configurar la variable `JAVA_HOME=path` de instalación y exportar la carpeta “bin” en el path, como por ejemplo:

`JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_31.jdk/Contents/Home`  
`export PATH=$PATH:$JAVA_HOME/bin`  
`export JAVA_HOME=$JAVA_HOME`

* Ejecutar `javac -version` en la terminal para asegurarse de que la instalación sea correcta.

# 3. Instalación de Gradle

* [Descargar](http://gradle.org/gradle-download/) y descomprimir en la ubicación de su preferencia.
* Configurar la variable GRADLE_HOME=path de instalación y exportar la carpeta “bin” en el path, como por ejemplo:

`GRADLE_HOME=/Users/rvasquez/Library/gradle-2.0`  
`export PATH=$PATH:$GRADLE_HOME/bin`

* Ejecutar `gradle -version` en la terminal para asegurarse que la instalación sea correcta.

# 4. Instalación de Maven

* [Descargar](https://maven.apache.org/download.cgi) y descomprimir en la ubicación de su preferencia.
* Configurar la variable MAVEN_HOME=path de instalación y exportar la carpeta “bin” en el path, como por ejemplo:

`MAVEN_HOME=/Users/rvasquez/Library/apache-maven-3.2.5`  
`export PATH=$PATH:$MAVEN_HOME/bin`

* Ejecutar “mvn -version” en la terminal para asegurarse que la instalación sea correcta.

# 5. Instalación de Glassfish

* [Descargar](https://glassfish.java.net/download-archive.html) y descomprimir en la ubicación de su preferencia.
* Configurar la variable de entorno GLASSFISH_HOME y exportar la carpeta “bin” en el PATH, como por ejemplo:

`GLASSFISH_HOME=/Users/rvasquez/Library/glassfish4/glassfish`  
`export PATH=$PATH:$GLASSFISH_HOME/bin`

* Descargar y copiar el JDBC Connector [“Mysql JDBC Connector Platform Independent”](http://dev.mysql.com/downloads/connector/j/) que es el “mysql-connector-java-5.1.x.jar” en `$GLASSFISH_HOME/lib`
* Ejecutar el comando “asadmin start-domain” (si se está en windows, iniciar la consola con permisos de administrador)
* Entrar a localhost:4848 para entrar a la consola de administración.

# 6. Instalación de Neo4J

* Ingresar a la [página de descargas](https://neo4j.com/download/community-edition/) y descargar el archivo correspondiente a su sistema operativo.