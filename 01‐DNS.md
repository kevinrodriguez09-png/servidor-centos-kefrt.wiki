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

<img width="791" height="441" alt="imagen6" src="https://github.com/user-attachments/assets/055e79df-707a-42c5-9056-e8938946fb89" />

Se verificó SELinux mediante:

`getenforce`

Resultado: Enforcing.

## 4. Pruebas de aceptación y solución de problemas

Se realizaron consultas DNS mediante:

`dig @127.0.0.1 web.kefrt.lab`

<img width="793" height="494" alt="imagen8" src="https://github.com/user-attachments/assets/43e354bd-fadf-4927-a897-d99da2f4aa3c" />

También se comprobó la resolución con:

`getent hosts web.kefrt.lab`

<img width="787" height="77" alt="imagen7" src="https://github.com/user-attachments/assets/a563417e-e622-4b12-bb8e-62da37a6e7e6" />

Se verificó que el nombre web.kefrt.lab resolviera a la dirección 10.0.2.15.

<img width="698" height="76" alt="imagen9" src="https://github.com/user-attachments/assets/d10aa3d0-8ca4-4d83-ba3c-9c239b5dad52" />

## 5. Respaldo

Se guardó una copia del archivo de zona en:

`/root/respaldos/kefrt.lab.zone`