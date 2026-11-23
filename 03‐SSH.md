# 03 - Servicio SSH

## 1. Arquitectura y requisitos

El servicio SSH permite administrar el servidor de forma remota mediante una conexión segura.

**Sistema operativo:** CentOS Stream 10  
**Servidor:** srv-kefrt  
**Dominio:** ssh.kefrt.lab  
**Dirección IP:** 10.0.2.15  
**Servicio:** OpenSSH Server  
**Puerto configurado:** 2222

## 2. Despliegue y configuración

Se instaló el servicio SSH mediante:

`sudo dnf install openssh-server -y`

Se configuró el servicio para utilizar el puerto personalizado 2222.

Se inició y habilitó el servicio:

`sudo systemctl enable --now sshd`

## 3. SELinux y firewall

Se verificó el estado de SELinux mediante:

`getenforce`

Resultado: Enforcing.

Se configuró el firewall para permitir el puerto SSH personalizado.

## 4. Pruebas de aceptación y solución de problemas

Se comprobó el estado del servicio:

`sudo systemctl status sshd`

Se verificó la resolución del dominio:

`getent hosts ssh.kefrt.lab`

La conexión SSH se realiza utilizando el dominio y el puerto personalizado 2222.

## 5. Respaldo

Se guardó una copia de la configuración SSH en:

`/root/respaldos/sshd_config`