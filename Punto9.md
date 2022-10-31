# Los PCs de la red “Campus” deben correr un script cliente basado en socket TCP y conectarse con el servidor socket-TCP corriendo en el Servidor Web. El script lo puede desarrollar en el lenguaje de programación de su preferencia y disponible en Cisco Packet Tracer (Hint. Pestaña “Programming”).


Los sockets stream ofrecen un servicio orientado a conexión, donde los datos se transfieren como un flujo continuo, sin encuadrarlos en registros o bloques. Este tipo de socket se basa en el protocolo TCP. Donde mientras uno de los sockets atiende peticiones de conexión (servidor), el otro solicita la conexión (cliente). 

El lenguaje utilizado para este socket fue python y el código fue el siguiente:

    from tcp import *
    from time import *
    from simulation import *

    serverIP = "191.58.55.2"
    serverPort = 1234
    protocolName = "MyProtocol2"
    pduType = "MyPDU2"
    pduColor = 0xff00ff

    client = TCPClient()

    def onTCPConnectionChange(type):
        print("connection to " + client.remoteIP() + " changed to state " + str(type))

    def onTCPReceiveWithPDUInfo(data, pduInfo):
        print("received from " + client.remoteIP() + " with data: " + data)

        # add a msg to pdu info and set it as accepted
        pduInfo.addInMessage("I got some data.")
        pduInfo.setAccepted()

    def main():
        client.onConnectionChange(onTCPConnectionChange)
        client.onReceiveWithPDUInfo(onTCPReceiveWithPDUInfo)

        print(client.connect(serverIP, serverPort))

        count = 0
        while True:
            count += 1
            data = "hello " + str(count)

            # create pdu info, set the fields and add a msg
            pduInfo = PDUInfo(pduColor)
            pduInfo.addOutMessage("I am sending some request data.")
            pduInfo.setOutFormat(protocolName, pduType,
                {"type": "REQUEST", "data": data})
            
            # send it back
            client.sendWithPDUInfo(data, pduInfo)

            sleep(5)

    if __name__ == "__main__":
        main()

## PC
![p1](imagenes/progra1.png)

## Server
![p1](imagenes/progra2.png)        

Además, podemos evidenciar que esta siendo funcional el script con el "True"

![p1](<img width="690" alt="Captura de Pantalla 2022-10-31 a la(s) 1 37 44 a m" src="https://user-images.githubusercontent.com/93276000/198946524-b2b2a0cc-bb86-4836-b2ee-024a8c0c96b2.png">) 