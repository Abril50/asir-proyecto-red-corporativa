### Pruebas de conectividad de pfSense

Se han realizado pruebas de conectividad utilizando un equipo
VPCS conectado a la interfaz LAN del firewall pfSense.

#### Topología del laboratorio

![Topología del laboratorio pfSense](../imagenes/pruebas_pfsense/topologia-pfsense.jpg)

#### Comprobación DHCP

El equipo recibió automáticamente la dirección 192.168.100.100/24.

![Prueba DHCP y conectividad LAN](../imagenes/pruebas_pfsense/prueba-dhcp-conectividad-lan.jpg)

#### Conectividad LAN e Internet

Se verificó la comunicación con la puerta de enlace
192.168.100.1 y con la dirección pública 8.8.8.8.

![Prueba de conectividad a Internet](../imagenes/pruebas_pfsense/prueba-conectividad-internet-pfsense.jpg)

#### Resolución DNS

Se comprobó correctamente la resolución del dominio google.com.

![Prueba de resolución DNS](../imagenes/pruebas_pfsense/pruebas_dns.jpg)

