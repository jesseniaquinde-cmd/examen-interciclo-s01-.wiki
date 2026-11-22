# 01 — Servicio 01: Servidor DNS (`named` / BIND)

## 01 Arquitectura y Requisitos
El servidor DNS implementa la resolución autoritativa de nombres de dominio para la zona directa privada `jesseniaquinde.lab`. Su función es traducir nombres lógicos amigables (`web`, `ssh`, `admin`, `ns1`, `srv`) hacia la dirección IP alcanzable del servidor, permitiendo que los clientes de la red accedan a los servicios sin depender de direcciones IP numéricas.

* **Hostname del servidor:** `srv-jesseniaquinde`
* **Direcciones IP de escucha:** `127.0.0.1`, `10.0.2.15` y `192.168.56.101`
* **Puertos utilizados:** `53/TCP` (transferencias/consultas largas) y `53/UDP` (consultas estándar)
* **Paquetes instalados:** `bind`, `bind-utils`
* **Rutas de archivos y respaldos:**
  * Archivo de configuración principal: `/etc/named.conf`
  * Archivo de zona directa: `/var/named/jesseniaquinde.lab.zone`
  * Copia de seguridad previa: `/root/backups_interciclo/named.conf_20261122_*.bak`

## 02 Despliegue y Configuración

<img width="1000" height="530" alt="download" src="https://github.com/user-attachments/assets/03c6f9f3-99e0-4c42-a3e9-30962c1ea271" />

Se instalaron los paquetes del servidor BIND y sus herramientas de diagnóstico (`dig` y `nslookup`), realizando inmediatamente el respaldo preventivo de `/etc/named.conf`:

```bash
sudo dnf install -y bind bind-utils
sudo cp -p /etc/named.conf /root/backups_interciclo/named.conf_\$(date +%Y%m%d_%H%M%S).bak
```

Se configuró `/etc/named.conf` para escuchar peticiones en las interfaces locales y de red, permitir consultas desde los clientes del laboratorio y declarar la zona maestra `jesseniaquinde.lab`:

```text
options {
    listen-on port 53 { 127.0.0.1; 10.0.2.15; 192.168.56.101; };
    listen-on-v6 port 53 { ::1; };
    directory   "/var/named";
    allow-query     { any; };
    recursion yes;
    dnssec-validation no;
    ...
};

zone "jesseniaquinde.lab" IN {
    type master;
    file "jesseniaquinde.lab.zone";
    allow-update { none; };
};
```

A continuación, se creó el archivo de zona directa `/var/named/jesseniaquinde.lab.zone` definiendo el registro de inicio de autoridad (`SOA`), el servidor de nombres (`NS`) y los registros de dirección IPv4 (`A`) asociados al servidor y a cada servicio:

```text
\$TTL 86400
@   IN  SOA ns1.jesseniaquinde.lab. admin.jesseniaquinde.lab. (
            2026112202  ; Serial
            3600        ; Refresh
            1800        ; Retry
            604800      ; Expire
            86400 )     ; Minimum TTL

; Registro NS (Servidor de nombres)
@       IN  NS      ns1.jesseniaquinde.lab.

; Registros A (Asociados al servidor y servicios)
ns1     IN  A       192.168.56.101
srv     IN  A       192.168.56.101
web     IN  A       192.168.56.101
www     IN  A       192.168.56.101
ssh     IN  A       192.168.56.101
admin   IN  A       192.168.56.101
```

Finalmente, se asignaron los permisos propietarios al grupo `named`, se validó la sintaxis de los archivos y se habilitó el arranque automático del servicio:

```bash
sudo chown root:named /var/named/jesseniaquinde.lab.zone
sudo chmod 640 /var/named/jesseniaquinde.lab.zone
sudo named-checkconf
sudo named-checkzone jesseniaquinde.lab /var/named/jesseniaquinde.lab.zone
sudo systemctl enable --now named
```

## 03 Aseguramiento Seguridad SELinux/Firewall
* **FirewallD:** Se añadió de forma permanente el servicio `dns` en la zona `public`, abriendo únicamente los puertos `53/TCP` y `53/UDP`.
* **SELinux:** Se verificó mediante `semanage port` que el puerto `53` en TCP y UDP esté asignado al contexto `dns_port_t` y que los archivos dentro de `/var/named/` mantengan el contexto `named_zone_t`, permitiendo al demonio `named` leer la zona bajo SELinux `Enforcing`.

```bash
sudo firewall-cmd --permanent --add-service=dns
sudo firewall-cmd --reload
sudo semanage port -l | grep dns_port_t
```

## 04 Pruebas de Aceptación y Troubleshooting

### Evidencias Funcionales
1. **Validación sintáctica e interna en el servidor (`dig` y `nslookup`):** `named-checkzone` retornó `OK`, `systemctl is-active named` devolvió `active`, y las consultas `dig` y `nslookup` respondieron con estado `NOERROR` entregando `ns1.jesseniaquinde.lab.` y las direcciones configuradas.

<img width="1000" height="625" alt="download" src="https://github.com/user-attachments/assets/bfd79d54-8f50-4ea7-b29f-7c1fd54cae41" />


2. **Resolución desde la máquina hospedadora (Windows):** Desde la consola CMD de Windows se ejecutó `nslookup web.jesseniaquinde.lab 192.168.56.101`, `nslookup ssh.jesseniaquinde.lab 192.168.56.101` y `nslookup admin.jesseniaquinde.lab 192.168.56.101`, obteniendo en todos los casos la resolución exacta hacia `192.168.56.101`.
<img width="872" height="652" alt="download" src="https://github.com/user-attachments/assets/7b4dea53-3993-4401-a1fd-efd9b90a5f52" />


### Troubleshooting (Incidente y Solución)
* **Incidente encontrado:** Durante la configuración inicial de `/etc/named.conf` se generó una definición duplicada de la zona `jesseniaquinde.lab` y, posteriormente, al probar `nslookup` desde Windows a través de reenvío de puertos NAT en puerto `5353`, el cliente reportaba *No response from server* debido a limitaciones de traducción UDP en modo NAT.
* **Solución aplicada:** Se reconstruyó `/etc/named.conf` de forma limpia validando con `named-checkconf` sin errores, y se enlazó el servicio DNS a la interfaz Host-Only (`192.168.56.101`), permitiendo consultas directas por el puerto estándar `53` desde Windows.
<img width="1000" height="548" alt="download" src="https://github.com/user-attachments/assets/27d18ffb-cdb5-4149-b040-9cd8aa22f634" />