# 00 - Entorno Base, Conectividad y Gestión de Respaldos

## 01 Arquitectura y Requisitos
* **Rol del componente:** Servidor base sobre CentOS Stream 10 encargado de alojar los servicios de red (DNS, HTTP y SSH) con conectividad hacia Internet y gestión centralizada de respaldos.
* **Hostname asignado:** `srv-corte`
* **Usuario administrador:** `chrisspatoby2008`
* **Direccionamiento IP:** `192.168.100.132` (Adaptador Puente / Bridged)
* **Puertos utilizados:** ICMP (pruebas de conectividad)
* **Paquetes instalados:** `iproute`, `iputils`, `systemd` (base del sistema)
* **Rutas de archivos de configuración y respaldos:**
  * Configuración de red y hostname: `/etc/hostname`
  * Directorio centralizado de respaldos: `/root/respaldo_interciclo/`

## 02 Despliegue y Configuración
Se configuró el hostname personalizado del servidor, se verificó el direccionamiento IPv4 asignado, se comprobó la salida a Internet mediante el envío de 10 paquetes ICMP y se creó el directorio de respaldos previos:

```bash
# Configuración de hostname personalizado
sudo hostnamectl set-hostname srv-corte
exec bash
hostnamectl

# Verificación de dirección IP y conectividad externa (10 paquetes)
ip -4 addr show
ping -c 10 8.8.8.8

# Creación del directorio dedicado de respaldos
sudo mkdir -p /root/respaldo_interciclo
```

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Firewall (`firewalld`):** Servicio activo en zona `public` filtrando tráfico entrante por defecto (`sudo systemctl status firewalld`).
* **SELinux:** Modo `Enforcing` activo y verificado mediante `getenforce`.

## 04 Pruebas de Aceptación y Troubleshooting
* **Evidencias funcionales:**
  * Identificación del prompt `chrisspatoby2008@srv-corte` y salida de `ip -4 addr show` mostrando `192.168.100.132`.
  * Resultado exitoso de `ping -c 10 8.8.8.8` con `0% packet loss`.
  
![Evidencia Entorno Base](https://github.com/christiancorte08-cyber/servicios-linux-corte_chriss/blob/main/img/1parteinterciclo.png)
* **Incidente encontrado y solución aplicada:**
  * **Incidente:** El adaptador de red en modo NAT impedía que el equipo anfitrión Windows se comunicara directamente con la máquina virtual.
  * **Solución:** Se cambió el adaptador de red de la VM a **Adaptador Puente (Bridged)**, obteniendo una IP dentro de la red local (`192.168.100.132`) con acceso tanto al host Windows como a Internet.
