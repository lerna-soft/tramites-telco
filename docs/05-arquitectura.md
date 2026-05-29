# 05 · Arquitectura, privacidad y accesibilidad

> Coherente con el stack de Lerna Soft (frontend estático + IA, infra mínima).

## Componentes

```
┌──────────────────────────────────────────────────────────┐
│  FRONTEND (web app estática, móvil-first)                 │
│  - Diagnóstico guiado + guía para leer tu factura         │
│  - "Mis casos", cronómetros, biblioteca de derechos       │
└───────────────┬──────────────────────────────────────────┘
                │
     ┌──────────┴───────────┐
     ▼                      ▼
┌─────────────┐     ┌──────────────────────┐
│ MOTOR DE     │     │ IA (Claude) — opcional│
│ REGLAS       │     │ - refina redacción    │
│ (datos JSON  │     │ - explica en claro    │
│  por operador│     │ (NO lee la factura:   │
│  y caso)     │     │  lo hace el usuario)  │
└─────────────┘     └──────────────────────┘
     │
     ▼
┌──────────────────────────────────────────┐
│ ALMACENAMIENTO LOCAL (en el dispositivo)  │
│ - datos sensibles (cédula, factura)       │
│ - sync opcional cifrado solo si el usuario│
│   quiere recordatorios                    │
└──────────────────────────────────────────┘
```

## Decisiones técnicas
- **Frontend estático** servible en GitHub Pages u hosting simple; funciona en
  celular de gama baja.
- **Motor de reglas como datos** (JSON/YAML versionado): cada palanca (`R-XX`) y
  cada perfil de operador es editable sin tocar código. Facilita mantenerlo al
  día con el normograma de la CRC.
- **IA (Claude)** para tres tareas: (1) OCR/extracción estructurada de la
  factura, (2) selección/priorización de palancas según el caso, (3) redacción
  del documento final en lenguaje claro.
- **Local-first**: lo sensible no sale del dispositivo salvo que el usuario
  active recordatorios (entonces, mínimo dato y cifrado).
- **Sin backend pesado**: barato de operar (alineado con "el norte es el impacto").

## Base de conocimiento (mantenibilidad)
- `operadores/*.json` — canales de PQR, tiempos, mañas y sanciones previas por operador.
- `reglas/*.yaml` — las palancas `R-XX`.
- `plantillas/*.md` — esqueletos de documentos (`D-XX`).
- `normas/` — referencias citables y su mapeo a reglas.
- Un proceso de **revisión periódica** contra el normograma CRC mantiene todo vigente.

## Privacidad y ética
- Datos sensibles **en el dispositivo**; nada se publica.
- El sistema **no actúa como apoderado** (evita suplantación): asiste y redacta;
  el usuario radica y firma.
- Aviso claro: herramienta de apoyo, **no asesoría jurídica formal**.
- Manejo de evidencia (videos, facturas) con consentimiento y control del usuario.

## Accesibilidad (requisito, no extra)
- Texto grande y alto contraste; pocos pasos por pantalla.
- Lectura en voz alta del contenido.
- Lenguaje sencillo + botón "¿qué significa esto?" en cada término.
- Modo **"lo hago por un familiar"** (un cuidador gestiona el caso de otro).
- Funciona con conexión pobre y en equipos modestos.

## Seguridad
- Sin almacenamiento central de cédulas/facturas por defecto.
- Si hay sync, cifrado en tránsito y en reposo, dato mínimo.
- Las claves de IA y servicios nunca en el cliente.
