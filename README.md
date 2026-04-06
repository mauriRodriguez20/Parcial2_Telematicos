# Parcial 2 — Servicios Telemáticos
**Universidad Autónoma de Occidente**  
**Facultad de Ingeniería — Departamento de Telemática**  
**Estudiante:** Mauriel Rodríguez Ospina  
**Docente:** Oscar H. Mondragón  
**Fecha:** Abril 7 de 2026  

---

## Descripción del proyecto

Implementación práctica de tres servicios de red seguros utilizando máquinas virtuales aprovisionadas con Vagrant y VirtualBox. Cada servicio demuestra el uso de cifrado, autenticación y control de acceso mediante firewall UFW.

### Topología
- **Servidor 1** (`192.168.50.3`): Firewall UFW
- **Servidor 2** (`192.168.50.2`): Servidor FTPS (vsftpd) y SFTP (OpenSSH)
- **Cliente Linux** (`192.168.50.10`): Cliente de pruebas

---

## Parte 1 — FTP Seguro (FTPS) protegido por Firewall UFW

Implementación de un servidor FTP cifrado con TLS explícito usando vsftpd, protegido por un firewall UFW con política de denegación por defecto.

**Componentes:**
- Certificados SSL/TLS generados con OpenSSL (CA propia + certificado de servidor)
- vsftpd configurado en modo FTPS con TLS explícito
- UFW con puertos habilitados: 22 (SSH), 21 (control FTP), 50000-50010 (puertos pasivos)
- Verificación de cifrado con `openssl s_client` y Wireshark

**Archivos de configuración:**
- `Scripts/servidor2_vsftpd.conf` — Configuración vsftpd
- `Scripts/servidor2_ca.crt` — Certificado de la CA
- `Scripts/servidor2_server.crt` — Certificado del servidor
- `Scripts/servidor1_ufw_rules` — Reglas UFW servidor 1
- `Scripts/servidor2_ufw_rules` — Reglas UFW servidor 2

---

## Parte 2 — DNS sobre TLS (DoT)

Configuración de DNS sobre TLS en el cliente Linux usando systemd-resolved, cifrando todas las consultas DNS en el puerto 853.

**Componentes:**
- systemd-resolved configurado con DNSOverTLS=yes
- Servidores DNS: 1.1.1.1 y 8.8.8.8 (primarios), 9.9.9.9 y 8.8.4.4 (fallback)
- Verificación con resolvectl y comparación de tráfico en Wireshark (puerto 853 cifrado vs puerto 53 en texto claro)

**Archivos de configuración:**
- `Scripts/cliente_resolved.conf` — Configuración systemd-resolved

---

## Parte 3 — SFTP protegido por Firewall UFW

Implementación de transferencia segura de archivos usando SFTP sobre OpenSSH, protegida por UFW. A diferencia de FTPS, SFTP encapsula toda la comunicación en un único canal SSH cifrado.

**Componentes:**
- OpenSSH con subsistema SFTP habilitado
- UFW controlando acceso al puerto 22
- Captura de tráfico con tcpdump + análisis en Wireshark
- Tabla comparativa FTPS vs SFTP

**Archivos de configuración:**
- `Scripts/servidor2_sshd_config` — Configuración OpenSSH
- `Scripts/servidor2_ufw_rules` — Reglas UFW (puerto 22)

---

## Estructura del repositorio
Parcial_2/
├── Vagrantfile                     # Definición de las 3 VMs
├── README.md                       # Este archivo
└── Scripts/
├── servidor1_ufw_rules         # Reglas UFW Servidor 1
├── servidor2_vsftpd.conf       # Configuración vsftpd
├── servidor2_ca.crt            # Certificado CA
├── servidor2_server.crt        # Certificado servidor
├── servidor2_sshd_config       # Configuración SSH
├── servidor2_ufw_rules         # Reglas UFW Servidor 2
└── cliente_resolved.conf       # Configuración DNS over TLS

---

## Tecnologías utilizadas

- Vagrant + VirtualBox
- Ubuntu 20.04 (focal64)
- vsftpd, OpenSSL, OpenSSH
- UFW (Uncomplicated Firewall)
- systemd-resolved
- Wireshark, tcpdump
