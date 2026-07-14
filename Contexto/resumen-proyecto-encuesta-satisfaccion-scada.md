# Resumen: prototipo de encuestas de percepción sobre el SCADA/EMS de la institución

## Contexto

La institución opera actualmente un sistema SCADA/EMS centralizado (SIEMENS SPECTRUM POWER 7), que da soporte al Centro Nacional (CEN) y al Centro Alterno (CEA). Un análisis preliminar interno, realizado por especialistas de GCN, USO y USCTR, ya identificó fortalezas y debilidades del sistema centralizado y planteó una propuesta de arquitectura híbrida que distribuye ciertas funcionalidades a las regiones y mantiene otras centralizadas.

Ese análisis preliminar se hizo con participación de especialistas centrales, sin consulta amplia a las 8 Gerencias de Control Regionales ni a las 2 Subgerencias de Control. Ahí está el vacío que este proyecto busca llenar.

## Objetivo del proyecto

Diseñar y construir un prototipo de plataforma de encuestas para medir la percepción de usuarios y administradores del SCADA/EMS sobre aspectos funcionales, operativos y de soporte del sistema.

Los resultados serán insumo para el proyecto de evaluación y análisis de riesgos operativos vinculados a los procesos del sistema SCADA/EMS, que a su vez alimenta el proceso de adquisición de un nuevo sistema que la institución llevará a cabo.

## Alcance de la plataforma

Es un prototipo, no una solución de producción. Lo desarrolla y mantiene [nombre de la consultora], de forma independiente, sin desplegarse en infraestructura de la institución.

Cubre los 12 sitios operativos de la institución:

- Centro Nacional (CEN)
- Centro Alterno (CEA)
- Gerencia Central (01CEL)
- Gerencia Oriental (02ORI)
- Gerencia Occidental (03OCC)
- Gerencia Noroeste (04NOR)
- Gerencia Norte (05NTE)
- Gerencia Noreste (06NES)
- Gerencia Baja California (07BCA)
- Gerencia Peninsular (08PEN)
- Subgerencia Baja California Sur (07LPZ)
- Subgerencia Santa Rosalía (07SRL)

## Requisitos funcionales

- Acceso por usuario y contraseña.
- Preguntas genéricas construidas a partir de los temas cubiertos en las especificaciones técnicas, funcionales y de soporte de un sistema SCADA/EMS de referencia (documento usado como ejemplo, no corresponde al sistema de la institución).
- Espacio abierto de comentario para que el encuestado incluya temas no contemplados en las preguntas.
- Respuestas anónimas a nivel individual, pero trazables por sitio (y posiblemente por rol: usuario u administrador), para poder comparar entre los 12 centros.
- Panel de administrador con estadísticas y consolidados, de uso exclusivo de la consultora.

## Restricciones conocidas

- No se cuenta con información sobre el tamaño real de cada sitio (número de usuarios y administradores por centro), lo cual afecta tanto el diseño del anonimato como la representatividad de los resultados.
- No hay claridad todavía sobre las políticas de seguridad de la información de la institución respecto al uso de herramientas externas para este tipo de recolección de datos, ni sobre si se requiere autorización institucional previa.
- No hay fecha límite definida para este ejercicio.
- No está definida aún la herramienta o stack de desarrollo del prototipo.

## Riesgos identificados

1. **Seguridad de la información**: las respuestas contienen percepciones sobre riesgos operativos de un sistema que opera infraestructura eléctrica crítica, recolectadas en una herramienta externa al perímetro de la institución.
2. **Aceptación institucional**: es probable que el área de seguridad de la información de la institución deba aprobar el uso de una herramienta externa antes de convocar a los 12 sitios.
3. **Representatividad**: sin conocer el tamaño real de cada sitio, no es posible evaluar si el anonimato por centro es efectivo en las gerencias más pequeñas, ni si el volumen de respuestas alcanza para sostener conclusiones defendibles en un proceso de adquisición formal.

## Siguiente paso definido

Construir una versión mínima del prototipo, con un set reducido de preguntas y sin panel de administrador todavía, y probarla con un solo centro conocido de cerca antes de involucrar a los 12 sitios.

## Preguntas abiertas para la siguiente etapa

- Herramienta o stack de desarrollo a usar para el prototipo.
- Tamaño aproximado de usuarios y administradores por sitio.
- Necesidad y proceso de autorización institucional para el uso de una herramienta externa.
- Si el ejercicio es puntual (ligado solo a este análisis de riesgos) o si se espera reutilizar la plataforma en mediciones futuras.
