# 03 — Servicio 03: Acceso Remoto Seguro (`sshd`)

## 01 Arquitectura y Requisitos
El servicio OpenSSH (`sshd`) proporciona administración remota cifrada sobre la red. Como medida de endurecimiento (*hardening*), se modificó su puerto de escucha predeterminado (`22/TCP`) hacia el puerto personalizado `2222/TCP` para mitigar intentos de conexión automatizados, validando el acceso desde la máquina hospedadora Windows mediante el nombre de dominio `ssh.jesseniaquinde.lab` (Modalidad Individual).

* **Hostname del servidor:** `srv-jesseniaquinde`
* **Dominio de acceso:** `ssh.jesseniaquinde.lab` (`192.168.56.101`)
* **Puerto personalizado utilizado:** `2222/TCP`
* **Paquetes instalados:** `openssh-server`, `policycoreutils-python-utils`
* **Rutas de archivos y respaldos:**
  * Archivo de configuración principal: `/etc/ssh/sshd_config`
  * Copias de seguridad previas: `/root/backups_interciclo/sshd_config_20261122_*.bak`

## 02 Despliegue y Configuración

Antes de modificar el puerto del servicio SSH, se generó una copia de seguridad con marca de tiempo en el directorio de respaldos:

```bash
sudo cp -p /etc/ssh/sshd_config /root/backups_interciclo/sshd_config_\$(date +%Y%m%d_%H%M%S).bak
sudo ls -lh /root/backups_interciclo/
```

Seguidamente, se editó `/etc/ssh/sshd_config` para establecer la directiva `Port 2222`, se aplicaron las reglas correspondientes en SELinux y FirewallD, y se reinició el demonio `sshd` verificando su escucha activa:

```bash
sudo sed -i 's/^#Port 22/Port 2222/g' /etc/ssh/sshd_config
sudo systemctl restart sshd
sudo ss -tlnp | grep 2222
```

## 03 Aseguramiento Seguridad SELinux/Firewall
* **SELinux:** Con SELinux operando en modo `Enforcing`, el servicio `sshd` tiene restringida la apertura de puertos distintos al `22`. Para permitir el puerto `2222/TCP` sin comprometer la seguridad del sistema, se registró el nuevo puerto dentro del tipo `ssh_port_t` mediante `semanage port`.
* **FirewallD:** Se autorizó explícitamente el tráfico entrante hacia el puerto `2222/TCP` en la zona `public`.

```bash
sudo semanage port -a -t ssh_port_t -p tcp 2222
sudo firewall-cmd --permanent --add-port=2222/tcp
sudo firewall-cmd --reload
getenforce && sudo firewall-cmd --list-all && sudo semanage port -l | grep ssh_port_t
```

## 04 Pruebas de Aceptación y Troubleshooting

### Evidencias Funcionales
1. **Verificación de escucha en puerto personalizado:** El comando `sudo ss -tlnp | grep 2222` confirmó que el proceso `sshd` se encuentra en estado `LISTEN` sobre `0.0.0.0:2222` y `[::]:2222`.
<img width="947" height="708" alt="download" src="https://github.com/user-attachments/assets/3ed87076-8a4a-4200-8dcc-e03b5c5ae538" />



2. **Auditoría de seguridad SELinux y FirewallD:** La ejecución conjunta de `getenforce`, `firewall-cmd --list-all` y `semanage port -l` validó SELinux en `Enforcing`, el puerto `2222/tcp` abierto en el cortafuegos y etiquetado como `ssh_port_t`.
<img width="1000" height="353" alt="download" src="https://github.com/user-attachments/assets/a859637c-5635-44f8-b8b0-0bc8980e6bd3" />


3. **Conexión remota desde cliente hospedador por dominio:** Desde la terminal CMD de Windows se ejecutó `ssh -p 2222 centosmin@ssh.jesseniaquinde.lab`. Tras aceptar la huella criptográfica ED25519 e ingresar la contraseña del usuario `centosmin`, se obtuvo acceso a la shell del servidor (`centosmin@srv-jesseniaquinde`), verificando la sesión establecida (`ESTAB`) entre `192.168.56.1` y `192.168.56.101:2222` mediante `ss -tn | grep 2222`.


### Troubleshooting (Incidente y Solución)
* **Incidente encontrado:** Tras cambiar el puerto de `sshd` al `2222`, la sesión administrativa por NAT (MobaXterm) dejó de conectar porque la regla de reenvío de puertos en VirtualBox apuntaba al puerto invitado `22`, y la primera prueba desde Windows con `ssh -p 2222 centosmin@ssh.jesseniaquinde.lab` arrojó *Connection timed out* por caché DNS desactualizada.
* **Solución aplicada:** Se modificó la regla de reenvío de puertos en VirtualBox actualizando el puerto invitado a `2222`, se limpió la caché DNS en Windows con `ipconfig /flushdns` y se comprobó la conexión exitosa mediante el nombre de dominio.
