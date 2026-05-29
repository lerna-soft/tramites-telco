# 03 · Flujos del sistema

> Cómo el usuario atraviesa el producto. Cada flujo arranca en el **diagnóstico**
> y termina con un **documento + seguimiento**. Las reglas (`R-XX`) vienen de
> `02-reglas-palancas.md`.

## Flujo base (común a todos)

```
┌─────────────┐   ┌──────────────┐   ┌───────────────┐   ┌────────────────┐
│ DIAGNÓSTICO │ → │ MOTOR DE      │ → │ GENERA         │ → │ RUTEO +        │
│ (preguntas +│   │ REGLAS        │   │ DOCUMENTO       │   │ SEGUIMIENTO    │
│ guía factura)│  │ (qué palancas)│   │ (dedicado/PQR) │   │ (plazos, SAP)  │
└─────────────┘   └──────────────┘   └───────────────┘   └────────────────┘
```

1. **Diagnóstico** — "¿Qué te pasó?" El usuario describe el problema (no tiene que
   saber que "quiere cancelar"); la app lo clasifica en uno de los **trámites del
   catálogo** ([`06-catalogo-tramites.md`](06-catalogo-tramites.md)): terminación,
   compensación, cobros, suscripciones premium, portabilidad, saldo, IMEI robado,
   acoso de cobranza, habeas data, visita fantasma, velocidad. La app **guía al
   usuario a leer su propia factura** (dónde está cada dato) para que él copie y
   **valide** operador, contrato, valores y **fecha de corte** — sin lector automático.
2. **Motor de reglas** — evalúa el caso y selecciona las palancas aplicables.
3. **Generación** — arma el documento citando normas, en lenguaje claro, en PDF.
4. **Ruteo** — canal exacto del operador + recordatorio de exigir el radicado/CUN.
5. **Seguimiento** — cronómetro de plazos, recordatorios y disparo de escalamiento.

---

## Flujo 1 — "Quiero cancelar"

```
Inicio → ¿Hay fallas? ──sí──► activa R-10/R-12 (compensación) + R-21 (incumplimiento)
   │                  └─no──► terminación voluntaria
   ▼
Calcula ventana de 3 días hábiles (R-02)
   │   ¿alcanza? ──no──► avisa: "igual te cobran junio; concentra en otras palancas"
   ▼
Genera PQR de terminación (+ compensación/objeción si aplica)
   ▼
Ruteo al canal del operador + exige CUN (R-22)
   ▼
Cronómetro 15 días hábiles → si no responden, R-30 (SAP)
```

**Salida:** PQR listo, fecha límite para no pagar mes extra, y plan de escalamiento.

---

## Flujo 2 — "Me están cobrando de más"

```
Sube factura → el sistema detecta:
   ├─ cargos no autorizados (R-24)
   ├─ promo caída (R-13)
   ├─ reconexión/prorrateo indebido (R-04)
   └─ cobro tras cancelar (R-25)
   ▼
Genera objeción de cobro (no pagan lo disputado; no condicionan PQR — R-23)
   ▼
Recuerda: no pueden reportarte a centrales por deuda en disputa (R-40)
   ▼
Cronómetro 15 días → SAP (R-30) si callan
```

---

## Flujo 3 — "El servicio no sirve" (falla / compensación)

```
Registra evidencia: tests de velocidad, horas de caída, fotos (expediente R-10/R-12)
   ▼
¿Pidieron visita y no llegó o reportaron falsa? ──sí──► módulo R-20 (visita fantasma)
   │                                                     (preservar video de cámaras)
   ▼
Genera reclamo de compensación (incl. retroactivo) + soporte de incumplimiento (R-21)
   ▼
Cronómetro 15 días → SAP (R-30)
```

---

## Flujo 4 — "Visita técnica fantasma"

```
El operador reportó visita que no ocurrió
   ▼
⚠️ ACCIÓN URGENTE: exportar el video de cámaras del día/hora (antes de sobrescribir)
   ▼
Pide: orden de visita, ID del técnico, soporte de la supuesta visita
   ▼
Genera denuncia (dentro del PQR) ofreciendo el video como prueba
   ▼
Si no resuelven → queja a la SIC (R-33) — aquí el video es demoledor
```

---

## Flujo 5 — "Quiero cambiarme de operador" (portabilidad)

```
Terminación (Flujo 1) + activa derecho de portabilidad (conservar número)
   ▼
Guía el proceso de portación (gratis, plazos cortos; el operador no puede dilatar)
```

---

## Flujo 7 — "Me cobran mensajes/contenidos que no pedí" (premium)

```
Identifica el cobro (factura/saldo) → R-50
   ▼
Pasos para cancelar YA: responder CANCELAR / SALIR al SMS
   ▼
Inscribe en el Registro Nacional de Excluidos (RNE) — R-51
   ▼
Genera reclamo de reversión + devolución del saldo descontado (D-11)
   ▼
Cronómetro 15 días → SAP (R-30); si persiste → queja SIC (R-33)
```

---

## Flujo 8 — "Me robaron / perdí el celular" (IMEI)

```
¿Robo/pérdida o bloqueo erróneo de MI equipo?
   ├─ Robo/pérdida ──► reportar IMEI a base negativa; si sin actividad en red,
   │                    radicar ante CRC denuncia + IMEI (R-70 → D-13)
   └─ Bloqueo erróneo ► solicitud de exclusión con prueba de propiedad (R-71 → D-13)
   ▼
Evidencia: denuncia Fiscalía con IMEI, factura/caja del equipo
```

---

## Flujo 9 — "No dejan de llamar/escribir" (acoso de cobranza)

```
Registra llamadas/horas y mensajes
   ▼
¿Fuera de horario (Ley 2300) o reiterados o a referencias? → R-27
   ▼
Genera solicitud de cese de contacto + exclusión de bases (D-14)
   │   (si la deuda está en disputa, enlaza R-40: no reporte a centrales)
   ▼
Si persiste → queja SIC (R-33)
```

---

## Flujo 6 — Escalamiento (transversal)

```
Respuesta del operador:
   ├─ No respondió en 15 días hábiles ──► R-30 SAP: "ya ganaste, radica esto"
   ├─ Respondió en contra ─────────────► R-31 reposición + apelación SIC
   └─ Quiero mediar / no resuelven ────► R-32 SIC Facilita / R-33 queja SIC
```

---

## Estados de un caso (para "Mis casos")

```
BORRADOR → RADICADO (con CUN) → EN ESPERA (corre el reloj) →
   ├─ RESUELTO A FAVOR
   ├─ RESUELTO EN CONTRA → ESCALADO (SIC)
   └─ VENCIÓ SIN RESPUESTA → SAP
```

Cada estado dispara recordatorios y/o el documento siguiente. El sistema nunca
deja al usuario sin saber "¿y ahora qué hago?".

---

## Principios de los flujos

- **Un paso a la vez**, lenguaje claro, siempre con un botón "¿qué significa esto?".
- **El sistema decide las palancas**, el usuario solo cuenta su problema.
- **Honestidad**: si una palanca no aplica (p. ej. los 3 días perdidos), lo dice
  y redirige a la que sí sirve.
- **El usuario radica y firma** (no suplantamos): el sistema le entrega el
  documento y el dónde, pero el acto formal lo hace la persona.
