# 🏥 Red de datos para Recoup – Proyecto Integrador

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-9.0.1-1BA0D7?logo=cisco&logoColor=white)
![Estado](https://img.shields.io/badge/estado-completado-success)
![Materia](https://img.shields.io/badge/UIDE-Introducci%C3%B3n%20a%20las%20Redes%20de%20Datos-0B3C5D)

Diseño e implementación de la red de datos de **Recoup**, una clínica de fisioterapia con **matriz en la Cofavi** y **sucursal en Tumbaco** (Quito, Ecuador). El proyecto cubre el ciclo completo de una red empresarial pequeña: análisis, diseño con VLSM y VLAN, configuración en Cisco Packet Tracer, seguridad y propuesta de costos.

> Proyecto académico de la asignatura *Introducción a las Redes de Datos* – Ingeniería en Ciberseguridad, Universidad Internacional del Ecuador (UIDE), 2026.

---

## 📌 Contenido

- [Topología](#-topología)
- [Requerimientos del caso](#-requerimientos-del-caso)
- [Direccionamiento IP (VLSM)](#-direccionamiento-ip-vlsm)
- [VLAN](#-vlan)
- [Tecnologías y configuraciones](#-tecnologías-y-configuraciones)
- [Pruebas realizadas](#-pruebas-realizadas)
- [Seguridad](#-seguridad)
- [Estructura del repositorio](#-estructura-del-repositorio)
- [Cómo abrir el proyecto](#-cómo-abrir-el-proyecto)
- [Autor](#-autor)

---

## 🗺️ Topología

![Topología de la red de Recoup](img/topologia.png)

| Equipo | Modelo | Función |
|---|---|---|
| R-MATRIZ | Cisco 2911 | Router-on-a-stick, DHCP, NAT/PAT y salida a Internet |
| R-SUCURSAL | Cisco 2911 | Router-on-a-stick y DHCP de la sucursal |
| R-ISP | Cisco 2911 | Simula al proveedor de Internet (loopback `8.8.8.8`) |
| SW-MATRIZ / SW-MATRIZ-2 | Cisco 2960-24TT | Acceso de usuarios, TI y servidor |
| SW-SUCURSAL | Cisco 2960-24TT | Acceso de usuarios de la sucursal |
| SVR-M | Server-PT | DNS y HTTP (`historias.recoup.local`) |
| 4 × AP | AccessPoint-PT-N | Wi-Fi de personal e invitados en cada sede |

---

## 📋 Requerimientos del caso

- 34 usuarios internos: 8 directivos, 7 administrativos, 15 especializados y 4 de TI.
- Acceso a récords médicos, gestión de usuarios, Internet, Wi-Fi y seguridad de la información.
- Dos sedes conectadas y disponibilidad "absoluta" del servicio.
- Presupuesto TIC máximo de **30 000 USD**.

| Grupo | Matriz | Sucursal |
|---|:---:|:---:|
| Directivos | 8 | – |
| Administrativo | 5 | 2 |
| Especializados | 10 | 5 |
| TI | 4 | – |
| **Total** | **27** | **7** |

---

## 🧮 Direccionamiento IP (VLSM)

Red principal privada **`172.20.0.0/16`** (RFC 1918), organizada de forma jerárquica:

| Bloque | Uso |
|---|---|
| `172.20.10.0/24` | Matriz – Cofavi |
| `172.20.20.0/24` | Sucursal – Tumbaco |
| `172.20.255.0/30` | Enlace WAN matriz ↔ sucursal |
| `203.0.113.0/30` | Enlace matriz ↔ ISP (simulado) |

### Matriz

| VLAN | Nombre | Subred | Máscara | Gateway | Broadcast |
|---|---|---|---|---|---|
| 70 | WIFI-INVITADOS | 172.20.10.0/26 | 255.255.255.192 | 172.20.10.1 | 172.20.10.63 |
| 30 | ESPECIALIZADOS | 172.20.10.64/27 | 255.255.255.224 | 172.20.10.65 | 172.20.10.95 |
| 60 | WIFI-PERSONAL | 172.20.10.96/27 | 255.255.255.224 | 172.20.10.97 | 172.20.10.127 |
| 10 | DIRECTIVOS | 172.20.10.128/28 | 255.255.255.240 | 172.20.10.129 | 172.20.10.143 |
| 20 | ADMINISTRATIVO | 172.20.10.144/28 | 255.255.255.240 | 172.20.10.145 | 172.20.10.159 |
| 40 | TI | 172.20.10.160/28 | 255.255.255.240 | 172.20.10.161 | 172.20.10.175 |
| 50 | SERVIDORES | 172.20.10.176/28 | 255.255.255.240 | 172.20.10.177 | 172.20.10.191 |
| 99 | GESTION | 172.20.10.192/28 | 255.255.255.240 | 172.20.10.193 | 172.20.10.207 |

### Sucursal

| VLAN | Nombre | Subred | Máscara | Gateway | Broadcast |
|---|---|---|---|---|---|
| 170 | WIFI-INVITADOS | 172.20.20.0/27 | 255.255.255.224 | 172.20.20.1 | 172.20.20.31 |
| 130 | ESPECIALIZADOS | 172.20.20.32/28 | 255.255.255.240 | 172.20.20.33 | 172.20.20.47 |
| 160 | WIFI-PERSONAL | 172.20.20.48/28 | 255.255.255.240 | 172.20.20.49 | 172.20.20.63 |
| 120 | ADMINISTRATIVO | 172.20.20.64/29 | 255.255.255.248 | 172.20.20.65 | 172.20.20.71 |
| 199 | GESTION | 172.20.20.72/29 | 255.255.255.248 | 172.20.20.73 | 172.20.20.79 |

**Servidor:** `SVR-M` → `172.20.10.178/28` (IP fija), DNS de toda la red.

---

## 🔀 VLAN

| Sede | VLAN | Switch | Puertos |
|---|---|---|---|
| Matriz | 10 DIRECTIVOS | SW-MATRIZ | Fa0/11 – Fa0/18 |
| Matriz | 20 ADMINISTRATIVO | SW-MATRIZ | Fa0/19 – Fa0/23 |
| Matriz | 30 ESPECIALIZADOS | SW-MATRIZ | Fa0/1 – Fa0/10 |
| Matriz | 60 WIFI-PERSONAL | SW-MATRIZ | Fa0/24 (AP) |
| Matriz | 40 TI | SW-MATRIZ-2 | Fa0/1 – Fa0/4 |
| Matriz | 50 SERVIDORES | SW-MATRIZ-2 | Fa0/5 |
| Matriz | 70 WIFI-INVITADOS | SW-MATRIZ-2 | Fa0/6 (AP) |
| Sucursal | 130 ESPECIALIZADOS | SW-SUCURSAL | Fa0/1 – Fa0/5 |
| Sucursal | 120 ADMINISTRATIVO | SW-SUCURSAL | Fa0/6 – Fa0/7 |
| Sucursal | 160 WIFI-PERSONAL | SW-SUCURSAL | Fa0/8 (AP) |
| Sucursal | 170 WIFI-INVITADOS | SW-SUCURSAL | Fa0/9 (AP) |

Los enlaces entre switches y routers son troncales **802.1Q** con solo las VLAN necesarias permitidas.

---

## ⚙️ Tecnologías y configuraciones

### Router-on-a-stick
```
interface g0/0.10
 encapsulation dot1Q 10
 ip address 172.20.10.129 255.255.255.240
```

### Rutas estáticas
```
! R-MATRIZ
ip route 172.20.20.0 255.255.255.0 172.20.255.2
ip route 0.0.0.0 0.0.0.0 203.0.113.1
! R-SUCURSAL
ip route 0.0.0.0 0.0.0.0 172.20.255.1
```

### DHCP
```
ip dhcp excluded-address 172.20.20.33
ip dhcp pool VLAN130-ESPECIALIZADOS
 network 172.20.20.32 255.255.255.240
 default-router 172.20.20.33
 dns-server 172.20.10.178
```

### NAT / PAT
```
access-list 1 permit 172.20.0.0 0.0.255.255
ip nat inside source list 1 interface g0/2 overload
interface g0/0.10
 ip nat inside
interface g0/2
 ip nat outside
```

### Wi-Fi
| AP | VLAN | SSID | Canal |
|---|---|---|---|
| AP-M-PERSONAL | 60 | Recoup-Personal | 1 |
| AP-M-INVITADOS | 70 | Recoup-Invitados | 11 |
| AP-S-PERSONAL | 160 | Recoup-Personal-Suc | 1 |
| AP-S-INVITADOS | 170 | Recoup-Invitados-Suc | 11 |

---

## ✅ Pruebas realizadas

| Prueba | Origen → Destino | Resultado |
|---|---|---|
| Ping entre sedes | PCS-ES5 (sucursal) → SVR-M (matriz) | 4/4, TTL=126 |
| Wi-Fi → servidor | LAP-M-PERSONAL → SVR-M | 4/4, TTL=127 |
| Salida a Internet | LAP-S-PERSONAL → 8.8.8.8 | 4/4, TTL=253 |
| NAT | `show ip nat translations` | 172.20.20.2 → 203.0.113.2 |
| DNS + HTTP | PC-ES10 → `historias.recoup.local` | Página cargada |
| DHCP | Todas las PC y laptops | IP del pool correcto |

**Troubleshooting documentado:** una laptop recibió `169.254.x.x` (APIPA) porque faltaba el pool DHCP de su VLAN; se diagnosticó por capas (asociación Wi-Fi → VLAN del puerto → servicio DHCP).

---

## 🔐 Seguridad

Propuesta para la red real (más allá del prototipo):

- Firewall de nueva generación con IPS y SD-WAN (por ejemplo, FortiGate 60F).
- Dos proveedores de Internet (principal + respaldo) para alta disponibilidad.
- ACL para aislar la red de invitados de la VLAN de servidores.
- Wi-Fi con **WPA3** o WPA2-Enterprise (802.1X + LDAP/RADIUS).
- HTTPS para el software de historias clínicas, respaldos cifrados y SIEM gestionado.
- Cambio de la VLAN nativa de los troncales para evitar *VLAN hopping*.

> ⚠️ **Limitación del prototipo:** el AccessPoint-PT-N de Packet Tracer conservó el modo WPA-PSK (AES). En la implementación real se usaría WPA2/WPA3.

---

## 📁 Estructura del repositorio

```
.
├── README.md
├── img/
│   └── topologia.png
├── packet-tracer/
│   └── Recoup.pkt
└── docs/
    ├── AA1_Redes_Recoup_Rosero.pdf          # Reconocimiento y modelo OSI
    ├── AA2_Redes_Recoup_Rosero.pdf          # Diseño: VLSM y VLAN
    ├── AA3_Redes_Recoup_Rosero.pdf          # Implementación (manual)
    └── Proyecto_Final_Redes_Recoup_Rosero.pdf
```

---

## ▶️ Cómo abrir el proyecto

1. Instala **Cisco Packet Tracer 9.0.1** o superior (gratis con cuenta de [Cisco Networking Academy](https://www.netacad.com/)).
2. Descarga o clona este repositorio:
   ```bash
   git clone https://github.com/<tu-usuario>/<nombre-del-repo>.git
   ```
3. Abre `packet-tracer/Recoup.pkt`.
4. Prueba la conectividad desde cualquier PC: *Desktop → Command Prompt → `ping 172.20.10.178`*.

---

## 👤 Autor

**Juan Andrés Rosero Guerra**
Estudiante de Ingeniería en Ciberseguridad – Universidad Internacional del Ecuador (UIDE), Quito.

Docente: Ing. Juan Carlos Cisneros Cevallos.
