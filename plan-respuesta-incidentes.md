# Plan de respuesta a incidentes

Basado en el ciclo clásico de respuesta a incidentes (preparación, detección y análisis, contención, erradicación y recuperación, y lecciones aprendidas), en línea con las guías NIST SP 800-61.

## 1. Roles

| Rol | Responsabilidad |
|---|---|
| Líder de incidente | Coordina, decide y registra la línea de tiempo |
| Analista de seguridad | Investiga, recopila evidencia, propone contención |
| Líder de infraestructura | Ejecuta aislamiento y recuperación de sistemas |
| Comunicaciones | Informa a clientes y medios con mensajes aprobados |
| Legal y cumplimiento | Evalúa obligaciones de notificación y evidencia |
| Gerencia | Aprueba decisiones de alto impacto (por ejemplo, apagar un servicio) |

## 2. Clasificación de severidad

| Nivel | Criterio | Respuesta |
|---|---|---|
| SEV1 Crítico | Afecta datos de clientes, dinero o servicios críticos | Activar el plan completo de inmediato |
| SEV2 Alto | Afecta un servicio importante o hay indicios de intrusión | Equipo de seguridad e infraestructura, informar a gerencia |
| SEV3 Medio | Evento sospechoso contenido sin impacto al cliente | Analista de seguridad, revisar en el día |

## 3. Fases

### Preparación
- Roles y contactos actualizados; lista de decisiones que cada rol puede tomar.
- Backups aislados y probados; herramientas de monitoreo funcionando.
- Mensajes de comunicación pre-aprobados.

### Detección y análisis
- Fuentes: alertas del SIEM, reportes de clientes, avisos de proveedores.
- Confirmar si es un incidente real, clasificar la severidad y abrir un registro con hora de inicio.
- Preservar evidencia (copias de logs, capturas, hashes) antes de modificar sistemas.

### Contención
- Corto plazo: aislar los sistemas afectados de la red, deshabilitar cuentas comprometidas, bloquear indicadores conocidos.
- Largo plazo: aplicar controles temporales mientras se prepara la recuperación.
- Decisión clave: mantener el servicio con riesgo o apagarlo. Se documenta quién decide y por qué.

### Erradicación
- Eliminar la causa raíz: malware, cuentas maliciosas, vulnerabilidad explotada.
- Confirmar que el atacante ya no tiene acceso antes de recuperar.

### Recuperación
- Restaurar desde backups limpios siguiendo el orden del [BIA](bia.md).
- Monitoreo reforzado durante las siguientes semanas.

### Lecciones aprendidas
- Reunión posincidente en un máximo de 5 días hábiles, sin culpables.
- Actualizar el registro de riesgos, los controles y este plan.

## 4. Guía específica: ransomware

**Señales:** archivos con extensión desconocida, notas de rescate, alertas masivas de cifrado, servicios que dejan de responder.

| Paso | Acción | Responsable |
|---|---|---|
| 1 | Confirmar el incidente y declarar SEV1 | Analista, Líder de incidente |
| 2 | Aislar de la red los equipos afectados (no apagarlos, para conservar evidencia en memoria) | Infraestructura |
| 3 | Deshabilitar cuentas comprometidas y cambiar credenciales privilegiadas | Seguridad |
| 4 | Verificar que los backups están intactos y desconectados | Infraestructura |
| 5 | Identificar el alcance: qué sistemas y datos fueron cifrados o robados | Analista |
| 6 | Evaluar obligaciones legales y de notificación | Legal y cumplimiento |
| 7 | Comunicar a la gerencia y preparar el mensaje a clientes si aplica | Líder de incidente, Comunicaciones |
| 8 | Erradicar la causa y restaurar siguiendo el orden del BIA | Infraestructura |
| 9 | Monitoreo reforzado y reunión de lecciones aprendidas | Todos |

**Postura sobre el pago del rescate:** la decisión corresponde a la gerencia con asesoría legal. El plan no la recomienda y prioriza la recuperación desde backups.

## 5. Plantilla de registro del incidente
- ID del incidente y severidad
- Fecha y hora de detección
- Quién lo detectó y cómo
- Sistemas y datos afectados
- Acciones realizadas, con hora y responsable
- Decisiones tomadas y quién las aprobó
- Hora de contención y de recuperación
- Causa raíz y acciones de mejora
