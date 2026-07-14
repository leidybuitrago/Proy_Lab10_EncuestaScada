# Roadmap: Encuesta de percepción sobre el SCADA/EMS de la institución
Fecha: 14 de julio de 2026

## La idea en una frase

Plataforma de encuestas para medir la percepción de usuarios y administradores del SCADA/EMS de la institución, empezando por un piloto en un solo centro y escalando después a los 12 sitios operativos.

## La acción core

Que un usuario o administrador del SCADA/EMS responda la encuesta de percepción y su respuesta quede registrada de forma anónima, pero trazable por rol y por sitio.

## Fase 1 — Lanzamiento (ya especificada en spec.md)

| # | Feature | Por qué va primero | Depende de |
|---|---------|--------------------|------------|
| 1 | Acceso con usuario y contraseña compartidos del centro piloto | Es la puerta de entrada; sin esto nadie llega a la encuesta | — |
| 2 | Set reducido de preguntas mixtas (Likert + opción múltiple) más comentario abierto | Es la acción core: aquí se captura la percepción | #1 |
| 3 | Registro anónimo trazable por rol | Sin esto la respuesta no sirve para analizar patrones | #2 |
| 4 | Confirmación de envío al encuestado | Cierra el ciclo de confianza de que la respuesta quedó registrada | #2 |

Esta fase ya está detallada en `spec.md` y lista para construirse.

## Fase 2 — Mejora

| # | Feature | Por qué va en este orden | Depende de |
|---|---------|---------------------------|------------|
| 1 | Panel de administrador con estadísticas y consolidados | Se construye primero porque sin él no hay forma de analizar el piloto ni de sostener la decisión de escalar a más sitios | Fase 1 completa |
| 2 | Exportar consolidados a Excel/Word | Permite anexar los resultados al informe de evaluación de riesgos operativos | #1 |
| 3 | Despliegue del instrumento (ya validado en el piloto) a los 12 sitios operativos | Solo tiene sentido escalar una vez el panel existe para consolidar los resultados de más de un centro | #1 |
| 4 | Credenciales o mecanismo de acceso diferenciado por sitio | Necesario para distinguir respuestas entre los 12 centros una vez se escala | #3 |

## Backlog

- **Recordatorios automáticos a sitios sin responder**: mejora la tasa de participación, pero requiere haber corrido al menos una ronda con los 12 sitios para saber si el problema es real.
- **Adaptación a otros idiomas**: descartada explícitamente en el spec; no hay indicio de que se necesite.
- **Cuentas individuales por encuestado**: rompe el diseño de anonimato definido en el spec; solo se reconsidera si el enfoque de anonimato cambia.

### Pendientes que no son features, pero bloquean el roadmap

- Definir si el ejercicio es puntual (ligado solo a este análisis de riesgos) o si se reutiliza en mediciones futuras. Esto afecta si vale la pena construir la Fase 2 completa o solo lo mínimo para cerrar este ciclo.
- Resolver con seguridad de la información de la institución si se requiere autorización institucional antes de convocar a los 12 sitios. Bloquea el inicio de la Fase 2, no de la Fase 1.
- Conocer el tamaño real de usuarios y administradores por sitio, necesario para fijar umbrales de participación al escalar.

## Siguiente paso

La Fase 1 ya tiene su spec (`spec.md`). El siguiente paso es construirla y correr el piloto. Cuando el piloto valide el instrumento, usa `crear-specs` de nuevo para convertir la Fase 2 (panel de administrador) en su propio spec, usando este roadmap como contexto.
