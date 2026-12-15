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

