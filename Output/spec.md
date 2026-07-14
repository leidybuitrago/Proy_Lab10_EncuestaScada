# Spec: Piloto de encuesta de percepción sobre el SCADA/EMS de la institución
Fecha: 14 de julio de 2026

## Overview

Un prototipo de encuesta digital para medir la percepción de usuarios y administradores del SCADA/EMS de la institución (SIEMENS SPECTRUM POWER 7) sobre sus aspectos funcionales, operativos y de soporte. Esta primera versión se prueba en un único centro piloto, sin panel de administrador, con un set reducido de preguntas. El objetivo es validar que el instrumento se entiende bien y que el flujo funciona antes de convocar a los 12 sitios operativos de la institución. Los resultados alimentan el proyecto de evaluación de riesgos operativos del SCADA/EMS, que a su vez es insumo para el proceso de adquisición de un nuevo sistema.

## Usuarios objetivo

Personal operativo del centro piloto que usa o administra el SCADA/EMS a diario: operadores del sistema y administradores técnicos. Hoy no existe un canal formal para que este personal exprese su percepción sobre el sistema; el análisis previo de fortalezas y debilidades lo hicieron especialistas centrales de GCN, USO y USCTR, sin consultar a quienes operan el sistema en el día a día. Este piloto llena ese vacío para un solo centro, antes de escalarlo.

## Alcance

### La v1 SÍ hace

- Formulario de encuesta accesible con usuario y contraseña compartidos para el centro piloto, sin cuentas individuales (para no comprometer el anonimato).
- Un set reducido de preguntas de percepción sobre el SCADA/EMS, en formato mixto: escalas tipo Likert para percepción (por ejemplo, grado de acuerdo del 1 al 5) y opción múltiple para datos de clasificación (por ejemplo, rol: usuario u administrador).
- Un campo de comentario abierto al final, para que el encuestado agregue temas no cubiertos por las preguntas cerradas.
- Confirmación visible al encuestado de que su respuesta se guardó correctamente al enviar el formulario.

### La v1 NO hace

- No incluye panel de administrador con estadísticas ni consolidados. Las respuestas quedan almacenadas para revisión manual de la consultora, sin un dashboard.
- No se despliega en infraestructura de la institución ni requiere integración con sus sistemas.
- No cubre los 12 sitios operativos: solo el centro piloto definido.
- No maneja cuentas de usuario individuales ni recuperación de contraseña.
- No traduce ni adapta el instrumento a otros idiomas.

## Comportamiento esperado

1. El encuestado recibe el enlace y las credenciales compartidas del centro piloto por el canal que defina la consultora (por ejemplo, correo institucional).
2. Ingresa usuario y contraseña. Si son incorrectos, ve un mensaje de error claro y puede reintentar.
3. Ve una pantalla inicial breve que explica el propósito de la encuesta, que las respuestas son anónimas a nivel individual, y cuánto tiempo toma responder.
4. Selecciona su rol (usuario u administrador del SCADA/EMS) como primera pregunta de clasificación.
5. Responde el set reducido de preguntas de percepción, una sección a la vez o en una sola pantalla continua (a definir en el plan de construcción).
6. Antes de enviar, puede usar el campo de comentario abierto para agregar cualquier tema no cubierto.
7. Al enviar, ve una confirmación de que su respuesta fue registrada. No puede editarla después de enviada.
8. La respuesta se guarda de forma anónima a nivel individual, pero trazable por rol, para que la consultora pueda analizar patrones dentro del centro piloto.

## Errores y seguridad

- Si el encuestado pierde la conexión antes de enviar, ve un aviso de que su respuesta no se guardó y debe volver a intentarlo; no hay guardado parcial en esta versión.
- Las credenciales del centro piloto son compartidas y de un solo propósito: dan acceso al formulario, no identifican a la persona que responde.
- No se recolecta ningún dato que permita identificar a un encuestado individual (nombre, correo, IP asociada a la persona). Solo se registra el rol.
- La plataforma la desarrolla y mantiene la consultora, fuera del perímetro de la institución. Antes de convocar al centro piloto, queda pendiente confirmar si se requiere autorización institucional para el uso de una herramienta externa; este spec no resuelve esa pregunta, solo la señala como bloqueante.
- Dado que las respuestas tocan percepciones de riesgo operativo sobre infraestructura eléctrica crítica, el acceso a los datos crudos se restringe exclusivamente a la consultora.

## Éxito

El piloto se considera exitoso si se cumplen ambas condiciones:

- Participación: un porcentaje mínimo del personal del centro piloto responde la encuesta (el umbral exacto depende de conocer cuántos usuarios y administradores tiene el centro, dato hoy no disponible).
- Validación del instrumento: las preguntas se entienden sin ambigüedad, el flujo de acceso y envío funciona sin fricción, y los comentarios abiertos no revelan que faltó una pregunta clave. Esto se confirma con una revisión cualitativa de las respuestas y comentarios recibidos, no solo con el conteo de participación.

Si ambas condiciones se cumplen, el siguiente paso es ajustar el instrumento con lo aprendido y preparar la versión para los 12 sitios.

## V2 (fuera de esta versión)

- Panel de administrador con estadísticas y consolidados por sitio y por rol, de uso exclusivo de la consultora.
- Despliegue a los 12 sitios operativos de la institución (CEN, CEA, 01CEL, 02ORI, 03OCC, 04NOR, 05NTE, 06NES, 07BCA, 08PEN, 07LPZ, 07SRL).
- Definición de credenciales o mecanismo de acceso diferenciado por sitio, una vez se conozca el tamaño real de usuarios y administradores por centro.
- Resolución formal del proceso de autorización institucional para el uso de una herramienta externa.
- Decisión sobre si el instrumento se reutiliza en mediciones futuras o si es un ejercicio puntual ligado solo a este análisis de riesgos.

## Preguntas abiertas heredadas del contexto (no resueltas por este spec)

- Stack o herramienta de desarrollo del prototipo: se define en el plan de construcción, no aquí.
- Nombre definitivo del centro piloto.
- Tamaño aproximado de usuarios y administradores del centro piloto, necesario para fijar el umbral de participación exitosa.
