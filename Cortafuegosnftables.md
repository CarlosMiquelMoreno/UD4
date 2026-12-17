# Práctica 4 · Cortafuegos con nftables, a mano.

## Parte A · Cortafuegos del propio equipo (cadena input)

A.1 Tabla de reglas (antes de escribir comandos)

| # | Origen | Protocolo/Puerto | Acción | Motivo |
| - | ------ | ---------------- | ------ | ------ |
| 1 | cualquiera (conexiones ya aceptadas) | estado established,related | accept | Que vuelvan las respuestas |
| 2 | interfaz de gestión enp0s3 | cualquiera | accept | Para no quedarnos sin acceso |
| 3 | cliente (203.0.113.50) | TCP / 22 | accept | La adiministración remota SSH solo desde el cliente autorizado |
| 4 | cualquiera (203.0.113.50 / interfaz enp0s8) | ICMP | accept | Que Funcione los ping hacia el cortafuegos |
| 5 | cualquiera (interfaz enp0s8) | UDP / 1194 | accept | Mantener operativo el acceso VPN |

A.2 Escribirlas

<img width="928" height="51" alt="image" src="https://github.com/user-attachments/assets/37311f9f-ffcd-4254-b08a-5ca750552056" />
<img width="562" height="177" alt="image" src="https://github.com/user-attachments/assets/4b9d4962-66e3-4eaf-87d2-f0a4bf291699" />

¿qué habría pasado si hubieras puesto policy drop antes de la regla 2?

Me quedaría sin acceso por SSH desde el anfitrión a la dmz-vpn.

A.3 Comprobar desde cliente

| Prueba | Resultado esperado | Resultado obtenido |
| ------ | ------------------ | ------------------ |
| ping | 0% de paquetes perdidos | el ping da OK |
| ssh (22) | puerto abierto | permite acceso SSH |
| puerto 80 | puerto filtered | sin respuesta, el paquete se descarta |

<img width="675" height="205" alt="image" src="https://github.com/user-attachments/assets/79d54fcb-a50c-4b8d-8a69-dc2a46f3a231" />

Filtered en Nmap significa que Nmap no sabe si esta abierto o cerrado por que el cortafuegos bloquea los paquetes de sondeo y los descarta en silencio, sin devolver respuesta, tras no saber nada, nmap dice que esta filtrado.

## Parte B · Cortafuegos de paso (cadena forward)

B.1 Listado de reglas

| # | Origen | Destino | Protocolo/Puerto | Acción | Motivo |
| - | ------ | ------- | ---------------- | ------ | ------ |
| 1 | cualquiera | cualquiera | estado established,related | accept | Permitir las respuestas de conexiones aceptadas |
| 2 | EXT (enp0s8) 203.0.113.50 | LAN (enp0s9) 10.0.20.20 | TCP / 8080 | accept | Que el cliente pueda acceder al servicio HTTP de srv-hmi |
| 3 | EXT (enp0s3) 203.0.113.50 | LAN (enp0s9) 10.0.20.20 | ICMP | accept | Que el cliente pueda hacer ping a srv-hmi |
| 4 | Politíca de base | cualquiera | cualquiera | drop | Descarta el resto de tráfico de EXT y LAN |

B.2 Escribirlas
<img width="1082" height="158" alt="image" src="https://github.com/user-attachments/assets/cd377f16-9cc5-4613-9776-143c59eecdca" />
<img width="471" height="772" alt="image" src="https://github.com/user-attachments/assets/d2380740-ae1a-48a2-a61e-79f4717a9133" />
<img width="1076" height="151" alt="image" src="https://github.com/user-attachments/assets/e4c68c40-bca0-446c-9afd-d3f0335a4db1" />

B.3 Qué pasa si falta la regla de estado
<img width="1073" height="161" alt="image" src="https://github.com/user-attachments/assets/450f34cd-567b-46a3-b638-82989e84dd57" />

Responde: ¿qué ve el cliente?

El cliente ve un timed out por que no ha conseguido respuesta

¿Qué ves en tcpdump?

Se ven paquetes TCP entrando a 10.0.20.20.8080 con [S] seguidos de paquetes de respuesta desde 10.0.20.20.8080 hacia 203.0.113.50 con flags [S].

¿Llega el SYN a srv-hmi?

Si, el paquete llega por que la reglas definen que origen 203.0.113.50, destino 10.0.20.20.8080.

¿Qué hace srv-hmi y por qué no llega la respuesta? Pega la captura.

Srv-hmi procesa la peticion y la responde enviando un paquete pero cuando llega a dmz-vpn no coincide con ninguna regla ya que hemos quitado la regla que autorizaba el trafico de vuelta, por tanto cae en el policy drop y la descarta.

B.4 DROP frente a REJECT

<img width="957" height="211" alt="image" src="https://github.com/user-attachments/assets/2156073b-ac21-4442-816e-38e56555c4a2" />
<img width="672" height="246" alt="image" src="https://github.com/user-attachments/assets/4e661152-f1f4-4a9f-b745-c1b6e900196c" />

<img width="960" height="193" alt="image" src="https://github.com/user-attachments/assets/5c811459-f429-410b-a4c2-4ca914918b1b" />
<img width="881" height="268" alt="image" src="https://github.com/user-attachments/assets/1ce4f195-3537-4a03-8501-be13fbc82d90" />

<img width="962" height="193" alt="image" src="https://github.com/user-attachments/assets/07debd85-5583-418d-bfa1-a6668c18729b" />
<img width="881" height="270" alt="image" src="https://github.com/user-attachments/assets/355f8518-b391-446e-a802-50cd686c8753" />

| Acción | curl:¿cuánto tarda? ¿qué error? | nmap: estado del puerto |
| ------ | ------------------------------- | ----------------------- |
| drop | 5 segundos, Error curl 28 | filtered |
| reject | inmediato, Error curl 7 | filtered |
| reject with tcp reset | inmediato, Error curl 7 | closed |

Responde: ¿cuál de las tres elegirías hacia Internet?

Yo elegiría drop, no revela información, realentiza escaneos y ataques automáticos y evita consumo de ancho de banda de subida.

¿Y hacia los usuarios de la LAN? Razónalo.

Yo elegiría reject, evita esperar tiempo innecesario y muy fácil de sacar el diagnóstico de red.

B.5 Contadores y registro
<img width="962" height="192" alt="image" src="https://github.com/user-attachments/assets/723d00dd-589e-417e-974c-246a2744c474" />
<img width="673" height="423" alt="image" src="https://github.com/user-attachments/assets/b08a8e11-663f-48ab-bc25-91ffe2768c87" />

Significado de cada campo

In=enp0s8: Interfaz de red de entrada

OUT=enp0s9: Interfaz de red de salida

SRC=203.0.113.50: Direccion IP de origen

DST=10.0.20.20:  Direccion IP de destino

PROTO=TCP: Protocolo de transporte utilizado

DPT=25: Puerto de destino

Qué cuenta el counter

El counter cuenta el numero de paquetes y el total de bytes, ya que cada paquete SYN tiene LEN=60 bytes. Al tener al principio limit rate 5/minute, solo se registran los 5 primeros paquetes de los 11 puertos sondeados por nmap.

## Parte C · Fichero y persistencia

<img width="845" height="358" alt="image" src="https://github.com/user-attachments/assets/176b6c0e-3916-4941-b92b-84c5a287ae60" />
<img width="397" height="37" alt="image" src="https://github.com/user-attachments/assets/f4d3f8a1-513f-424e-97e6-7db3518683b0" />
<img width="611" height="118" alt="image" src="https://github.com/user-attachments/assets/f392248b-5e5f-4b9b-9154-79e3cd3c74a0" />
<img width="680" height="398" alt="image" src="https://github.com/user-attachments/assets/2377301a-b6d0-417f-86aa-9c0acb931aa3" />
<img width="545" height="725" alt="image" src="https://github.com/user-attachments/assets/da11591e-d0d0-46f6-882e-b2ebc9a3d17a" />

Responde: ¿qué ventaja tiene cargar el fichero entero frente a ir añadiendo reglas una a una?

Se hace de forma atómica, o se ejecuta todo o nada. Se valida antes y rollback automático. Persistencia, reproducibilidad y control de las verisones.

## Parte D · Caza de errores

<img width="757" height="395" alt="image" src="https://github.com/user-attachments/assets/fe54d81e-3d64-425f-bdb5-cb961ab08756" />


Error 1 = SSH a dmz-vpn bloqueado por interfaz equivocada ($LAN en vez de $EXT).

Síntoma: Desde cliente el ping a 203.0.113.10 da ok, pero ssh 203.0.113.10 da timeout y nmap muestra el puerto 22/tcp filtered.

Cómo lo descubriste: Ejecute sudo nft list ruleset y el contador de la ragla de iifname "enp0s9" salia que packets 0 bytes 0.

Causa: La regla de input dice que tiene que ser el trafico SSH por $LAN cuando el cliente llega a la dmz-vpn por el $EXT, como no coincide, drop.

Arreglo: cambiamos el iifname por "iifname $EXT ip saddr $CLIENTE tcp dport 22 counter accept.

Error 2 = Orden invertido en forward: la regla general drop tapa a la regla accept del 8080.

Síntoma: Desde el cliente, el curl falla con timed out y da 8080/tcp filtered y en el srv-hmi no llegan paquetes.

Cómo lo descubriste: Ejecute sudo nft list ruleset en dmz-vpn y mirando los contadores del forward, subia el contador de el drop y no los de accept.

Causa: En nftables las reglas se hacen de arriba a abajo, como la regla ip saddr 203.0.113.0/24 counter drop esta antes que $CLIENTE => $HMI:8080, captura el trafico de la subred y la descarta de una.

Arreglo: Eliminamos la regla ip saddr 203.0.113.0/24 counter drop.

Error 3 = Falta la regla de estado (ct state established,related accept) en forward (solo se ve tras arreglar el Error 2).

Síntoma: Después de eliminar el drop, el curl sigue fallando.

Como lo descubriste: ejecute sudo nft list ruleset en dmz-vpn y el ip saddr $CLIENTE ip daddr $HMI tcp dport 8080 counter accept si sube. En srv-hmi, sudo tcpdump -ni any tcp port 8080 los paquetes SYN del cliente su llegan a 10.0.20.20:8080 y srv-hmi envia otra vez paquetes SYN-ACK a el cliente.

Causa: En la cadena de forward, falta la regla de ct state established,related accept, el trafico de ida pasa, pero cuando va a volver ningun paquete coincide con la reglas del forward y se descartan.

Arreglo: Añadir al principio del forward ct state established,related accept.

<img width="782" height="337" alt="image" src="https://github.com/user-attachments/assets/25150404-8339-448c-a74f-fc42c0c28b6c" />

## Preguntas de reflexión

¿Por qué las reglas que protegen a srv-hmi van en forward y no en input?

El hook input tiene el trabajoj de evaluar los paquetes que la IP de destino sean a la propia maquina, cuando el cliente envía tráfico a srv-hmi, dmz-vpn consulta la tabla de enrutamiento, ve la IP, sabe que no es suya y actua como pasarela para otra red, por lo que el paquete pasa por las reglas input y no por las forward.

¿Qué significa que "el primer veredicto gana"? Pon un ejemplo de tu práctica.

Significa que nftables evalúa las reglas de arriba hacia abajo y cuando un paquete cumple todas las especificaciones de una regla y acaba en accept, drop o reject, aplica ese veredicto y deja de evaluar ek resti de reglas.

Un ejemplo podría ser la parte D, en la cadena forward, las 2 primeras reglas, como 203.0.113.50 es la red de 203.0.113.0/24 el paquete coincide con la primera regla y recibe el veredicto de drop, sin llegar a pasar por las otras

En B.3 el fallo se ve en el servidor y no en el cliente. ¿Qué herramienta usaste para verlo y por qué es importante saber dónde mirar?

Use tcpdump, desde el cliente, cualquier paquete perdido de ida o vuelta produce el mismo síntoma, timed out, significa esto que mirar desde el cliente no nos dice nada, al capturar tráfico intermedio y destino comprobamos que SYN llegaba y que srv-hmi enviaba el SYN-ACK, pudiendo ver el problema al instante en el filtrado de vuelta de dmz-vpn.

¿Qué diferencia hay entre nmap mostrando filtered y closed? ¿Qué información le das a un atacante en cada caso?

Filtered significa que nmap no recibe ninguna respuesta del puerto, antes de expirar por timeout. Le damos nada y menos de información, no sabe si esta abierto o cerrado detrás del filtro y no puede confirmar si el equipo de destino esta encendido, aparte de sus escaneos son mucho mas largos por los tiempo de expiración

Closed significa que nmap ha recibido de inmediato un TCP RST. Bastante información le estamos dando, le decimos que le IP esta activa y que los paquetes atraviesan el cortafuegos sin ser bloqueados y que SO o TCP responde.

Si mañana añades un servicio nuevo en srv-hmi, ¿qué tendrías que tocar en el cortafuegos? ¿Y si lo olvidas?

Tendríamos que añadir una regla asi "iifname "enp0s8" oifname "enp0s9" ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 'PUERTO' accept, y guardarlo en la configuración persistente para que se puedan hacer reinicios.

Si lo olvido, forward tiene la lista blanca (policy drop) asi que nada del exterior o VPN puede conectarse al servicio nuevo.

¿Por qué se comprueba un fichero con nft -c antes de cargarlo?

Hacer esto evitaría todos estos problemas de errores de sintáxis que acabarian dejando el cortafuegos a medio cargar o sin protección.
