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

<img width="1279" height="935" alt="imagen 1" src="https://github.com/user-attachments/assets/6b4e5123-931d-482a-83bf-285bc8e79bf8" />

Se comprobó que SELinux permaneciera en modo Enforcing, manteniendo las protecciones del sistema.

## 4. Pruebas de Aceptación y Troubleshooting

Se comprobó el estado del servidor web mediante:

`systemctl status httpd`

<img width="783" height="501" alt="imagen10" src="https://github.com/user-attachments/assets/82ef1b87-bdca-42b1-8aae-aaeb905fdbc9" />

Se verificó la respuesta HTTP utilizando:

`curl -I http://web.kefrt.lab`

Se obtuvo una respuesta HTTP 200 OK.

<img width="790" height="217" alt="imagen11" src="https://github.com/user-attachments/assets/295f0d02-172f-4a30-a866-460ee223f2eb" />

Finalmente, se ingresó desde Firefox al dominio:

`http://web.kefrt.lab`

La página web se visualizó correctamente.

<img width="1279" height="935" alt="imagen 1" src="https://github.com/user-attachments/assets/37168a2a-124a-45f4-929e-40c976a23caf" />
