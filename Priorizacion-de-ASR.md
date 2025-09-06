|Escenario de Calidad | ASR Relacionado | Prioridad | Justificación|
|-|-|-|-|
|Manejo de pico de 50,000 señales/minuto | ASR03 (Sistema de colas de mensajería) | Alta | Garantiza que el sistema no se sature durante picos excepcionales de tráfico|
|Disponibilidad 99.95% 7x24x365 | ASR02 (Replicación de PostgreSQL) | Alta | Asegura el cumplimiento del acuerdo de nivel de servicio con los clientes|
|Visualización de información en ≤2 segundos | ASR05 (Sistema de caching) | Alta | Impacta directamente la experiencia de usuario y productividad de operadores|
|Procesamiento de señales en ≤2 segundos | ASR03 (Sistema de colas) | Alta | Requisito crítico para la efectividad del servicio de monitoreo|
|Expansión a nuevo país en ≤40 horas/hombre | ASR06 (Contenedores y orquestación) | Media | Facilita el crecimiento internacional del negocio|
|Prevención de señales falsas | ASR07 (Autenticación robusta) | Alta | Fundamental para la confiabilidad del servicio y evitar falsas alarmas|
|Auditoría de acciones de operadores | ASR08 (Sistema de logging) | Media | Requerimiento legal y de seguridad para el sector|
|Modificaciones tecnológicas en ≤20 horas/hombre | ASR01 (Arquitectura de microservicios) | Media | Permite mantener la competitividad tecnológica con bajo esfuerzo|
|Integración con servicios de emergencia | ASR04 (APIs RESTful) | Media | Esencial para la funcionalidad core del sistema de alarmas|
|Soporte para 100 operadores simultáneos | ASR01 + ASR03 (Microservicios + Colas) | Media | Permite el crecimiento planificado del equipo de operaciones|
