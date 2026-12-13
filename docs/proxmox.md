# Proxmox VE

Hipervisor donde corren casi todos los servicios.

| ID | Tipo | Sistema | Uso |
|---|---|---|---|
| 100 | CT | Ubuntu 24.04 | Docker (Nextcloud, Grafana, WireGuard) |
| 101 | CT | Ubuntu 24.04 | Servidor de Minecraft → [repo](https://github.com/alestagli919/minecraft-server-proxmox) |
| 102 | CT | Ubuntu 24.04 | MySQL para prácticas de bases de datos |
| 200 | VM | Windows Server | Active Directory, DNS y DHCP (prácticas ASIR) |

## Buenas prácticas que sigo
- Contenedores LXC sin privilegios siempre que se puede (gastan mucho menos que una VM).
- Para Docker dentro de un LXC: activar `nesting=1` en las opciones del contenedor.
- Backups programados de cada CT/VM con `vzdump` (modo snapshot) hacia el NAS.
- Plantillas (`templates`) para crear contenedores nuevos en segundos.
