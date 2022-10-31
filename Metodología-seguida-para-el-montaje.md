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
