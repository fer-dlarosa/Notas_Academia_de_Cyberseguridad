## El Modelo OSI


El Modelo OSI es una Sistema de Referencia de Interconexion de Sistemas Abiertos (Open System Interconnection)

El Modelo OSI esta basado en Capas. las capas ayudan a dividir un problema en problemas mas pequenos, que despues puedes comunicarse. Divide y venceras.

El Modelo OSI solo es un modelo de referencia.

**Capa**: es una agrupacion logica de procesos

Cuando un Sistema de Comunicacion se disena de base al modelo OSI se denomina **arquitectura de Capas**.

Tener Capas ayuda al desarrollo para comprender que tipos de funciones deben realizarse en cualquier Capa. Si se desarrolla un protocolo para una capa solo debes preocuparte por esa capa en especifico. Otra capa se ataca con otro protocolo.

el modelo OSI evita que los cambios de una capa afecten a otra capa.

## Las Capas del Modelo OSI

El Modelo OSI tiene 7 capas, que podemos dividir en dos grupos:
- Las primeras 3 Capas Comunican al Usuario con el Dispositivo
- Las ultimas 4 Capas definen como se transmiten los datos de un lugar a otro

![](Assets/Pasted%20image%2020261201001245.png)


Adicionalmente, en las capas inferiores tambien tenemos la tarea de reconstruir un flujo de datos desde un host de transmicion a la aplicacion de un host destino.

### La Capa de Aplicacion
Es la capa mas cercana al usuario y proporciona la interconectividad de este con la red:
- Provee servicio al software instalado en un dispositivo
- brinda los protocolos necesarios para la comunicacion
- hace uso del modelo cliente-servidor (inicio de solicitud - cliente, receptor - servidor)

### La Capa de Presentacion
- Es responsable de definir como se transmite y presenta la informacion al usuario en la interfaz
- define como la capa de aplicacion transmite y utiliza varias formas de informacion de texto, graficos, multimedia

### La Capa de Sesion
- Es responsabble de iniciar la configuracion y desconexion de las conexiones
- debe determinar si los datos permanecen locales o deben enviarse de componentes remotos
- Para establecer o interrumpir conexciones debe comunicarse con la capa de transporte

### La Capa de Transporte
La capa de transporte comienza a aplicar y definir las funciones a nivel de red:
- se encarga de procesos como:
	- Control de flujo
	- Comunicacion Orientada a la Conexion
	- Windowing
	- Acuse de recibido

#### Control de Flujo
El control de flujo garantiza la integridad de datos y permite transporte confiable entre sistemas. Control de Flujo = Velocidad.
Evita que los buffers del host receptor se desborden y haya perdida de datos.
DoS [Introduccion a la Seguridad de Red](Clase%201.md#Introduccion%20a%20la%20Seguridad%20de%20Red) -> si mando muchas peticiones puedes desbordar un buffer y empiezas a rechar peticiones legitimas.

los protocolos involucrados aseguran que se lograra lo siguiente:
- Para los segmentos entregados se envia un acuse de recibo al remitente al momento de su recepcion.
- Todos los segmentos sin acuse de recibido se retransmiten.
- Los segmentos se vuelven a secuencias en su orden correcto al llegar a su destino.
- Se mantiene un flujo de datos manejable para evitar congestion, sobrecarga y perdida de datos.

#### Comunicacion Orientada a la Conexion
para que exista la conexion el transmisor deb establecer una sesion con el dispositivo remoto.

La sesion establecida se denomia como Three Way Handshake

#### Windowing
La Cantidad de segmentos de datos que el transmisor puede enviar sin recibir un acuse de recibo se denomina ventana.

las ventanas se utilizan para controlas la cantidad de segmentos de datos pendientes y no reconocidos

Por ejemplo puedo mandar Tres paquetes de datos y solo recibir un acuse de recibido. Depende de la red

#### Acuse recibido (ack)
Notifica que el paquete de datos o los paquetes de datos fueron recibidos.

### La Capa de Red
La capa de red administra el direccionesmiento (logico, es decir es programable).
- Rastrea la ubicacion de los dispositivos de red y determina la mejor manera de mover los datos.
- Transporta el trafico entre dispositivos que no estan conectados localmente.
- Utiliza dos tipos de paquetes:
	- Paquetes de Datos: Transporta datos de usuarios a traves de la internetwork
	- Paquetes de Actualizacion de Ruta (Routing): Actualiza los datos de los dispositivos conectados a la red
- Dispotivos de Red Comunes: Router
- Funciones de Router:
	- No reenvian ningn de paquete de transmicion o multicast
	- usan direccion logica en un encabezado de capa de red para determinar el siguiente router de salto al que reenviar los paquetes
	- los router puedes usar listas de acceso para controlar la seguridad de los tipos de paquetes que pueden entrar o salir

### La Capa de Datos
La capa de datos proporciona direcciones fisicas o de Hardware (MAC)
- define como un componente de red accede a los medios a los que esta conectado
- define el tipo de trama y el metodo de transmicion de los medios
- detecta errores y detecta tramas malas, pero no correcion de errores (sobre todo en Inalambrico)
- la capa de Datos se divide en dos subcapas:
	- Control de enlace Logico (LLC): identifica el protocolo aplicado en capa 2 y convierte el paquete en una trama - las tramas son 0 y 1
	- Control de acceso al medio (MAC): Agrega direcciones fisicas del origen y destino de la comunicacion.
- Los Dispositivos de Capa 2 son Switches y Bridges

### La Capa Fisica
Conecta directamente los medios para realizar envio de datos:
- Identifica Componentes fisicos - cables
- Codifica - Transforma datos en bits
- tiene funcion de senalizacion - como represntas bits en medio fisicos (0 y1 a corriente electrica)
- Los dispotivos de esta capa son los Hubs (como las USB)

### Para Recordar el Modelo OSI
"**P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way"
Phyisical, Data, Network, Transport, Session, Presentation, Application

### Comunicacion en la Red
Cuando la informacion para de capas superiores a inferiores, cada capa agrega mas informacion a los datos originales, como los encabezados y avanzes este proceso se llama **encapsulacion**

PDU (Protocol Data Unit):  Sirve para describir datos y su encabezados

![](Assets/Pasted%20image%2020261201010324.png)

Proceso de Encapsulacion por Capa

![](Assets/Pasted%20image%2020261201010437.png)