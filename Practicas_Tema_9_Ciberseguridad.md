# Tema 9. Seguridad inalámbrica y perimetral

**2.º DAM — Ciberseguridad — Duración: 180 minutos**

## Operación SecureNet

Una empresa de desarrollo de aplicaciones solicita una auditoría autorizada de su servidor y su infraestructura inalámbrica. El alumnado deberá identificar riesgos, documentar evidencias, aplicar medidas defensivas y verificar su eficacia.

## Planificación

| Minutos | Actividad |
|---|---|
| 0–20 | Exposición del tema |
| 20–35 | Reconocimiento virtual y Nmap |
| 35–55 | Wireshark y TCPDump |
| 55–70 | Metasploit |
| 70–85 | Cortafuegos |
| 85–95 | Descanso |
| 95–110 | Reconocimiento wifi y comparación de bandas |
| 110–125 | Inventario y auditoría del router |
| 125–145 | Aislamiento de clientes |
| 145–170 | Securización y verificación |
| 170–180 | Conclusiones |

Los tiempos son orientativos; preparar las máquinas y el router antes de clase.

# Bloque I. Kali Linux y Metasploitable 2

## 1. Preparación del laboratorio

- Kali Linux 2026.3 y Metasploitable 2 en VirtualBox.
- La configuración actual de Red NAT permite capturar tráfico propio. Se recomienda migrar a una red interna LAB-CIBER para aislar Metasploitable de Internet.
- Crear instantáneas antes de las prácticas.
- Ejemplo de direccionamiento: Kali 192.168.50.10/24 y Metasploitable 192.168.50.20/24. Sustituir estas IP por las reales.
- Kali puede disponer de un segundo adaptador NAT para actualizaciones, sin reenviar tráfico entre interfaces. Metasploitable debe tener únicamente la interfaz interna.

## 2. Reconocimiento y auditoría con Nmap

Desde Kali:

```bash
ip -br a
ip route
ping -c 4 192.168.50.20
ip neigh
sudo nmap -sn 192.168.50.0/24
nmap 192.168.50.20
sudo nmap -sV 192.168.50.20
sudo nmap -O 192.168.50.20
mkdir -p ~/auditoria
sudo nmap -sV 192.168.50.20 -oN ~/auditoria/informe-nmap.txt
```

Registrar IP, MAC, equipos detectados y cinco servicios. Clasificar su riesgo y justificar si deberían estar accesibles a usuarios externos.

| Puerto | Servicio habitual | Riesgo a estudiar |
|---|---|---|
| 21 | FTP | Falta de cifrado |
| 22 | SSH | Versión y configuración |
| 23 | Telnet | Falta de cifrado |
| 80 | HTTP | Comunicaciones sin TLS |
| 445 | SMB | Exposición de recursos |
| 3306 | MySQL | Exposición de datos |
| 5432 | PostgreSQL | Exposición de datos |

Los servicios reales pueden variar. Un puerto abierto no demuestra por sí solo una vulnerabilidad.

## 3. Monitorización con Wireshark

Identificar la interfaz que comunica con Metasploitable:

```bash
ip route get 192.168.50.20
wireshark -i eth1 -k
```

Sustituir eth1 si procede. Mantener la captura activa y generar tráfico en otra terminal:

```bash
ping -c 5 192.168.50.20
curl http://192.168.50.20
nmap -p 21,22,23,80 192.168.50.20
```

Filtros de visualización, aplicar uno cada vez:

| Filtro | Evidencia esperada |
|---|---|
| `icmp` | Echo Request y Echo Reply |
| `arp` | Resolución de IP a MAC, si se genera tráfico ARP |
| `http` | Petición GET y respuesta |
| `tcp.port == 80` | SYN, SYN-ACK y ACK |
| `ip.addr == 192.168.50.20` | Comunicaciones con el servidor |

Guardar una captura PCAPNG. Explicar el establecimiento TCP y qué información queda visible en HTTP.

### TCPDump

```bash
sudo tcpdump -i eth1 -nn -c 20
```

Generar tráfico en otra terminal. Comparar la información con Wireshark.

### Incidencia: eth1 no aparece en Wireshark

```bash
ip -br a
dumpcap -D
sudo dumpcap -D
```

Si solo aparece con sudo, revisar permisos. Si aparece en ambos, revisar Captura > Opciones > Gestionar interfaces y comprobar si está oculta.

```bash
sudo dpkg-reconfigure wireshark-common
sudo usermod -aG wireshark "$USER"
```

Seleccionar Sí en la pregunta sobre captura por usuarios no privilegiados. Cerrar sesión y volver a entrar. Comprobar `groups` y `dumpcap -D`.

```bash
wireshark -i eth1 -k
sudo tcpdump -i eth1 -nn icmp
```

Mientras TCPDump captura, hacer ping desde otra terminal. Si TCPDump funciona y Wireshark no, revisar permisos, interfaz y filtros. No es necesario activar modo promiscuo para capturar tráfico propio ni ejecutar la interfaz gráfica como root.

## 4. Evaluación de vulnerabilidades con Metasploit

```text
msfconsole
search vsftpd
search samba
search mysql
use auxiliary/scanner/ftp/ftp_version
set RHOSTS 192.168.50.20
show options
run
exit
```

Comparar la versión FTP obtenida con Nmap. Consultar la información de los módulos mediante `info` y elaborar una ficha con servicio, versión, CVE si procede, impacto, riesgo y medida correctora. Distinguir vulnerabilidad potencial de confirmada. No es necesario comprometer el servidor.

## 5. Protección mediante iptables

Desde Kali, registrar el estado inicial:

```bash
nmap -p 21,22,23,80,3306 192.168.50.20
```

Desde la consola local de Metasploitable:

```bash
sudo iptables -L -n -v
sudo sh -c 'iptables-save > /tmp/firewall-original.rules'
sudo iptables -I INPUT -p tcp --dport 23 -j DROP
sudo iptables -I INPUT -p tcp --dport 21 -j DROP
sudo iptables -I INPUT -p tcp --dport 3306 -j DROP
```

Repetir el escaneo desde Kali. Si estaban abiertos inicialmente, FTP, Telnet y MySQL deberían aparecer filtrados; SSH y HTTP deberían conservar su estado anterior.

Restaurar desde Metasploitable:

```bash
sudo sh -c 'iptables-restore < /tmp/firewall-original.rules'
```

Preguntas: ¿Qué diferencia hay entre cerrado y filtrado? ¿Hemos corregido la vulnerabilidad o reducido su exposición? ¿Qué servicios permitiríamos a invitados?

# Bloque II. Auditoría del router ZTE F680

## 6. Preparación

No se dispone de adaptador wifi USB. Windows utiliza la tarjeta interna; Kali recibe normalmente una interfaz Ethernet virtual, no una interfaz 802.11 en modo monitor.

- Desconectar la fibra y cualquier conexión a la red del centro.
- Conectar el portátil al router de laboratorio por wifi o Ethernet.
- Acceder a la administración con credenciales propias y guardar una copia de configuración si es posible.
- IP orientativa del router: 192.168.1.1/24. Comprobar la real con `ipconfig` en Windows.
- DHCP activo; SSID LAB-DAM-24 y LAB-DAM-5G, WPA2-AES o superior compatible, contraseña exclusiva del laboratorio.
- Para auditar el router desde Kali, usar un adaptador puente sobre la interfaz física conectada al ZTE. Si el puente wifi falla, utilizar Ethernet o realizar las comprobaciones desde Windows.
- Mantener Metasploitable en la red interna independiente y desactivar el reenvío IP de Kali.

## 7. Reconocimiento inalámbrico desde Windows

En CMD:

```cmd
netsh wlan show interfaces
netsh wlan show drivers
netsh wlan show networks mode=bssid
```

Registrar exclusivamente los datos de la red autorizada: SSID, BSSID, canal, señal, autenticación, cifrado, tipo de radio y velocidad de enlace. Windows puede requerir permisos de ubicación.

En Kali comprobar la limitación del hardware virtual:

```bash
ip link
iw dev
iw list
sudo airmon-ng
```

Es normal que no aparezca una interfaz wifi. No se plantea captura directa de tramas 802.11 ni recuperación de claves.

## 8. Comparación de 2,4 GHz y 5 GHz

Conectar alternativamente a ambos SSID. Repetir cerca y lejos del router:

```cmd
netsh wlan show interfaces
ping -n 20 192.168.1.1
```

| Medición | 2,4 GHz | 5 GHz |
|---|---|---|
| Señal cerca | | |
| Señal lejos | | |
| Velocidad de enlace | | |
| Latencia media | | |
| Pérdida de paquetes | | |

Justificar qué banda elegir según cobertura y rendimiento. La velocidad de enlace no equivale al rendimiento real.

## 9. Inventario y auditoría del router

Desde Kali, conectado exclusivamente a la red de pruebas del ZTE:

```bash
ip -br a
ip route
ping -c 4 192.168.1.1
sudo nmap -sn 192.168.1.0/24
ip neigh
sudo nmap -sV -p 21,22,23,53,80,443,8080 192.168.1.1
```

El profesor conecta un móvil de pruebas. Repetir el inventario y comparar con los clientes DHCP y asociados del router. Registrar únicamente dispositivos autorizados.

| Puerto | Servicio | Estado | ¿Necesario? |
|---|---|---|---|
| 21 | FTP | | |
| 22 | SSH | | |
| 23 | Telnet | | |
| 53 | DNS TCP | | |
| 80 | HTTP | | |
| 443 | HTTPS | | |
| 8080 | HTTP alternativo | | |

Analizar riesgos de administración sin cifrar y comparar con Metasploitable. Este escaneo no demuestra exposición desde Internet.

## 10. Aislamiento de clientes

Conectar dos portátiles autorizados al mismo SSID. Identificar sus IP y comprobar comunicación inicial mediante ping. Verificar que sus cortafuegos permiten la prueba antes de atribuir un fallo al router.

Buscar AP Isolation, Client Isolation o SSID Isolation. Activar la opción si existe y repetir la prueba. Alternativamente, comprobar una red de invitados aislada si está disponible.

Registrar conectividad entre clientes y hacia el router antes y después. Si el firmware no ofrece aislamiento, diseñar una solución conceptual mediante redes separadas y reglas de cortafuegos.

## 11. Securización del router

- [ ] Revisar versión del firmware.
- [ ] Cambiar credenciales de administración si procede.
- [ ] Revisar los SSID y evitar información sensible.
- [ ] Configurar WPA2-AES o superior compatible.
- [ ] Establecer una contraseña larga, única y robusta.
- [ ] Desactivar WPS.
- [ ] Desactivar administración remota innecesaria.
- [ ] Revisar servicios y cortafuegos.
- [ ] Revisar dispositivos conectados.
- [ ] Crear red de invitados y comprobar aislamiento si están disponibles.
- [ ] Repetir auditoría y documentar diferencias.
- [ ] Guardar la configuración final.

El profesor realiza los cambios y los alumnos justifican cada decisión. No instalar firmware de procedencia desconocida. Los menús y funciones dependen de la versión y del operador.

## 12. Reto final y evaluación formativa

Diseñar una red empresarial con zona corporativa, DMZ y red de invitados. Indicar comunicaciones permitidas y bloqueadas. No asumir que el F680 permite implementar toda la arquitectura.

Entregar capturas propias, informe Nmap, ficha de vulnerabilidad, comparación antes/después del cortafuegos y tabla de configuración inalámbrica. No incluir contraseñas reales.

| Criterio | Puntos |
|---|---:|
| Reconocimiento y Nmap | 2 |
| Wireshark y TCPDump | 2 |
| Metasploit e interpretación | 1,5 |
| Cortafuegos y verificación | 1,5 |
| Auditoría inalámbrica y router | 2 |
| Conclusiones y evidencias | 1 |
| **Total** | **10** |

## Referencia y limitaciones

Basado en el Tema 9, Seguridad inalámbrica y perimetral, especialmente los apartados 2, 3, 5, 6 y 7 y los casos prácticos de las páginas 13 y 15. Los ejercicios y comandos son una adaptación docente, no una transcripción del manual. Las IP, interfaces, servicios y funciones del firmware deben verificarse antes de clase. No se han ejecutado los comandos en las máquinas del aula.
