# VPN con WireGuard

Acceso remoto seguro a todo el homelab sin exponer ningún servicio más.

1. Crear `.env` con `WG_HOST` (IP pública o dominio DDNS) y `PASSWORD_HASH` (hash bcrypt de la contraseña del panel).
2. Redirigir en el router **solo** el puerto `51820/udp` hacia el servidor.
3. `docker compose up -d`
4. Desde el panel `http://IP-LOCAL:51821` crear un cliente por dispositivo y escanear el QR con la app de WireGuard.

`WG_ALLOWED_IPS` hace *split tunnel*: solo el tráfico hacia la red del lab va por la VPN.
