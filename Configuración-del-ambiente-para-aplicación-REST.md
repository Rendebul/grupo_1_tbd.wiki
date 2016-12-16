# 1. Configuración de recursos en Glassfish.

* Teniendo lista la base de datos en MySql Workbench y haber inicializado el servicio con el comando `asadmin start-domain`, se abre Glassfish en `localhost:4848` y se abre Resources>JDBC>JDBC Connection Pools.

* Se crea un nuevo Connection pool, con los siguientes datos, y se le da a continuar.

![new_pool](https://i.imgur.com/eyORY5u.png)
* Se baja hasta encontrar las propiedades del pool, y se completa con los siguientes datos. Luego se le da a finish.

![properties_pool](https://i.imgur.com/R4mC4EL.png)
* Para poder probar la conexión, se le da a Ping, y si resulta exitosa, se puede continuar.

![ping](https://i.imgur.com/FTKZjri.png)
* Se abre Resources>JDBC>JDBC Resources y se crea un nuevo recurso con los siguientes datos y se le da a OK.

![resource](https://i.imgur.com/nR0e0OV.png)