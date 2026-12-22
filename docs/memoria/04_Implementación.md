## 4. Implementación
## 4.1 Preparación del entorno
La infraestructura fue desplegada sobre un equipo físico dotado de un procesador AMD Ryzen 5 7600X y 32 GB de memoria RAM.
El entorno de virtualización se desplegó sobre un SSD dedicado de 480 GB donde se instaló Proxmox VE.
Adicionalmente se utilizó un disco duro secundario de 500 GB destinado al almacenamiento de copias de seguridad, imágenes ISO y evidencias generadas durante el proyecto.
El sistema operativo principal del equipo (Windows 11) se mantuvo instalado en una unidad NVMe independiente de 1 TB, garantizando la separación entre el entorno de trabajo habitual y el laboratorio de virtualización.
## 4.2 Instalación de Proxmox VE
- Descarga de ISO.
- Creación del USB arrancable.
- Instalación.
- Configuración IP inicial.
- Acceso web:



- Conecto con el servidor Proxmox VE a través de mi portátil a través del navegador. Todo esto después de haber descargado la ISO de Proxmox VE
  y la creación de un USB arranca-ble con balenaEtcher programa para crear autoarrancable de proxmox VE, luego instalo, configuro varias pasos e inicio el acceso. 


  https://192.168.1.45:8006/
  <img width="1911" height="1071" alt="imagen" src="https://github.com/user-attachments/assets/8a3595b1-9354-40cd-bbf9-ea09aab6cabc" />
  
  - Me logueo con el usuario y contraseña, muestro como queda el data center de proxmox en su ventana inicial.
  
  <img width="1919" height="1071" alt="imagen" src="https://github.com/user-attachments/assets/e1158024-4a45-43b7-ba99-875af8fa19d6" />

   - En el servidor donde instale Proxmox VE. Muestro los discos enmarcados en rojo con los que voy a trabajar.
  
   <img width="1919" height="1079" alt="imagen" src="https://github.com/user-attachments/assets/e990bf66-493e-43b1-a1ce-e6feaf296050" />

   - Después de instalar proxmox, lo actualizo con apt update
     <img width="1919" height="1073" alt="imagen" src="https://github.com/user-attachments/assets/d5a5a4cc-52c5-4c52-94d2-7a708475a0b0" />
   - Termina la instalación de actualización 
   <img width="1901" height="1075" alt="imagen" src="https://github.com/user-attachments/assets/23cdabba-6938-4341-939b-d40a7b0aad94" />
   
  ## 4.3.1 Configuración del almacenamiento
  
  - Tras la instalación de Proxmox VE se procedió a la configuración del sistema de almacenamiento que dará soporte a las máquinas virtuales y a los recursos necesarios para el desarrollo de la infraestructura.

  - El entorno de virtualización se ha desplegado utilizando dos unidades de almacenamiento independientes:

  - Un SSD de 480 GB destinado a la instalación de Proxmox VE y al almacenamiento principal de las máquinas virtuales.
  - Un disco duro mecánico de 500 GB destinado al almacenamiento secundario para copias de seguridad, imágenes ISO, plantillas y recursos auxiliares.
  -  El sistema operativo principal del equipo, Windows 11, permanece instalado en una unidad NVMe independiente de 1 TB, manteniéndose aislado del entorno de virtualización para evitar interferencias entre ambos sistemas.

 - La configuración del almacenamiento se ha realizado siguiendo una estrategia de separación entre rendimiento y capacidad. El SSD proporciona un acceso rápido a las máquinas virtuales críticas, mientras que el disco duro secundario permite almacenar copias de seguridad y otros recursos sin consumir espacio en la unidad principal.

 - La distribución prevista del almacenamiento es la siguiente:

 - Almacenamiento	Uso principal
 - SSD 480 GB	Proxmox VE, Windows Server, Linux Server, pfSense y GNS3
 - HDD 500 GB	Copias de seguridad, imágenes ISO, plantillas y evidencias del proyecto
 - NVMe 1 TB	Sistema Windows 11 (uso independiente del laboratorio)
 - Esta configuración permite optimizar el rendimiento de la plataforma de virtualización y facilita la gestión de las copias de seguridad y la recuperación ante incidencias.
  
   
  ## 4.3.2 Configuración de red
  - Tras la instalación de Proxmox VE se verificó la configuración de red creada automáticamente durante el proceso de instalación.

  - La plataforma configuró el bridge virtual vmbr0 utilizando la interfaz física principal nic0.

  - La dirección IP asignada al servidor Proxmox fue 192.168.1.45/24, permitiendo el acceso a la interfaz de administración web desde la red local.

  - Este bridge actúa como punto de conexión entre las máquinas virtuales y la red física, permitiendo que los diferentes servicios desplegados dispongan de conectividad y acceso a Internet.
    
  ## 4.4 Implementación del entorno GNS3

  - Con el fin de validar la infraestructura diseñada en fases anteriores, se desplegó una máquina virtual Ubuntu Server sobre Proxmox VE, destinada a ejecutar el servicio GNS3 Server.

  - Esta plataforma permitió construir laboratorios virtuales para verificar la conectividad entre VLANs, las políticas de seguridad implementadas en pfSense y el funcionamiento general de la infraestructura antes de su despliegue definitivo.
  - Descargo Ubuntu Server 24.04.3-live-server-amd64.iso
   <img width="1450" height="204" alt="imagen" src="https://github.com/user-attachments/assets/422d6265-732d-4ce9-b697-c0bd62370247" />
  - Subo la imagen a Proxmox para la posterior creación de la máquina virtual para la implementación de GNS3 Server.
    <img width="1901" height="1079" alt="imagen" src="https://github.com/user-attachments/assets/f9865e16-777e-49a1-990c-9928e0746be5" />
  - Tarea ok, como resultado de la subida de la imagen.
    <img width="1919" height="1074" alt="imagen" src="https://github.com/user-attachments/assets/8a339988-adbc-45c3-a5b4-ede8dc01551a" />
  - Configuro el asistente con los valores necesarios para la máquina virtual.
    <img width="1919" height="1073" alt="imagen" src="https://github.com/user-attachments/assets/93876586-39f8-4bd5-9fc7-5f294eac748e" />
  - Se desplegó una máquina virtual Ubuntu Server 24.04 LTS destinada a alojar GNS3 Server. Durante la instalación se configuró un disco virtual de 40 GB        utilizando almacenamiento SSD gestionado por Proxmox VE, garantizando un rendimiento adecuado para las tareas de simulación de red. USUARIO = diego
   CONTRASEÑA usuario26
    <img width="1915" height="1076" alt="imagen" src="https://github.com/user-attachments/assets/eabff135-3eb5-47fd-aabf-d62c9e7e3ad8" />

  - Realizo captura de pantalla completa de la instalación y realizo actualización con apt update a continuación.
    <img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/99cfe616-c8b4-4750-9471-0c2af4fbf3f2" />
  - Y apt upgrade -y
    <img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/df4227db-8c59-4b75-909b-2c2cabe20abc" />
  - Se desplegó una máquina virtual Ubuntu Server 24.04.5 LTS sobre la plataforma Proxmox VE.

    Posteriormente se incorporó el repositorio oficial de GNS3 y se instaló GNS3 Server versión 2.2.61, permitiendo la creación de laboratorios de               simulación para validar la infraestructura diseñada durante las fases previas del proyecto.

    La máquina virtual obtuvo conectividad mediante el bridge vmbr0 de Proxmox y recibió una dirección IP dentro de la red local para permitir la                administración remota y la conexión desde el cliente GNS3.
    <img width="1913" height="1076" alt="imagen" src="https://github.com/user-attachments/assets/bcc87a1e-554a-4f27-87bd-6a660fbfa71c" />

   - Se desplegó una máquina virtual Ubuntu Server 24.04.5 LTS sobre Proxmox VE. En dicha máquina se instaló GNS3 Server 2.2.61, configurándose para aceptar      conexiones remotas a través del puerto TCP 3080.

     Posteriormente se instaló GNS3 Desktop en un equipo cliente Windows 10 y se configuró para utilizar el servidor remoto desplegado en Proxmox VE. Esta        arquitectura permite centralizar la ejecución de los laboratorios y optimizar el uso de los recursos hardware disponibles
     <img width="1907" height="1075" alt="imagen" src="https://github.com/user-attachments/assets/52f25163-5529-4087-a136-2ae87529a35c" />
     

## 4.5 Implementación inicial del firewall pfSense
Para implementar la seguridad perimetral de la infraestructura corporativa de TechMarbella Solutions S.L., se ha desplegado pfSense Community Edition 2.9.2 mediante la plataforma de simulación GNS3.
El firewall se ejecuta mediante QEMU en el servidor GNS3 alojado en una máquina virtual Ubuntu Server dentro de Proxmox VE.
Durante la instalación se realizaron las siguientes operaciones:

- Importación de la appliance de pfSense en GNS3.
- Configuración de los recursos de la máquina virtual.
- Instalación de pfSense CE 2.9.2.
- Configuración de la interfaz WAN mediante DHCP.
- Configuración de la interfaz LAN con dirección 192.168.100.1/24.
- Activación del servicio DHCP para los equipos de la red interna.
- Verificación del arranque correcto del firewall.
La interfaz WAN obtuvo la dirección 192.168.122.206/24 mediante el nodo NAT de GNS3.
La instalación finalizó correctamente y se comprobó el funcionamiento inicial del sistema mediante su consola de administración.
En las siguientes fases se realizarán las pruebas de conectividad, la configuración de las VLAN corporativas, las políticas de seguridad y los mecanismos de alta disponibilidad previstos en el diseño.

Muestro capturas realizadas en GNS3 de topología inicial con nat1 de la WAN  y pfsense.
<img width="1918" height="1079" alt="imagen" src="https://github.com/user-attachments/assets/52bc9aa6-02bc-45d1-8ebc-456b02e805fe" />
Configuración QUEMU de PfSense.
<img width="1919" height="1071" alt="imagen" src="https://github.com/user-attachments/assets/b60f43f5-7585-4c18-8538-b57f4ed195e0" />
Consola e interfaces wan y lan configuradas en PfSense.
<img width="1919" height="1079" alt="imagen" src="https://github.com/user-attachments/assets/b116eda3-af7e-4e8a-844e-a77e3f850127" />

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

![Prueba de conectividad a Internet](../imagenes/pruebas_pfsense/prueba-conectividad-internet-pfsense(2).jpg)

#### Resolución DNS

Se comprobó correctamente la resolución del dominio google.com.

![Prueba de resolución DNS](../imagenes/pruebas_pfsense/pruebas_dns.jpg)



    
 
 
  

  

    


  



   
   

