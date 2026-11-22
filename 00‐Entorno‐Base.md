# 00 — Entorno Base, Conectividad y Gestión de Respaldos

## 01 Arquitectura y Requisitos
El entorno base constituye el cimiento operativo de la infraestructura de red. Su rol principal es garantizar la correcta identificación del servidor dentro de la red y en los registros de auditoría del sistema, proveer conectividad tanto hacia Internet (para descarga de paquetes y actualizaciones) como hacia la máquina cliente/hospedadora (para pruebas de servicios locales), y establecer una política estricta de copias de seguridad previas a cualquier modificación.

* **Hostname asignado:** `srv-jesseniaquinde`
* **Usuario administrador:** `centosmin`
* **Direccionamiento IP:**
  * Interfaz `enp0s3` (Adaptador 1 en modo NAT): `10.0.2.15/24` — Utilizada para acceso y salida hacia Internet.
  * Interfaz `enp0s8` (Adaptador 2 en modo Solo-Anfitrión / Host-Only): `192.168.56.101/24` — Utilizada para comunicación directa sin NAT con la máquina hospedadora Windows (`192.168.56.1`).
* **Paquetes base utilizados:** `systemd`, `NetworkManager`, `iputils`, `coreutils`
* **Rutas de archivos y respaldos:**
  * Archivo de resolución local: `/etc/hosts`
  * Directorio centralizado de copias de seguridad: `/root/backups_interciclo/`

## 02 Despliegue y Configuración

Para establecer la identidad permanente del nodo se utilizó la utilidad `hostnamectl`, asegurando que tanto el prompt interactivo (`centosmin@srv-jesseniaquinde`) como los registros del demonio `systemd-journald` reflejen la autoría del servidor:

```bash
sudo hostnamectl set-hostname srv-jesseniaquinde
exec bash
hostnamectl
logger "Prueba de registro de autoria" && sudo journalctl -n 5
```

Posteriormente, se verificó el direccionamiento asignado en ambas interfaces de red y se ejecutó una prueba de alcance ICMP de 10 paquetes hacia un destino público en Internet para validar la salida y la resolución DNS externa:

```bash
ip -4 addr show enp0s3
nmcli device
sudo nmcli device connect enp0s8
ip -4 a
ping -c 10 google.com
```

Siguiendo las buenas prácticas de administración de sistemas, se creó un directorio protegido bajo `/root/` y se generaron respaldos preservando permisos y propietarios (`cp -p`) junto con la marca de tiempo exacta (`YYYYMMDD_HHMMSS`):

```bash
sudo mkdir -p /root/backups_interciclo
sudo cp -p /etc/hosts /root/backups_interciclo/hosts_\$(date +%Y%m%d_%H%M%S).bak
sudo cp -p /etc/ssh/sshd_config /root/backups_interciclo/sshd_config_\$(date +%Y%m%d_%H%M%S).bak
sudo ls -lh /root/backups_interciclo/
```

## 03 Aseguramiento Seguridad SELinux/Firewall
Desde la preparación del entorno base se verificó que los controles de seguridad nativos de CentOS Stream 10 permanecieran activos sin deshabilitarse:

* **SELinux:** Configurado y verificado en modo `Enforcing`, aplicando políticas de control de acceso obligatorio sobre todos los procesos y archivos del sistema.
* **FirewallD:** Servicio activo gestionando la zona predeterminada `public`, a la cual se asociaron ambas interfaces de red (`enp0s3` y `enp0s8`), bloqueando por defecto cualquier conexión entrante no autorizada explícitamente.

```bash
getenforce
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
```

## 04 Pruebas de Aceptación y Troubleshooting

### Evidencias Funcionales
1. **Identificación en prompt y registros del sistema:** La ejecución de `hostnamectl` confirmó el *Static hostname* como `srv-jesseniaquinde`, y la consulta `sudo journalctl -n 5` evidenció la escritura del mensaje de prueba etiquetado bajo dicho nombre de host.
<img width="1000" height="547" alt="download" src="https://github.com/user-attachments/assets/f51daddb-1c51-449d-91dc-d481b39a7c27" />



2. **Conectividad IPv4 y salida a Internet:** El comando `ip -4 addr show enp0s3` mostró la interfaz en estado `UP` con dirección `10.0.2.15/24`, mientras que `ping -c 10 google.com` completó el envío y recepción de los 10 paquetes con `0% packet loss`.
<img width="1000" height="151" alt="download" src="https://github.com/user-attachments/assets/b2e94ada-5355-4381-ad8a-f2ae6a346a92" />



3. **Integridad de respaldos:** El listado `sudo ls -lh /root/backups_interciclo/` confirmó el almacenamiento seguro de los archivos `.bak` con sus marcas de tiempo correspondientes.
<img width="1000" height="163" alt="download" src="https://github.com/user-attachments/assets/83eee392-8539-411a-9afc-d2ff7d234b24" />



### Troubleshooting (Incidente y Solución)
* **Incidente 1 — Interfaz secundaria desconectada tras añadir adaptador Host-Only:** Al incorporar el segundo adaptador de red en VirtualBox para habilitar comunicación directa con Windows, la interfaz `enp0s8` aparecía sin dirección IPv4 asignada al consultar `ip -4 a`.
  * **Solución:** Se inspeccionó el estado con `nmcli device` y se activó la interfaz mediante `sudo nmcli device connect enp0s8`, obteniendo de inmediato la IP `192.168.56.101/24`.
* **Incidente 2 — Error al expandir comodines en `/root/`:** Al ejecutar `sudo ls -lh /root/backups_interciclo/*.bak` desde el usuario `centosmin`, el intérprete Bash devolvió *No existe el fichero o el directorio* porque la expansión del asterisco ocurre antes de elevar privilegios con `sudo`.
  * **Solución:** Se listó el contenido indicando directamente la ruta del directorio (`sudo ls -lh /root/backups_interciclo/`), visualizando todos los respaldos sin errores.
