# ASI-2026-Repo
## ENVIO YA

Proyecto enfocado en la arquitectura de un sistema de domicilios.

---

## 👥 Integrantes

| Usuario de GitHub | Correo Institucional |
| :--- | :--- |
| **AlejandroCebM** | `alejandroceballos@estudiante.uniajc.edu.co` |
| **Edward Fernandez** | `ejosephfernanez@estudiante.uniajc.edu.co` |

---

## Enlaces de interes

- [Requisitos No Funcionales (RNF)](docs/rnf.md)
- [Despliegue]()
- [ADR]()

### Diagramas C4

- [Nivel 1: Contexto del Sistema](docs/Arquitectura/Envios%20Ya!%20Contexto.png)
- [Nivel 2: Contenedores]()
- [Nivel 3: Componentes]()

## Contexto del Proyecto y Reto Arquitectónico

### El Problema
**Una plataforma de domicilios** gestiona el ciclo de vida completo de un pedido: asigna repartidores, permite el seguimiento visual de la ubicación en el mapa mientras la orden va en camino y actualiza estados de entrega.

### El Reto Técnico
**Con miles de repartidores activos**, el sistema recibe **miles de actualizaciones de posición GPS por minuto**.

Esto nos obliga a separar arquitectónicamente los **datos efímeros** (ubicación actual) de los **datos durables** (pedidos, clientes, cobros).