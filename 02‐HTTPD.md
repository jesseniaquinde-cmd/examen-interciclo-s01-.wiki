# 02 — Servicio 02: Servidor Web Apache (`httpd`)

## 01 Arquitectura y Requisitos
El servidor web Apache (`httpd`) tiene como rol publicar contenido HTTP accesible desde el navegador de la máquina hospedadora utilizando el nombre de dominio `web.jesseniaquinde.lab` resuelto previamente por el servidor DNS propio. De acuerdo con los requerimientos de la **Modalidad Individual**, se conserva la página de prueba oficial de Apache en CentOS, incorporando el identificador de autoría del estudiante y el logo institucional.

* **Hostname del servidor:** `srv-jesseniaquinde`
* **URL de acceso:** `http://jesseniaquinde.lab` (`192.168.56.101`)
* **Puerto utilizado:** `80/TCP`
* **Paquetes instalados:** `httpd`
* **Rutas de archivos y respaldos:**
  * Archivo de configuración principal: `/etc/httpd/conf/httpd.conf`
  * Raíz de documentos web: `/var/www/html/index.html` y `/var/www/html/logo.png`
  * Copias de seguridad previas: `/root/backups_interciclo/httpd.conf_20261122_*.bak` e `index.html_20261122_*.bak`

## 02 Despliegue y Configuración

Se instaló el paquete `httpd` y se respaldó su archivo principal de configuración antes de realizar cualquier intervención:

```bash
sudo dnf install -y httpd
sudo cp -p /etc/httpd/conf/httpd.conf /root/backups_interciclo/httpd.conf_\$(date +%Y%m%d_%H%M%S).bak
```

Para mantener la página de prueba oficial de CentOS en `/var/www/html/` sin alterar su estructura base, se copiaron los archivos de plantilla del sistema, se respaldó el `index.html` original, se trasladó el logo institucional (`logo.png`) a la raíz web y se insertó una barra superior identificativa con los datos de autoría:

```bash
sudo cp -r /usr/share/testpage/* /var/www/html/ 2>/dev/null || sudo cp -r /usr/share/httpd/noindex/* /var/www/html/
sudo cp -p /var/www/html/index.html /root/backups_interciclo/index.html_\$(date +%Y%m%d_%H%M%S).bak
sudo mv "/home/centosmin/Documentos/logopag (1).png" /var/www/html/logo.png
sudo chmod 644 /var/www/html/logo.png

sudo sed -i 's|<body[^>]*>|&\n<div style="background:#262577; color:#ffffff; text-align:center; padding:15px; font-family:sans-serif; border-bottom:4px solid #932279;"><img src="logo.png" alt="Logo Institucional" style="height:70px; vertical-align:middle; margin-right:15px;"><span style="font-size:17px;"><strong>Servidor Web Apache (httpd)</strong> \| Estudiante: <strong>Jessenia Quinde</strong> \| Host: <strong>srv-jesseniaquinde</strong> \| Dominio: <strong>web.jesseniaquinde.lab</strong></span></div>|' /var/www/html/index.html
```

Finalmente, se habilitó e inició el demonio `httpd`:

```bash
sudo systemctl enable --now httpd
sudo systemctl status httpd --no-pager
```

## 03 Aseguramiento Seguridad SELinux/Firewall
* **FirewallD:** Se habilitó el servicio `http` en la zona `public` para autorizar el tráfico entrante por el puerto `80/TCP`.
* **SELinux:** Dado que el archivo del logo fue movido desde el directorio personal del usuario (`/home/centosmin/Documentos/`), conservaba originalmente el contexto `user_home_t`, lo que impide su lectura por procesos web bajo SELinux `Enforcing`. Se ejecutó `restorecon` para reetiquetar todo el contenido de `/var/www/html/` con el tipo `httpd_sys_content_t`.

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
sudo restorecon -Rv /var/www/html/
sudo semanage port -l | grep http_port_t
```

## 04 Pruebas de Aceptación y Troubleshooting

### Evidencias Funcionales
1. **Verificación de estado del servicio:** `sudo systemctl status httpd` confirmó el servicio como `active (running)` y `enabled`.
<img width="1000" height="327" alt="download" src="https://github.com/user-attachments/assets/6d4b7142-9a2f-4580-9998-88bd1372f6c3" />


2. **Acceso web mediante resolución DNS desde Windows:** Configurando `192.168.56.101` como servidor DNS preferido en el adaptador de red de Windows y accediendo desde el navegador a `http://jesseniaquinde.lab`, se visualizó correctamente la página oficial de prueba de Apache/CentOS junto con el logo institucional de **UCUENCATEC** y el encabezado con el nombre de la estudiante (`Jessenia Quinde`) y el servidor (`srv-jesseniaquinde`).


<img width="1000" height="501" alt="download" src="https://github.com/user-attachments/assets/6cc9393a-f9cb-498b-b135-5840b6240beb" />

### Troubleshooting (Incidente y Solución)
* **Incidente encontrado:** Tras actualizar el registro `A` de `web.jesseniaquinde.lab` en el servidor DNS de `10.0.2.15` a `192.168.56.101`, el navegador de Windows arrojaba el error `ERR_CONNECTION_TIMED_OUT` debido a que el cliente mantenía almacenada en caché la dirección IP anterior.
* **Solución aplicada:** Se ejecutó el comando `ipconfig /flushdns` en la consola de Windows con privilegios de administrador para purgar la caché de resolución DNS, tras lo cual el navegador resolvió inmediatamente la nueva IP y cargó el sitio completo.
