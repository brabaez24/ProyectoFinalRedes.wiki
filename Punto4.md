# Soportar el enrutamiento RIPv2 en las interfaces de routers requeridos.

Para realizar la configuración del enrutamiento RIPv2 utilizamos los siguientes comandos:

    Router(config)#router rip

    Router(config-router)# version 2

    Router(config-router)# network 192.168.13.0

 Y los podemos verificar con los comandos show startup-config ó show ip protocols.

 ![prueba1](imagenes/ripv2.png)
 ***
 
 ![prueba1](imagenes/ripv22.png)   