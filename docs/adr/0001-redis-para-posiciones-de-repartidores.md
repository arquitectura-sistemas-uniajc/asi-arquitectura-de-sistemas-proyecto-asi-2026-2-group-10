# ADR 0001: Redis para las posiciones actuales de los repartidores

- Estado: Aceptado
- Fecha: 2026-12-01
- Reto del proyecto: seguimiento en tiempo real de domicilios

## Contexto

EnviosYa! muestra al cliente la ubicación del repartidor mientras el pedido va en camino y asigna el pedido al repartidor disponible más cercano. En la hora pico hay 5.000 repartidores activos que reportan su posición cada 5 s (unas 1.000 escrituras por segundo) y 10.000 usuarios concurrentes. Se prevé crecer ×5 en 12 meses (hoja de estimación, supuestos S-04 y S-13).

La posición solo importa mientras es reciente. En la hoja de estimación se asumió que no se guarda historial de ubicaciones (S-15 = 0 días).

## Decisión

Las posiciones **actuales** de los repartidores viven en Redis, usando sus comandos geoespaciales (GEO) para buscar repartidores cercanos y un TTL en cada posición para que expire sola si el repartidor deja de reportar. PostgreSQL guarda los datos del negocio (pedidos, usuarios, pagos) y no las posiciones.

## Alternativas descartadas

- **PostgreSQL (con PostGIS) como almacén principal de posiciones:** generaría un volumen de escrituras y de datos históricos que no se necesitan para conocer la posición actual, y competiría por recursos con las operaciones críticas (pedidos y pagos).
- **Memcached:** es igual de rápido en memoria, pero no ofrece consultas geoespaciales; habría que calcular la cercanía en la aplicación.
- **Guardar todas las posiciones en una base de series temporales:** resuelve el historial, pero hoy no hay requisito de historial (S-15) y añade un componente más que operar.

## RNF que la justifica

- Rendimiento: p95 de la latencia de ubicación ≤ 3 s con 5.000 repartidores y 10.000 usuarios concurrentes.
- Escalabilidad: ×5 en 12 meses (25.000 repartidores y unas 5.000 escrituras por segundo) con p95 ≤ 3 s.
- Recuperación de Redis: failover ≤ 30 s más unos 5 s de repoblado. El RPO no aplica porque los repartidores reenvían su posición.

## Consecuencias

- Si Redis se reinicia, se pierden las posiciones de forma temporal: el mapa muestra «ubicación no disponible» o la última posición conocida, y las asignaciones nuevas se encolan y se reintentan. Los pedidos ya asignados no se pierden porque viven en PostgreSQL.
- En el despliegue del Hito 1 corren solo proxy, api y db. Redis es la decisión de diseño para el seguimiento y entra con el módulo de seguimiento.

## Cuándo revertirla

- Si el cliente exige conservar el recorrido de cada repartidor (reclamos, evidencia de entrega, analítica), es decir, si S-15 pasa de 0 a varios días: habría que añadir un almacén de series temporales o de objetos para el historial.
- Si una sola instancia de Redis no sostiene las escrituras tras pasar a un clúster, o el costo de memoria supera el techo de US$ 2.500 al mes del RNF de costo.
