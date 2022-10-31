# Las direcciones IP de las interfaces de red de los nodos terminales deben ser configuradas de forma  dinámica utilizando el protocolo DHCP, exceptuando las interfaces seriales de los routers, las cuales se asignan de forma manual. Para las redes “Campus”, Servidores y enlaces WAN, se debe realizar el Subneteo teniendo en cuenta los espacios de direccionamiento presentadas a continuación:
## a. Red “Campus”: 191.58.0.0/16. Considere la información de red de la Tabla 1 y que cada VLAN  requiere 254 clientes.
## b. WAN (enlace serial y Cloud): 12.130.28.0/24.
## c. LAN de servidores: 209.175.108.0/24. Considere que la LAN requiere 30 clientes.
***
Para ver los subneteos clic [acá](https://github.com/brabaez24/ProyectoFinalRedes/wiki/Subneteo).

Primero, configuramos el servidor DHCP del campus con los subneteos correspondientes y hacemos la verificación con PCs pertenecientes a VLANs distintas.

## Configuración
![dhcp1](imagenes/DHCP1.png)

## Verificación
![dhcp1](imagenes/DHCP2.png)
![dhcp1](imagenes/DHCP3.png)
***
Luego, configuramos el servidor DHCP de la oficina con los subneteos correspondientes y hacemos la verificación con el PC admin.

## Configuración
![dhcp1](imagenes/DHCP4.png)

## Verificación

***

Luego, para la casa inteligente configuramos el router ISP para que pueda convertirse en DHCP con los siguientes comandos:

    ISP(config-router)#

    ISP(config-router)#exit

    ISP(config)#ip dhcp pool WAN

    ISP(dhcp-config)#network 12.130.10.66 255.255.255.192

    ISP(dhcp-config)#de

    ISP(dhcp-config)#default-router 12.130.10.65

    ISP(dhcp-config)#dns

    ISP(dhcp-config)#dns-server 209.175.108.3

    ISP(dhcp-config)#exit

Seguido a esto, en el home gateway se configura el DHCP desde el apartado de "Internet".

![dhcp](imagenes/DCHP6.png)

Y podemos realizar la verificación desde el smartphone y el PC.

![dhcp](imagenes/DHCP7.png)
![dhcp](imagenes/DHCP8.png)








 