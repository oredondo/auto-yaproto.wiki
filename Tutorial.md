# **Este es el tutorial de Auto-Yaproto**

Primero de todo deberemos seguir las instrucciones para tener todo instalado:

**[Instrucciones de instalación](https://github.com/oredondo/auto-yaproto/blob/master/README.md)**

## **Creación del mapa de red**

- Entramos en la [web](http://127.0.0.1:5000), ahí lo primero que vemos es un mapa de red predefinido que podemos usar o rehacer.

![Panatalla de Inicio](/imagenes/inicio.png)

- Podemos mover los nodos en la web a nuestro antojo para poder visualizarlo de la mejor manera posible.
- Podemos agregar los nodos que queramos pulsando el botón *Nodes*

![Nodes](/imagenes/nodes.png)

- Podemos agregar el nombre del nodo, y la red a la que pertenece (nueva o existente) puslando *Add*.
- También podemos borrar nodos existentes introduciendo su nombre y pulsando *Delete*.
- Para agregar Routers utilizaremos el boton *Routers*, ahí también podremos borrarlos.

![Routers](/imagenes/router.png)

- Una vez creado el nodo o router que queramos tenemos que unirlos unos a otros, mediante el botón *Edges* aquí unimos routers con nets o entre routers.

![Edges](/imagenes/edges.png)

- Ya tendremos nuestro mapa de red.

![Mapas2](/imagenes/mapa2.png)

- Podremos consultar como sera la configuración de red antes de desplegar el laboratorio pulsando *Info Network*.

![Infonetwork](/imagenes/infonetwork.png)

## **Deploy**

- Una vez creado el mapa de red y comprobada que la información de la red es la correcta podemos desplegar el laboratorio.
- Para desplegar el laboratorio pulsaremos *Deploy*
- Una vez pulsado veremos el log de como se empiezan a desplegar.

![deploy](/imagenes/deploy.png)

- Una vez el log haya finalizado ya tendremos todas las instancias desplegadas.

## **Interacutar con las instancias**

- Si pulsamos sobre una instancia se abrirá una ventana con el terminal para interactuar con ellas, se habrá creado un usuario de consulta llamado *user* y con contraseña *temporal* .

![terminal](/imagenes/terminal.png)

- Podremos ejecutar el protocolo RIPv2 pulsando el botón *Rip*.

![rip](/imagenes/rip.png)

- Ahí podremos elegir a que se suscribirá el log, en función de lo que el usuario vea necesario y podremos seleccionar los log de que instancias querremos ver. Se abrirá una ventana en la que veremos el log.

![mqtt](/imagenes/mqtt.png)

## **Destroy**

- Por ultimo para liberar los recursos podremos destruir todo lo creado gracias al botón *Destroy*.

![destroy](/imagenes/destroy.png)
