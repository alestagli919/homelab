# 🏠 Homelab

Mi laboratorio personal de sistemas: virtualización, almacenamiento en red, nube privada, VPN y monitorización. Aquí documento cómo está montado y guardo la configuración de los servicios para poder replicarlo desde cero.

## Arquitectura

```
                Internet
                    │
            (WireGuard VPN :51820/udp)
                    │
        ┌───────────┴───────────┐
        │  Router · Switch · WiFi│
        └─────┬───────────┬─────┘
              │           │
   ┌──────────┴───┐   ┌───┴──────────────┐
   │  Proxmox VE  │   │     TrueNAS      │
   │ ─ CT Docker  │   │ ─ Pool ZFS       │
   │ ─ CT Minecraft│  │ ─ SMB / usuarios │
   │ ─ CT MySQL   │   │ ─ Snapshots y    │
   │ ─ VM Windows │   │   backups        │
   │   Server     │   └──────────────────┘
   └──────────────┘
```

| Servicio | Dónde corre | Carpeta |
|---|---|---|
| Nextcloud + MariaDB + Redis | Docker (CT en Proxmox) | [`nextcloud/`](nextcloud) |
| Prometheus + Grafana + Node Exporter | Docker | [`monitoring/`](monitoring) |
| WireGuard (wg-easy) | Docker | [`wireguard/`](wireguard) |
| NAS con SMB y backups | TrueNAS | [`docs/truenas.md`](docs/truenas.md) |
| Hipervisor | Proxmox VE | [`docs/proxmox.md`](docs/proxmox.md) |

## Cómo levantar un servicio

```bash
git clone https://github.com/alestagli919/homelab.git
cd homelab/nextcloud
cp .env.example .env      # y cambia las contraseñas
docker compose up -d
```

## Lo que he aprendido

- Separar cada servicio en su propio contenedor y volumen hace que las copias y las actualizaciones sean triviales.
- Nunca exponer paneles de administración a Internet: todo el acceso remoto va por la VPN.
- Sin monitorización no sabes que algo falla hasta que falla del todo: Grafana me avisa antes.
- Un backup que no se ha probado a restaurar no es un backup.

## Próximos pasos

- [ ] Proxy inverso con certificados (Nginx Proxy Manager / Traefik)
- [ ] Alertas de Grafana por Telegram
- [ ] Backups 3-2-1 con copia fuera de casa
