# 00 - Entorno Base

## 1. Arquitectura y requisitos

**Sistema operativo:** CentOS Stream 10  
**Nombre del servidor:** srv-kefrt  
**Dominio:** kefrt.lab  
**Dirección IP:** 10.0.2.15  
**Interfaz de red:** enp0s3  

El servidor proporciona los servicios DNS, HTTPD y SSH dentro de una red de laboratorio.

## 2. Configuración del entorno

Se configuró el nombre del servidor y la dirección IP de la máquina.

Se instalaron y configuraron los servicios necesarios para el funcionamiento del servidor.

## 3. Seguridad: firewall y SELinux

Se verificó el estado de SELinux mediante:

`getenforce`

Resultado: Enforcing.

Se habilitaron los servicios necesarios en el firewall:

- DNS
- HTTP
- SSH

## 4. Pruebas de aceptación

Se realizaron las siguientes comprobaciones:

- Verificación de conectividad mediante ping.
- Comprobación del servicio DNS.
- Verificación del servicio HTTPD.
- Comprobación del servicio SSH.
- Verificación del estado del firewall y SELinux.

## 5. Respaldos

Se creó la carpeta `/root/respaldos` para almacenar copias de seguridad de las configuraciones DNS, HTTPD y SSH.
