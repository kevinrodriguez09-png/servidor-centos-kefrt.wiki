# 02 - Servidor Web HTTPD

## 1. Arquitectura y Requisitos

Se implementó un servidor web utilizando Apache HTTPD para proporcionar acceso a una página web mediante el dominio web.kefrt.lab.

- Hostname: srv-kefrt
- Dominio web: web.kefrt.lab
- Dirección IP: 10.0.2.15
- Puerto HTTP: 80
- Directorio web: /var/www/html/
- Archivo principal: /var/www/html/index.html

## 2. Despliegue y Configuración

Se instaló el servicio Apache HTTPD y se habilitó su inicio automático.

Se configuró el contenido de la página web dentro del directorio /var/www/html/.

Se inició el servicio mediante systemctl y se verificó su funcionamiento utilizando curl.

## 3. Aseguramiento de Seguridad SELinux/Firewall

Se habilitó el servicio HTTP en el firewall para permitir el acceso a la página web mediante el puerto 80.

Se comprobó que SELinux permaneciera en modo Enforcing, manteniendo las protecciones del sistema.

## 4. Pruebas de Aceptación y Troubleshooting

Se comprobó el estado del servidor web mediante:

`systemctl status httpd`

Se verificó la respuesta HTTP utilizando:

`curl -I http://web.kefrt.lab`

Se obtuvo una respuesta HTTP 200 OK.

Finalmente, se ingresó desde Firefox al dominio:

`http://web.kefrt.lab`

La página web se visualizó correctamente.