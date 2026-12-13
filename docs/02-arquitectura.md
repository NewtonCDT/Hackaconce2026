# Arquitectura conceptual
La propuesta considera una arquitectura híbrida de procesamiento local y servicios externos de inteligencia artificial.
## Flujo de procesamiento
```mermaid
flowchart TD
    A[Consulta del usuario] --> B[Detección mediante reglas]
    B --> C[Detección de entidades]
    C --> D[Análisis contextual local]
    D --> E[Propuesta de minimización]
    E --> F[Revisión del usuario]
    F --> G[Procesamiento local]
    F --> H[Servicio externo de IA]
    G --> I[Respuesta]
    H --> I
```
## Componentes
| Componente | Función |
|---|---|
| Motor de reglas | Detectar identificadores explícitos. |
| Detección de entidades | Reconocer información potencialmente identificable. |
| Modelo local | Analizar el contexto. |
| Interfaz | Presentar advertencias y alternativas. |
| Servicio externo | Procesar la consulta revisada. |
## Principios de diseño
- Procesamiento local prioritario.
- Minimización de datos.
- Control del usuario.
- Privacidad por diseño.
- Transparencia sobre las limitaciones.
## Alcance
Representación conceptual de la arquitectura abordada durante Hackaconce 2026. No constituye una certificación del funcionamiento de todos sus componentes.
