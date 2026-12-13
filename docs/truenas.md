# TrueNAS: almacenamiento y backups

## Montaje
- Pool ZFS en espejo (mirror) con dos discos: si falla uno, no se pierden datos.
- Datasets separados: `familia`, `nextcloud`, `backups`, `isos`.

## Usuarios y permisos
- Un usuario por persona y un grupo `familia` con acceso de lectura/escritura al dataset compartido.
- Recursos SMB para Windows; NFS para que el contenedor de Nextcloud guarde ahí sus datos.

## Backups
- **Snapshots** automáticos: cada hora (se guardan 24) y cada día (se guardan 14).
- **Tarea de replicación / Cloud Sync** semanal del dataset importante a un disco externo.
- Prueba de restauración de un fichero cada mes.
