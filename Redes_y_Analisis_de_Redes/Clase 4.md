
## Direccionamiento IP

La direccion TCP/IP es un identificador numerico, logico y jerarquico de una interfaz en la red un dispositivo que utilize el protocolo IP.

Existen dos tipos de direccionamiento TCP/IP:
IPV4
IPV6
Para resolver el problema de los IPV4 se utilizo un protocolo llamado NAT

Las direcciones IPV4 tiene una longitud de 32 bits, y se dividen en 4 bytes (llamados octetos) separados por un punto decimal

![](Assets/Pasted%20image%2020261204001309.png)

Las Clases de Red por su diseno original se dividen en las siguientes clases:

- Clase A, B y C se usan para hosts de red
- Clase D se usan para multidifusion
- Clase E se usa para investigacion

### La Clase A

en la clase A se utilizan los primero 8 bits como identificador de red y los otros 24 bits como identificador del host. Siempre comienzan con un 0. 

En la clase A el rango va de 1 a 127

![](Assets/Pasted%20image%2020261204003731.png)

Cualquier Red que empieze con esos rangos en automatico es clase A

### La Clase B

La clase B utiliza 16 bits como identificador de Red y los otros 16 como identificador de host.
Siempre empiezan con 1 0

El rango del primer octeto es del 128 al 191

![](Assets/Pasted%20image%2020261204004325.png)

### La Clase C

La Clase C utiliza 24 bits como identificador de red y los otros 8 como identificador de host
Siempre empieza con 1 1 0

El rango del primer octetos es de 192 a 223

![](Assets/Pasted%20image%2020261204004511.png)

### La Clase D y la Clase E

La Clase D comienza con 1 1 1 0
La Clase E comienda con 1 1 1 1

La Clase D tiene un rango en primer octeto de 224 a 239
La Clase E tiene un rango en primer octeto de 240 a 255

![](Assets/Pasted%20image%2020261204005316.png)

![](Assets/Pasted%20image%2020261204005332.png)

## Subnets

Cuando se trata de direcciones de una direccion IP cada direccion tiene tres componentes:

- Componente de Red
- Componente host
- una mascara de subred

La Mascara de subred (subnet Mask) sirve para diferenciar una direccion de red de las direcciones de host y de broadcast. y tiene una longitud de 32 bits

Cada clase de red tiene un submascara de red predeterminada

Clase A = 255.0.0.0
Clase B = 255.255.0.0
Clase C = 255.255.255.0

![](Assets/Pasted%20image%2020261204010814.png)

![](Assets/Pasted%20image%2020261204010939.png)

![](Assets/Pasted%20image%2020261204010958.png)


## Ejercicio 1 en Packet Tracer

**Problema:** 

Disene una Red local de tipo C, Considerando lo siguiente:
- Usar una Mascara de Red Predeterminada para ese Tipo de Red
- Elija un Identificador de Red
- Implementar el siguiente equipo de red:
	- Un switch 2960 como dispositivo Central
	- Conectar 4 PCs
	- Asignar direccioines IP necesarias
	- Comprobar Comunicacion

**Solucion:**

Para una Red Clase C sabemos que el rango del primer octato comienza con 192 y sabemos que las Redes Clase C utilizan 24 bits como identificador de Red y el resto como identificador de host.

Por lo tanto podemos elegir para empear la red 192.0.0.0/24. Siendo esta nuestra Red podemos asignar las siguientes Direcciones IP

| **Dispositivo**      | **Direecion IP** | **Submascara** |
| -------------------- | ---------------- | -------------- |
| Identificador de Red | 192.0.0.0        | 255.255.255.0  |
| PC1                  | 192.0.0.2        | 255.255.255.0  |
| PC2                  | 192.0.0.3        | 255.255.255.0  |
| PC3                  | 192.0.0.4        | 255.255.255.0  |
| PC4                  | 192.0.0.5        | 255.255.255.0  |
**NOTA:** la direccion 192.0.0.1 normalmente esta reservada para el router

**Implementacion en Packet Tracer**

Paso 1 -  Seleccionamos el icono de switch y buscamos el icono para el switch 2960, lo arragastramos y lo soltamos en el canvas

![](Assets/Pasted%20image%2020261205000410.png)

Paso 2 - Seleccionamos el Icono de End Devices, y Seleccionamos PC. podemos arrastrarlas y colocarlas en Canvas

![](Assets/Pasted%20image%2020261205000629.png)

Paso 3 - Ahora tenemos que Conectar las PC a los Switch, para esto necesitamos utilizar el tipo de cable adeacuado para estructurar la conexion. en este caso vamos a selecciona el cable Copper- Straight, para generar la conexion una vez selecionado el cable, seleccionamos una PC, aqui nos preguntara que interfaz usar. En este caso seleccionamos la Interfaz de Ethernet y jalamos la conexion al switch, en el switch tenemos que especificar a que puerto del switch vamos a generar la conexion

Seleccion del cable

![](Assets/Pasted%20image%2020261205001313.png)

Seleccion de Interfaz en la PC

![](Assets/Pasted%20image%2020261205001518.png)

Seleccion del Puerto en el Switch

![386](Assets/Pasted%20image%2020261205001615.png)

Conexion Completa

![](Assets/Pasted%20image%2020261205001640.png)

Paso 4 - Repetimos la Conexion con todas las demas PC

![](Assets/Pasted%20image%2020261205001755.png)

Paso 5 - Una vez que todas los componentes esten fisicamente conectados, tenemos que hacer la configuracion IP de cada una de las PC.

Para hacer la conifguracion de una direccion IP, primer hacemos doble click en cualquier PC. Una vez dentro de la vista de la PC seleccionamos el tab Desktop, y buscamos la aplicacion llamada IP Configuration

![409](Assets/Pasted%20image%2020261205002317.png)

Dentro de esa aplicacion podemos encontrar todas las opciones de configuracion de red
para esta red Local, dejaremos una Direccion IP Static, utilizando nuestra tabla de direccionamiento colocamos la IP que le toca a cada PC con su Subnet Mask. Como es una Red local no necesita DNS ni default gateway

![525](Assets/Pasted%20image%2020261205002543.png)

y Repetimos este paso para todas las demas PC

Paso 5 - Para Terminar, vamos a probar la Comunicacion entre dos PC, para esto seleccionamos el icono Add Simple PDU, este nos permitira selecciona dos dispositivos en los que queremos probar comunicacion (cambia el cursor por un sobre)

![](Assets/Pasted%20image%2020261205003039.png)

una vez que seleccionamos ambos dispositivos en la parte inferior podemos ver el estado de la conexion

![](Assets/Pasted%20image%2020261205003137.png)

Como el Last Status es Succesful, esto indica que la conexion no tuve ningun problema en hacerse.