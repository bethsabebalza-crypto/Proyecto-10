# PROYECTO 10

Auditor de Logs y Guardrails para Prompts de IA Generativa. 
*Nivel: Intermedio*

## OBJETIVO DE NEGOCIO

Supervisar el funcionamiento de un asistente de IA en producción para garantizar respuestas rápidas,
satisfactorias y libres de fugas de información confidencial.

### **QUÉ DEBE HACER TU CÓDIGO (GUÍA DE TRABAJO)**

*Detectar riesgos de seguridad (Guardrails):* Revisar el texto de cada respuesta buscando si contiene alguna
de las palabras_prohibidas (sin importar si están en mayúsculas o minúsculas) y marcar esos
registros como alerta de seguridad.

*Evaluar rendimiento técnico:* Identificar qué interacciones superaron el tiempo máximo de respuesta
permitido (3.0 segundos) y calcular el consumo total y promedio de tokens.

*Medir satisfacción:* Calcular el porcentaje de feedback positivo por categoría de consulta, ignorando los
casos donde el usuario no dejó valoración (None).
###DATASET SIMULADO (PYTHON PURO)

## Resultados: 
1. Se detectaron dos Alertas de Seguridad una en el log 2 del departamento de Ventas y otra en el log 5 del departamento de seguridad. 
2. La tercera consulta al departamento de soporte fue la que reporto fallos de rendimiento (sup 3 seg) y consumio muchos tokens debido a que la respuesta era muy larga.
3. El departamento de soporte y ventas tiene un feedback 100% positivo, ventas negativo y no hay datos de feedback para RRHH.
