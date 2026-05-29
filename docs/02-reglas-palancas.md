# 02 · Motor de reglas (las palancas)

> Cada palanca es una **regla** con la misma estructura, pensada para volverse
> código (un motor de reglas que, dado el caso del usuario, decide qué aplica y
> qué documento generar). Fundamento legal en `01-marco-regulatorio.md`.

## Estructura de una regla

```yaml
id: R-XX
nombre: ...
disparador:        # condición(es) que activan la regla
derecho:           # qué obtiene el usuario
norma:             # fundamento legal
plazo:             # ventana o tiempo relevante
genera:            # documento(s) que produce el sistema
evidencia:         # pruebas que pide al usuario
explicacion_clara: # cómo se lo decimos al usuario, sin jerga
```

---

## A. Terminación y facturación

### R-01 · Terminación libre del contrato
- **Disparador:** el usuario quiere cancelar.
- **Derecho:** terminar en cualquier momento; el operador no puede oponerse ni pedir justificación.
- **Norma:** Régimen de Protección (Res. CRC 5111/2017, 7356/2024); Ley 2300/2023.
- **Plazo:** inmediato; la *fecha efectiva* depende de R-02.
- **Genera:** solicitud de terminación / PQR de terminación.
- **Evidencia:** datos del contrato (de la factura).
- **Explicación clara:** "Tienes derecho a cancelar cuando quieras y no tienen que dejarte; no te pueden pedir que expliques por qué."

### R-02 · Ventana de los 3 días hábiles
- **Disparador:** hay una fecha de corte y una fecha de solicitud de retiro.
- **Derecho:** si se avisa con **≥ 3 días hábiles** antes del corte, no se paga el mes siguiente; con menos, se corre al siguiente ciclo.
- **Norma:** Res. CRC 4625/2014.
- **Plazo:** calcular días **hábiles** entre solicitud y corte (excluir fines de semana y festivos).
- **Genera:** aviso al usuario ("avisa antes del [fecha] para no pagar otro mes") o nota en el PQR.
- **Evidencia:** fecha de corte (factura) + fecha de la solicitud (radicado).
- **Explicación clara:** "Si avisas con 3 días hábiles o más antes de tu corte, no te cobran el otro mes. Ojo: si tu corte cae en fin de semana, el plazo se adelanta."
- **⚠️ Caso límite:** corte en sábado/domingo/festivo adelanta la fecha tope.

### R-03 · Permanencia vencida / equipo pagado
- **Disparador:** el operador pretende cobrar penalidad de permanencia.
- **Derecho:** no se cobra penalidad si la permanencia ya venció, el equipo ya se pagó, o la terminación es por incumplimiento del operador.
- **Norma:** régimen CRC (permanencia restringida desde 2014).
- **Genera:** objeción a la penalidad.
- **Evidencia:** fecha de inicio del contrato; estado del equipo.
- **Explicación clara:** "Si ya cumpliste el tiempo mínimo o ya pagaste el equipo, no te pueden cobrar multa por irte."

### R-04 · Reconexión / prorrateo indebido
- **Disparador:** cobro de reconexión o prorrateo que no corresponde.
- **Derecho:** no pagar cobros improcedentes.
- **Genera:** objeción de cobro.
- **Evidencia:** factura con el cobro.

---

## B. Compensaciones

### R-10 · Compensación por falla de internet/voz
- **Disparador:** servicio caído **> 2,5 horas** (continuas o sumadas) en un mes.
- **Derecho:** compensación automática; pospago = **doble** del valor proporcional de las horas sin servicio.
- **Norma:** régimen de compensación CRC.
- **Plazo:** se refleja en la siguiente factura; reclamable retroactivamente.
- **Genera:** reclamo de compensación.
- **Evidencia:** reportes de la falla, radicados, registro de caídas, tests de velocidad.
- **Explicación clara:** "Si tu internet se cayó más de 2 horas y media en el mes, te deben devolver el doble de lo que costó ese tiempo sin servicio — automáticamente."
- **Cálculo:** `compensación = 2 × horas_sin_servicio × (valor_mensual_servicio / (días_mes × 24))`.

### R-11 · Compensación por falla de TV
- **Disparador:** TV caída **> 16 horas** en 24 horas.
- **Derecho:** compensación.
- **Genera:** reclamo de compensación (TV).

### R-12 · Velocidad real menor a la contratada
- **Disparador:** tests muestran velocidad por debajo de lo contratado.
- **Derecho:** es una falla → compensación + soporte para terminación por incumplimiento.
- **Genera:** reclamo + evidencia para R-21.
- **Evidencia:** varios tests de velocidad fechados.

### R-13 · Promoción/descuento que "se cae"
- **Disparador:** el descuento prometido en la venta dejó de aplicarse.
- **Derecho:** que se respete lo pactado.
- **Genera:** reclamo + objeción de cobro.
- **Evidencia:** contrato/grabación de venta, facturas comparadas.

---

## C. Tácticas ilegales del operador (voltea-jugadas)

### R-20 · Visita técnica fantasma / reporte falso
- **Disparador:** se reporta una visita técnica que no ocurrió ("nadie abrió").
- **Derecho:** que se desvirtúe el reporte; prueba de incumplimiento y mala fe.
- **Norma:** deber de prestación + buena fe; reportable a la SIC.
- **Genera:** denuncia dentro del PQR (pide orden de visita, ID del técnico, soporte); ofrece evidencia.
- **Evidencia:** **video de cámaras 24h** (preservarlo antes de que se sobrescriba), testimonios.
- **Explicación clara:** "Si dicen que vinieron y no abriste pero tú estabas, eso es falso y se prueba. Es de lo más fuerte ante la Superintendencia."

### R-21 · Reencuadre: terminación por incumplimiento
- **Disparador:** fallas reiteradas no resueltas.
- **Derecho:** terminar **sin penalidad** y objetar cobros de periodos no prestados; deja de ser "cancelación voluntaria".
- **Genera:** marca el PQR como "por incumplimiento" y enlaza R-10/R-20.
- **Explicación clara:** "Como el daño es de ellos, no es que tú te quieras ir porque sí: te vas porque incumplieron — y eso te quita multas y cobros."

### R-22 · No entregaron radicado/CUN
- **Disparador:** una solicitud quedó sin número.
- **Derecho:** exigir el radicado (prueba).
- **Genera:** instrucción al usuario + PQR pidiendo el CUN.

### R-23 · Exigir pago de factura para tramitar PQR
- **Disparador:** el operador condiciona el PQR al pago.
- **Derecho:** prohibido condicionarlo.
- **Genera:** cláusula en el PQR citando la prohibición.

### R-24 · Cargos no autorizados / servicios no solicitados
- **Disparador:** aparecen adicionales que el usuario no pidió.
- **Derecho:** reversión del cobro.
- **Genera:** objeción de cobro.
- **Evidencia:** factura, ausencia de consentimiento.

### R-25 · Reactivación "por error" tras cancelar
- **Disparador:** siguen cobrando después de la terminación.
- **Derecho:** cese del cobro y reversión.
- **Genera:** PQR de cumplimiento de la terminación + objeción.

### R-26 · Cobro por equipos
- **Disparador:** cobran equipos ya devueltos o no entregados.
- **Derecho:** no pagar lo improcedente.
- **Evidencia:** comprobante de devolución.

### R-27 · Acoso de cobranza / contacto fuera de horario
- **Disparador:** llamadas o mensajes de cobranza/publicidad reiterados o fuera de horario.
- **Derecho:** cobranza solo **L–V 7am–7pm y sáb 8am–3pm** (nunca domingos/festivos); no contactar referencias; un contacto efectivo limita el resto de la semana; derecho a exigir el cese y la salida de bases de datos.
- **Norma:** **Ley 2300/2023** ("Dejen de Fregar").
- **Genera:** solicitud de cese de contacto y exclusión de bases (D-14); enlaza R-40 si la deuda está en disputa.
- **Evidencia:** registro de llamadas con hora, capturas de mensajes.
- **Explicación clara:** "No te pueden llamar a cualquier hora ni todos los días, y menos domingos o festivos. Puedes exigir que paren y que te saquen de sus listas."

---

## D. Escalamiento

### R-30 · Silencio Administrativo Positivo (SAP) 🥇
- **Disparador:** pasaron **15 días hábiles** desde el radicado del PQR **sin respuesta de fondo**.
- **Derecho:** el reclamo se entiende **resuelto a favor del usuario**.
- **Norma:** Ley 1341/2009 + régimen CRC.
- **Plazo:** contar 15 días hábiles desde el radicado.
- **Genera:** escrito "**hágase efectivo el Silencio Administrativo Positivo**".
- **Explicación clara:** "Si no te respondieron en 15 días hábiles, ya ganaste. Esto es lo que mandas para que lo cumplan."

### R-31 · Recurso de reposición y apelación
- **Disparador:** el operador respondió en contra del usuario.
- **Derecho:** reponer ante el operador y, en subsidio, apelar ante la SIC.
- **Genera:** recurso de reposición y en subsidio apelación.
- **Plazo:** dentro del término que indique la respuesta (típico 10 días hábiles).

### R-32 · SIC Facilita (mediación)
- **Disparador:** el operador no resuelve o el usuario quiere mediar.
- **Derecho:** mediación gratuita.
- **Genera:** caso para SIC Facilita (hechos, derecho vulnerado, pretensión).

### R-33 · Queja formal ante la SIC
- **Disparador:** mediación fallida o conducta sancionable (p. ej. visita fantasma).
- **Genera:** queja/denuncia ante la SIC con el expediente.

---

## E. Datos personales

### R-40 · No reporte en disputa (Habeas Data)
- **Disparador:** riesgo o hecho de reporte a centrales por deuda en disputa.
- **Derecho:** prohibido reportar deuda en disputa.
- **Norma:** Ley 1266/2008.
- **Genera:** requerimiento de no reporte / solicitud de retiro del reporte.

### R-41 · Supresión de datos
- **Disparador:** contrato terminado.
- **Derecho:** solicitar supresión de datos personales.
- **Genera:** solicitud de supresión.

---

## F. Contenidos y suscripciones premium

### R-50 · Suscripción premium no consentida / reversión
- **Disparador:** cobros o descuentos de saldo por contenidos (trivias, horóscopos, juegos) que el usuario no solicitó.
- **Derecho:** la suscripción requiere **opt-in expreso** (confirmar con *ACEPTO* vía SMS gratuito); sin él, derecho a **cancelar** y a la **reversión del cobro / devolución del saldo** descontado.
- **Norma:** Régimen de Protección (Res. CRC 5050/2016); supervisión SIC.
- **Genera:** pasos de cancelación (*CANCELAR*/*SALIR*) + reclamo de reversión y devolución (D-11).
- **Evidencia:** factura/historial de saldo con los descuentos, SMS recibidos.
- **Explicación clara:** "Si te cobran por mensajes o 'contenidos' que nunca pediste, puedes cancelarlos y exigir que te devuelvan lo que te descontaron."

### R-51 · Bloqueo de SMS comerciales (RNE)
- **Disparador:** el usuario no quiere recibir SMS comerciales/publicitarios.
- **Derecho:** inscribirse gratis en el **Registro Nacional de Excluidos (RNE)**.
- **Genera:** instrucción de inscripción al RNE + cese de envíos.
- **Explicación clara:** "Puedes registrar tu número gratis para que dejen de mandarte publicidad por mensaje."

---

## G. Portabilidad y planes

### R-60 · Portabilidad numérica sin dilación
- **Disparador:** el usuario quiere cambiar de operador conservando su número.
- **Derecho:** portación **gratis**, **≤3 días hábiles** (normal 24 h), 100% digital; el operador **NO puede exigir estar al día en pagos** ni negarse o dilatar.
- **Norma:** **Res. CRC 7151/2023**.
- **Genera:** guía del proceso; si lo dilatan, solicitud/queja de portabilidad (D-12).
- **Evidencia:** validación de identidad del titular (obligatoria en prepago).
- **Explicación clara:** "Puedes llevarte tu número a otro operador gratis y rápido, aunque debas plata: no te lo pueden impedir por eso."

### R-61 · Vigencia de recargas y traslado de saldo
- **Disparador:** "se venció el saldo" o se perdió al migrar prepago↔pospago.
- **Derecho:** recarga con vigencia **mínima de 60 días**; el **saldo monetario se recupera** recargando dentro de los 30 días siguientes al vencimiento; al migrar prepago→pospago **el saldo se transfiere**.
- **Norma:** condiciones de prepago del régimen (Res. CRC 5050/2016).
- **Genera:** reclamo de restitución de saldo.
- **Evidencia:** historial de recargas/saldo.

---

## H. Equipo robado o perdido (IMEI)

### R-70 · Bloqueo por hurto/pérdida
- **Disparador:** robaron o se perdió el equipo.
- **Derecho:** reportar el **IMEI** para bloqueo en la **base negativa**; si el equipo no había tenido actividad en red, radicar ante la CRC la denuncia con el IMEI.
- **Norma:** Cap. 7, Título II de Res. CRC 5050/2016 (Ley 1453/2011 art. 106 + Res. CRC 3128/2011).
- **Genera:** solicitud de bloqueo (D-13).
- **Evidencia:** denuncia ante Fiscalía con el IMEI.

### R-71 · Desbloqueo por reporte erróneo (dueño real bloqueado)
- **Disparador:** bloquearon el equipo del usuario por un reporte de un tercero.
- **Derecho:** exclusión de la base negativa; solo el verdadero dueño que prueba propiedad puede pedir el desbloqueo.
- **Norma:** Cap. 7, Título II de Res. CRC 5050/2016.
- **Genera:** solicitud de exclusión de la base negativa con prueba de propiedad.
- **Evidencia:** factura/caja del equipo (IMEI), denuncia.

---

## Cómo el motor combina reglas (ejemplo)

Caso "internet dañado meses + me quieren cobrar otro mes + visita fantasma":
`R-01` (terminación) + `R-21` (por incumplimiento) + `R-10` (compensación) +
`R-20` (visita fantasma) + `R-02` (calcula que la ventana de 3 días se perdió →
no pelear ahí) → **un solo PQR combinado** + cronómetro `R-30` (SAP) armado.

Esto es exactamente el caso de ejemplo en [`../casos/`](../casos/).
