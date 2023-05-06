# **Mongo DB**
MongoDB es una base de datos NoSQL (no relacional) orientada a documentos, es de código abierto y fue desarrollada por MongoDB Inc. Esta base de datos utiliza una estructura de documentos JSON (JavaScript Object Notation) para almacenar los datos, en lugar de una estructura de tablas relacionales utilizada por las bases de datos SQL tradicionales.

![](https://sg.com.mx/sites/default/files/images/stories/sg43/sg43-tecnologia-basesdedatos-figura1.jpg)

## **¿Dónde utilizar MongoDB?**
Cualquier aplicación que necesite almacenar datos semi estructurados puede usar MongoDB. Aunque las colecciones de MongoDB no necesitan definir une esquema, es importante que diseñemos nuestra aplicación para seguir uno. 

MongoDB es especialmente útil en entornos que requieran escalabilidad. Con sus opciones de replicación y sharding, que son muy sencillas de configurar, se puede conseguir un sistema que escale horizontalmente sin demasiados problemas.

## **¿Cómo instalar MongoDB?**
* ### En MAC OS
 1. Descarga el archivo de instalación de MongoDB Community Server desde el sitio web oficial de MongoDB:
[https://www.mongodb.com/download-center/community](https://www.mongodb.com/download-center/community)
***

 2. Se debe tomar en cuanta la arquitectura del computador al elegir el instalador:
    * Si la arquitectura del chip  es **_INTEL x86-64_**, se debe seleccionar la plataforma macOS.
    * Si la arquitectura es **_ARM 64_** (Chips M1, M2), se debe seleccionar la plataforma macOS ARM 64.
![](https://lamanzanamordida.net/app/uploads-lamanzanamordida.net/2020/12/MacBook-Air-M1-vs-Intel.jpg)
***

 3. Usando la terminal, se crea una carpeta para almacenar los datos de MongoDB. La ruta en dónde colocar la carpeta es a elección.
  ```python
     sudo mkdir -p /mongo/data
  ```
***
 4. Asignamos permiso de lectura y escritura de la carpeta a nuestro usuario:

  ```python
     sudo chown -R `id -un` /mongo/data
  ```
***
 5. Establecemos que el directorio creado, será usado por mongo como la ruta predeterminada de datos
  ```python
     mongod --dbpath /mongo/data
  ```
***
 6. Iniciamos mongo.
  ```python
     mongo
  ```
***


### Bibliografía
