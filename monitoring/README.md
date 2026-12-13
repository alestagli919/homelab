# Monitorización con Prometheus y Grafana

```bash
docker compose up -d
```

1. Grafana en `http://IP:3000` (usuario `admin`).
2. Añadir origen de datos **Prometheus** con la URL `http://prometheus:9090`.
3. Importar el dashboard **Node Exporter Full** (ID `1860`).

Para monitorizar otro equipo Linux basta con instalar `prometheus-node-exporter` y añadir su IP en `prometheus.yml`.
