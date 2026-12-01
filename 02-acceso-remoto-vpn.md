## Parte 0 · La red del laboratorio

0.1 Adaptadores en VirtualBox
<img width="282" height="285" alt="image" src="https://github.com/user-attachments/assets/1028da11-8564-496f-8fab-f96b610ad44f" />

0.2 Direcciones IP
<img width="958" height="81" alt="image" src="https://github.com/user-attachments/assets/ea389b5d-245c-4501-8827-ae29f8f96bfb" />
<img width="892" height="68" alt="image" src="https://github.com/user-attachments/assets/26cf3843-ff8e-4a2b-b14c-d47f9374fbde" />
<img width="913" height="80" alt="image" src="https://github.com/user-attachments/assets/8e8d77c6-6137-461c-8903-0eeaeb15d2d5" />
<img width="802" height="115" alt="image" src="https://github.com/user-attachments/assets/eca04b44-5923-4c7f-a75d-816b83292cb7" />

0.3 Ruta de retorno en srv-hmi
<img width="498" height="35" alt="image" src="https://github.com/user-attachments/assets/f4abbc4b-3a01-4062-9ba8-5da6c0e4d448" />

0.4 Antes de montar nada: sin VPN no se llega
<img width="366" height="395" alt="image" src="https://github.com/user-attachments/assets/c96305f0-fece-4782-8f59-81425df33ff1" />
<img width="767" height="137" alt="image" src="https://github.com/user-attachments/assets/a650ad25-da64-42ec-99c8-f1d6bd165803" />

## Parte 1 · Montar la CA con Easy-RSA y emitir los certificados
1.1 Instalar Easy-RSA y preparar la PKI de la CA
<img width="612" height="387" alt="image" src="https://github.com/user-attachments/assets/1d0e79de-b080-4bd5-93ea-be7fe0362839" />

1.2 Crear la CA
<img width="958" height="657" alt="image" src="https://github.com/user-attachments/assets/b93e49a4-7c5a-46f8-8cba-76aa847abaa3" />
<img width="958" height="367" alt="image" src="https://github.com/user-attachments/assets/764cafd5-1fd9-4565-a1ea-67748fb253ec" />

1.3 Certificado de la pasarela (servidor)
Paso A · En dmz-vpn: generar la clave y la petición.
<img width="960" height="640" alt="image" src="https://github.com/user-attachments/assets/fbd77373-baff-4f06-93a1-ed42bd401350" />
Paso B · Llevar la petición a srv-ca.
<img width="697" height="197" alt="image" src="https://github.com/user-attachments/assets/8b546e5b-27e8-4cf2-9690-e89028b45847" />
Paso C · En srv-ca: importar y firmar.
<img width="958" height="683" alt="image" src="https://github.com/user-attachments/assets/1b57a9b8-50fa-462a-b6b1-fb6fc9b58601" />
<img width="636" height="372" alt="image" src="https://github.com/user-attachments/assets/52523252-abe1-4152-a322-92eb3b6e5ae8" />

1.4 Certificado del cliente (el técnico)
Paso A · En el cliente: generar clave y petición.
<img width="893" height="837" alt="image" src="https://github.com/user-attachments/assets/243955d9-84a3-49f7-b698-e22026a6454d" />

Paso B · Llevar la petición a srv-ca.
<img width="848" height="180" alt="image" src="https://github.com/user-attachments/assets/94568dad-bcd9-4dac-921a-a7b0f285435b" />
<img width="527" height="55" alt="image" src="https://github.com/user-attachments/assets/49516424-6f60-4ed0-854e-b05dcfa19bf3" />

Paso C · En srv-ca: importar y firmar como client.
<img width="912" height="163" alt="image" src="https://github.com/user-attachments/assets/e98ae184-f708-4aa4-aee8-409a97a23b12" />

1.5 Lista de revocación (CRL) inicial
<img width="805" height="97" alt="image" src="https://github.com/user-attachments/assets/23886526-0822-4287-81da-d513281bace4" />
<img width="826" height="51" alt="image" src="https://github.com/user-attachments/assets/02b76e69-29b0-45d3-a596-7e2b150dd126" />

x509-types/server incluye extendedKeyUsage = serverAuth (junto con keyEncipherment) para que el certificado solo pueda identificar a una pasarela VPN, mientras que x509-types/client incluye extendedKeyUsage = clientAuth para que solo pueda autenticar a un cliente. Esta separación evita ataques de suplantación o intermediario (MitM), impidiendo que un técnico use su certificado de cliente para hacerse pasar por el servidor VPN (o viceversa).

1.6 Qué se copia a cada máquina
<img width="895" height="175" alt="image" src="https://github.com/user-attachments/assets/4c46cffb-5af1-4830-bf1b-c6c02b157c87" />
<img width="737" height="70" alt="image" src="https://github.com/user-attachments/assets/fcbb5a69-0fd3-48f3-8b03-5001de01d831" />
<img width="880" height="136" alt="image" src="https://github.com/user-attachments/assets/f27fff76-b9fc-445b-ac39-daad409f63c8" />

## Parte 2 · La pasarela dmz-vpn
2.1 Instalar OpenVPN y activar el reenvío
Comprobacion
<img width="411" height="42" alt="image" src="https://github.com/user-attachments/assets/7e57bdfb-7973-44bc-ad7e-3148dc0f7ff0" />

2.2 Colocar los ficheros
<img width="961" height="80" alt="image" src="https://github.com/user-attachments/assets/40aaa196-53fa-42f5-b2dc-904dc9b01b10" />
<img width="417" height="131" alt="image" src="https://github.com/user-attachments/assets/83c53254-a4ea-47dc-a064-9160c787bf59" />

2.3 Clave de protección del canal de control
<img width="582" height="50" alt="image" src="https://github.com/user-attachments/assets/7e6427d4-5c71-463f-917e-9189aa061c50" />

2.4 Configuración del servidor
<img width="805" height="441" alt="image" src="https://github.com/user-attachments/assets/42d30863-2583-4f2c-b7b4-2ba89ced665a" />

2.5 Arrancar y comprobar
<img width="958" height="497" alt="image" src="https://github.com/user-attachments/assets/e38058ba-ff37-46e9-b0ec-b613a4278736" />
<img width="835" height="342" alt="image" src="https://github.com/user-attachments/assets/b77dad23-1e5d-4cb9-94ee-14f81bc7873b" />

## Parte 3 · Cortafuegos mínimo en la pasarela
<img width="755" height="442" alt="image" src="https://github.com/user-attachments/assets/101f1145-4f7c-4571-86b2-c165bbe2e4da" />
<img width="957" height="355" alt="image" src="https://github.com/user-attachments/assets/ea66112a-7979-4b12-9a18-4ccd28469672" />

## Parte 4 · El cliente
4.1 Colocar los ficheros
<img width="696" height="32" alt="image" src="https://github.com/user-attachments/assets/df3ce8bd-3560-456f-9bc7-5e83e6f206a1" />
<img width="727" height="92" alt="image" src="https://github.com/user-attachments/assets/69526a08-8ae8-4ccf-be4a-08805a90f2c0" />
<img width="838" height="112" alt="image" src="https://github.com/user-attachments/assets/ce9c208d-59ab-4c5a-b5bb-cbb280d64389" />

4.2 Configuración del cliente
<img width="658" height="382" alt="image" src="https://github.com/user-attachments/assets/de4476ff-6fd8-41fa-b0a8-0fa2952b7d57" />

4.3 Conectar
<img width="1841" height="723" alt="image" src="https://github.com/user-attachments/assets/866c9d22-391b-4b33-912b-adee808e758b" />

## Parte 5 · Comprobar que funciona
<img width="773" height="483" alt="image" src="https://github.com/user-attachments/assets/2ff6cfb9-24e3-4566-aa37-3121386e152d" />
<img width="790" height="803" alt="image" src="https://github.com/user-attachments/assets/13ad71e9-95b8-4271-9626-a6e8ff1ee315" />

## Parte 6 · Pruebas de ataque y defensa
6.1 La ruta no es un control de acceso
<img width="770" height="753" alt="image" src="https://github.com/user-attachments/assets/367be1d1-5ff4-401e-803e-193a69f2ea89" />
Anunciar una ruta (push "route") o añadirla manualmente en el cliente solo indica por qué interfaz enviar los paquetes, pero el control de acceso real lo impone el cortafuegos (nftables) en la pasarela dmz-vpn. Su política forward por defecto es drop y únicamente autoriza tráfico procedente de tun0 hacia la IP concreta del HMI (10.0.20.20) en los puertos SSH (22) e ICMP, descartando cualquier paquete dirigido a srv-ca (10.0.20.30) o a otras subredes.

6.2 Qué ve un atacante en el cable
<img width="668" height="435" alt="image" src="https://github.com/user-attachments/assets/3526a6ab-e475-46bf-b934-f1f3b45c92fe" />
<img width="958" height="500" alt="image" src="https://github.com/user-attachments/assets/f1af9e79-190c-4d2a-9027-c3a5c1681005" />
En la captura sobre la red externa (enp0s8), un atacante que intercepte el cable solo ve paquetes UDP cifrados entre las IPs públicas de la pasarela y el cliente (203.0.113.50 <-> 203.0.113.10:1194), ocultando tanto las direcciones internas reales como el contenido de la sesión y el handshake (gracias a tls-crypt y al cifrado AES-256-GCM). En cambio, dentro de tun0 el tráfico ya ha sido descifrado por OpenVPN, por lo que se observa en claro el origen del túnel (10.8.0.2), el destino interno (10.0.20.20) y el protocolo de aplicación (SSH/ICMP).

6.3 Revocar un certificado
<img width="572" height="717" alt="image" src="https://github.com/user-attachments/assets/17e921e7-2c6d-4cfb-a353-3e410baa621b" />
<img width="567" height="258" alt="image" src="https://github.com/user-attachments/assets/3be9668b-bd8e-4fa1-af3e-90416dab3828" />
<img width="820" height="148" alt="image" src="https://github.com/user-attachments/assets/70be1167-fdee-4d92-99d5-d5bb864c8cc7" />
<img width="1292" height="210" alt="image" src="https://github.com/user-attachments/assets/ec5d3e89-5beb-4713-9876-985a78fb906c" />
<img width="602" height="47" alt="image" src="https://github.com/user-attachments/assets/06c7eae2-54ad-4275-ad7c-924ae32c675f" />
<img width="687" height="37" alt="image" src="https://github.com/user-attachments/assets/6ed1efb2-fbde-4275-865d-5af1546114ff" />
<img width="877" height="405" alt="image" src="https://github.com/user-attachments/assets/8df7a2d8-3e9f-4495-8058-a30bbfdaa76c" />
<img width="965" height="115" alt="image" src="https://github.com/user-attachments/assets/f0b91608-9f2d-4e99-9df3-eb57e4ce7e38" />

## Parte 7 · Preguntas de reflexión

1. Un atacante roba tecnico01.key. ¿Qué puede hacer y qué le falta para entrar?

Con solo la clave privada tecnico01.key no puede establecer el túnel VPN directamente, ya que necesita además el certificado público firmado (tecnico01.crt), el certificado de la CA (ca.crt) y, sobre todo, la clave compartida ta.key (tls-crypt), sin la cual la pasarela descarta sus paquetes antes de iniciar TLS. Si lograra robar todo el directorio de configuración del cliente, podría levantar el túnel y llegar hasta la interfaz SSH de srv-hmi, pero aún le faltaría superar la autenticación propia del servidor interno (contraseña y segundo factor/2FA del técnico), además de que el acceso quedaría cortado en cuanto revoquemos el certificado en la CRL.

2. ¿Por qué ca.key no sale nunca de srv-ca? ¿Qué podría hacer alguien que la robara?

ca.key es la raíz de confianza de toda la infraestructura PKI; mantenerla aislada en una máquina que permanece apagada reduce al mínimo su exposición a ataques remotos. Si un atacante la robara (y conociera su contraseña), podría emitir y firmar sus propios certificados falsos tanto de cliente (para conectarse libremente a la VPN sin que nadie lo detecte) como de servidor (para suplantar la pasarela dmz-vpn y realizar ataques de intermediario MitM), obligando a reconstruir desde cero toda la PKI de la empresa.

3. ¿Qué ocurre si la CRL caduca y nadie la renueva?

Por seguridad (fail-closed), cuando la fecha nextUpdate de crl.pem expira, OpenVPN deja de confiar en el estado de revocación y rechaza automáticamente todas las conexiones nuevas de cualquier cliente, incluso de aquellos con certificados válidos. Esto provoca una denegación de servicio en el acceso remoto de los técnicos hasta que el administrador encienda srv-ca, ejecute ./easyrsa gen-crl y copie la nueva lista actualizada a la pasarela.

4. La ruta del túnel anunciaba toda la LAN. ¿Por qué eso no era un problema? ¿Qué lo habría convertido en uno?

Anunciar 10.0.20.0/24 mediante push "route" solo informa al cliente de qué tráfico debe encaminar hacia tun0, pero no otorga permisos de acceso; no era un problema porque el cortafuegos nftables de dmz-vpn tiene una política forward por defecto en drop que solo deja pasar tráfico hacia la IP del HMI (10.0.20.20) y los puertos autorizados. Se habría convertido en un problema grave si la política forward hubiera estado en accept o si se hubiera permitido tráfico hacia toda la subred 10.0.20.0/24 sin filtrar por IP destino ni puerto, exponiendo máquinas críticas como srv-ca.

5. Si cae la propia pasarela, ¿qué consigue el atacante y qué lo frena? Relaciona la respuesta con la DMZ y con los flujos que definiste en la Práctica 1.

Si el atacante compromete dmz-vpn, obtiene su clave privada (vpn-gw.key), la clave compartida ta.key y una posición privilegiada en la DMZ con interfaz directa hacia net-lan (10.0.20.0/24), pudiendo intentar pivotar hacia los servidores internos. Sin embargo, lo frenan tres barreras: su certificado tiene perfil serverAuth (no puede usarlo para autenticarse como cliente en otro sitio), ca.key no está en la pasarela (no puede emitir certificados nuevos) y, siguiendo los flujos estrictos de la DMZ definidos en la Práctica 1, los servidores internos como srv-hmi y srv-ca exigen su propia autenticación (contraseña y 2FA por SSH) y solo aceptan los flujos mínimos necesarios desde la pasarela.

6. Si firmaras el certificado del técnico con sign-req server en lugar de sign-req client, ¿qué podría hacer ese técnico que ahora no puede? ¿Qué mecanismo de OpenVPN lo impediría?

Ese certificado llevaría la extensión extendedKeyUsage = serverAuth, por lo que el técnico podría montar una pasarela OpenVPN falsa y suplantar al servidor oficial (dmz-vpn) ante otros usuarios que confíen en la misma CA, interceptando su tráfico (Man-in-the-Middle). El mecanismo que lo impide en nuestra configuración es la directiva remote-cert-tls client en el servidor (que exige clientAuth y rechazaría ese certificado al intentar conectarse como usuario) y remote-cert-tls server en los clientes (que valida que el certificado presentado tenga serverAuth junto con el subjectAltName correspondiente).

