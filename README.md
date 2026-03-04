# 🛰️ Primer Parcial – Servicios Telemáticos

**Autor:** Samuel  
**Fecha:** Marzo 2026  

---

## 🚀 Descripción General

Implementación de un sistema **DNS maestro–esclavo** con **Bind9**, un **servidor web Apache con compresión GZIP**, y acceso externo mediante **Ngrok**.  
Todo el trabajo fue documentado, probado y subido a GitHub.

---

## ⚙️ Infraestructura

| Rol | Hostname | IP | Descripción |
|-----|-----------|----|--------------|
| Maestro | maestro.empresa.local | 192.168.50.2 | Servidor DNS principal |
| Esclavo | servidor.empresa.local | 192.168.50.3 | Replica DNS + Apache GZIP |
| Cliente | — | 192.168.50.X | Para pruebas de resolución |

---

## 🌐 DNS Maestro–Esclavo (Bind9)

### Maestro
- Zona directa con registros:
  ```bash
  www     IN  A       192.168.50.3
  www     IN  AAAA    ::1
  ftp     IN  CNAME   www
  parcial IN  A       192.168.50.3

# 🛰️ Primer Parcial – Servicios Telemáticos

**Autor:** Samuel  
**Fecha:** Marzo 2026  

---

## 🚀 Descripción General

Implementación de un sistema **DNS maestro–esclavo** con **Bind9**, un **servidor web Apache con compresión GZIP**, y acceso externo mediante **Ngrok**.  
Todo el trabajo fue documentado, probado y subido a GitHub.

---

## ⚙️ Infraestructura

| Rol | Hostname | IP | Descripción |
|-----|-----------|----|--------------|
| Maestro | maestro.empresa.local | 192.168.50.2 | Servidor DNS principal |
| Esclavo | servidor.empresa.local | 192.168.50.3 | Replica DNS + Apache GZIP |
| Cliente | — | 192.168.50.X | Para pruebas de resolución |

---

## 🌐 DNS Maestro–Esclavo (Bind9)

### Maestro
- Zona directa con registros:
  ```bash
  www     IN  A       192.168.50.3
  www     IN  AAAA    ::1
  ftp     IN  CNAME   www
  parcial IN  A       192.168.50.3


Pruebas
dig @127.0.0.1 parcial.empresa.local +short → 192.168.50.3
dig @127.0.0.1 -x 192.168.50.3 +short → servidor.empresa.local.

### Esclavo
- zone "empresa.local" {
    type slave;
    masters { 192.168.50.2; };
    file "/var/lib/bind/db.empresa.local";
};

Sincroniza automaticamente con el maestro
Si se apaga sigue resolviendo
dig @localhost parcial.empresa.local +short → 192.168.50.3

🌍 Apache con Compresión GZIP
Servidor web activo en el esclavo (192.168.50.3).
Configuración mod_deflate:
AddOutputFilterByType DEFLATE text/html text/plain text/css application/javascript
SetEnvIfNoCase Request_URI \.(?:gif|jpg|jpeg|png|mp4)$ no-gzip dont-vary

### Verificacion
curl -I http://parcial.empresa.local
curl -H "Accept-Encoding: gzip" -I http://parcial.empresa.local
# → Content-Encoding: gzip


🌎 Acceso Externo (Ngrok)
Túnel HTTPS activo desde el host:

ngrok config add-authtoken 
ngrok http 80
# → https://xxxx.ngrok-free.app

💾 Archivos Principales
db.empresa.local.maestro
db.192.maestro
named.conf.local.maestro
named.conf.options.maestro
named.conf.local.esclavo
db.empresa.local.esclavo

🧠 Conclusión
Se implementó correctamente un sistema DNS maestro–esclavo con seguridad y tolerancia a fallos, un servidor web Apache con compresión GZIP, y acceso remoto mediante Ngrok.
Todos los requerimientos del parcial fueron cumplidos y verificados.
