# 🛡️ Plan Maestro de Ciberseguridad
### De cero a Analista Junior (SOC/SecOps) y camino a especialización

Este plan une los dos planes que ya tenías más los requisitos reales que pegaste de varias vacantes (PriceSmart, SOC Tier 1-2, Analista SIEM/SOAR, etc.). Está ordenado de lo más general a lo más específico y de lo básico a lo avanzado, con teoría, herramientas, laboratorios y recursos en cada fase. Las fases 0-7 te dejan listo para postular como Analista Junior / SOC Tier 1; las fases 8-11 te llevan hacia un perfil semi-senior/especializado.

**Cómo usarlo:** sigue las fases en orden, pero la Fase 2 (Python/Bash) puedes llevarla en paralelo con cualquier otra. Dedica siempre tiempo a laboratorio, no solo a teoría. Documenta todo en un blog o repositorio de GitHub desde la Fase 0.

---

## 🗺️ Mapa rápido de fases

| Fase | Tema | Duración aprox. | Nivel |
|---|---|---|---|
| 0 | Fundamentos de IT (SO + Redes) | 4-6 semanas | Básico |
| 1 | Seguridad fundamental, normativa y criptografía | 3-4 semanas | Básico |
| 2 | Programación y automatización (Python/Bash) | 4 semanas (paralelo) | Básico-Intermedio |
| 3 | Redes avanzadas y análisis de tráfico | 3 semanas | Intermedio |
| 4 | Reconocimiento, OSINT y escaneo de redes | 2-3 semanas | Intermedio |
| 5 | Seguridad de aplicaciones web (OWASP) | 4 semanas | Intermedio |
| 6 | Pentesting y explotación | 4-5 semanas | Intermedio-Avanzado |
| 7 | Seguridad defensiva, SOC y SIEM/SOAR | 5-6 semanas | Intermedio-Avanzado |
| 8 | Respuesta a incidentes (IR) y threat intel | 3-4 semanas | Avanzado |
| 9 | Cloud Security (GCP/AWS/Azure) | 2-3 semanas | Avanzado |
| 10 | Certificaciones e inglés técnico | Continuo | Transversal |
| 11 | Especialización (elige rama) | Mes 12+ | Experto |

Con las fases 0-7 ya cumples el perfil de Analista Junior/SOC Tier 1. Con 8-11 llegas a Tier 2/3, Analista SecOps senior o tu especialización elegida.

---

## FASE 0 — Fundamentos de IT (4-6 semanas)

**0.1 Sistemas Operativos**
- Arquitectura de SO: kernel, procesos, hilos, memoria.
- Linux: `pwd`, `ls -la`, `cd`, `mkdir`, `cp`, `mv`, `rm`, `chmod`, `chown`, `sudo`, `systemctl`, `ps aux`, `top`, `find`.
- Windows: administración interna, Event Viewer, registro, GPO básicas, PowerShell intro.
- Usuarios, grupos, privilegios, servicios y daemons.

**0.2 Fundamentos de Redes**
- Modelo OSI (7 capas) y modelo TCP/IP.
- Direccionamiento: IPv4/IPv6, subredes, CIDR, NAT, IP pública vs privada.
- Protocolos: DNS, DHCP, HTTP/HTTPS, SSH, FTP, SMTP, ARP, ICMP.
- Dispositivos: hubs, switches, routers, access points.

**Laboratorios**
- Instalar VirtualBox/VMware, crear VM Ubuntu y trabajar solo desde terminal.
- Cisco Packet Tracer: armar una red con 2 PCs, switch, router, servidor DHCP/DNS simulado.

**Herramientas:** VirtualBox, Ubuntu Server/Desktop, Windows 10/11, Cisco Packet Tracer.

**Recursos:** Professor Messer — CompTIA A+ (220-1201/1202) y Network+ (N10-009) Study Groups y Training Courses; Neso Academy — playlist de Computer Networks.

---

## FASE 1 — Seguridad fundamental, normativa y criptografía (3-4 semanas)

- Tríada CIA, activos, amenazas, vulnerabilidades, riesgo.
- Controles físicos, administrativos y técnicos. Hardening básico.
- Marcos de referencia: ISO 27001, NIST CSF (Identify-Protect-Detect-Respond-Recover), CIS Controls, PCI-DSS.
- Criptografía: cifrado simétrico vs asimétrico, funciones hash (MD5, SHA-256), PKI, certificados digitales, SSL/TLS.

**Laboratorio:** generar hashes de archivos con Python (`hashlib`), crear certificado autofirmado, capturar un handshake TLS con Wireshark y explicarlo.

**Recursos:** Professor Messer — CompTIA Security+ (SY0-701) Study Groups y Training Course.

---

## FASE 2 — Programación y automatización (4 semanas, en paralelo)

**Python:** variables, control de flujo, funciones, manejo de errores; librerías clave: `socket`, `requests`, `subprocess`, `hashlib`, `re`.

**Bash:** variables, arrays, condicionales, loops, funciones, entrada/salida.

**Laboratorios (constrúyelos tú mismo):**
- Port scanner básico en Python con `socket`.
- Calculadora de hashes MD5/SHA-256 de archivos.
- Parser de logs con expresiones regulares (detectar `Failed password` en `/var/log/auth.log`).
- Script de monitoreo en Bash que verifique servicios críticos (`ssh`, `apache2`, `mysql`) y uso de disco.

**Recursos:** "Automate the Boring Stuff with Python" (cap. 1-6), "Black Hat Python" (cap. 1-2).

---

## FASE 3 — Redes avanzadas y análisis de tráfico (3 semanas)

- TCP/IP en profundidad: three-way handshake, ventanas, TTL.
- Subnetting práctico (ejercicios de cálculo manual).
- Análisis de tráfico con Wireshark: filtros, seguimiento de flujos, detección de anomalías.

**Laboratorio:** capturar tráfico propio, identificar protocolos, filtrar tráfico sospechoso, analizar un handshake TCP completo.

**Herramientas:** Wireshark, tcpdump.

**Recursos:** Neso Academy (subnetting y protocolos), Professor Messer Network+.

---

## FASE 4 — Reconocimiento, OSINT y escaneo de redes (2-3 semanas)

- OSINT: DNS records (A, CNAME, MX, TXT), WHOIS, Google dorking, redes sociales, bases de datos públicas.
- Reconocimiento pasivo vs activo, footprinting.
- Descubrimiento de hosts: ping sweeps, ARP scanning, TCP/UDP probes.
- Port scanning con Nmap: SYN scan, TCP connect, UDP scan, detección de servicios, OS fingerprinting, scripts NSE.

**Laboratorio:** ejercicio OSINT completo sobre un dominio de práctica; automatizar escaneos Nmap con un script Python que reciba target y tipo de escaneo como argumentos.

**Herramientas:** Nmap, `dig`, `nslookup`, `whois`, Shodan (consulta básica).

**Recursos:** salas de reconocimiento en TryHackMe.

---

## FASE 5 — Seguridad de aplicaciones web (4 semanas)

- Arquitectura cliente-servidor, frontend/backend, REST APIs.
- HTTP a fondo: métodos, headers, status codes, cookies/sesiones, CORS.
- **OWASP Top 10:** inyección (SQLi, command injection), broken authentication, exposición de datos sensibles, XXE, broken access control (IDOR), security misconfiguration, XSS (reflejado/almacenado/DOM), CSRF.

**Laboratorio:** practicar en DVWA o Juice Shop; escribir un script Python que pruebe reflejo de payloads XSS en parámetros GET.

**Herramientas:** Burp Suite, OWASP ZAP.

**Recursos:** PortSwigger Web Security Academy (gratis e interactivo, es el estándar para OWASP + Burp Suite); OWASP Testing Guide.

---

## FASE 6 — Pentesting y explotación (4-5 semanas)

- Ciclo de vulnerabilidades: descubrimiento, CVSS, priorización, remediación.
- Explotación controlada con Metasploit Framework.
- Escalada de privilegios básica en Linux y Windows.
- Introducción a vulnerability scanners: OpenVAS/Nessus.

**Laboratorio:** Metasploitable2, máquinas "easy" de TryHackMe/Hack The Box; documentar cada hallazgo como si fuera un informe real.

**Herramientas:** Metasploit, Nmap, OpenVAS/Nessus, Burp Suite.

**Meta a mediano plazo:** certificación eJPT y, más adelante, OSCP si decides especializarte en Red Team.

---

## FASE 7 — Seguridad defensiva, SOC y SIEM/SOAR (5-6 semanas) — núcleo de las vacantes que viste

- Hardening: patch management, minimización de servicios, gestión de cuentas, configuración de firewall.
- Endpoint security: conceptos de EDR/XDR.
- Firewalls (packet filtering, stateful), IDS/IPS (red vs host), proxies, WAF.
- **SIEM/SOAR:** ingesta de logs, correlación de eventos, creación de alertas, playbooks de respuesta automatizada. Herramientas del mercado: Splunk, Elastic (ELK), Wazuh, Google SecOps, FortiSIEM.
- Tipos de logs: sistema, aplicación, seguridad (Syslog en Linux, Event Viewer en Windows).

**Laboratorio:** desplegar Wazuh o ELK Stack; forzar intentos fallidos de SSH en tu VM y analizar `/var/log/auth.log`; construir un dashboard de detección; reutilizar/ampliar tu script Python `analyze_auth_log` para generar alertas automáticas de fuerza bruta.

**Herramientas:** Wazuh, Splunk (free tier), Elastic Stack, pfSense, Fortinet/Palo Alto/Checkpoint (al menos en versión virtual/demo si es posible).

---

## FASE 8 — Respuesta a incidentes (IR) y threat intelligence (3-4 semanas)

- Ciclo de vida NIST: preparación, detección/análisis, contención, erradicación/recuperación, lecciones aprendidas.
- Manejo de evidencia: cadena de custodia, preservación de datos (introducción a forense digital).
- **MITRE ATT&CK:** identificación de TTPs (tácticas, técnicas, procedimientos).
- Indicadores de Compromiso (IoCs) e inteligencia de amenazas.
- Redacción de reportes técnicos y ejecutivos.

**Laboratorio:** simular un incidente completo (por ejemplo, un ataque de fuerza bruta detectado en tu SIEM casero) y redactar el informe de incidente de principio a fin.

---

## FASE 9 — Cloud Security (2-3 semanas)

- Modelo de responsabilidad compartida.
- IAM (gestión de identidades y accesos).
- GCP (mencionado en varias de las vacantes que viste): IAM, Cloud Armor, Security Command Center (SCC).
- Nociones equivalentes en AWS/Azure.
- Automatización e IaC: scripts Python/Bash + plantillas básicas de Terraform.

**Laboratorio:** cuenta gratuita de GCP o AWS; configurar roles IAM, activar logging/monitoreo básico, aplicar una regla de hardening.

---

## FASE 10 — Certificaciones, reportes e inglés técnico (transversal, todo el proceso)

- Orden recomendado de certificaciones: CompTIA A+ → Network+ → Security+ → (opcional) CCNA CyberOps o CySA+.
- Certificaciones de fabricante mencionadas en las vacantes: Fortinet NSE, Palo Alto PCNSA, Check Point CCSA.
- Práctica de Security Awareness Training: preparar una charla corta de concientización para usuarios no técnicos (pedido explícito en la vacante de PriceSmart).
- Generación de métricas de seguridad y "audit artifacts" (otro requisito explícito de PriceSmart).
- Inglés técnico bilingüe: lectura de documentación y conversación.
- Manejo de estrés y disponibilidad para guardias/on-call rotativo (mencionado como parte del rol).

---

## FASE 11 — Especialización (Mes 12+, elige una rama)

- **Red Team / Pentesting:** camino hacia OSCP, profundizar en explotación y post-explotación.
- **Blue Team avanzado / Detection Engineering:** threat hunting, creación de reglas de detección, Sigma rules.
- **GRC (Gobierno, Riesgo y Cumplimiento):** ISO 27001 Lead Implementer/Auditor, gestión de auditorías.
- **Cloud Security Specialist:** profundizar en GCP/AWS security, certificaciones cloud específicas.
- **DevSecOps:** seguridad en CI/CD, IaC security, scripting avanzado.

---

## 📁 Proyectos de portafolio (constrúyelos a medida que avanzas)

1. **Auditoría completa de red doméstica:** asset discovery → vulnerability assessment (OpenVAS/Nessus) → análisis de riesgo (CVSS) → reporte ejecutivo y técnico con roadmap de remediación.
2. **Aplicación web segura:** desarrollar una app pequeña implementando validación de input, prevención de SQLi/XSS, tokens CSRF, manejo seguro de sesiones, hashing de contraseñas, rate limiting y logging de eventos de seguridad.
3. **Laboratorio de seguridad personal:** red segmentada con VLANs, honeypot básico, SIEM casero con ELK/Wazuh, pipeline de escaneo automatizado, playbooks de respuesta a incidentes.
4. **Simulación de incidente SOC:** detectar y responder a un ataque de fuerza bruta SSH usando tu SIEM casero, terminando con el informe de incidente.
5. **Portafolio público:** blog técnico con tus writeups de TryHackMe/HTB + repositorio de GitHub con tus scripts propios (port scanner, log parser, automatizador de Nmap, etc.).

---

## 🎓 Recursos generales

| Recurso | Para qué te sirve |
|---|---|
| Professor Messer (YouTube) | A+, Network+ y Security+ completos y gratuitos, en orden secuencial |
| Neso Academy (YouTube) | Redes, modelo OSI, subnetting, arquitectura de computadores explicado visualmente |
| PortSwigger Web Security Academy | OWASP Top 10 y Burp Suite, gratis e interactivo |
| TryHackMe / Hack The Box | Laboratorios guiados de pentesting y SOC |
| "Automate the Boring Stuff with Python" / "Black Hat Python" | Scripting orientado a seguridad |
| NIST CSF / ISO 27001 / CIS Controls / MITRE ATT&CK | Marcos de referencia que piden las vacantes |
| Wazuh / Elastic / Splunk (docs oficiales) | SIEM gratuito o con free tier para tus labs |

---

## 🧰 Resumen de herramientas a dominar

- **Sistemas:** Linux (Ubuntu, idealmente también probar Arch para entender el SO desde cero), Windows Server.
- **Redes/Perímetro:** Cisco Packet Tracer, Wireshark, firewalls (Fortinet, Palo Alto, pfSense).
- **Ofensivo:** Nmap, Burp Suite, Metasploit, OpenVAS/Nessus.
- **Defensivo/SOC:** Wazuh, Splunk (free), Elastic Stack, herramientas EDR.
- **Automatización:** Python, Bash, nociones de Terraform.
- **Cloud:** GCP (IAM, Cloud Armor, SCC), nociones de AWS/Azure.

---

## ✅ Señales de que estás listo para postular a Analista Junior

- Puedes explicar conceptos de redes y seguridad sin mirar tus notas.
- Encuentras vulnerabilidades en labs controlados sin seguir un tutorial paso a paso.
- Automatizas tareas repetitivas con scripts propios (no copiados).
- Tienes al menos 2-3 proyectos documentados en tu portafolio/GitHub.
- Cubres al menos dos de las tecnologías que piden las vacantes (EDR, SIEM/XDR, NDR, Firewalls, WAF).
- Tienes Security+ aprobado o en proceso, y puedes sostener una conversación técnica básica en inglés.

---

### Nota sobre el orden
Las fases 0-7 son las que realmente determinan si calificas como Junior/Tier 1 según las vacantes que compartiste (PriceSmart, SOC Tier 1-2, SIEM/SOAR). No te apresures a las fases 8-11 sin tener sólidas las fases 4, 5 y 7 — son las que más se repiten en los requisitos que pegaste.
