# Plan de continuidad de los servicios de ciberseguridad

Este plan responde a: **si falla una herramienta de seguridad, ¿cómo seguimos protegidos?** Complementa el [BIA](bia.md) y el [plan de respuesta](plan-respuesta-incidentes.md).

## 1. Servicios de seguridad críticos

| Servicio | Función | Riesgo si falla |
|---|---|---|
| Servicio de identidad y MFA | Autenticar a clientes y empleados | Nadie entra, o peor, se debilita la autenticación |
| SIEM | Ver y alertar sobre la actividad | Ataques sin detectar |
| WAF y protección DDoS | Filtrar tráfico malicioso | Exposición a ataques web y saturación |
| Gestor de llaves (KMS/HSM) | Proteger las llaves de cifrado | Datos ilegibles o expuestos |

## 2. Escenarios y respuesta

| Escenario | Qué se hace | Qué **no** se hace |
|---|---|---|
| Cae el servicio de identidad | Conmutar a la réplica de la otra zona; si no es posible, limitar el servicio a consultas de solo lectura para clientes con sesión válida | No se desactiva la MFA ni se permiten transferencias sin ella |
| Cae el SIEM | Los componentes retienen logs locales al menos 7 días; un analista revisa manualmente los registros de autenticación y transferencias cada 2 horas | No se dejan sistemas sin ningún monitoreo |
| Falla el WAF | Activar el WAF de respaldo; si no está disponible, reglas de bloqueo básicas en el gateway y rate limiting estricto | No se deja el gateway expuesto sin filtros |
| Falla el KMS | Usar la réplica del KMS en otra zona; las llaves en caché solo con duración limitada | No se guardan llaves en texto plano para "salir del paso" |
| Ataque DDoS prolongado | Activar el servicio anti-DDoS del proveedor y priorizar el tráfico de autenticación y transferencias | No se apaga todo el servicio salvo decisión de gerencia |

## 3. Criterios de activación
- El incumplimiento del RTO se vuelve probable.
- Falla de un servicio de seguridad crítico durante más de 30 minutos.
- Decisión del líder de incidente.

## 4. Pruebas y mantenimiento
- Prueba de conmutación del servicio de identidad: cada 6 meses.
- Prueba de restauración de backups: cada 3 meses.
- Ejercicio de mesa del [escenario de ransomware](ejercicio-de-mesa.md): cada año.
- Revisión del plan: cada 12 meses o tras un incidente grave.

## 5. Supuestos
Los tiempos y la arquitectura de respaldo son supuestos de un caso ficticio. En una organización real se validan con las áreas responsables y se prueban de forma periódica.
