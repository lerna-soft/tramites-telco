# 04 · Catálogo de documentos generables

> Cada documento se arma a partir de las reglas activadas (`02-reglas-palancas.md`)
> y los datos del diagnóstico. Todos en lenguaje claro, citando normas, y en PDF
> descargable. El usuario los **radica y firma** (el sistema no radica por él).

## Convenciones de plantilla
- Campos dinámicos entre `{llaves}`.
- Bloques opcionales que el motor incluye solo si la regla aplica: `[[R-XX: ...]]`.
- Encabezado, peticiones numeradas y sección de notificaciones siempre presentes.

---

## D-01 · PQR de terminación de contrato
**Reglas:** R-01, R-02, (R-21 si hay incumplimiento).
**Esqueleto:**
```
Señores {OPERADOR}
Asunto: Terminación del contrato N° {CONTRATO}. Radicado de retiro {CUN_RETIRO}.

Yo, {NOMBRE}, C.C. {CEDULA}, titular del contrato {CONTRATO}, solicito la
terminación del contrato conforme al Régimen de Protección de los Derechos de
los Usuarios (Res. CRC 5111/2017 y 7356/2024) y la Ley 2300/2023, sin que se me
exija justificación ni documentos adicionales.
[[R-02: Manifiesto que aviso con {N} días hábiles de antelación a mi corte ({FECHA_CORTE}).]]
Peticiones: confirmar fecha efectiva de terminación; informar sobre portabilidad.
{NOTIFICACIONES}
```

## D-02 · Reclamo de compensación por fallas
**Reglas:** R-10, R-11, R-12 (retroactivo posible).
**Incluye:** detalle de fallas, solicitud del histórico de radicados, cálculo de
compensación (doble proporcional), referencia a la(s) factura(s) afectada(s).

## D-03 · Objeción de cobro
**Reglas:** R-04, R-13, R-23, R-24, R-25, R-26.
**Incluye:** identificación del cobro objetado, motivo, solicitud de no cobro/no
condicionar el PQR al pago, y (si aplica) advertencia de Habeas Data (R-40).

## D-04 · Denuncia de visita técnica no realizada
**Reglas:** R-20.
**Incluye:** descripción de la visita reportada como falsa, solicitud de orden de
visita e identificación del técnico, ofrecimiento del **video de cámaras** como
prueba, y constancia de que la falla nunca fue atendida.

## D-05 · PQR combinado (el más común)
**Reglas:** combinación de las anteriores (caso típico de retiro por fallas).
Estructura en secciones numeradas: 1) terminación, 2) compensación, 3) visita
fantasma, 4) objeción de cobro, + peticiones concretas y notificaciones.
> Es el documento que se generó en el caso de ejemplo (ver `../casos/`).

## D-06 · Escrito de Silencio Administrativo Positivo (SAP)
**Reglas:** R-30.
**Disparo:** automático al vencer 15 días hábiles sin respuesta.
**Esqueleto:**
```
Asunto: Hágase efectivo el Silencio Administrativo Positivo. PQR {CUN}.
Habiendo transcurrido más de quince (15) días hábiles desde la radicación del
PQR {CUN} ({FECHA_RADICADO}) sin respuesta de fondo, ha operado el SILENCIO
ADMINISTRATIVO POSITIVO conforme a la Ley 1341/2009 y el Régimen de Protección
de Usuarios. Solicito se reconozca y haga efectivo a mi favor lo pedido: {PRETENSION}.
```

## D-07 · Recurso de reposición y en subsidio apelación
**Reglas:** R-31.
**Incluye:** identificación de la respuesta recurrida, argumentos, y solicitud de
que, si no se repone, se conceda apelación ante la SIC.

## D-08 · Caso para SIC Facilita
**Reglas:** R-32.
**Incluye:** hechos en orden, derecho vulnerado, pretensión concreta, pruebas.

## D-09 · Queja / denuncia ante la SIC
**Reglas:** R-33.
**Incluye:** relato, normas vulneradas, conducta sancionable (p. ej. visita
fantasma), expediente de pruebas adjunto.

## D-10 · Requerimiento de Habeas Data
**Reglas:** R-40, R-41.
**Incluye:** prohibición de reportar deuda en disputa y/o solicitud de supresión
de datos al terminar el contrato.

## D-11 · Cancelación de suscripción premium + reversión de saldo
**Reglas:** R-50, R-51.
**Incluye:** identificación de la suscripción/cobro no consentido, solicitud de
**cancelación inmediata**, **reversión del cobro y devolución del saldo**
descontado, e inscripción al **Registro Nacional de Excluidos (RNE)**. Recuerda
los pasos por SMS (*CANCELAR*/*SALIR*).

## D-12 · Solicitud de portabilidad / no dilación
**Reglas:** R-60.
**Incluye:** solicitud de portación conservando el número, recordando que es
gratis, en ≤3 días hábiles, **sin exigir estar al día en pagos**; si ya la
dilataron, queja por obstrucción (citando Res. CRC 7151/2023).

## D-13 · Solicitud de bloqueo / desbloqueo de IMEI
**Reglas:** R-70, R-71.
**Incluye:** IMEI del equipo, número de denuncia ante Fiscalía, solicitud de
inclusión en la base negativa (robo/pérdida) o de **exclusión** con prueba de
propiedad (bloqueo erróneo del dueño real).

## D-14 · Solicitud de cese de contacto y exclusión de bases (Ley 2300)
**Reglas:** R-27, R-51, (R-40 si la deuda está en disputa).
**Incluye:** exigencia de respetar horarios de cobranza, cese del contacto
reiterado/fuera de horario, no contactar referencias, y **supresión del número
de las bases de datos** de la empresa y sus gestores de cobranza.

---

## Datos que alimentan las plantillas (del diagnóstico)
`NOMBRE, CEDULA, OPERADOR, CONTRATO, REFERENTE_PAGO, SERVICIO, DIRECCION,
FECHA_CORTE, VALOR_FACTURA, CUN_RETIRO, CUN_PQR, FECHA_RADICADO, TELEFONO,
CORREO, CIUDAD, FECHA, MESES_FALLA, RADICADO_VISITA, PRETENSION, IMEI,
NUMERO_DENUNCIA, SALDO_DESCONTADO, OPERADOR_DESTINO`.

La mayoría los toma el usuario de su **factura**, guiado por la app sobre dónde
está cada dato (no hay lector automático; la persona los copia y valida).
