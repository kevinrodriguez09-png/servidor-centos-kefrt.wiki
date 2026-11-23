# 01 - Servicio DNS

## 1. Arquitectura y requisitos

El servicio DNS permite traducir nombres de dominio en direcciones IP.

**Dominio:** kefrt.lab  
**Servidor DNS:** ns1.kefrt.lab  
**Dirección IP:** 10.0.2.15  
**Archivo de zona:** /var/named/kefrt.lab.zone

## 2. Despliegue y configuración

Se instaló BIND mediante:

`sudo dnf install bind bind-utils -y`

Se configuró la zona directa kefrt.lab y los registros:

- ns1 → 10.0.2.15
- web → 10.0.2.15
- ssh → 10.0.2.15

Se verificó la configuración con:

`sudo named-checkconf`

`sudo named-checkzone kefrt.lab /var/named/kefrt.lab.zone`

## 3. SELinux y firewall

Se habilitó el servicio DNS en el firewall.

Se verificó SELinux mediante:

`getenforce`

Resultado: Enforcing.

## 4. Pruebas de aceptación y solución de problemas

Se realizaron consultas DNS mediante:

`dig @127.0.0.1 web.kefrt.lab`

También se comprobó la resolución con:

`getent hosts web.kefrt.lab`

Se verificó que el nombre web.kefrt.lab resolviera a la dirección 10.0.2.15.

## 5. Respaldo

Se guardó una copia del archivo de zona en:

`/root/respaldos/kefrt.lab.zone`