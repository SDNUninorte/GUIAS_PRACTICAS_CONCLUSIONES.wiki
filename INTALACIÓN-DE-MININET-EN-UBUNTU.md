Para usar mininet lo único que se requiere es tener instalado "Net-tools" el cual es un paquete que contiene una colección de programas que permiten el control de redes en linux.

**Instalación de Net-tools**

* `sudo su`
* `apt-install net-toolsapt-get update`

**Instalar mininet**

* `sudo su`
* `git clone git://github.com/mininet/mininetcd `
* `mininetgit tag`

Aparecerán en la terminal todas las versiones disponibles de mininet, la última versión y las versiones más antiguas me presentaron problemas durante la instalación por lo que aconsejo instalar la versión 2.3.0d5 con el siguiente comando, ya que me funcionó sin problemas en las versiones 18.04 y 19.04 de Ubuntu

* `git checkout -b 2.3.0d5 2.3.0d5`
* `cd ..`
* m`ininet/util/install.sh`

Si no hay ningún problema la instalación debería ser exitosa, solo quedaría actualizar y abrir mininet con el comando "mn"

* `apt-get update`

> Publicado por Luis Solís