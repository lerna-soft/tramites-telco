# Caso de ejemplo (anonimizado) — Retiro por fallas en triple play

> Caso real anonimizado que validó los flujos. Sirve como prueba de concepto del
> motor de reglas. Los datos personales se omiten a propósito.

## Situación
- **Perfil:** pareja mayor, paquete hogar **triple play** (internet + telefonía + TV).
- **Operador:** uno de los grandes.
- **Problema:** internet con fallas reiteradas y no resueltas **desde hace meses**.
- **Antecedente grave:** hace ~1 mes pidieron **visita técnica**; el técnico
  **nunca llegó**, pero el operador notificó que "fue y nadie abrió". La familia
  vive y trabaja en casa y tiene **cámaras 24h** que prueban que nadie llegó.
- **Detonante:** fueron a la oficina (2+ h sin atención), cancelaron por teléfono
  (radicado de retiro obtenido), y les dijeron que **igual deben pagar el mes siguiente**.
- **Tiempo:** la solicitud de retiro entró a solo **2 días hábiles** del corte
  (el corte cayó en domingo y se comió el plazo).

## Cómo lo resuelve el motor de reglas

| Regla | Aplicación al caso |
|---|---|
| **R-02** (3 días hábiles) | Detecta que la ventana se perdió (corte en domingo) → **no pelear por ahí**; lo dice con honestidad. |
| **R-21** (incumplimiento) | Reencuadra: no es cancelación voluntaria, es **terminación por fallas del operador** → sin penalidad y con objeción de cobro. |
| **R-10** (compensación) | Reclama el **doble** proporcional por los meses de internet caído (probablemente supera el mes en disputa). |
| **R-20** (visita fantasma) | Denuncia el reporte falso y ofrece el **video** como prueba (lo más fuerte ante la SIC). |
| **R-30** (SAP) | Arma el cronómetro: si no responden en 15 días hábiles, gana automáticamente. |

## Resultado del sistema
Un **PQR combinado** (documento `D-05`) con 4 secciones — terminación,
compensación, visita fantasma y objeción del cobro del mes siguiente — más:
- Acción urgente: **preservar el video** de las cámaras antes de que se sobrescriba.
- Cronómetro de 15 días hábiles con disparo de SAP.
- Plan de escalamiento a SIC Facilita si no resuelven.

## Aprendizajes que el producto incorpora
1. La trampa de los 3 días cuando el corte cae en fin de semana.
2. El reencuadre de "cancelación" a "incumplimiento" como llave maestra.
3. La compensación retroactiva como palanca de mayor valor que el mes disputado.
4. La visita fantasma + cámara como prueba contundente.
5. Distinguir la factura **ya consumida** (se paga) de la del **ciclo siguiente**
   (se objeta).
