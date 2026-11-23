# 03 - Servidor SSH

## 1. Arquitectura y requisitos

Se configuró el servicio SSH para permitir el acceso remoto seguro al servidor CentOS.

- Hostname: srv-kefrt
- Dominio SSH: ssh.kefrt.lab
- Dirección IP: 10.0.2.15
- Usuario: kefrt
- Puerto SSH personalizado: 2222
- Archivo de configuración: /etc/ssh/sshd_config

## 2. Despliegue y configuración

Se verificó la instalación del servicio SSH y se modificó su configuración para utilizar el puerto personalizado 2222.

Se habilitó el servicio sshd para iniciar automáticamente y se comprobó su funcionamiento.

Se realizó una copia de seguridad del archivo sshd_config antes de modificarlo.

## 3. Seguridad SELinux/Firewall

Se verificó el estado de SELinux mediante el comando `getenforce`.

Se habilitó el puerto 2222/tcp en el firewall para permitir conexiones SSH mediante el puerto personalizado.

<img width="760" height="118" alt="imagen15" src="https://github.com/user-attachments/assets/eefc8951-d42d-41a6-a82d-e90b86ee1e41" />


## 4. Pruebas de aceptación y solución de problemas

Se verificó el estado del servicio mediante `systemctl status sshd`.

<img width="786" height="481" alt="imagen13" src="https://github.com/user-attachments/assets/39b46376-9591-405c-8cd0-275fc7313f39" />

Se comprobó el puerto configurado mediante:

`grep -i '^Port' /etc/ssh/sshd_config`

<img width="723" height="60" alt="imagen14" src="https://github.com/user-attachments/assets/dd62fa82-3854-47c9-a649-2313ec8da6ed" />

Se verificó el puerto permitido en el firewall mediante:

`firewall-cmd --list-ports`

Finalmente, se comprobó la conexión SSH utilizando:

`ssh -p 2222 kefrt@ssh.kefrt.lab`

La conexión se realizó correctamente.

<img width="762" height="60" alt="imagen16" src="https://github.com/user-attachments/assets/28f212ae-f785-4c7a-bb20-b0520c5e2c77" />
