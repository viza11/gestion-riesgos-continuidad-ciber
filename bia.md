# Análisis de impacto del negocio (BIA)

El BIA responde: **¿qué pasa si este servicio deja de funcionar, y cuánto tiempo aguantamos?**

## Definiciones
- **MTD** (tiempo máximo tolerable de caída): pasado ese tiempo, el daño al negocio es grave.
- **RTO** (objetivo de tiempo de recuperación): en cuánto tiempo queremos tener el servicio de vuelta. **RTO ≤ MTD.**
- **RPO** (objetivo de punto de recuperación): máxima pérdida de datos aceptable, medida en tiempo.

## Servicios analizados (ficticios)

| Prioridad | Servicio | Impacto si cae | MTD | RTO | RPO | Depende de |
|---|---|---|---|---|---|---|
| 1 | Autenticación y MFA | Ningún cliente puede entrar; pérdida de confianza | 4 h | 1 h | 15 min | Base de datos, KMS |
| 2 | Transferencias | Pérdida económica directa e incumplimiento con clientes | 4 h | 2 h | 5 min | Autenticación, base de datos, core bancario |
| 3 | Consulta de cuentas y saldos | Molestia al cliente, aumento de llamadas al soporte | 8 h | 4 h | 1 h | Autenticación, base de datos |
| 4 | SIEM y monitoreo | Se pierde visibilidad; riesgo de no detectar ataques | 24 h | 12 h | 1 h | Almacenamiento de logs |
| 5 | Notificaciones | Menor aviso de actividad al cliente | 24 h | 8 h | 4 h | Proveedor de mensajería |
| 6 | Reportes internos | Retraso en análisis, sin impacto al cliente | 72 h | 48 h | 24 h | Base de datos |

## Orden de recuperación recomendado
1. Base de datos y KMS (base de los demás servicios).
2. Autenticación y MFA.
3. Transferencias y consulta de cuentas.
4. SIEM y monitoreo (que no se quede fuera mucho tiempo).
5. Notificaciones y reportes.

## Observaciones
- El **SIEM tiene RTO de 12 h**, pero mientras esté caído se aplican compensaciones manuales (ver [plan de continuidad](plan-continuidad-ciberseguridad.md)).
- Un RPO de 5 minutos en transferencias exige replicación continua de datos. Es el requisito más caro del plan y debe validarse con el negocio.
- Los tiempos son supuestos de un caso ficticio. En una organización real se acuerdan con las áreas dueñas de cada servicio.
