# Examen Práctico de Interciclo — Infraestructura de Servicios de Red en Linux

* **Asignatura:** S01
* **Estudiante:** Jessenia Quinde
* **Modalidad:** Individual
* **Entorno de Virtualización:** Oracle VM VirtualBox
* **Sistema Operativo:** CentOS Stream 10
* **Hostname del Servidor:** `srv-jesseniaquinde`
* **Dominio Configurado:** `jesseniaquinde.lab`

## Resumen del Proyecto
El presente proyecto documenta el despliegue, aseguramiento (hardening) y validación funcional de una infraestructura integrada de servicios de red sobre Linux (DNS, Servidor Web Apache y Acceso Remoto Seguro SSH). Toda la configuración se realizó bajo buenas prácticas de administración de sistemas, manteniendo activos los mecanismos de control de acceso obligatorio (SELinux en modo *Enforcing*) y filtrado de paquetes (*FirewallD*), así como la generación previa de copias de seguridad con marca de tiempo antes de intervenir cualquier archivo crítico.

## Estructura de la Documentación
1. [[00-Entorno-Base]] — Identificación del nodo, direccionamiento de red, conectividad externa y gestión de respaldos.
2. [[01-DNS]] — Implementación y validación autoritativa del servidor DNS (`named` / BIND).
3. [[02-HTTPD]] — Despliegue y validación del servidor Web Apache (`httpd`) con identidad institucional.
4. [[03-SSH]] — Aseguramiento de acceso remoto SSH en puerto personalizado (`2222/TCP`) y validación por dominio.
