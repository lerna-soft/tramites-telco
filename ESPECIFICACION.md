# Especificación de producto — Asistente de Trámites y Derechos Telco (Colombia)

*Borrador 2026-05-28 · reencuadrado 2026-05-29 (de "retiro" a asistente integral
de trámites). Nota: el negocio NO está orientado a la plata; el norte es el
IMPACTO — que cualquier colombiano pueda ejercer sus derechos frente a las telco
sin fricción. Eso permite que sea gratis/abierto y enfocado 100% en el usuario.*

## 1. Visión
Que **resolver cualquier problema** con una empresa de telecomunicaciones en
Colombia sea tan fácil como contratar: cancelar, reclamar compensación, objetar
cobros, frenar suscripciones que no pediste, portar tu número, bloquear un equipo
robado o parar el acoso de cobranza. La ley ya le da la razón al usuario; el
producto pone ese conocimiento en manos de cualquiera, gratis y en lenguaje claro.

## 2. Misión
Convertir un derecho confuso en 3 clics y un documento listo para radicar, y
acompañar al usuario hasta que gane — sin abogados, sin filas, sin llamadas
eternas. El usuario cuenta qué le pasó; la app sabe **cuál de los ~12 trámites**
aplica (ver [`docs/06-catalogo-tramites.md`](docs/06-catalogo-tramites.md)) y qué
hacer en cada uno.

## 3. El problema
- Contratar toma 5 minutos; cancelar puede tomar semanas.
- Áreas de retención que disuaden, visitas técnicas que nunca llegan, cobros de
  meses no usados, reportes falsos.
- El usuario tiene la razón legal pero no sabe qué palanca usar ni cómo redactar.
- Caso origen: pareja mayor en Cali, Tigo, internet dañado meses, visita
  fantasma, le cobran un mes que no usará (ver `casos/caso-rafael-tigo.md`).

## 4. Para quién es
- El usuario común abrumado por el trámite.
- Adultos mayores y personas poco digitales (accesibilidad = requisito).
- Cuidadores/familiares que gestionan por otro.
- Más adelante: pequeños negocios con servicios corporativos.

## 5. Principios de diseño (no negociables)
1. **Lenguaje claro:** cero jerga sin explicar; cada término con descripción y
   ejemplo. El usuario nunca debe sentirse tonto.
2. **Accesibilidad real:** texto grande, alto contraste, pocos pasos, celular
   gama baja, lectura en voz alta. Que un adulto mayor lo use solo.
3. **Confianza:** la app muestra por qué recomienda algo (cita la norma) y el
   usuario mantiene el control (él radica, él decide).
4. **Privacidad primero:** maneja cédulas y facturas → datos sensibles en el
   dispositivo siempre que se pueda.
5. **Honestidad:** dice cuándo el usuario tiene la razón y cuándo no. No vende
   falsas esperanzas.

## 6. Funcionalidades completas
### 6.1 Diagnóstico guiado
Asistente de 4–6 preguntas (qué quieres, operador, servicio, qué pasó). Lector de
factura (foto/PDF) que extrae titular, contrato, valores, fecha de corte. Calcula
plazos automáticamente.
### 6.2 Motor de conocimiento (corazón)
Base de reglas legal-operativa por operador que decide qué palancas aplican
(sección 7).
### 6.3 Generador de documentos
PQR, terminación, compensación, objeción de cobro, denuncia de visita falsa,
recurso de reposición/apelación, escrito de Silencio Administrativo Positivo,
queja a la SIC. Prellenado, citando normas, en PDF.
### 6.4 Ruteo por operador
Dice dónde radicar (web/app/correo de cada operador) con el texto listo y recuerda
exigir el radicado/CUN.
### 6.5 Seguimiento de plazos
Cronómetro de 15 días hábiles y de los 3 días antes del corte. Recordatorios. Al
vencer sin respuesta, dispara el escrito de SAP automáticamente.
### 6.6 Expediente de pruebas
Radicados, facturas, tests de velocidad, fotos, videos (visita fantasma),
grabaciones de llamadas; se adjuntan a los documentos.
### 6.7 Escalera de escalamiento
Guía a SIC Facilita y a queja formal ante la SIC, generando cada documento.
### 6.8 Biblioteca "Conoce tus derechos"
Explicaciones cortas y claras de cada derecho, con ejemplos.
### 6.9 Mis casos
Historial del usuario; gestiona varios trámites (propios y de familiares).

## 7. Base de conocimiento (palancas) — el MOAT
Detalle en `IDEA-PRODUCTO.md`. Resumen:
- 🥇 **Silencio Administrativo Positivo:** sin respuesta en 15 días hábiles = ganaste.
- Tiempos/facturación: 3 días hábiles, fecha óptima, permanencia vencida,
  reconexión y prorrateos indebidos.
- Compensaciones: internet/voz >2,5 h, TV >16 h, retroactivas, velocidad real,
  promos caídas.
- Tácticas ilegales: visita fantasma, no dar CUN, exigir pago para PQR, pedir
  justificación, reactivaciones, cargos no autorizados, cobro de equipos.
- Escalamiento: reposición + apelación, SIC Facilita/queja/demanda, CRC/SIC/MinTIC.
- Habeas data: no reportar deuda en disputa, supresión de datos.
- Estrategia: reencuadrar a "incumplimiento", expediente de pruebas, grabación
  legal de llamadas, peticiones numeradas, mañas por operador y precedentes SIC.

## 8. Flujos de usuario (ejemplos)
- **Cancelar:** diagnóstico → detecta fallas y calcula ventana de 3 días → PQR
  terminación + compensación → ruteo + radicado → cronómetro → SAP si no responden.
- **Cobro de más:** lee factura → detecta cargos/promo caída → objeción → seguimiento.
- **Servicio no sirve:** registra evidencia → compensación → módulo de visita falsa.

## 9. Arquitectura técnica
- Frontend estático (patrón Devil TV / BudgetApp; GitHub Pages). Celular gama baja.
- IA (Claude) para leer factura (visión), elegir palancas y redactar documentos.
- Almacenamiento local para datos sensibles; sync opcional cifrado solo si el
  usuario quiere recordatorios.
- Motor de reglas en datos (JSON) por operador/caso, fácil de actualizar con la norma.
- Sin backend pesado → baja infra, barato de sostener.

## 10. Privacidad y ética
- Datos sensibles en el dispositivo; nada se publica.
- NO actúa como apoderado (sería suplantación): asiste y redacta; el usuario
  radica y firma.
- Aviso: herramienta de apoyo, no asesoría jurídica formal; casos complejos →
  abogado/SIC.

## 11. Accesibilidad
Texto grande, lectura en voz alta, lenguaje sencillo, flujo "paso a paso", modo
"lo hago por un familiar".

## 12. Roadmap por fases
- **MVP:** los trámites que **solo necesitan PQR + reloj** (donde la fricción es
  pura redacción/seguimiento): **T-01 terminación, T-02 compensación, T-03 cobros,
  T-04 suscripciones premium, T-10 visita fantasma**, con el núcleo transversal
  **T-00 PQR/SAP**. Lector de factura, generador de PQR, cronómetro de 15 días y
  fecha SAP. Empezar por el caso de Rafael (Tigo).
- **v1:** todos los trámites del catálogo (incluye **T-05 portabilidad, T-06
  saldo, T-07 IMEI, T-08 acoso, T-09 habeas data, T-11 velocidad**), 3 operadores,
  SAP automático, expediente de pruebas, escalamiento a SIC.
- **v2:** representación con poder digital, otros sectores (gimnasios,
  suscripciones, servicios públicos), versión para entidades de consumidor.

> Criterio de priorización del MVP: el usuario eligió **alcance integral** y, como
> "todas las compañías son problemáticas con los PQR", se prioriza **todo lo que
> se resuelve con un PQR bien hecho + el reloj del SAP**. Los trámites que dependen
> de procesos externos (portabilidad, IMEI) entran en v1.

## 13. Métricas de éxito (impacto, no plata)
- Trámites resueltos a favor del usuario.
- % de casos ganados (incluidos por SAP).
- Tiempo ahorrado vs hacerlo solo.
- Dinero recuperado/evitado (compensaciones + cobros tumbados).
- Casos que no tuvieron que llegar a la SIC.

## 14. Sostenibilidad
Gratuita/abierta. Si hay que cubrir costos: donaciones, apoyo de entidades de
consumidor, o modelo de portabilidad. El norte es el impacto, no el ingreso.

## 15. Límites y riesgos
- No es asesoría jurídica formal; no garantiza resultados.
- Depende de mantener la base de conocimiento al día.
- No automatiza la radicación (por diseño, para evitar suplantación).

## 16. Nombre (propuestas)
Chao · Cancelado · Libre · Salir es tu derecho · PQRea. (A definir.)
