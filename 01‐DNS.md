# 01 - Servidor DNS

## 1. Arquitectura y Requisitos

Se configuró un servidor DNS utilizando BIND para administrar la resolución de nombres dentro del dominio kefrt.lab.

- Hostname: srv-kefrt
- Dominio: kefrt.lab
- Servidor DNS: ns1.kefrt.lab
- Dirección IP: 10.0.2.15
- Puerto DNS: 53
- Archivo de zona: /var/named/kefrt.lab.zone

## 2. Despliegue y Configuración

Se instalaron los paquetes necesarios para el funcionamiento del servicio DNS:

`bind bind-utils`

Se configuró la zona directa kefrt.lab y se agregaron registros para los servicios web y SSH.

Se verificó la configuración y se habilitó el servicio named para iniciar automáticamente.

## 3. Aseguramiento de Seguridad SELinux/Firewall

Se verificó que SELinux permaneciera activo mediante el comando getenforce.

Se habilitó el servicio DNS en el firewall para permitir las consultas por el puerto 53.

Se comprobó la configuración mediante firewall-cmd --list-services.

## 4. Pruebas de Aceptación y Troubleshooting

Se verificó el estado del servicio DNS mediante:

`systemctl status named`

Se validó la zona con:

`named-checkzone kefrt.lab /var/named/kefrt.lab.zone`

También se realizaron consultas DNS mediante:

`dig @127.0.0.1 web.kefrt.lab`

Se comprobó la resolución del dominio mediante:

`getent hosts web.kefrt.lab`

El dominio web.kefrt.lab resolvió correctamente a la dirección IP 10.0.2.15.