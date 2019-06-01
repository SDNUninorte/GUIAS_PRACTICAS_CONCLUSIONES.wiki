Para usar mininet lo único que se requiere es tener instalado "Net-tools" el cual es un paquete que contiene una colección de programas que permiten el control de redes en Linux. Hay que tener instalado Git para clonar el repositorio de Github y hacer la instalación de mininet

**Instalación de Net-tools y Git**

* `sudo su`
* `apt-get install net-tools`
* `apt-get update`
* `apt-get install git`
* `apt-get update`

**Instalar mininet**

* `sudo su`
Recomiendo clonar la carpeta de mininet afuera de la carpeta de usuario para no tenerla revuelta con los archivos de la carpeta de usuario.
* `cd ..`
* `git clone git://github.com/mininet/mininet`
* `cd mininet`
* `git tag`

Aparecerán en la terminal todas las versiones disponibles de mininet, la última versión y las versiones más antiguas me presentaron problemas durante la instalación por lo que aconsejo instalar la versión 2.3.0d5 con el siguiente comando, ya que me funcionó sin problemas en las versiones 18.04 y 19.04 de Ubuntu

* `git checkout -b 2.3.0d5 2.3.0d5`
* `cd ..`
* `mininet/util/install.sh -a`

Si no hay ningún problema la instalación debería ser exitosa, solo quedaría actualizar y abrir mininet con el comando `sudo mn`

* `apt-get update`

Una vez que lo intenté instalar en otro equipo me apareció el siguiente error al intentar correr el comando  `mn`:

* `*** Creating network`
* `*** Adding controller`
* `*** Adding hosts:`
* `h1 h2 `
* `*** Adding switches:`
* `ovs-vsctl: unix:/var/run/openvswitch/db.sock: database connection failed (No such file or directory)`
* ``ovs-vsctl exited with code 1``
* `*** Error connecting to ovs-db with ovs-vsctl`
* ``Make sure that Open vSwitch is installed, that ovsdb-server is running, and that``
* ``"ovs-vsctl show" works correctly.``
* `You may wish to try "service openvswitch-switch start".`

Lo solucioné inicializando el Open Virtual Switch con el siguiente comando:

`sudo /usr/share/openvswitch/scripts/ovs-ctl start`



> Publicado por Luis Solís