
# Soportar el protocolo PVRST (Per VLAN Rapid Spanning Tree) y 802.1Q trunking en las LANs.

## Protocolo PVRST:
Para configurar el protocolo Per VLAN Rapid Spanning Tree utilizamos los siguientes comandos en los switches y en los routers:


    sw2(config)#spanning-tree mode rapid-pvst 

    sw2(config)#interface range fastEthernet 0/1-24

    sw2(config-if-range)#spanning-tree link-type point-to-point 

    sw2(config-if-range)#end

    sw2#clear spanning-tree detected-protocols

Y los verificamos con el comando show startup-config, tanto el protocolo PVRST como el 802.1Q

![stprotocol](imagenes/sptr.png)
