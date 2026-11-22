# 01 - Servicio DNS (named / BIND)

## 01 Arquitectura y Requisitos
* **Rol del servicio:** Hacer visible y legible el dominio creado(zona directa) para el dominio interno `corte.lab`.
* **Hostname asignado:** `serv-corte`
* **Direccionamiento IP:** `192.168.100.132`
* **Puertos utilizados:** `53/TCP` y `53/UDP` (DNS)
* **Paquetes instalados:** `bind`, `bind-utils`
* **Rutas de archivos de configuración y respaldos:**
  * Configuración principal: `/etc/named.conf`
  * Archivo de zona directa: `/var/named/fwd.corte.lab.db`
  * Respaldo previo: `/root/respaldo_interciclo/named.conf.<fecha_hora>`

## 02 Despliegue y Configuraciones
1. **Instalación y respaldo previo:**
```bash
sudo dnf install -y bind bind-utils
sudo cp -p /etc/named.conf /root/respaldo_interciclo/named.conf.$(date +%F_%H%M%S)
```

2. **Bloque configurado en `/etc/named.conf`:**
```text
options {
        listen-on port 53 { any; };
        allow-query     { any; };
        ...
};

zone "corte.lab" IN {
        type master;
        file "fwd.corte.lab.db";
        allow-update { none; };
};
```

3. **Archivo a la zona directa (`/var/named/fwd.corte.lab.db`):**
```text
\$TTL 86400
@   IN  SOA     ns1.corte.lab. root.corte.lab. (
                2026112101  ; Serial
                3600        ; Refresh
                1800        ; Retry
                604800      ; Expire
                86400 )     ; Minimum TTL
; Registros NS
@       IN  NS      ns1.corte.lab.
; Registros A
ns1     IN  A       192.168.100.132
web     IN  A       192.168.100.132
ssh     IN  A       192.168.100.132
admin   IN  A       192.168.100.132
```

4. **Validación de sintaxis y arranque del servicio:**
```bash
sudo chown root:named /var/named/fwd.corte.lab.db
sudo named-checkconf
sudo named-checkzone corte.lab /var/named/fwd.corte.lab.db
sudo systemctl enable --now named
```

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Reglas de Firewall (`firewalld`):**
```bash
sudo firewall-cmd --add-service=dns --permanent
sudo firewall-cmd --reload
```
* **SELinux:** Mantuve el contexto `named_zone_t` en `/var/named/fwd.corte.lab.db` y la propiedad `root:named` para permitir la lectura de forma segura por el demonio `named` sin deshabilitar el SELinux.

## 04 Pruebas de Aceptación y Troubleshooting
* **Evidencias funcionales desde cliente Windows:**
```cmd
ipconfig /flushdns
nslookup web.corte.lab
nslookup ssh.corte.lab
```

![Evidencia Servicio DNS](https://github.com/christiancorte08-cyber/servicios-linux-corte_chriss/blob/main/img/8parteinterciclo.png)

* **Incidente encontrado y solución que aplique:**
  * **Incidente:** Al ejecutar `ipconfig /flushdns` en Windows se recibió el error *"La operación solicitada requiere elevación"*, y mi Windows seguía usando caché antigua.
  * **Solución:** Ejecute el Símbolo del sistema (CMD) en modo **Administrador** y se asignó `192.168.100.132` como DNS preferido en el adaptador activo de mi red de internet(`Wi-Fi 2`).
