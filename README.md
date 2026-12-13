# Gestión de riesgos y continuidad de ciberseguridad (caso ficticio)

Registro de riesgos, análisis de impacto del negocio (BIA), plan de respuesta a incidentes y plan de continuidad de los servicios de seguridad para **"Banca Móvil Demo"**, el sistema ficticio diseñado en el proyecto [arquitectura-segura-banca-demo](https://github.com/viza11/arquitectura-segura-banca-demo).

> **Aviso:** ejercicio de portafolio. El sistema, los servicios, los tiempos y los roles son inventados. No contiene información de ninguna empresa real.

**Autor:** Victor Orlando Archaga Zavala · [LinkedIn](https://www.linkedin.com/in/victor-zavala-980a92293)

## Qué responde este proyecto

| Pregunta | Documento |
|---|---|
| ¿Qué puede salir mal y qué tan grave sería? | [Registro de riesgos](registro-de-riesgos.md) |
| ¿Qué servicios no pueden caer y cuánto tiempo toleramos? | [Análisis de impacto (BIA)](bia.md) |
| ¿Qué hacemos cuando ocurre un incidente? | [Plan de respuesta a incidentes](plan-respuesta-incidentes.md) |
| ¿Cómo seguimos protegidos si falla una herramienta de seguridad? | [Plan de continuidad de ciberseguridad](plan-continuidad-ciberseguridad.md) |
| ¿Funciona el plan? | [Ejercicio de mesa](ejercicio-de-mesa.md) |

## Escala de riesgo

Igual que en el proyecto de arquitectura: probabilidad (P) e impacto (I) de 1 a 3. **Riesgo = P × I.** Bajo: 1-2 · Medio: 3-4 · Alto: 6-9.

## Conceptos clave

- **Riesgo:** posibilidad de que una amenaza explote una debilidad y cause daño.
- **BIA (Business Impact Analysis):** análisis de qué servicios son críticos y cuánto daño causa que dejen de funcionar.
- **MTD:** tiempo máximo que el negocio tolera sin el servicio antes de un daño grave.
- **RTO:** tiempo objetivo para recuperar el servicio. Siempre menor o igual al MTD.
- **RPO:** cuánta información como máximo se puede perder, medida en tiempo.
- **Plan de respuesta a incidentes:** qué hacer cuando ocurre un ataque.
- **Plan de continuidad:** cómo mantener operando lo esencial mientras se resuelve el problema.
