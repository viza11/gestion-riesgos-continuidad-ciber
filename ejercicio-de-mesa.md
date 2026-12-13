# Ejercicio de mesa: ransomware un viernes por la noche

Un ejercicio de mesa (tabletop) simula un incidente **sin tocar sistemas reales**: el equipo lee el escenario y decide qué haría en cada momento. Su objetivo es encontrar huecos en el plan antes de que ocurra un incidente real.

**Participantes (roles):** líder de incidente, analista de seguridad, líder de infraestructura, comunicaciones, legal y cumplimiento, gerencia.

## Escenario y avisos
| Hora | Aviso | Preguntas para el equipo |
|---|---|---|
| Viernes 18:05 | El SIEM genera alertas de cifrado masivo de archivos en dos servidores de aplicaciones | ¿Quién recibe la alerta? ¿Es un incidente? ¿Qué severidad se le asigna? |
| 18:20 | Aparece una nota de rescate en uno de los servidores | ¿Se activa el plan completo? ¿Quién es el líder de incidente? |
| 18:40 | El servicio de transferencias deja de responder | ¿Qué servicios se priorizan según el BIA? ¿Se informa a gerencia? |
| 19:15 | Se detecta que los backups más recientes también fueron alcanzados | ¿Qué backup se usa? ¿Cuánto dato se perdería (RPO)? |
| 20:00 | Un cliente reporta en redes sociales que no puede transferir | ¿Quién habla con el público y con qué mensaje? |
| 21:30 | Hay indicios de que se copiaron datos antes del cifrado | ¿Cambia la severidad? ¿Qué obligaciones legales aplican? |

## Resultados esperados
- Se declara SEV1 y se activa el plan.
- Se aíslan los equipos sin apagarlos, para preservar evidencia.
- Se restaura desde el último backup limpio en el orden del BIA.
- Comunicaciones emite un mensaje aprobado, sin detalles técnicos.
- Legal evalúa la notificación por posible fuga de datos.

## Resultados de este ejercicio (plantilla)
| Hallazgo | Responsable | Acción de mejora | Fecha |
|---|---|---|---|
| (Ejemplo) El plan no indica quién decide apagar un servicio | Gerencia | Definir la autoridad en el plan | |
| | | | |

> Cuando hagas este ejercicio por tu cuenta, responde cada pregunta por escrito y anota aquí los huecos que encuentres. Esos hallazgos propios son lo más valioso del proyecto.
