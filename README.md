# VLAN frente a microsegmentación: contención del movimiento lateral en una red LAN

Evaluación experimental, en Cisco Packet Tracer, de la segmentación tradicional por VLAN y de políticas de microsegmentación como mecanismos de control de acceso interno.

- **Autor:** David Sánchez Acero (20232020049)
- **Institución:** Facultad de Ingeniería, Universidad Distrital Francisco José de Caldas (UDFJC), Bogotá D.C., Colombia
- **Asignatura:** Metodología de la Investigación
- **Video explicativo:** [COMPLETAR: enlace al video]

## Resumen

En una red local, las VLAN agrupan equipos y un router puede filtrar el tráfico *entre* grupos con listas de control de acceso (ACL). Dentro de un mismo grupo, los equipos se comunican libremente, por lo que un equipo comprometido puede saltar a otros (movimiento lateral). La microsegmentación propone controlar la comunicación equipo por equipo y servicio por servicio, a costa de más reglas y más configuración.

**Pregunta de investigación:** ¿en qué medida la microsegmentación permite mitigar las limitaciones de la segmentación tradicional basada en VLAN frente al movimiento lateral de equipos comprometidos dentro de una red LAN?

**Objetivo:** comparar ambos enfoques según el alcance de un equipo comprometido y el costo de configuración.

Este proyecto **no usa algoritmos de análisis de datos ni modelos entrenados**. Es un trabajo experimental: se construyen redes simuladas, se ejecutan pruebas de conectividad y se contabilizan los resultados.

> **Alcance.** El nivel N4 representa políticas de microsegmentación con los mecanismos de Packet Tracer. No es una plataforma comercial de microsegmentación. Los resultados valen solo para esta topología, estos roles y los equipos comprometidos evaluados.

## Diseño experimental

### Topología

Un router (R1, Cisco 2911), un switch (SW1, Cisco 2960-24TT), tres servidores (SRV-WEB, SRV-DNS y SRV-APP), equipos de TI (TI1 a TI4) y PC de usuarios (PC1 a PC13). Todos los equipos se conectan al mismo switch con cable de cobre directo, y el switch al router por `Gi0/1` – `Gi0/0`.

| Iteración | Equipos finales | Servidores | TI | Usuarios | Puertos del switch usados |
|---|---|---|---|---|---|
| `iter10` | 10 | 3 | 2 | 5 | fa0/1–5 y fa0/8–12 |
| `iter15` | 15 | 3 | 3 | 9 | fa0/1–6 y fa0/8–16 |
| `iter20` | 20 | 3 | 4 | 13 | fa0/1–7 y fa0/8–20 |

Las iteraciones son incrementales: cada una amplía la anterior con equipos de TI y usuarios. Los puertos son fijos: servidores en `fa0/1`–`fa0/3`, TI en `fa0/4`–`fa0/7` y usuarios en `fa0/8`–`fa0/20`.

### Niveles de granularidad

En cada iteración se configuran cinco niveles:

| Nivel | Nombre | Qué cambia |
|---|---|---|
| N0 | Red plana | Una VLAN, una subred, sin ACL |
| N1 | VLAN sin ACL | Tres VLAN (usuarios, TI, servidores); el router permite todo |
| N2 | VLAN + ACL entre segmentos | ACL entre VLAN. **Línea base** de la segmentación tradicional |
| N3 | VLAN + ACL por servicio | ACL por destino y puerto; siguen siendo tres VLAN |
| N4 | Segmento por equipo | Una VLAN y una subred /30 por equipo, con ACL por rol |

### Política legítima

La política que define el «exceso de alcance»:

| Origen | Destino | Permitido |
|---|---|---|
| Usuarios | SRV-WEB | HTTP (TCP 80) |
| Usuarios | SRV-DNS | DNS (UDP 53) |
| TI | SRV-WEB, SRV-DNS | HTTP y DNS |
| TI | SRV-APP | HTTP |
| TI | Servidores | ping (diagnóstico) |
| Servidores | cualquiera | solo responden |

### Direccionamiento

Los PC y equipos de TI usan DHCP (lo entrega R1). Los servidores usan IP fija según el plan del nivel.

| Plan | Subredes | SRV-WEB / SRV-DNS / SRV-APP |
|---|---|---|
| N0 | 10.0.0.0/24 | 10.0.0.11 / .12 / .13 |
| N1 a N3 | 10.1.10.0/24 (VLAN 10, usuarios), 10.1.20.0/24 (VLAN 20, TI), 10.1.30.0/24 (VLAN 30, servidores) | 10.1.30.11 / .12 / .13 |
| N4 | Un /30 por puerto a partir de 10.4.0.0 (de a 4 direcciones) | 10.4.0.2 / 10.4.0.6 / 10.4.0.10 |

## Estructura del repositorio

```
.
├── README.md
├── plantilla_resultados.csv      # Resultados observados (425 observaciones)
├── reporte.pdf                   # Reporte de resultados (3 páginas)
├── resultados_microsegmentacion.pdf   # Informe completo de métricas y resultados
├── iter10/
│   ├── iter10_base.pkt           # Topología sin configurar R1 ni SW1
│   ├── iter10_N0.pkt ... iter10_N4.pkt
│   └── configuraciones .txt      # R1 y SW1 de cada nivel
├── iter15/                       # Misma organización
└── iter20/                       # Misma organización
```

> Ajusta esta sección a los nombres reales de tus archivos. Los guiones de configuración tienen un archivo `.txt` por equipo (R1 y SW1), iteración y nivel.

## Cómo reproducir

1. Abre Cisco Packet Tracer (versión usada: **[COMPLETAR]**).
2. Abre `iterXX/iterXX_base.pkt`. Tiene la topología cableada, los servicios de los servidores activos y los PC en DHCP, con R1 y SW1 sin configurar.
3. Guárdalo con otro nombre (por ejemplo `iterXX_N2.pkt`) para no arrastrar configuración entre niveles.
4. En R1 y SW1, pega el contenido de los `.txt` del nivel elegido en modo CLI. En el router responde `no` al diálogo inicial. Pega en bloques de unas 40 líneas y verifica con `show running-config` que quedó completo.
5. En cada servidor, configura la IP fija según el plan del nivel y actualiza el registro DNS `www.empresa.local` para que apunte a la IP de SRV-WEB.
6. En cada PC y equipo de TI, ejecuta `ipconfig /renew` (en orden: TI primero y luego PC).
7. Verifica con `show vlan brief`, `show ip interface brief`, `show ip dhcp binding` y `show access-lists`.

## Pruebas y métricas

Se supone comprometido un equipo representativo de cada rol: **PC1** (usuario), **TI1** (TI) y **SRV-WEB** (servidor).

- **Ping:** desde cada equipo comprometido a los demás. En `iter10` se probaron todos los destinos; en `iter15` e `iter20`, hasta dos por clase, con extrapolación por clase (no hubo clases con resultados mixtos).
- **Servicios:** seis pruebas por nivel (HTTP y consulta DNS) desde PC1 y TI1.
- **Total:** 425 observaciones (335 de ping y 90 de servicios), en 15 configuraciones (3 iteraciones por 5 niveles).

Las métricas son:

- **Alcance** $R$: destinos alcanzables por ping. $P = R/(n-1)\times 100$.
- **Exceso de alcance** $E = R - L_s$, con $L_s$ los destinos que el equipo necesita alcanzar.
- **Permitidos y bloqueados:** conteo de pruebas exitosas y fallidas.
- **Costo de configuración:** entradas de ACL, aplicaciones de ACL y líneas de configuración totales (calculadas a partir de los guiones aplicados).

### Columnas de `plantilla_resultados.csv`

| Columna | Contenido |
|---|---|
| `iteracion` | 10, 15 o 20 |
| `nivel` | N0 a N4 |
| `origen_comprometido` | PC1, TI1 o SRV-WEB |
| `destino` | Equipo destino |
| `clase_destino` | U (usuarios), T (TI), S (servidores) |
| `tamano_clase` | Equipos de esa clase (sin contar el origen) |
| `tipo_prueba` | ICMP, HTTP o DNS |
| `ip_destino_esperada` | IP del destino según el plan |
| `comando` | Comando de prueba |
| `observado` | ALCANZABLE, BLOQUEADO u OK |

## Resultados principales

Destinos alcanzables por ping ($R$) según el equipo comprometido y $n = 10 / 15 / 20$:

| Nivel | PC1 (usuario) | TI1 (TI) | SRV-WEB (servidor) |
|---|---|---|---|
| N0 Red plana | 9 / 14 / 19 | 9 / 14 / 19 | 9 / 14 / 19 |
| N1 VLAN sin ACL | 9 / 14 / 19 | 9 / 14 / 19 | 9 / 14 / 19 |
| N2 VLAN + ACL (base) | 7 / 11 / 15 | 4 / 5 / 6 | 2 / 2 / 2 |
| N3 VLAN + ACL por servicio | 4 / 8 / 12 | 4 / 5 / 6 | 2 / 2 / 2 |
| N4 Segmento por equipo | 0 / 0 / 0 | 3 / 3 / 3 | 0 / 0 / 0 |

Costo de configuración (líneas totales de R1 y SW1): 26, 42, 58 y 62 para N0 a N3 en las tres iteraciones; en N4, 152, 222 y 292, es decir, $12 + 14n$. Las entradas de ACL son 10 (N2), 14 (N3) y 16 (N4).

El detalle, la interpretación y la discusión están en `reporte.pdf` y en `resultados_microsegmentacion.pdf`.

## Limitaciones

- Los resultados se obtuvieron en simulación, con una topología de un router y un switch.
- Se evaluaron tres equipos comprometidos representativos y, en `iter15` e `iter20`, una muestra de destinos por clase.
- Ping y dos servicios son un indicador de alcance, no una evaluación de técnicas reales de movimiento lateral.
- Las ACL no guardan estado y las reglas de retorno de la ACL de servidores son amplias; Packet Tracer no permite evaluar su posible abuso ni simular ataques de capa 2.
- Las cantidades de costo salen de los guiones, no de archivos `running-config` exportados.

## Referencias principales

1. S. Rose et al., *Zero Trust Architecture*, NIST SP 800-207, 2020. doi: 10.6028/NIST.SP.800-207
2. N. Sheikh, M. Pawar y V. Lawrence, «Zero trust using network micro segmentation», *IEEE INFOCOM Workshops*, 2021. doi: 10.1109/INFOCOMWKSHPS51825.2021.9484645
3. M. Arifeen, A. Petrovski y S. Petrovski, «Automated microsegmentation for lateral movement prevention in IIoT», *SIN*, 2021. doi: 10.1109/SIN54109.2021.9699232
4. N. Basta et al., «Towards a zero-trust micro-segmentation network security strategy: An evaluation framework», *IEEE/IFIP NOMS*, 2022. doi: 10.1109/NOMS54207.2022.9789888
5. A. Wool, «A quantitative study of firewall configuration errors», *Computer*, vol. 37, n.º 6, 2004. doi: 10.1109/MC.2004.2

## Licencia

[COMPLETAR: por ejemplo MIT para los archivos de configuración y CC BY 4.0 para los documentos]
