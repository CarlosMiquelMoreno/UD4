# Práctica 4 · Cortafuegos con nftables, a mano.

## Parte A · Cortafuegos del propio equipo (cadena input)

A.1 Tabla de reglas (antes de escribir comandos)

| # | Origen | Protocolo/Puerto | Acción | Motivo |
| - | ------ | ---------------- | ------ | ------ |
| 1 | cualquiera (conexiones ya aceptadas) | estado established,related | accept | Que vuelvan las respuestas |
| 2 | interfaz de gestión enp0s3 | cualquiera | accept | Para no quedarnos sin acceso |
| 3 |
| 4 |
| 5 |
