# 03 - Acceso Remoto SSH en Puerto Personalizado

## 01 Arquitectura y Requisitos
* **Rol del servicio:** Servicio de administración remota cifrada mediante protocolo SSH operando en puerto personalizado (`2222/TCP`) y accesible mediante el nombre de dominio `ssh.corte.lab`.
* **Hostname asignado:** `srv-corte`
* **Direccionamiento IP:** `192.168.100.132`
* **Puertos utilizados:** `2222/TCP` (SSH personalizado)
* **Paquetes instalados:** `openssh-server`, `policycoreutils-python-utils`
* **Rutas de archivos de configuración y respaldos:**
  * Configuración principal: `/etc/ssh/sshd_config`
  * Respaldo previo: `/root/respaldo_interciclo/sshd_config.<fecha_hora>`

## 02 Despliegue y Configuración
1. **Respaldo previo obligatorio:**
```bash
sudo cp -p /etc/ssh/sshd_config /root/respaldo_interciclo/sshd_config.\$(date +%F_%H%M%S)
```

2. **Cambio de puerto en `/etc/ssh/sshd_config`:**
```bash
sudo sed -i 's/^#Port 22/Port 2222/' /etc/ssh/sshd_config
grep "^Port" /etc/ssh/sshd_config
```

3. **Reinicio y verificación del servicio:**
```bash
sudo systemctl restart sshd
sudo ss -tulpn | grep 2222
```

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Registro del puerto personalizado en SELinux:**
```bash
sudo dnf install -y policycoreutils-python-utils
sudo semanage port -a -t ssh_port_t -p tcp 2222
sudo semanage port -l | grep ssh
```
* **Reglas de Firewall (`firewalld`):**
```bash
sudo firewall-cmd --add-port=2222/tcp --permanent
sudo firewall-cmd --reload
```

## 04 Pruebas de Aceptación y Troubleshooting
* **Evidencias funcionales desde cliente Windows:**
```cmd
ssh -p 2222 chrisspatoby2008@ssh.corte.lab
```

![Evidencia Acceso SSH](https://github.com/christiancorte08-cyber/servicios-linux-corte_chriss/blob/main/img/16parteinterciclo.png)


* **Incidente encontrado y solución aplicada:**
  * **Incidente:** Al intentar conectar desde Windows con `ssh -p 2222 chrisspatoby2008@ssh.corte.lab`, la terminal devolvió `Connection refused` porque `sshd` aún no escuchaba en el puerto `2222` / SELinux bloqueaba el enlace al nuevo puerto.
  * **Solución:** Se registró el puerto `2222/tcp` bajo el tipo `ssh_port_t` en SELinux con `semanage port`, se habilitó en `firewalld` y se reinició `sshd`.
