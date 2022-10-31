#  Resultados de configuración y verificación de funcionamiento de la topología 


## Verificación de la comunicación entre los usuarios pertenecientes a VLANs diferentes en la red “Campus”.

Para verificarf conexión entre diferentes VLAN, realizamos dos formas. La primera, desde el terminal utilizamos el comando ping desde un PC a otro de una VLAN, de esta manera:

![ping](imagenes/intervlan2.jfif)

La segunda, es una manera más eficiente donde utilizamos la opción de packet tracer "Add simple PDU" desde un PC a otro, de esta manera:

![ping2](imagenes/intervlan.jfif)


## Protocolo PVRST:
Para configar el protocolo Per VLAN Rapid Spanning Tree utilizamos los siguientes comandos en los switches y en los routers:


    sw2(config)#spanning-tree mode rapid-pvst 

    sw2(config)#interface range fastEthernet 0/1-24

    sw2(config-if-range)#spanning-tree link-type point-to-point 

    sw2(config-if-range)#end

    sw2#clear spanning-tree detected-protocols

Y los verificamos con el comando show startup-config
![stprotocol](imagenes/sptr.png)
