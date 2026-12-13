# Metodología de evaluación
## Objetivo
Evaluar la capacidad del prototipo para detectar información personal y reducir su exposición antes de transmitir consultas a servicios externos de inteligencia artificial.
## Datos sintéticos
Se prepararon escenarios ficticios para representar diferentes situaciones de exposición de datos, sin utilizar información personal real.
## Categorías de evaluación
| Categoría | Objetivo |
|---|---|
| Identificadores directos | Detectar datos explícitamente identificables. |
| Identificadores indirectos | Reconocer atributos personales. |
| Riesgo contextual | Analizar combinaciones de atributos. |
| Casos de control | Identificar falsas alarmas. |
## Indicadores propuestos
- Precisión de detección.
- Recall.
- F1-score.
- Tasa de falsos positivos.
- Tasa de falsos negativos.
- Latencia de procesamiento.
- Conservación de información relevante.
## Criterios de validación
- Detección de información identificable.
- Reducción de la exposición de datos.
- Conservación del significado de la consulta.
- Revisión de las advertencias generadas.
- Control del usuario sobre la información transmitida.
## Resultados y limitaciones
No se publican métricas cuantitativas del prototipo original, debido a que sus resultados aún no han sido verificados mediante una evaluación independiente y reproducible.
Los indicadores anteriores representan una propuesta metodológica de evaluación.
