|ID ASR | Requisito | Prioridad | Justificación|
|-|-|-|-|
|ASR01 | Arquitectura de microservicios | Alta | Permite escalabilidad independiente y despliegue ágil de funcionalidades, esencial para manejar el crecimiento a 30,000 clientes y expansión a múltiples países|
|ASR02 | Base de datos PostgreSQL con replicación y clustering | Alta | Garantiza alta disponibilidad (99.95%) y consistencia de datos, crítico para el monitoreo continuo 7x24x365|
|ASR03 | Sistema de colas de mensajería (Kafka/RabbitMQ) | Alta | Permite manejar picos de 50,000 señales/minuto con procesamiento asíncrono y distribución de carga|
|ASR04 | APIs RESTful para integración | Media | Facilita la comunicación con aplicaciones móviles, web y servicios de emergencia de forma estandarizada|
|ASR05 | Sistema de caching (Redis) | Media | Reduce latencia en consultas frecuentes de ubicaciones y eventos, cumpliendo con RNF de respuesta en ≤2 segundos
||ASR06 | Contenedores y orquestación (Docker/Kubernetes) | Media | Permite despliegue consistente en múltiples países y escalabilidad horizontal automática|
|ASR07 | Autenticación robusta (OAuth2/JWT) | Alta | Garantiza seguridad e integridad de datos, previniendo señales falsas y suplantación de identidad|
|ASR08 | Sistema de logging y auditoría | Media | Cumple con requerimientos de trazabilidad de operaciones y auditoría de acciones de operadores|