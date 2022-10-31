#  Resultados de configuración y verificación de funcionamiento de la topología 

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

    Switch3(config)#interface range fa0/6-24

    Switch3(config-if-range)#no shutdown

    Switch3(config-if-range)#exit

    Switch3(config)#interface range Gi0/1-2

    Switch3(config-if-range)#no shutdown

    Switch3(config-if-range)#exit

