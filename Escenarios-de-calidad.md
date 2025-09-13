## Escenarios de calidad

- **Escenario 1 – Rendimiento:**

**Fuente:** 500 usuarios concurrentes.

**Estímulo:** todos consultan el estado de trámites al mismo tiempo.

**Ambiente:** operación normal.

**Respuesta:** el sistema responde sin colapsar.

**Medida de la Respuesta:** tiempo de respuesta ≤ 3 segundos.

- **Escenario 2 – Disponibilidad:**

**Fuente:** falla en un servidor.

**Estímulo:** el servidor se cae en horario de alta demanda.

**Ambiente:** día de impuestos.

**Respuesta:** otro servidor toma la carga.

**Medida de la Respuesta:** el sistema sigue funcionando con una interrupción máxima de 1 minuto.