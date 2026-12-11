# Práctica 3 · Autenticación centralizada con RADIUS en la pasarela

## Parte 1 · El servidor srv-radius

1.1 Direccionamiento
<img width="958" height="175" alt="Captura de pantalla 2026-12-11 153426" src="https://github.com/user-attachments/assets/e1e2b8a7-d716-4803-a4e7-743faed340d4" />

1.2 Instalar FreeRADIUS y conocer sus ficheros
<img width="957" height="175" alt="Captura de pantalla 2026-12-11 154941" src="https://github.com/user-attachments/assets/0298a350-8164-4618-86df-b3d7dce0d723" />

1.3 Declarar dmz-vpn como cliente RADIUS
<img width="753" height="281" alt="image" src="https://github.com/user-attachments/assets/175f5f59-6fc8-432f-a982-728b0f9395db" />
<img width="112" height="257" alt="image" src="https://github.com/user-attachments/assets/81ed9d08-719a-4b4f-ab60-b7cbdad2d618" />


1.4 Dar de alta usuarios

<img width="252" height="128" alt="image" src="https://github.com/user-attachments/assets/80e71e66-fa5c-45b8-8595-c9ac1c5febde" />


1.5 Probar el servidor antes de conectar nada
<img width="652" height="37" alt="image" src="https://github.com/user-attachments/assets/ffbfc710-461c-4b53-b49d-61af7a171272" />
<img width="628" height="36" alt="image" src="https://github.com/user-attachments/assets/8ab09a45-06b0-4e3f-93b5-92713c98434d" />

<img width="742" height="417" alt="image" src="https://github.com/user-attachments/assets/642afa01-f320-45e8-9dcb-01047a6b20e3" />

## Parte 2 · Conectar la pasarela con RADIUS

2.1 Instalar el plugin
<img width="867" height="433" alt="image" src="https://github.com/user-attachments/assets/f2ffeb3d-c1cf-4c6d-b8df-1af07be62a08" />

2.2 Configurar el plugin
<img width="507" height="272" alt="image" src="https://github.com/user-attachments/assets/74925e94-cf1d-4eae-ba0b-b18e2d5c4640" />
<img width="816" height="80" alt="image" src="https://github.com/user-attachments/assets/5f385401-3a73-476f-8425-d7d96acb0f14" />

2.3 Cambios en server.conf
<img width="840" height="447" alt="image" src="https://github.com/user-attachments/assets/66202d08-2ad8-47e8-8047-dd80f136de39" />

2.4 Cambio en el cliente
<img width="613" height="248" alt="image" src="https://github.com/user-attachments/assets/1257de8d-4469-4f03-9c14-61b1b2f2d98d" />

## Parte 3 · Conectar y comprobar

3.1 Conexión correcta
<img width="827" height="92" alt="image" src="https://github.com/user-attachments/assets/4f3085ce-5977-417d-a9ba-4fec1365bb11" />
<img width="791" height="706" alt="image" src="https://github.com/user-attachments/assets/111ef286-5034-475c-9999-2317840ef9bd" />

3.2 Casos que deben fallar
| Prueba | Que cambios | Lo que ves en el cliente | Lo que ves en el servidor |
| ------ | ----------- | ------------------------ | ------------------------- |
| Contraseña mala | Usuario correcto, contraseña incorrecta | Auth-Failed | En el srv-radius, "Passwords dont´t match" y "Access-Reject" |
| Usuario inexistente | Un usuario que no esta en authorize | Auth-Failed | En el srv-radius, "files = noop" y "Access-Reject" | 
| Sin contraseña | Quita auth-user-pass de cliente.conf (y devuelvelo despues) | Auth-Failed | En dmz-vpn: error en el plugin |
| RADIUS caido | sudo systemctl stop freeradius en srv-radius, y conecta con todo correcto | Auth-Failed | En dms-vpn: timeout de radiusplugin con 10.0.20.40 |

3.3 Una sorpresa: ¿quién es quién?
<img width="956" height="512" alt="image" src="https://github.com/user-attachments/assets/4c016974-9e06-4a98-9924-86150b3a6bc7" />

 Anota qué ocurre y qué nombre aparece en el registro de OpenVPN de dmz-vpn para esa conexión. ¿Es un fallo de la configuración o es el comportamiento esperado?

El fallo es esperado, TLE y radiusplugin validan cada uno y no se cruzan el CN con User-name.
 
¿Qué problema de seguridad crea?

Lo que pasa es que credenciales prestadas o rabadas pasan desapercibidas, alguien con un portatil con tecnico03 y la contraseña de tecnico02 entra, la trazabilidad se enturbia (incluso llegando a revocar un certificado sin bloquear al usuario en RADIUS o viceversa).

## Parte 4 · Accounting: el registro de quién entró y cuándo
<img width="682" height="178" alt="image" src="https://github.com/user-attachments/assets/8db257e3-f7c1-42e7-8303-821f08a4b2b2" />
<img width="957" height="561" alt="image" src="https://github.com/user-attachments/assets/f2b8e1f0-77a3-49da-8307-d6af180f83ab" />

## Parte 5 · La última prueba: certificado revocado



