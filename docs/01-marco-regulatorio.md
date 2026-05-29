# 01 · Marco regulatorio

> Base legal del producto. Todo el motor de reglas (`02-reglas-palancas.md`) se
> apoya en lo de aquí. **Verificar siempre contra el normograma oficial de la
> CRC**, que es la fuente viva: https://normograma.crcom.gov.co

## 1. Entidades y qué hace cada una

| Entidad | Rol | Cuándo aplica |
|---|---|---|
| **CRC** — Comisión de Regulación de Comunicaciones | **Regula** el sector y fija el Régimen de Protección de Usuarios. | Define los derechos, plazos y obligaciones. No resuelve casos individuales. |
| **SIC** — Superintendencia de Industria y Comercio | **Vigila y sanciona**; resuelve quejas de usuarios (apelación) y media. | Cuando el operador incumple. Opera **SIC Facilita** (mediación gratuita) y recibe quejas/denuncias. |
| **MinTIC** — Ministerio TIC | Política pública del sector. | Marco general; rara vez en casos individuales. |

**Ruta del usuario:** primero el **operador** (PQR) → si no resuelve, **recurso
de apelación ante la SIC** y/o **SIC Facilita** → en última instancia, vía judicial.

## 2. Normas clave

| Norma | Qué establece (para este producto) |
|---|---|
| **Ley 1341 de 2009** | Marco general del sector TIC. Consagra los derechos de los usuarios y el **Silencio Administrativo Positivo (SAP)** cuando el operador no responde el PQR a tiempo. |
| **Ley 1266 de 2008** (Habeas Data) | Protección de datos en centrales de riesgo. Prohíbe reportar negativamente una **deuda en disputa**. |
| **Ley 1453 de 2011** (art. 106) | Origen del control de hurto de celulares: bloqueo de equipos por **IMEI** (bases positiva y negativa). |
| **Ley 2300 de 2023** ("Dejen de Fregar") | Protección frente a contactos no deseados y acoso de cobranza: **horarios** (L–V 7am–7pm, sáb 8am–3pm, nunca domingos/festivos), no contactar referencias, derecho a salir de las bases de datos. Vigente desde el 10-oct-2023. |
| **Resolución CRC 5050 de 2016** | **Compilación única** de la regulación de la CRC. El **Régimen de Protección de los Derechos de los Usuarios** vive en su **Título II** (terminación, PQR/SAP, compensación, portabilidad, prepago, contenidos premium). **Es la fuente viva: leer de aquí, no de números sueltos.** El control de IMEI/hurto está en su **Cap. 7, Título II**. |
| **Resolución CRC 5111 de 2017** | Modificó el Régimen de Protección (integrada a la compilación 5050). |
| **Resolución CRC 7356 de 2024** | Último ajuste al régimen y a los modelos de contrato (vigente desde abril de 2024, alineada con la Ley 2300/2023). Clave: la **cancelación por canales digitales debe ser tan fácil como un aumento de plan**. |
| **Resolución CRC 4625 de 2014** | Regla operativa de los **3 días hábiles** de antelación al corte para que la terminación aplique en el ciclo en curso. |
| **Resolución CRC 4444 de 2014** | **Prohíbe las cláusulas de permanencia mínima en móvil** (contratos desde 1-jul-2014); el servicio y la compra del equipo van en contratos separados. |
| **Resolución CRC 7151 de 2023** | Simplifica la **portabilidad numérica móvil**: gratis, ≤3 días hábiles (normal 24 h), 100% digital, **sin exigir estar al día en pagos**. |
| **Resolución CRC 3128 de 2011** | Base del régimen de **bloqueo de IMEI** por hurto/pérdida (hoy compilado en el Cap. 7, Título II de la 5050). |

> ⚠️ Estas normas se actualizan. La CRC mantiene la **compilación 5050/2016** que
> va integrando las modificaciones; la app debe leer de ahí. Verificar siempre
> contra el **normograma oficial**: https://normograma.crcom.gov.co

## 3. Derechos del usuario (lo que el producto explota)

### 3.1 Terminación del contrato
- Se puede terminar **en cualquier momento y por cualquier canal de atención**.
- El operador **no puede oponerse, exigir justificación, ni pedir documentos o
  requisitos innecesarios**.
- Debe informar al usuario que puede **conservar su número y portarlo**.
- **Canal digital:** terminar debe ser **tan fácil como subir de plan** (Res. 7356/2024).
- **Regla de los 3 días hábiles** (Res. 4625/2014): si se avisa con **≥ 3 días
  hábiles** de antelación al corte, el servicio se interrumpe **al final del
  periodo de facturación en curso**. Con **menos** de 3 días hábiles, la
  interrupción y el cobro pasan **al periodo siguiente**.
  - ⚠️ Trampa: si el corte cae en fin de semana o festivo, los días hábiles se
    "comen" el plazo. La app debe calcular esto.
- Se paga lo efectivamente consumido y, si aplica, la penalidad de permanencia
  (ver 3.5).

### 3.2 Compensación automática por indisponibilidad
- **Telefonía / Internet:** indisponibilidad superior a **2,5 horas** (continuas
  o sumadas) en un mismo mes → compensación **automática**.
  - Pospago: descuento del **doble** del valor que resulte de multiplicar las
    horas sin servicio por el valor/hora del plan mensual.
  - Se refleja en la **siguiente factura**.
- **Televisión:** indisponibilidad superior a **16 horas** (continuas o
  discontinuas) en 24 horas → compensación.
- **Móvil (llamadas caídas):** compensación mensual del tiempo al aire afectado.
- Aunque es automática, el usuario puede **reclamarla** si no se aplicó, y
  **retroactivamente** por meses anteriores.

### 3.3 PQR (Petición, Queja o Recurso) y plazos
- Se puede presentar **por cualquier medio** (verbal, escrito, electrónico).
- El operador tiene **15 días hábiles** para responder.
- **No pueden exigir el pago de la factura** como requisito para recibir,
  tramitar o responder un PQR.
- Todo PQR genera un **radicado / CUN** (Código Único Numérico) que el usuario
  tiene derecho a recibir como prueba.

### 3.4 Silencio Administrativo Positivo (SAP) — la palanca estrella
- Si el operador **no responde el PQR dentro de los 15 días hábiles**, **opera el
  SAP**: el reclamo se entiende **resuelto a favor del usuario**.
- El usuario puede pedir que **se haga efectivo el SAP** con un escrito.
- Convierte la demora del operador (su táctica favorita) en victoria automática.

### 3.5 Cláusula de permanencia mínima
- Desde 2014 están **muy restringidas**: solo proceden cuando hubo un beneficio
  real (p. ej. subsidio de equipo) y por tiempo limitado.
- Si **ya venció** o el equipo **ya está pagado**, cobrar penalidad es indebido.
- Si la terminación se da por **fallas reiteradas / incumplimiento del operador**,
  no procede penalidad.

### 3.6 Portabilidad numérica
- Derecho a conservar el número al cambiar de operador, **gratis** y en plazos cortos.
- El operador que se deja **no puede negarse ni dilatar**.

### 3.6.1 Portabilidad numérica (detalle Res. CRC 7151 de 2023)
- **Gratis**, en **≤ 3 días hábiles** (normalmente 24 h), **100% digital**.
- El operador **NO puede exigir estar al día en pagos** para portar, ni negarse o
  dilatar. En prepago, validación de identidad obligatoria.
- ⚠️ Al portar **se pierde el saldo prepago** y los paquetes activos del operador
  anterior → la app recuerda consumirlos y desactivar suscripciones antes.

### 3.7 Habeas Data (Ley 1266 de 2008)
- **Prohibido reportar a centrales de riesgo** una deuda que está **en disputa**
  (PQR en curso).
- Derecho a solicitar la **supresión de datos** al terminar la relación.

### 3.8 Contenidos y suscripciones premium (SMS de pago)
- Una suscripción a contenidos requiere **consentimiento expreso (opt-in)**: el
  proveedor debe enviar antes un SMS gratuito y el usuario **confirma con "ACEPTO"**.
- El usuario puede **cancelar** respondiendo **"CANCELAR" / "SALIR"**.
- Si siguen cobrando o descontando saldo → derecho a **reversión del cobro y
  devolución del saldo**, reclamable al operador y escalable a la **SIC**.
- **Registro Nacional de Excluidos (RNE):** inscripción gratuita para no recibir
  SMS comerciales/publicitarios.

### 3.9 Equipo robado o perdido (bloqueo de IMEI)
- Se reporta el **IMEI** para bloqueo en la **base negativa**; si el equipo no
  había tenido actividad en red, se radica ante la CRC la **denuncia con el IMEI**.
- El **desbloqueo** solo lo puede pedir **quien hizo el reporte** (protege al dueño
  real); si bloquearon el equipo del verdadero dueño por un reporte ajeno, este
  puede pedir la **exclusión** probando propiedad.
- Base: **Ley 1453/2011** art. 106 + **Res. CRC 3128/2011**, hoy en el **Cap. 7,
  Título II de la Res. CRC 5050/2016**.

### 3.10 Acoso de cobranza y contacto no deseado (Ley 2300 de 2023)
- Cobranza solo **L–V 7am–7pm y sáb 8am–3pm**; **nunca domingos ni festivos**.
- No pueden **contactar a referencias** ni hacer visitas al domicilio/trabajo.
- Un **contacto efectivo** limita el resto de contactos de esa semana.
- Derecho a **rechazar** llamadas comerciales y exigir **salir de las bases de datos**.

### 3.11 Prepago: vigencia de recargas y saldo
- Una recarga tiene **vigencia mínima de 60 días**.
- El **saldo monetario no consumido se recupera** si se recarga dentro de los **30
  días** siguientes al vencimiento.
- Al **migrar prepago → pospago**, el saldo no consumido **se transfiere** al plan.

## 4. Deberes y prohibiciones del operador (lista de "voltea-jugadas")

El operador **NO puede**:
- Oponerse a la terminación o exigir que la justifiques.
- Pedir documentos/requisitos innecesarios para cancelar.
- Exigir pagar la factura para tramitar un PQR.
- Reportarte a centrales de riesgo por una deuda en disputa.
- Hacer cobros no autorizados (servicios/adicionales no solicitados).
- Cobrar reconexión o periodos por un servicio que no prestó debidamente.
- Reportar como atendida una visita técnica que no realizó.

El operador **DEBE**:
- Entregar el radicado/CUN de cada solicitud.
- Responder el PQR en 15 días hábiles (o aplica SAP).
- Informar el derecho a portar el número.
- Informar el derecho a recurso de reposición y, en subsidio, apelación ante la SIC.
- Aplicar la compensación automática por fallas.

## 5. Glosario rápido (lenguaje claro para el usuario)

- **PQR:** carta formal de Petición, Queja o Recurso ante el operador.
- **Radicado / CUN:** número que prueba que pusiste la solicitud.
- **SAP (Silencio Administrativo Positivo):** si no te responden a tiempo, ganas.
- **Corte de facturación:** día en que el operador cierra tu consumo del mes.
- **Permanencia:** tiempo mínimo que te ataron al contrato (hoy muy limitado).
- **Portabilidad:** llevarte tu número a otro operador.
- **SIC Facilita:** plataforma gratis donde un mediador de la Superintendencia
  ayuda a resolver con el operador.
