# Documentar las configuraciones de todos los dispositivos de red en un archivo .txt (Hint. show running-config) y construya la tabla de direccionamiento de toda la topología de red (ejemplo Tabla 2).

Para ver el archivo .txt de clic [acá](imagenes/p10.txt).


A continuación encontrará cada tabla de direccionamiento de la topología. 

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40"><p class="MsoNormal" style="margin: 0cm; font-size: medium; font-family: Calibri, sans-serif; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><span lang="ES">Tabla 1. Campus<span class="Apple-converted-space"> </span><o:p></o:p></span></p><p class="MsoNormal" style="margin: 0cm; font-size: medium; font-family: Calibri, sans-serif; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><span lang="ES"><o:p> </o:p></span></p><div align="center" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">

Dispositivo | Interfaz | Dirección IP | Máscara de subred
-- | -- | -- | --
PC0 | NIC | DHCP ( VLAN 55) | DHCP
PC1 | NIC | DHCP(VLAN 40) | DHCP
PC2 | NIC | DHCP(VLAN 20) | DHCP
PC3 | NIC | DHCP(VLAN 35) | DHCP
PC4 | NIC | DHCP ( VLAN 55) | DHCP
PC5 | NIC | DHCP(VLAN 40) | DHCP
PC6 | NIC | DHCP(VLAN 20) | DHCP
PC7 | NIC | DHCP(VLAN 35) | DHCP
PC8 | NIC | DHCP ( VLAN 55) | DHCP
PC9 | NIC | DHCP(VLAN 40) | DHCP
PC10 | NIC | DHCP(VLAN 20) | DHCP
PC11 | NIC | DHCP(VLAN 35) | DHCP
Switch1 | VLAN 99 | 191.58.99.2 | 255.255.255.0
Switch2 | VLAN 99 | 191.58.99.3 | 255.255.255.0
Switch3 | VLAN 99 | 191.58.99.4 | 255.255.255.0
Switch4 | VLAN 99 | 191.58.99.5 | 255.255.255.0
Server DHCP Campus | NIC | 191.58.55.2 | 255.255.255.0
R1 | Fa0/1.20Fa0/1.35Fa0/1.40Fa0/1.55Fa0/1.99S0/3/0 | 191.58.20.1191.58.35.1191.58.40.1191.58.55.1191.58.99.1191.58.10.2 | 255.255.255.0255.255.255.0255.255.255.0255.255.255.0255.255.255.0255.255.255.192

</div><p class="MsoNormal" style="margin: 0cm; font-size: medium; font-family: Calibri, sans-serif; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><span lang="ES"><o:p> </o:p></span></p></html>