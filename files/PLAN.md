# Plan propuesto por el agente (Claude Sonnet 5.5)

**Fuente:** REQ-01 a REQ-05 y CU-01 (tablas 2.2 y 2.3 del informe G07). No hay `specs/*.md` sueltos.

**Archivos**
- `index.html`: HTML, CSS y JS en un solo archivo, sin backend.
- `datos.json`: datos de prueba que imitan SIGA (pólizas, primas) y Siniestros 2025.xlsx (22 filas reales de la Fig. A.1, con ESTADO de texto libre y celdas vacías). Incluye un escenario aparte para CA-04.

**Qué implementa cada pantalla**
1. **Pendientes** (siempre visibles): los 7 `[NEEDS CLARIFICATION]` con su decisor. No se resuelven.
2. **Paso 1 · Período y datos** (CU-01 pasos 1-3, REQ-02): elegir período, generar borrador, simular «SIGA no responde» (2a).
3. **Paso 2 · Borrador** (pasos 4-6, REQ-03 y REQ-04): ESTADO normalizado según la tabla 1.3; inconsistencias (CU-03 `extend`); siniestralidad, reservas (pendiente) y cartera por ramo.
4. **Paso 3 · Conformidad y emisión** (pasos 7-8, REQ-05): conformidad con usuario, «no dar conformidad» con motivo (7a), emisión bloqueada sin conformidad (CA-05), reportes emitidos inmutables y reabribles.

**Cómo trato los pendientes**
- «en trámite», «en tramite» y «ok» no se asignan a ningún estado: van al listado de inconsistencias con su pendiente.
- Reservas: se muestra «Pendiente» y solo los montos por estado, sin decidir cuáles son reserva.
- Siniestralidad: se calcula con lo pagado sobre primas (como dice REQ-04), con el pendiente prima/premio visible.
- Envío a la SSN, conformidad manual y emisión con inconsistencias: se muestran como pendientes, sin implementar la decisión.

**Supuestos míos que la especificación no cubre** (se muestran en pantalla): el período filtra por FECHA DENUNCIA; las primas del período son las de las pólizas vigentes.

**No implementado:** REQ-01 (se mide fuera del sistema) y el cruce de pólizas contra SIGA (CU-01 4a, «datos que no cruzan»), porque la especificación no define el dato de cruce.

**Pregunta para vos antes de codificar:** ninguna; seguimos con el plan.
