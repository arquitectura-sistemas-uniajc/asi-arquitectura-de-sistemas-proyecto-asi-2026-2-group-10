# Despliegue en AWS: EnviosYa!

- **Región:** us-east-2 (Ohio)
- **Fecha del despliegue:** 24 y 25 de noviembre de 2026
- **Cuenta:** ASI-G10-EnvioYa (Ready Set Build)
- **Estado actual:** instancia **detenida** (no terminada). La VPC y la red siguen creadas.
- **Diagramas:** [despliegue](arquitectura/despliegue.png) · [red](arquitectura/red.png)

## Recursos creados

| Recurso | Nombre / ID | Detalle |
|---|---|---|
| VPC | Envios_Ya-vpc | 10.0.0.0/16, sin IPv6 |
| Subred pública | Envios_Ya-subnet-public1-us-east-2a | 10.0.0.0/20, zona us-east-2a |
| Subred privada | Envios_Ya-subnet-private1-us-east-2a | 10.0.128.0/20, zona us-east-2a, sin recursos |
| Internet Gateway | Envios_Ya-igw | asociado a la VPC |
| Tabla de rutas pública | Envios_Ya-rtb-public | local y 0.0.0.0/0 → Envios_Ya-igw |
| Tabla de rutas privada | Envios_Ya-rtb-private-us-east-2a | solo ruta local, sin NAT |
| Grupo de seguridad | enviosya-web-sg (sg-071de381b706c569d) | ver tabla siguiente |
| Par de llaves | enviosya-kp | RSA, creado el 24/11/2026 20:54 (GMT-5); la llave privada no está en el repositorio |
| EC2 | enviosya-web (i-0ba11b86f40caf279) | t3.micro, subred pública, arranque con `infra/nube/user-data.sh` |

La IP pública cambia cada vez que se detiene y se enciende la instancia (no hay IP elástica). Durante las pruebas fue 3.135.190.231 y, tras reiniciar, 18.222.115.120.

![Mapa de recursos](despliegue/resource-map.png)

## Grupo de seguridad enviosya-web-sg

| Dirección | Protocolo y puerto | Origen o destino | Justificación |
|---|---|---|---|
| Entrada | TCP 80 | 0.0.0.0/0 | Es el único servicio público: el proxy Nginx recibe a los usuarios. |
| Entrada | TCP 22 (SSH) | 38.51.244.50/32 | Administración solo desde la IP del administrador. |
| Salida | todo | 0.0.0.0/0 | Regla por defecto: descargar paquetes e imágenes de Docker al crear la instancia. |
| (sin regla) | TCP 3000 y 5432 | — | api y db no se exponen: no existe regla de entrada para ellos. |

## Pruebas de aislamiento

| Prueba | Comando | Esperado | Resultado |
|---|---|---|---|
| La aplicación responde por el proxy | `curl http://IP/api/health` | 200 | _pendiente de captura (ver nota)_ |
| La API no es alcanzable desde internet | `curl -m 5 http://3.135.190.231:3000/api/health` | tiempo de espera agotado | Connection timed out after 5001 ms |
| La base no es alcanzable desde internet | `curl -m 5 telnet://3.135.190.231:5432` | tiempo de espera agotado | Connection timed out after 5010 ms |

Pruebas adicionales en local con `docker compose`:

- `docker compose port api 3000` y `docker compose port db 5432` devuelven `:0`: ningún puerto publicado.
- Desde el proxy, `nc -zv db 5432` falla con «bad address 'db'»: el proxy ni siquiera resuelve el nombre de la base, que solo es visible para la api.
- Desde la api, `wget https://example.com` falla con «bad address»: la api no tiene salida a internet.

![health](despliegue/prueba-health.png)
![puerto 3000](despliegue/prueba-3000.png)
![puerto 5432](despliegue/prueba-5432.png)
![docker compose ps](despliegue/compose-ps.png)
![instancia detenida](despliegue/stopped.png)

## Costo mensual estimado

Precios de lista en us-east-2, Linux, bajo demanda, para la instancia encendida 730 h al mes. Verificar en la calculadora de precios de AWS antes de entregar.

| Concepto | Cálculo | Costo al mes (US$) |
|---|---|---|
| EC2 t3.micro | 0,0104 USD/h × 730 h | 7,59 |
| Dirección IPv4 pública | 0,005 USD/h × 730 h | 3,65 |
| EBS gp3 (8 GB, ajustar al tamaño real) | 0,08 USD/GB-mes × 8 GB | 0,64 |
| **Total encendida todo el mes** | | **≈ 11,9** |

Con la instancia detenida solo se cobra el volumen EBS (unos US$ 0,64 al mes); la IPv4 pública y las horas de cómputo no.

**Comparación con el RNF de costo (≤ US$ 2.500 al mes):** el prototipo cumple con holgura. El techo está pensado para la carga de producción (3.000 pedidos por hora y 5.000 repartidores activos), que este prototipo no representa.

**Gastado hasta hoy:** al 25/11/2026 el panel de EC2 muestra créditos restantes de US$ 119,999925 de 120, es decir, unos US$ 0,0001 gastados, y 146 días de vigencia (hasta el 20/04/2027).

## Estado actual de la instancia

El panel de EC2 del 25/11/2026 01:53 muestra 0 instancias en ejecución y 1 instancia en total: la instancia está detenida, no terminada. Se comprobó el ciclo completo: encender, abrir la aplicación con la IP nueva y detener otra vez.

## Brechas conocidas frente a los RNF

- **TLS:** el despliegue sirve HTTP en el puerto 80; el RNF de seguridad pide TLS 1.2 o superior en todos los canales. Ver ADR 0002.
- **Recuperación y disponibilidad:** una sola instancia en una zona y sin respaldos automáticos. Ver ADR 0003.
- **Redis:** el módulo de seguimiento con Redis (ADR 0001) no forma parte del despliegue del Hito 1.
