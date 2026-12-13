# Registro de riesgos

Sistema: Banca Móvil Demo (ficticio). Los riesgos se relacionan con las amenazas del [modelo de amenazas](https://github.com/viza11/arquitectura-segura-banca-demo/blob/main/docs/modelo-de-amenazas.md) cuando corresponde.

**Escala:** P (1 a 3) × I (1 a 3). Bajo: 1-2 · Medio: 3-4 · Alto: 6-9.
**Tratamiento:** Mitigar (reducir), Aceptar (conscientemente), Transferir (por ejemplo, a un proveedor o seguro) o Evitar (eliminar la actividad).

| ID | Riesgo | Causa principal | P | I | Nivel | Tratamiento | Acción | Responsable (rol) |
|---|---|---|---|---|---|---|---|---|
| R01 | Toma de cuentas de clientes (T01) | Phishing y credenciales reutilizadas | 3 | 3 | 9 Alto | Mitigar | MFA obligatoria, alertas de inicio de sesión anómalo, campañas al cliente | Jefe de seguridad |
| R02 | Acceso indebido a datos por permisos excesivos (T06, T09) | Privilegios no revisados | 2 | 3 | 6 Alto | Mitigar | Revisión trimestral de accesos, mínimo privilegio | Líder de operaciones |
| R03 | Ransomware cifra los servidores de aplicaciones | Correo malicioso o vulnerabilidad sin parchear | 2 | 3 | 6 Alto | Mitigar | Backups aislados, segmentación, parches, detección en equipos | Jefe de seguridad |
| R04 | Caída del servicio de identidad y MFA | Falla de infraestructura o del proveedor | 2 | 3 | 6 Alto | Mitigar | Alta disponibilidad en dos zonas, procedimiento alterno | Líder de infraestructura |
| R05 | Fuga de datos por backups mal protegidos (T10) | Backups sin cifrar o con acceso amplio | 2 | 3 | 6 Alto | Mitigar | Cifrado de backups, acceso restringido, auditoría | Líder de datos |
| R06 | Explotación de una dependencia vulnerable (T14) | Librerías sin actualizar | 2 | 3 | 6 Alto | Mitigar | Escaneo de dependencias, política de actualización | Líder de desarrollo |
| R07 | Ataque de denegación de servicio (T04) | Tráfico malicioso masivo | 3 | 2 | 6 Alto | Transferir y mitigar | Servicio anti-DDoS de un proveedor, rate limiting | Líder de infraestructura |
| R08 | Falla del proveedor de mensajes SMS | Dependencia de un solo proveedor | 2 | 2 | 4 Medio | Mitigar | Segundo canal (notificación en la app o correo) | Líder de producto |
| R09 | Pérdida o alteración de registros de seguridad (T13) | Logs en el mismo sistema que se ataca | 2 | 3 | 6 Alto | Mitigar | SIEM separado, almacenamiento inmutable | Jefe de seguridad |
| R10 | Error humano en un cambio de producción | Cambios sin revisión | 3 | 2 | 6 Alto | Mitigar | Control de cambios, revisión por pares, ventana de despliegue | Líder de operaciones |
| R11 | Falta de evidencia de controles ante una auditoría | Documentación incompleta | 2 | 2 | 4 Medio | Mitigar | Repositorio de evidencias y revisión semestral | Cumplimiento |
| R12 | Pérdida de personal clave con conocimiento concentrado | Dependencia de pocas personas | 2 | 2 | 4 Medio | Mitigar | Documentar procedimientos y capacitar un respaldo | Gerencia de TI |

## Resumen
- **Altos:** R01, R02, R03, R04, R05, R06, R07, R09, R10.
- **Medios:** R08, R11, R12.
- **Prioridad de atención:** R01 (riesgo 9). Después, los de nivel 6 que afectan directamente la disponibilidad o los datos: R03, R04 y R05.

## Notas
- Las estimaciones son un primer análisis y deben revisarse con el negocio y con datos de incidentes.
- Un riesgo **aceptado** necesita un responsable y una fecha de revisión. En este registro ningún riesgo alto se acepta sin tratamiento.
