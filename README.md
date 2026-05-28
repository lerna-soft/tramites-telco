# Retiro Telco — Asistente de Retiro y Reclamos de Telecomunicaciones (Colombia)

> Proyecto de **Lerna Soft**. Estado: **ideación / documentación** (2026-05).
> Nombre de marca por definir (`Chao` · `Cancelado` · `Libre` · `Salir es tu derecho` · `PQRea`).

## Qué es

Una aplicación web que ayuda a cualquier persona en Colombia a **retirarse o
reclamarle a su operador de telecomunicaciones sin fricción**. La ley ya le da
la razón al usuario; el problema es que casi nadie sabe qué derecho le aplica ni
cómo ejercerlo. Este producto pone ese conocimiento en manos de cualquiera, en
lenguaje claro, y le genera el documento listo para radicar.

**El norte es el impacto, no la plata:** que un trámite que hoy toma semanas de
llamadas y filas se resuelva en 3 clics y un documento.

## El caso que originó la idea

Una pareja mayor en Cali, con internet hogar dañado hace meses: les reportaron
una visita técnica que nunca ocurrió ("vinieron y nadie abrió", desmentido por
las cámaras de la casa), 2 horas en la oficina sin atención, y al cancelar les
exigen pagar un mes más. Tenían toda la razón legal — solo faltaba saber cómo
usarla. Eso es lo que el producto resuelve.

## Cómo funciona (4 pasos)

1. **Diagnóstico guiado** — pocas preguntas; lee la factura (foto/PDF) y autollena.
2. **Motor de reglas** — decide qué *palancas legales* aplican al caso.
3. **Generación del documento** — redacta el PQR / solicitud a la medida, citando normas.
4. **Ruteo + seguimiento** — indica dónde radicar, cuenta los plazos y escala (incluido el Silencio Administrativo Positivo y la Superintendencia) si el operador incumple.

## Documentación

| Documento | Contenido |
|---|---|
| [docs/01-marco-regulatorio.md](docs/01-marco-regulatorio.md) | Entidades, leyes y resoluciones clave; derechos del usuario y deberes/prohibiciones del operador. **Base legal de todo.** |
| [docs/02-reglas-palancas.md](docs/02-reglas-palancas.md) | El motor de reglas: cada "palanca" como regla (condición → derecho → norma → plazo → documento → evidencia). |
| [docs/03-flujos.md](docs/03-flujos.md) | Los flujos del sistema paso a paso (cancelar, cobro indebido, falla/compensación, visita fantasma, portabilidad, escalamiento). |
| [docs/04-documentos.md](docs/04-documentos.md) | Catálogo de documentos que el sistema genera, con sus esqueletos. |
| [docs/05-arquitectura.md](docs/05-arquitectura.md) | Arquitectura técnica, privacidad y accesibilidad. |
| [ESPECIFICACION.md](ESPECIFICACION.md) | Especificación de producto (visión, funcionalidades, roadmap, métricas). |
| [IDEA-PRODUCTO.md](IDEA-PRODUCTO.md) | Pitch resumido del producto. |
| [casos/](casos/) | Casos de ejemplo (anonimizados) que validan los flujos. |

## Principios

- **Lenguaje claro** — cero jerga sin explicar.
- **Accesibilidad** — pensado para que un adulto mayor lo use solo.
- **Privacidad primero** — datos sensibles en el dispositivo del usuario.
- **Honestidad** — dice cuándo el usuario tiene la razón y cuándo no.
- **No suplanta** — asiste y redacta; el usuario radica y firma.

## ⚠️ Aviso importante

Esta es una herramienta de **apoyo**, no asesoría jurídica formal y no garantiza
resultados. La base de conocimiento debe mantenerse sincronizada con el
**normograma vigente de la CRC** (la regulación cambia). Las normas citadas
deben verificarse contra la compilación oficial antes de usarse en producción.
