
## Que es una Red?
Una red es todos los componentes hardware y software involucrados en una red computadora.

Que debo tomar en cuenta para disenar una red?
- costo : equipo e instalacion
- seguridad: proteccion de equipos y datos
- velocidad: que tan rapido se distribuyen los datos a los endpotins

## Caracterisiticas de una una Red
- Topologia: diseno del cableado y logica de la red
- Escalabilidad: que tanto va a crecer y actualizar la red
- Confiabilidad: MTBF - tiempo medio entre fallas, que tan confiabala es la red.
- Disponibilidad: probabilidad de que la red este disponible a los usuarios

Tipos de Redes:
 - Topologia
 - Medio Fisico
 - Area que cubre

## Clasificacion por Topologia:
forma en como que conectan los componenetes, tipos:
- Punto a Punto (dos componentes)

![](assets/Pasted%20image%2020261130000205.png)

- Estrella (dispositivo Central a los comnponenetes)

![](assets/Pasted%20image%2020261130000234.png)

- Bus (todos los componenetes en un solo cable)

![](assets/Pasted%20image%2020261130000313.png)

- Anillo (conexion en sentidos separados)

![](assets/Pasted%20image%2020261130000409.png)

**Topologia Fisica**: Describe como estan cableados los componentes
**Topologia Logica**: Describe como se comunican los componentes a traves de la Topologia Fisica

Token Ring: Es una Estrella que funciona logicamente como un anillo, solo un dispositivo habla a la vez (el que tiene el token).

**Medios**:
 - Guiados - medio fisico como el cable
 - No Guiados - medios dispersos no tangibles, infrarojo o micro ondas

**Por Cobertura**:
- LAN: area local 1KM
- WLAN: area local inalambrica
- MAN: area metropolitana
- WAN: Conexion de Ara amplia (conexion mundial)
- CAN: area en campus
- SAN: area de almacenamiento
- PAN: red de area personal
- EPN: red privada empresarial
- VPN: red privada virtual

**Elementos de una Red**:
- Dispositivos
- Medios
- Servicios

## Clasificacion de Dispositivos de Red
**Dispositivos Finales o Host**: lo que usa el usuario par interactuar con la red.
**Dispotivos Intermedios**: transmiten de usuario a host, router, multicapas, firewalls. Conectan a un dispositivo final

## Introduccion a la Seguridad de Red

La base de la seguridad se deriva de la politica de seguridad, toda medida de seguridad debe de estar contenida en la politica de seguridad.

Una defensa eficaz debe de Enfocarse en tres cosas:
**Adversarios** -  Quien es el atacante??
**Motivacaciones** - Por que Ataca?
**Clase de Ataques** - 5 tipos de ataque:
- **Ataque Pasivo**: Estar escuchando la red, Monitorio hasta capturar algo
- **Ataque Activo**: interactuo con la red, para encontrar vulnerabilidades en la red
- **Ataque distribudo**: ataque se distribuye a varios equipos (caballo de troya o backdoor)
- **Ataque interno**: una persona dentro de la red hace dano en la red
- **Ataque cercano**: ataque directo a la red intenta acercarse directamente a la red fisica, ataque tambien dirigo a sistemas que crea una denegacion de servicios (DoS)

**Cuatro Categorias de ameneza**:
- Instalacion Fisica
- Ataque de reconocimiento
- Ataque de acceso
- DoS (Denegacion de Servicio)

![](assets/Pasted%20image%2020261130002542.png)



