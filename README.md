# Trámites Telco — Asistente de Trámites y Derechos Telco (Colombia)

> Proyecto de **Lerna Soft**. Estado: **documentación + MVP funcional** (2026-05).
> Nombre: **Trámites Telco**. *(Antes "Retiro Telco" — el alcance se amplió: el
> retiro es solo uno de los trámites.)*

## Qué es

Una aplicación web que ayuda a cualquier persona en Colombia a **resolver su
problema con el operador de telecomunicaciones, sea cual sea**: cancelar,
reclamar compensación por fallas, objetar cobros, frenar suscripciones premium
que nunca pidió, portar su número, recuperar saldo, bloquear un celular robado,
parar el acoso de cobranza o borrar un reporte injusto.

El usuario **no tiene que saber qué quiere en términos legales**: cuenta qué le
pasó, y la app **diagnostica qué derechos le aplican**, **redacta el documento
correcto** (PQR a la medida, citando normas) y **arma el reloj de plazos** —
incluido el **Silencio Administrativo Positivo**, que convierte la demora del
operador en victoria automática.

La ley ya le da la razón al usuario; el problema es que casi nadie sabe qué
derecho le aplica ni cómo ejercerlo. Este producto pone ese conocimiento en manos
de cualquiera, en lenguaje claro.

**El norte es el impacto, no la plata:** que un trámite que hoy toma semanas de
llamadas y filas se resuelva en 3 clics y un documento.

### Los trámites que cubre

Terminación · compensación por fallas · objeción de cobros · suscripciones
premium/SMS · portabilidad · migración de plan y saldo prepago · bloqueo/desbloqueo
de IMEI (equipo robado) · acoso de cobranza (Ley 2300) · habeas data · visita
técnica fantasma · velocidad real. Detalle de **qué hace cada uno** en
[`docs/06-catalogo-tramites.md`](docs/06-catalogo-tramites.md).

## El caso que originó la idea

Una pareja mayor en Cali, con internet hogar dañado hace meses: les reportaron
una visita técnica que nunca ocurrió ("vinieron y nadie abrió", desmentido por
las cámaras de la casa), 2 horas en la oficina sin atención, y al cancelar les
exigen pagar un mes más. Tenían toda la razón legal — solo faltaba saber cómo
usarla. Eso es lo que el producto resuelve.

## Cómo funciona (4 pasos)

1. **Diagnóstico guiado** — el usuario cuenta qué le pasó; la app lo clasifica en
   un trámite del catálogo. **Te guía a leer tu propia factura** (dónde está cada
   dato) para que tú la copies y valides — sin lectores automáticos.
2. **Motor de reglas** — decide qué *palancas legales* aplican al caso.
3. **Generación del documento** — redacta el PQR / solicitud a la medida, citando normas.
4. **Ruteo + seguimiento** — indica dónde radicar, cuenta los plazos y escala (incluido el Silencio Administrativo Positivo y la Superintendencia) si el operador incumple.

## La app (MVP funcional)

En [`app/`](app/) hay un MVP funcional, **100% del lado del cliente** (sin build,
sin backend, sin API keys), listo para abrir en el navegador o servir como sitio
estático:

```
cd app && python3 -m http.server 8099   # luego abre http://localhost:8099
```

Implementa el flujo completo: diagnóstico guiado → motor de reglas (palancas) →
cálculo de plazos (regla de 3 días hábiles y fecha de Silencio Administrativo
Positivo, con festivos de Colombia) → generación del PQR a la medida (copiar /
descargar / imprimir a PDF) → pasos de radicación y escalamiento.

Estructura:
- `app/index.html` — entrada.
- `app/js/holidays.js` — días hábiles y festivos de Colombia.
- `app/js/operators.js` — perfiles y canales por operador.
- `app/js/rules.js` — motor de reglas (las palancas `R-XX`).
- `app/js/templates.js` — generador del documento PQR.
- `app/js/app.js` — wizard / controlador de la UI.
- `app/css/styles.css` — estilos (móvil-first, accesible).

## Documentación

| Documento | Contenido |
|---|---|
| [docs/01-marco-regulatorio.md](docs/01-marco-regulatorio.md) | Entidades, leyes y resoluciones clave; derechos del usuario y deberes/prohibiciones del operador. **Base legal de todo.** |
| [docs/02-reglas-palancas.md](docs/02-reglas-palancas.md) | El motor de reglas: cada "palanca" como regla (condición → derecho → norma → plazo → documento → evidencia). |
| [docs/06-catalogo-tramites.md](docs/06-catalogo-tramites.md) | **Catálogo de trámites: qué hace cada uno** (entrada → reglas → documento → ruteo → reloj). El corazón del producto. |
| [docs/03-flujos.md](docs/03-flujos.md) | Los flujos del sistema paso a paso (cancelar, cobros, compensación, premium, portabilidad, IMEI, acoso, visita fantasma, escalamiento). |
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
