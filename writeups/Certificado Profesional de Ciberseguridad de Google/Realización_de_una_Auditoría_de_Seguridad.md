# Auditoría interna de TI — Botium Toys

## Controles y cumplimiento — Lista de comprobación

### Evaluación de riesgos (resumen)

- **Puntuación de riesgo: 8/10** (bastante alta)
- Impacto potencial de la pérdida de un activo: **medio**
- Riesgo de multas/cumplimiento normativo: **alto**
- Causa principal: falta de controles técnicos y administrativos, gestión
  de activos inadecuada y posible incumplimiento de regulaciones
  (PCI DSS, GDPR, SOC).

### Checklist de controles

| ¿Botium Toys tiene este control en lugar? | Sí/No | Justificación (del informe) |
|---|---|---|
| Least Privilege | **No** | Los controles de acceso con privilegio mínimo no se han implementado; todos los empleados pueden acceder a datos internos. |
| Disaster recovery plans | **No** | No existen planes de recuperación ante desastres ni copias de seguridad de datos críticos. |
| Password policies | **Sí** | Existe una política de contraseñas, aunque es débil y no cumple los requisitos mínimos actuales. |
| Separation of duties | **No** | No se ha implementado la separación de funciones. |
| Firewall | **Sí** | Hay un firewall que bloquea tráfico según reglas de seguridad bien definidas. |
| Intrusion detection system (IDS) | **No** | El departamento de TI no ha instalado un IDS. |
| Backups | **No** | No hay copias de seguridad de datos críticos. |
| Antivirus software | **Sí** | El antivirus está instalado y monitorizado regularmente por TI. |
| Manual monitoring, maintenance & intervention (legacy) | **No** | Los sistemas heredados se vigilan, pero sin calendario regular y con métodos de intervención poco claros. |
| Encryption | **No** | No se usa cifrado para proteger la información de tarjetas de crédito. |
| Password management system | **No** | No existe un sistema centralizado que aplique los requisitos mínimos de la política. |
| Locks (offices, storefront, warehouse) | **Sí** | La ubicación física tiene cerraduras suficientes. |
| CCTV surveillance | **Sí** | Hay CCTV actualizado y operativo. |
| Fire detection/prevention | **Sí** | Sistemas de detección y prevención de incendios funcionando. |

### Checklist de cumplimiento

#### PCI DSS

| Mejor práctica | ¿Se cumple? | Justificación |
|---|---|---|
| Solo usuarios autorizados acceden a datos de tarjetas | **No** | Todos los empleados pueden acceder a datos de titulares de tarjeta. |
| Datos de tarjeta almacenados/procesados/transmitidos en entorno seguro | **No** | Se aceptan, procesan, transmiten y almacenan sin cifrado en la base de datos interna. |
| Procedimientos de cifrado de datos | **No** | No se utiliza cifrado actualmente. |
| Políticas seguras de gestión de contraseñas | **No** | La política es nominal, sin sistema centralizado que la aplique. |

#### GDPR

| Mejor práctica | ¿Se cumple? | Justificación |
|---|---|---|
| Datos de clientes de la UE privados/seguros | **No** | No hay cifrado ni control de acceso adecuado; la privacidad no está garantizada. |
| Plan de notificación a clientes de la UE en 72 h tras una brecha | **Sí** | TI ha establecido ese plan de notificación. |
| Datos correctamente clasificados e inventariados | **No** | La gestión de activos es inadecuada; falta clasificar e inventariar activos. |
| Privacidad: políticas, procedimientos y procesos documentados y aplicados | **Sí** | Existen y se aplican entre TI y otros empleados. |

#### SOC Tipo 1 / Tipo 2

| Mejor práctica | ¿Se cumple? | Justificación |
|---|---|---|
| Políticas de acceso de usuario establecidas | **No** | No se han implementado controles de acceso (least privilege / SoD). |
| Datos sensibles (PII/SPII) confidenciales/privados | **No** | Todos los empleados pueden acceder a PII/SPII almacenada internamente. |
| Integridad de los datos | **Sí** | TI integró controles para garantizar la integridad de los datos. |
| Datos disponibles a personas autorizadas | **Sí** | TI garantiza la disponibilidad de los datos. |

### Recomendaciones (opcional)

Para reducir el riesgo (actualmente 8/10) y mejorar la postura de seguridad, se recomienda priorizar:

1. **Cifrado de datos de tarjetas y PII/SPII** — mitigar el alto riesgo de multas (PCI DSS/GDPR).
2. **Controles de acceso**: implementar *least privilege* y *separación de duties*.
3. **Sistema de gestión de contraseñas** centralizado y reforzar la política vigente.
4. **Backups y plan de recuperación ante desastres** para asegurar la continuidad del negocio.
5. **Instalar un IDS** para detectar tráfico anómalo.
6. **Inventario y clasificación de activos** (función *Identify* del NIST CSF) y calendarizar el mantenimiento de sistemas heredados.

### Notas sobre los puntos dudosos

- **Password policies = Sí:** el informe indica que existe una política, aunque sea deficiente.
- **Legacy systems = No:** no existe un calendario regular ni métodos claros de intervención.
- **Integridad y disponibilidad (SOC) = Sí:** el informe confirma ambos controles.
- **Criterio general:** los controles físicos o implementados se marcan como “Sí”; las ausencias explícitas como “No”.
