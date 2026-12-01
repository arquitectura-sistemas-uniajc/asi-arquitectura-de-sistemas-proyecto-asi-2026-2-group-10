# ADR 0003: Una sola EC2 con Docker Compose en la subred pública para el Hito 1

- Estado: Aceptado para el Hito 1 (prototipo)
- Fecha: 2026-12-01

## Contexto

Para el Hito 1 hay que demostrar en AWS la arquitectura de proxy, api y db con aislamiento, y presentarla en vivo el 8 de diciembre. El presupuesto del curso es de US$ 120 en créditos. La VPC se creó con una subred pública y una privada, ambas en la zona us-east-2a. La instancia es una t3.micro.

## Decisión

Los tres contenedores (proxy, api y db) corren con Docker Compose en una sola EC2 `enviosya-web`, ubicada en la subred pública. La base de datos es un contenedor PostgreSQL sin puerto publicado, no un servicio gestionado. La subred privada queda creada pero sin recursos, reservada para una base gestionada futura. La instancia se detiene (no se termina) cuando no se usa.

## Alternativas descartadas

- **Amazon RDS en la subred privada:** es lo correcto para producción (respaldos y failover gestionados). Se descarta ahora porque RDS exige un grupo de subredes en al menos dos zonas de disponibilidad y la VPC tiene solo una, y porque añade costo mensual fijo mientras se detiene la EC2.
- **ECS con Fargate:** quita la administración del servidor, pero añade conceptos (definiciones de tarea, servicios, balanceador) que no aportan a lo que se evalúa en el Hito 1 y suben el costo.
- **Una EC2 por contenedor:** triplica el costo y la administración sin cambiar lo que se demuestra.

## RNF que la justifica

- Costo: ≤ US$ 2.500 al mes. La estimación del prototipo es de unos US$ 12 al mes encendido todo el mes (ver `docs/despliegue.md`), muy por debajo del techo.

## Consecuencias

- **No cumple los RNF de recuperación de PostgreSQL** (RTO ≤ 30 min y RPO ≤ 5 min) ni el 99,9 % de disponibilidad: una sola instancia en una sola zona, sin réplica ni respaldos automáticos. Es una limitación aceptada para el prototipo.
- La dirección IP pública cambia cada vez que se detiene y se enciende la instancia, porque no hay IP elástica.

## Cuándo revertirla

- Antes de recibir tráfico real o datos reales de clientes, se pasa a RDS en la subred privada con respaldos a un punto en el tiempo, y a más de una zona de disponibilidad.
- Si la carga del pico (2.000 peticiones por segundo según la hoja de estimación) se acerca, se pasa a varias instancias de aplicación con balanceador y autoescalado.
