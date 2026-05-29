# 06 · Catálogo de trámites — qué hace cada uno

> El corazón del producto reencuadrado. El usuario **no llega diciendo "quiero
> cancelar"**: llega con un problema. La app lo clasifica en uno de estos
> trámites, y cada trámite tiene un comportamiento definido aquí: **entrada →
> reglas que activa → documento que genera → dónde se radica → qué reloj corre**.
>
> Todos comparten el mismo núcleo transversal (`T-00`): **PQR + Silencio
> Administrativo Positivo**. Lo único realmente común a todas las telco es que
> *dilatan*; por eso el reloj del SAP es el motor de fondo de casi todo.
>
> Normas detalladas en [`01-marco-regulatorio.md`](01-marco-regulatorio.md);
> reglas en [`02-reglas-palancas.md`](02-reglas-palancas.md); documentos en
> [`04-documentos.md`](04-documentos.md).

## Cómo leer una ficha

```
T-XX · Nombre del trámite
- Cuándo aplica:   en qué situación lo elige el usuario
- Por qué duele:   la fricción real / la maña típica del operador
- Qué hace la app: entrada (qué pregunta/lee) → documento que arma → ruteo → reloj
- Reglas:          R-XX que se activan
- Norma:           fundamento legal
- Evidencia:       qué pruebas pide
- Estado:          MVP / v1 / v2
```

---

## T-00 · PQR + Silencio Administrativo Positivo (transversal) 🥇

- **Cuándo aplica:** SIEMPRE. Es la columna vertebral; todos los demás trámites
  terminan generando un PQR y arrancando este reloj.
- **Por qué duele:** la táctica favorita del operador es no responder o responder
  tarde. La ley convierte eso en derrota para ellos.
- **Qué hace la app:** toma el documento del trámite elegido → lo formatea como
  PQR formal (encabezado, peticiones numeradas, notificaciones) → indica el canal
  → **arranca el cronómetro de 15 días hábiles** (festivos de Colombia incluidos).
  Al vencer sin respuesta de fondo, genera solo el **escrito de SAP** (D-06):
  "ha operado el Silencio Administrativo Positivo, hágase efectivo a mi favor".
- **Reglas:** R-30 (SAP), R-22 (exigir CUN), R-23 (no condicionan PQR al pago).
- **Norma:** Ley 1341/2009 + Régimen de Protección (Res. CRC 5050/2016). 15 días
  hábiles (+15 si hay pruebas); cumplido el SAP, el operador acata en **72 horas**.
- **Evidencia:** el radicado/CUN del PQR + la fecha de radicación.
- **Estado:** MVP (ya implementado el cálculo de SAP con festivos).

---

## T-01 · Terminación del contrato (el "retiro" original)

- **Cuándo aplica:** el usuario quiere irse, parar el servicio o cerrar la cuenta.
- **Por qué duele:** áreas de retención, "no se puede ahora", piden justificación,
  amenazan con multa, te corren al mes siguiente.
- **Qué hace la app:** pregunta fecha de corte + si hay fallas → calcula la
  **ventana de 3 días hábiles** (avisa si ya se perdió y por qué) → si hay fallas,
  reencuadra a **terminación por incumplimiento** (sin penalidad) → genera PQR de
  terminación (D-01) o combinado (D-05) → ruteo + recuerda exigir CUN.
- **Reglas:** R-01 (terminación libre), R-02 (3 días hábiles), R-03 (permanencia
  vencida), R-21 (incumplimiento), R-22.
- **Norma:** Res. CRC 7356/2024 (digital tan fácil como subir de plan), Ley
  2300/2023, Res. CRC 4625/2014 (3 días).
- **Evidencia:** factura (contrato, corte), radicado de retiro si ya llamó.
- **Estado:** MVP (núcleo actual).

---

## T-02 · Compensación por fallas del servicio

- **Cuándo aplica:** internet/voz/TV con caídas, lentitud o cortes.
- **Por qué duele:** la compensación es **automática por ley**, pero casi nunca la
  aplican, y el usuario ni sabe que existe ni cómo calcularla.
- **Qué hace la app:** registra horas/días sin servicio y reportes previos →
  **calcula la compensación** (`2 × horas_sin_servicio × valor_hora` en pospago) →
  genera reclamo (D-02) **incluyendo meses retroactivos** → la enlaza al PQR.
- **Reglas:** R-10 (internet/voz >2,5 h/mes = doble), R-11 (TV >16 h/24 h), R-12
  (velocidad real < contratada = falla).
- **Norma:** Régimen de compensación, Res. CRC 5050/2016.
- **Evidencia:** registro de caídas, radicados de fallas, tests de velocidad
  fechados, fotos del módem/pantalla.
- **Estado:** MVP (ya medio implementado por el caso de Rafael).

---

## T-03 · Objeción de cobros / facturación

- **Cuándo aplica:** factura con cobros raros, doble cobro, promo que se cayó,
  reconexión, prorrateo, o cobro tras haber cancelado.
- **Por qué duele:** cobran y el usuario paga "por si acaso"; reportan a centrales
  si no paga.
- **Qué hace la app:** lee la factura → detecta y clasifica el cobro (no
  autorizado / promo caída / reconexión / post-cancelación) → genera objeción
  (D-03) → advierte: **no pueden condicionar el PQR al pago ni reportarte por
  deuda en disputa**.
- **Reglas:** R-04 (reconexión/prorrateo), R-13 (promo caída), R-24 (cargos no
  autorizados), R-25 (cobro tras cancelar), R-26 (equipos), R-23, R-40 (habeas data).
- **Norma:** Régimen Res. CRC 5050/2016; Ley 1266/2008 (habeas data).
- **Evidencia:** factura(s), contrato/grabación de venta (si era promo), comprobante
  de devolución de equipos.
- **Estado:** MVP.

---

## T-04 · Suscripciones premium / SMS de pago no solicitados

- **Cuándo aplica:** descuentos de saldo o cobros por "contenidos", trivias,
  horóscopos, juegos que el usuario nunca pidió.
- **Por qué duele:** suscriben sin consentimiento real y sangran el saldo/factura
  mes a mes; el usuario no sabe cómo cortarlo ni que le deben devolver.
- **Qué hace la app:** identifica el cobro → da los pasos exactos para **cancelar**
  (responder *CANCELAR*/*SALIR* al SMS) → inscribe en el **Registro Nacional de
  Excluidos (RNE)** para bloquear SMS comerciales → genera reclamo de **reversión
  del cobro y devolución del saldo** descontado (D-11) → si no resuelven, queja a
  la SIC.
- **Reglas:** R-50 (suscripción no consentida + reversión), R-51 (bloqueo SMS / RNE).
- **Norma:** Régimen Res. CRC 5050/2016 (opt-in obligatorio: confirmar con
  *ACEPTO*); RNE administrado vía CRC/SIC.
- **Evidencia:** factura/historial de saldo con los descuentos, los SMS recibidos.
- **Estado:** MVP.

---

## T-05 · Portabilidad numérica (cambiarse sin perder el número)

- **Cuándo aplica:** el usuario quiere cambiar de operador conservando su número.
- **Por qué duele:** el operador que se deja **dilata** o exige estar al día en
  pagos (ya no puede).
- **Qué hace la app:** explica el proceso (gratis, ≤3 días hábiles, normal 24 h,
  100% digital) → **deja claro que NO le pueden exigir estar al día** ni negarse →
  si lo dilatan, genera solicitud/queja de portabilidad (D-12) → recuerda consumir
  el saldo prepago antes (no se traslada al portar) y desactivar suscripciones.
- **Reglas:** R-60 (portabilidad sin condicionar a pagos / sin dilación).
- **Norma:** **Res. CRC 7151/2023** (proceso simplificado de portabilidad).
- **Evidencia:** identidad del titular (en prepago, validación obligatoria).
- **Estado:** v1 (alto valor; también es palanca de modelo de negocio: lead al
  operador entrante).

---

## T-06 · Migración de plan / prepago↔pospago + saldo

- **Cuándo aplica:** cambio de plan mal aplicado, migración prepago↔pospago, o
  "se me venció el saldo".
- **Por qué duele:** "el saldo caduca" (medias verdades) y migraciones que pierden
  beneficios.
- **Qué hace la app:** explica que la **recarga tiene vigencia mínima de 60 días**,
  que el **saldo monetario se recupera** recargando dentro de los 30 días
  siguientes, y que al migrar prepago→pospago **el saldo se transfiere** → si lo
  perdieron, genera reclamo de reversión/restitución.
- **Reglas:** R-61 (vigencia de recargas y traslado de saldo).
- **Norma:** Régimen Res. CRC 5050/2016 (condiciones de prepago).
- **Evidencia:** historial de recargas/saldo.
- **Estado:** v1.

---

## T-07 · Equipo robado o perdido — bloqueo / desbloqueo de IMEI

- **Cuándo aplica:** (a) le robaron/perdió el celular y necesita bloquearlo; (b)
  le bloquearon SU equipo porque alguien más lo reportó.
- **Por qué duele:** trámite confuso, plazos, y el caso doloroso del **dueño real
  bloqueado** por un reporte ajeno.
- **Qué hace la app:**
  - *Robo/pérdida:* guía para reportar el IMEI a la **base negativa** (líneas del
    operador / CRC) y, si el equipo no había tenido actividad, radicar ante la CRC
    la **denuncia con el IMEI** + comunicación pidiendo el bloqueo (D-13).
  - *Bloqueo indebido:* el desbloqueo solo lo hace quien reportó; si fue un error
    o un tercero, genera la solicitud de **exclusión de la base negativa** con
    prueba de propiedad (factura/IMEI + denuncia).
- **Reglas:** R-70 (bloqueo por hurto/pérdida), R-71 (desbloqueo por reporte erróneo).
- **Norma:** Cap. 7, Título II de Res. CRC 5050/2016 (origen Ley 1453/2011 art. 106
  + Res. CRC 3128/2011).
- **Evidencia:** denuncia ante Fiscalía con el IMEI, factura/caja del equipo.
- **Estado:** v1.

---

## T-08 · Acoso de cobranza / llamadas y mensajes no deseados

- **Cuándo aplica:** llamadas o mensajes de cobranza/publicidad fuera de horario o
  reiterados; el usuario quiere que paren.
- **Por qué duele:** acoso telefónico, contacto a referencias, llamadas a toda hora.
- **Qué hace la app:** explica los **límites de la Ley 2300** (cobranza solo L–V
  7am–7pm y sáb 8am–3pm; nunca domingos/festivos; sin contactar referencias; un
  contacto efectivo limita el resto de la semana) → genera **solicitud de cese de
  contacto y exclusión de bases de datos** (D-14) → si persiste, queja a la SIC.
- **Reglas:** R-27 (acoso de cobranza / contacto indebido), R-51 (exclusión de bases).
- **Norma:** **Ley 2300/2023** ("Dejen de Fregar"); también aplica a deuda en disputa
  (enlaza R-40).
- **Evidencia:** registro de llamadas/horas, capturas de mensajes.
- **Estado:** v1.

---

## T-09 · Habeas data — reporte en disputa / supresión

- **Cuándo aplica:** el operador reportó (o amenaza con reportar) a centrales una
  deuda que está en disputa; o el usuario terminó el contrato y quiere borrar sus datos.
- **Por qué duele:** un reporte daña el crédito; muchos pagan por miedo.
- **Qué hace la app:** genera **requerimiento de no reporte / retiro del reporte**
  mientras hay PQR abierto, y/o **solicitud de supresión de datos** al terminar (D-10).
- **Reglas:** R-40 (no reporte en disputa), R-41 (supresión).
- **Norma:** **Ley 1266/2008** (Habeas Data).
- **Evidencia:** el PQR/objeción que prueba la disputa.
- **Estado:** v1.

---

## T-10 · Visita técnica fantasma / reporte falso

- **Cuándo aplica:** el operador reportó una visita que no ocurrió ("nadie abrió").
- **Por qué duele:** cierran el caso de falla con un reporte falso; mala fe sancionable.
- **Qué hace la app:** ⚠️ **acción urgente** — exportar el video de cámaras de la
  franja antes de que se sobrescriba → genera denuncia dentro del PQR pidiendo
  orden de visita, ID del técnico y soporte; ofrece el video → si no resuelven,
  queja a la SIC (donde el video es demoledor).
- **Reglas:** R-20 (visita fantasma), enlaza R-10/R-21.
- **Norma:** deber de prestación y buena fe (Res. CRC 5050/2016); conducta reportable a la SIC.
- **Evidencia:** **video de cámaras 24h**, notificación de la "visita".
- **Estado:** MVP (validado en el caso de Rafael).

---

## T-11 · Velocidad / calidad real menor a la contratada

- **Cuándo aplica:** internet más lento de lo pagado.
- **Por qué duele:** difícil de probar sin método; el operador lo niega.
- **Qué hace la app:** guía para tomar **varios tests de velocidad fechados** →
  los vuelve evidencia → alimenta T-02 (compensación) y T-01 (terminación por
  incumplimiento).
- **Reglas:** R-12.
- **Norma:** régimen de calidad + protección (Res. CRC 5050/2016).
- **Evidencia:** tests de velocidad con fecha/hora.
- **Estado:** v1.

---

## Mapa rápido trámite → documento → reloj

| Trámite | Documento principal | Reloj que arranca |
|---|---|---|
| T-00 PQR/SAP | D-06 (SAP) | 15 días hábiles → SAP |
| T-01 Terminación | D-01 / D-05 | 3 días hábiles (corte) + 15 días (PQR) |
| T-02 Compensación | D-02 | 15 días |
| T-03 Cobros | D-03 | 15 días |
| T-04 Premium | D-11 | 15 días |
| T-05 Portabilidad | D-12 | ≤3 días hábiles (portación) |
| T-06 Migración/saldo | D-03/D-11 | 15 días |
| T-07 IMEI | D-13 | plazos de bloqueo CRC |
| T-08 Acoso | D-14 | 15 días |
| T-09 Habeas data | D-10 | 15 días |
| T-10 Visita fantasma | D-04 (en D-05) | 15 días |
| T-11 Velocidad | (alimenta D-02) | — |

> **Punto de diseño:** un caso real suele activar **varios trámites a la vez**
> (el caso de Rafael = T-01 + T-02 + T-10 + T-03). El motor los combina en **un
> solo PQR** con secciones numeradas, no en documentos sueltos.
