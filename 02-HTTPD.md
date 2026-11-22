# 02 - Servidor Web (httpd / Apache)

## 01 Arquitectura y requisitos
* **Rol del servicio:** Servidor web HTTP se encarga de publicar la página de prueba que personalice en Apache con mi identificación como estudiante y el logo de la Ucuencatec, ademas de hacerlo accesible mediante la vía del dominio `web.corte.lab`.
* **Hostname asignado:** `srv-corte`
* **Direccionamiento IP:** `192.168.100.132`
* **Puertos utilizados:** `80/TCP` (HTTP)
* **Paquetes instalados:** `httpd`
* **Rutas de archivos de configuración y respaldos:**
  * Configuración principal: `/etc/httpd/conf/httpd.conf`
  * DocumentRoot / Página web: `/var/www/html/index.html` y `/var/www/html/ucuenca.png`
  * Respaldos previos: `/root/respaldo_interciclo/`

## 02 Despliegue y configuración
1. **Instalación, respaldo y arranque del servicio:**
```bash
sudo dnf install -y httpd
sudo cp -p /etc/httpd/conf/httpd.conf /root/respaldo_interciclo/httpd.conf.\$(date +%F_%H%M%S)
sudo systemctl enable --now httpd
```

2. **Despliegue de página de prueba institucional (`/var/www/html/index.html`):**
Se mantuvo la estructura visual de prueba de Apache en CentOS Stream 10 incorporando el logo local de la Universidad de Cuenca (`ucuenca.png`) y los datos de identificación del estudiante (`Christian Fabian Corte Tepan` - `chrisspatoby2008`).

## 03 Aseguramiento seguridad SELinux/Firewall
* **Reglas de Firewall (`firewalld`):**
```bash
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
```
* **SELinux:** Se restauró el contexto `httpd_sys_content_t` en los archivos alojados dentro de `/var/www/html/` para permitir su lectura por Apache:
```bash
sudo chmod 644 /var/www/html/index.html /var/www/html/ucuenca.png
sudo restorecon -Rv /var/www/html/
ls -Z /var/www/html/
```

## 04 Pruebas de aceptación y troubleshooting
* **Evidencias funcionales:**
  * La carga exitosa de `http://corte.lab` desde el navegador Microsoft Edge en Windows mostrando el encabezado de prueba de Apache, mis datos como estudiante y el logo de la Ucuenca tec.


![Evidencia Servidor Web](https://github.com/christiancorte08-cyber/servicios-linux-corte_chriss/blob/main/img/13parteinterciclo.png)

* **Incidente encontrado y solución que aplique:**
  * **Incidente:** Al probar el dominio en el navegador Opera no cargaba `http://corte.lab`, mientras que en Microsoft Edge sí funcionaba.
  * **Solución:** Opera tenía habilitado **DNS sobre HTTPS (DoH)**, omitiendo el servidor DNS local configurado en Windows. Se desactivó DNS sobre HTTPS en Opera GX y se validó el acceso mediante el DNS local `192.168.100.132`.
