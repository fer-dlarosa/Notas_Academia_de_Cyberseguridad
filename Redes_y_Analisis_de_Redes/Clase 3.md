## Protocolo TCP/IP

Los protocolos TCP/IP son las reglas basicas con las que operan las redes
[Las Capas del Modelo OSI](Clase%202.md#Las%20Capas%20del%20Modelo%20OSI)

![](Assets/Pasted%20image%2020261202001153.png)

TCP/IP divide solo en 4 Capas: Applicacion, Transport, Internet and Network Access.

### La Capa de Aplicacion
Proporciona una interfaz entre el software por ejemplo un navegador web y la propia red:
Protocolo importantes de la capa de aplicacion:

- **Domain Name System (DNS)**: Proporciona la direccion IP de un sitio web o nombre de dominio para que un host pueda conectarse con el. el IP cambia por el nombre del dominio. DNS permite esa traduccion. Cliente hace pedido de traduccion y Host Responde.

- **Hypertext Transfer Protocol (HTTP)**: Transfiere informacion entre clientes web y servidores web

- **Telnet**: permite a los administradores iniciar sesion en un host desde una ubicacion remota, despues cambio a SSH

- **Simple Mail Transfer Protocol (SMTP)**: **Post Office Protocol (POP3)** e **Internet Message Access Protocol(IMAP)**, facilitan el envio de mensajes de correo electronico entre clientes y servidores.

- **Dynamic Host Configuration Protocol (DHCP)**: asigna direcciones IP a los clientes solicitantes. El Router Asigna IP a los devices conectados.

- **File Transfer Protocol (FTP)**: Facilita la descarga y carga de archivos entre un cliente FTP y un servidor FTP.

- **Simple Network Managment Protocol (SNMP)**: Permite que los sistemas de administracion de red monitorren los dispositivos conectados a la red.

### La Capa de Transporte
Esta capa, utilizando el **Transmision Control Protocol (TCP)**, proporciona un mecanismo para garantizar la entrega de datos a traves de la red.

Admite la recuperacion de errores en la capa de aplicacion mediante el uso de una logica de reconocimiento basica.

Ademas la capa de transporte proporciona **User Datagram Protocol (UDP)**, un protocolo no confiable y sin conexion para enviar datos que no requiere ni necesita recuperacion de errores.

**Diferencia Importante**:

| TCP                                               | UDP                                                        |
| ------------------------------------------------- | ---------------------------------------------------------- |
| Recupera Errores a traves del acuse de recibo ack | No utiliza el acuse de recibo para hacer la re transmision |

#### Caracterisiticas Principales de los Protocolos de Transporte
- Multiplexacion usando Puertos: permite al host receptor elegir la aplicacion correcta en base al puerto destino (Numero de Puerto)
- Control de Flujo usando ventanas: Cantidad de datos que envia el origen antes de recibir un reconocimiento del destino
- Recuperacion de Errores: Proceso de enumeracion y reconocimiento de datos con Secuencia y encabezado
- Establecimiento y Termino de Conexion: Proceso para inicializar numeros de puerto y los campos de secuencia y confirmacion
- Transferencia ordenada de datos y segmentacion de datos: segmentacion de datos para entrega a capas superiores, con los bytes en el mismo orden

#### El Encabezado TCP

TCP proporciona recuperacion de errores, para hacer esto usa mas ancho de banda y mas ciclos que UDP. Para esto TCP usa varios campos en el encabezado

![](Assets/Pasted%20image%2020261202004404.png)

El checksum se puede utilizar para identificar encabezados corruptos.
#### Numeros de Puerto
Los numeros de puerto permiten multiplexar varias aplicaciones en una sola computadora. Por ejemplo un web browser adminte varias pestanas o paginas. Cada vez que una pagina se abre, TCP asigna un numero de puerto de origien diferente y a veces varios numeros de puerto.

TCP asigna el puerto 80 (HTTP) para diferentes sesiones TCP y UDP, los puertos se asignan de manera dinamica desde 1024 al 65535.

Puertos Comunes:

![](Assets/Pasted%20image%2020261202005528.png)

#### Recuperacion de Errores
Los campos de Sequence y Ack en el encabezado TCP rastrean cada byte de la transferencia de datos y aseguran que los bytes faltantes se retransmitan

#### Control de Flujo
El control de flujo se maneja a traves del proceso de Windowing ( [La Capa de Transporte](Clase%202.md#La%20Capa%20de%20Transporte) )
los dispositivos negocian el tamano del window al inciar la conexcion, luego se negocia de manera dinamica el tamano de la ventana (maximo 65,535 bytes)

el tamano se especifica en Windowing del encabezado

#### Establecimiento de la conexcion
Para establecer la Conexion el proceso se inicializan los campos de Sequence, Acknowlegment, SrcPort, DstPort y Window

Aqui Ocurre el Three Way Hand-Shake [La Capa de Transporte](Clase%202.md#La%20Capa%20de%20Transporte)

![](Assets/Pasted%20image%2020261202010225.png)

todo incio de sesion se inicia con un paquete tipo SYN, el paquete. En la imagen pasa lo siguiente

Web Browser -> Envia paquete SYN con Seq Web Browser 200, a Puerto Dest 90, desde puerto Source 1027

Web Server -> Responde con paquetes SYN, ACK, con Seq Web Server 1450, a Dest 1027 (Source del Web Browser) y Source 80 (Destino del Web Browser) y ACK=201. 

el ACK determina si el paquete fue recibido correctamente sumando un uno a la SEQ del paquete anterior. en el primer paquete SYN enviado por el Web Browser tenemos un SEQ=200, en el segundo paso del Web Server al Web Browser el ACK es 201, confrimando que el 200 se recibio de manera adecuado, si esta cadena no funciona de esa manera entonces hay una error en la comunicacion.
**NOTA: en este punto el Web Browser Confirma que el Web Server esta vivo**

Web Browser -> Responde con paquete ACK, con SEQ-201 (confimado con el ACK=200), un ACK=1451 (corroborando SEQ anterior 1450 del Web Browser), usando los mismos puertos

**NOTA: En este Punto el Web Browser Confirma que recibio la senal de vida del Web Server**

#### Terminacion del Conexion
La terminacion de una Conexion se confirma a traves una terminacion de 4 vias que utiliza un indicador final conocido como bit FIN (END)

![](Assets/Pasted%20image%2020261202011336.png)


#### UDP
TCP establece y termina conexiones utilizando los hand shakes, UDP no lo hace por lo que se denomina protoclo sin conexion.

las aplicaciones con UDP cambian perdida de datos (o manejo de errores) por velocidad de transmicion.

Comparacion de encabezado TCP y UDP

![](Assets/Pasted%20image%2020261202011636.png)


### La Capa de Internet
La capa de Internet utiliza el protocolo de Internet (IP) definen direcciones para que cada computadora host pueda tener una direccion IP diferente.

La capa de internet define el proceso de routing par aque el router pueda determinar la mejor ruta para enviar el paquete destino.

#### La Capa de acceso a la red TCP/IP
El protocolo depende de la capa de acceso a la red para entregar paquetes IP a traves de una red fisica. Se necesita una direccion de enlace local para transferir datos de un salto al siguiente.

### Herramientas de TCP/IP

Comandos importantes para capa TCP/IP (windows):

- ipconfig: Sirve para conocer los parametros de configuracion IP de una PC

![](Assets/Pasted%20image%2020261202012440.png)


- ping: prueba conectividad a nivel de capa 3 entre dos dispotivos usando un protocolo echo ICMP

![](Assets/Pasted%20image%2020261202012927.png)

- tracert: enumera cada enrutador en el camino incluido el destino final 

![](Assets/Pasted%20image%2020261202013302.png)

Si hay un problema en capa 3 , tracert nos ayuda a identificarlo

- arp: comando de resolucion de direcciones, da una tabla con las direcciones IP y direccion MAC.

![](Assets/Pasted%20image%2020261202013942.png)

- nslookup: se emplea para conocer su el DNS esta resolviendo correctamente los nombre y las IPs

![](Assets/Pasted%20image%2020261202013848.png)
- 





