# Idea de producto — Asistente de trámites y derechos telco (Colombia)

*Documento para presentar a socio. Borrador 2026-05-28 · ampliado 2026-05-29.*

> **Reencuadre:** nació como "asistente de retiro", pero el problema real es más
> amplio. La salida es solo **uno** de los trámites en los que las telco ponen
> fricción. El producto cubre **~12 trámites** (compensación, cobros indebidos,
> suscripciones premium no pedidas, portabilidad, saldo, IMEI robado, acoso de
> cobranza, habeas data…), todos unidos por el mismo motor: **PQR + Silencio
> Administrativo Positivo**. Ver `docs/06-catalogo-tramites.md`.

## El problema (en una frase)
En Colombia **tomar** un servicio de telecomunicaciones toma 5 minutos, pero
**cualquier trámite después** (salirse, reclamar, objetar un cobro, frenar una
suscripción que nunca pediste) puede tomar semanas: llamadas eternas, áreas de
retención que disuaden, visitas técnicas que nunca llegan, cobros de meses que no
se usaron y, al final, tocar escalar a la Superintendencia. El usuario tiene la
razón legal, pero no sabe cómo ejercerla.

## La prueba (caso real, hoy)
Una pareja mayor en Cali, cliente de Tigo (paquete hogar de $171.192/mes):
- Internet con fallas sin resolver **desde hace meses**.
- Una **visita técnica que nunca ocurrió**, pero el operador notificó que
  "fueron y nadie abrió" (lo desmienten las cámaras 24h de la casa).
- Fue a la oficina, esperó 2 horas, nunca lo atendieron.
- Canceló por teléfono (llamada de 30+ min) y aún así le dicen que debe pagar
  otro mes.

Una persona normal no tiene cómo saber que el camino ganador no es pelear la
fecha de cancelación, sino **reclamar la compensación por las fallas + denunciar
la visita falsa + objetar el cobro**. Eso es exactamente lo que el producto
resuelve.

## Por qué AHORA (la oportunidad regulatoria)
La ley acaba de ponerse del lado del usuario:
- **Ley 2300 de 2023** + **Resolución CRC 7356 de 2024**: se puede terminar el
  contrato en cualquier momento, por cualquier canal; el operador **no puede
  oponerse, pedir justificación ni exigir documentos**. La cancelación digital
  debe ser **tan fácil como subir de plan**.
- **Compensación automática** por fallas (>2,5 h/mes): el operador debe
  devolver **el doble** proporcional.
- PQR: **15 días hábiles** para responder; no pueden exigir pagar la factura en
  disputa.

La regulación ya ganó la pelea. Falta una herramienta que la **ejecute** por el
usuario. (Y ojo: **no hay APIs** de operadores ni de la SIC; por eso el valor
no es integración técnica, es guía + documentos + seguimiento.)

## Qué es el producto
Una **webapp asistente** que convierte un derecho confuso en 4 pasos:

1. **Diagnóstico guiado** — pocas preguntas (qué pasó, operador, servicio). En vez
   de un lector automático, **guía a la persona a leer su propia factura** y
   validar lo que le cobran (más confiable y respeta su control sobre sus datos).
2. **Generación del documento** — redacta el **PQR/solicitud a la medida**,
   citando las normas correctas, con la estrategia ganadora del caso (núcleo de
   IA). Listo para copiar y radicar.
3. **Ruteo por operador** — lleva al canal correcto de Claro/Movistar/Tigo
   (form web, app, correo) con el texto listo.
4. **Reloj + escalamiento** — cuenta los plazos (los 3 días hábiles antes del
   corte, los 15 días hábiles de respuesta), avisa, y si incumplen **arma solo
   el caso de SIC Facilita**.

### Lo que lo hace inteligente (el MOAT — no es una plantilla)
El producto codifica como reglas todo lo que un experto en protección al usuario
sabe y la persona común ignora. El usuario llega con un lío y la app le dice cuál
de estas palancas le aplica y le redacta el documento. Esto NO se replica con una
plantilla de Word ni con un chatbot genérico: es una base de conocimiento
legal-operativa, viva y por operador.

**🥇 Silencio Administrativo Positivo (SAP) — la joya:** si el operador no responde
el PQR en 15 días hábiles, el reclamo se entiende resuelto A FAVOR del usuario. La
app cuenta los días y al día 16 genera el escrito "hágase efectivo el SAP".
Convierte la demora del operador en victoria automática.

**Trampas de tiempo y facturación:**
- Los 3 días hábiles (corte en fin de semana/festivo se come el plazo).
- Fecha óptima de cancelación para no pagar un mes extra.
- Cláusula de permanencia ya vencida / equipo ya pagado (penalidad indebida).
- Reconexión indebida y prorrateos mal calculados.

**Compensaciones que casi nadie cobra:**
- Internet/voz: caída >2,5 h/mes → doble proporcional.
- TV: >16 h en 24 h.
- Retroactivo de meses anteriores, no solo el mes actual.
- Velocidad real menor a la contratada = falla (test como prueba).
- Promociones/descuentos prometidos que "se caen".

**Tácticas ilegales del operador (se voltean):**
- Visita fantasma / reporte falso (caso Rafael).
- No dar radicado/CUN al cancelar.
- Exigir pagar la factura para tramitar el PQR (prohibido).
- Pedir justificación/documentos para cancelar (prohibido).
- Reactivar el servicio "por error" y seguir cobrando.
- Cargos no autorizados / servicios adicionales sin consentimiento.
- Cobro por equipos ya devueltos o no entregados.

**Saber escalar:**
- Recurso de reposición y en subsidio apelación ante la SIC.
- SIC Facilita vs queja formal vs demanda.
- Qué entidad: CRC (regula), SIC (vigila/sanciona), MinTIC.

**Habeas data (Ley 1266):**
- No pueden reportar a centrales de riesgo una deuda en disputa.
- Derecho a supresión de datos al terminar.

**Estrategia / framing:**
- Reencuadrar "cancelación voluntaria" → "terminación por incumplimiento".
- Expediente de pruebas: tests de velocidad, registro de caídas, fotos, cámaras,
  grabación de las propias llamadas (legal, el usuario es parte).
- Peticiones concretas y numeradas (el operador no puede evadir).
- Conocimiento por operador: canales, tiempos, mañas y sanciones previas de la
  SIC como precedente.

## Modelo de negocio (opciones a discutir con el socio)
- **Freemium:** diagnóstico + documento gratis; pago por seguimiento de plazos,
  recordatorios y escalamiento asistido.
- **Lead a portabilidad (el más interesante):** "no solo te ayudo a salir, te
  ayudo a cambiarte" → el **operador entrante paga** por el cliente. Convierte
  un servicio defensivo en un canal de adquisición rentable.
- **B2B2C:** vender a organizaciones de defensa del consumidor, fintech o
  comparadores que quieran ofrecer esto a sus usuarios.

## MVP propuesto (chico, validable rápido)
- Frontend estático (encaja con el stack de Lerna: como Devil TV / BudgetApp).
- Un solo operador para empezar (Tigo, por el caso real) y un solo flujo:
  **fallas + terminación + objeción de cobro**.
- Generador de PQR (IA) + checklist de pasos + temporizador de los 15 días.
- Sin backend pesado: datos en el cliente; IA para el documento.

## Riesgo a manejar
No actuar como **apoderado** sin poder firmado (suplantación). El MVP **asiste y
genera**, el usuario radica. La representación formal (con poder digital) es una
fase 2.

## Tracción de validación
Ya tenemos el **primer caso real** documentado (ver `casos/caso-rafael-tigo.md`).
La plantilla de PQR de ese caso ES el primer output del producto.
