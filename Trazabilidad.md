# 🔗 Trazabilidad

La trazabilidad permite demostrar que cada elemento diseñado responde a una necesidad previamente identificada.

## Cadena principal

**Requisito ↔ Historia de usuario ↔ Clase del sistema ↔ Pantalla**

## Ejemplo

| Requisito | Historia | Clase | Pantalla |
|---|---|---|---|
| RF-04 Registrar solicitud | HU-16 Crear solicitud de asistencia | `SolicitudAsistencia` | Registrar solicitud |

## Reglas de control

- Cada historia debe relacionarse con al menos un requisito.
- Cada funcionalidad debe contar con clases o componentes que la soporten.
- Cada pantalla debe responder a una historia de usuario identificada.
- Los cambios deben revisarse en todos los elementos relacionados.
- Las pruebas deberán vincularse posteriormente con los criterios de aceptación.

## Beneficios

- Reduce inconsistencias entre documentos.
- Facilita las revisiones de alcance.
- Permite identificar elementos sin soporte funcional.
- Mejora la preparación de pruebas.
- Mantiene coherencia entre análisis, diseño y desarrollo.
