# ADR 0002: Nginx como proxy reverso y único punto de entrada

- Estado: Aceptado
- Fecha: 2026-12-01

## Contexto

La aplicación tiene tres piezas (proxy, api y db) en una misma instancia EC2. Los datos de ubicación de las personas están protegidos por la Ley 1581 de 2012, y el RNF de seguridad pide bloquear el 100 % de los accesos no autorizados. Cuantas menos puertas haya abiertas hacia internet, menos superficie de ataque.

## Decisión

Solo el contenedor `proxy` (Nginx) publica un puerto, el 80. Reenvía `/api/*` a la API por la red interna de Docker. Los servicios `api` y `db` no tienen `ports:` en el `docker-compose.yml`. El grupo de seguridad `enviosya-web-sg` permite entrada por 80/TCP desde cualquier origen y por 22/TCP solo desde la IP del administrador.

La decisión se comprobó con pruebas: `curl` al puerto 3000 de la IP pública vence por tiempo de espera, y el puerto 5432 tampoco responde. En local, `docker compose port api 3000` y `docker compose port db 5432` devuelven `:0` (sin puerto publicado).

## Alternativas descartadas

- **Publicar la API directamente en el puerto 3000:** abre una segunda puerta a internet y obliga a repetir en la API lo que el proxy ya resuelve (encabezados, límites, TLS).
- **Application Load Balancer de AWS:** da balanceo y TLS gestionado, pero cuesta aproximadamente US$ 16 al mes por existir, y con una sola instancia no aporta nada hoy.
- **Abrir 5432 para administrar la base desde fuera:** contradice el aislamiento de la base de datos. Para administrarla se entra por SSH.

## RNF que la justifica

- Seguridad: 100 % de accesos no autorizados bloqueados y registrados.
- Seguridad: 100 % del tráfico con TLS 1.2 o superior. **Hoy no se cumple**: el despliegue del Hito 1 sirve HTTP por el puerto 80.
- Costo: ≤ US$ 2.500 al mes (el proxy no añade costo).

## Cuándo revertirla

- Al tener un dominio, se termina TLS en el mismo Nginx (puerto 443 y certificado), sin cambiar la decisión.
- Si hay más de una instancia de aplicación o el tráfico exige balanceo y autoescalado (la hoja de estimación dimensiona 44 instancias de aplicación para el pico), se reemplaza o se complementa con un Application Load Balancer delante.
