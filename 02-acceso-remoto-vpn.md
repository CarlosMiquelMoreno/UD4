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

