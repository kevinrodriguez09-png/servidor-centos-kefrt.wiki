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

1. Identificación del usuario
<img width="723" height="48" alt="imagen1" src="https://github.com/user-attachments/assets/12fe021f-7622-4d41-83ec-c03fdabcaea4" />

2. Nombre del servidor 
<img width="721" height="40" alt="imagen2" src="https://github.com/user-attachments/assets/87fd13e0-afe0-4242-a23f-fa85d706e6bf" />

3. Dirección IP
<img width="797" height="115" alt="imagen3-png" src="https://github.com/user-attachments/assets/72f9a926-3de5-40d2-815f-b63a7891e623" />

Se realizaron las siguientes comprobaciones:

- Verificación de conectividad mediante ping.

- Comprobación del servicio DNS.
- Verificación del servicio HTTPD.
- Comprobación del servicio SSH.
- Verificación del estado del firewall y SELinux.

## 5. Respaldos

Se creó la carpeta `/root/respaldos` para almacenar copias de seguridad de las configuraciones DNS, HTTPD y SSH.
