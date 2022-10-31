Para la topología del proyecto utilizamos como base el laboratorio 4. De allí, agregamos la parte de la oficina y la casa inteligente.

![imagen1](https://user-images.githubusercontent.com/87861344/198889043-d7921845-a958-4593-9a2c-c2423c8d4564.png)

---

Realizamos las conexiones con dos tipos de cables: Copper-Straight Through y Serial DTE (usado usulmente para conexiones WAN).

Seguido a esto, utilizamos el protocolo, el cual es comúnmente utilizado en redes TCP/IP pequeñas y medianas. Este utiliza un algoritmo de vector de distancia para calcular rutas.

El procedimiento que se utilizó fue el siguiente:

-En el router 1, entramos al terminal y colocamos los siguientes comandos:

    - R1#configure terminal

    -  R1(config)#router rip

    - R1(config-router)#network 12.0.0.0

    - R1(config-router)#network 191.58.0.0

    - R1(config-router)#end

Luego, en el router 2:

    - R2#configure terminal

    - R2(config)#router rip

    - R2(config-router)#network 9.0.0.0

    - R2(config-router)#network 192.168.13.0

    - R2(config-router)#network 196.168.208.0

    -  R2(config-router)#end

Y finalmente, el router ISP:

    - R2#configure terminal

    - R2(config)#router rip

    - R2(config-router)#network 9.0.0.0

    - R2(config-router)#network 12.0.0.0

    - R2(config-router)#network 209.175.108.0

    -  R2(config-router)#end
---

Luego, verificamos que el protocolo se haya establecido correctamente con los siguientes comandos:

- show IP protocols

# R1

![r1protocol](imagenes/r1ipprotocol.png)

# R2
![r2protocol](imagenes/r2ipprotocol.png)
 
# ISP
![ISPprotocol](imagenes/ispprotocol.png)

***

Después de hacer todas las configuraciones pudimos verificar que ya había conexión entre los routers, ya que nos aparecían en color verde.

![verificacion](imagenes/verificacion.png)

Lo primero que se realizó fue la configuración inicial de los switches y los routers. Esto con el fin de establecer la seguridad y la identificación de cada uno de llos dispositivos.

Se utilizaron los siguientes comandos por cada uno, teniendo  en cuenta que dependiento el dispositivo cambian algunos datos como el nombre y la línea de terminal virtual, que controlan las conexiones telnet.  

## Guía de comandos
    Switch>enable

    Switch#configure terminal

    Switch(config)#hostname Switch3

    Switch3(config)#line console 0

    Switch3(config-line)#password cisco

    Switch3(config-line)#login

    Switch3(config-line)#exit

    Switch3(config)#line vty 0 15

    Switch3(config-line)#password cisco

    Switch3(config-line)#login

    Switch3(config-line)#exit

    Switch3(config)#banner motd #Buenos Dias Usuario#

    Switch3(config)#enable password cisco

    Switch3(config)#login

    Switch3(config)#exit

# Creación de VLAN

Seguido a esto, creamos la VLAN en la red "Campus" utilizando los siguientes comandos:

    Switch3(config)#vlan 30

    Switch3(config-vlan)#name Tecnologia

    Switch3(config-vlan)#vlan 10

    Switch3(config-vlan)#name Tesoreria

    Switch3(config-vlan)#vlan 15

    Switch3(config-vlan)# name Marketing

    Switch3(config-vlan)#vlan 99

    Switch3(config-vlan)#name vlan99

    Switch3(config-vlan)#exit  
***

## Seleccionar puertos para cada vlan:

Además, seleccionamos los puertos correspondientes teniendo en cuenta la guía y utilizando los siguientes comandos:

    Switch3(config)#interface range fastEthernet0/6-9

    Switch3(config-if-range)#Switchport access vlan 30

    Switch3(config-if-range)#exit

    Switch3(config)#interface range fa0/10-12

    Switch3(config-if-range)#Switchport access vlan 15

    Switch3(config-if-range)#exit

    Switch3(config)#interface range fa0/13-24

    Switch3(config-if-range)#switchport access vlan 10

    Switch3(config-if-range)#exit

    Switch3(config)#interface range fa0/1-5

    Switch3(config-if-range)#switchport access vlan 99

    Switch3(config-if-range)#exit

 ***   

## Configuración de vlan 99 (Nativa):
También se configuró la VLAN nativa con los siguientes comandos, la cual se usa para transportar tráfico sin etiquetar (o tráfico que no usa el 802.1Q tag).


    Switch3(config)#interface vlan 99

    Switch3(config-if)#ip address 10.6.99.4   255.255.255.0

    Switch3(config-if)#exit
***
## No shutdown:
El comando no shutdown abre una interfaz. Este comando debe usarse en el modo de configuración de la interfaz. Es útil para nuevas interfaces y para la resolución de problemas. 

    Switch3(config)#interface range fa0/6-24

    Switch3(config-if-range)#no shutdown

    Switch3(config-if-range)#exit

    Switch3(config)#interface range Gi0/1-2

    Switch3(config-if-range)#no shutdown

    Switch3(config-if-range)#exit

Y para guardar los cambios utilizamos los siguientes comandos:

    Switch3#copy running-config startup-config 

    Destination filename [startup-config]? 

    Building configuration...

    [OK]


Para poder revisar los cambios utilizamos:

    Switch3#Show running-config

![shpwrc](imagenes/showrunningconfig.png)

***
## Encapsulación por VLAN para Router

Es un protocolo con el que conseguimos que los paquetes de una VLAN, "engañen" a los dispositivos para que crean que son de una VLAN distinta, y así alcanzar por ejemplo, la VLAN2 desde la 1, y posteriormente le asignamos la puerta de enlace.

    Router1(config)#Interface fa0/1.10

    Router1(config-if-range)#Encapsulation dot1q 10

    Router1(config-if-range)#Ip address “Dirección”

    Router1(config-if-range)#Exit

    Router1(config-if-range)#Interface fa0/1.15

    Router1(config-if-range)#Encapsulation dot1q 15

    Router1(config-if-range)#Ip address “Dirección”

    Router1(config-if-range)#Exit

    Router1(config-if-range)#Interface fa0/1.30

    Router1(config-if-range)#Encapsulation dot1q 30

    Router1(config-if-range)#Ip address “Dirección”

    Router1(config-if-range)#Exit

    Router1(config-if-range)#Interface fa0/1.99

    Router1(config-if-range)#Encapsulation dot1q 99 native

    Router1(config-if-range)#Ip address “Dirección”

 Esta configuración la podemos verificar con el comando show startup-config:

 ![encapsulamiento](imagenes/encapsula.png)   

