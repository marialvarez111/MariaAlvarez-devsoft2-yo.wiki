|Requerimiento|Descripcion|ID|
|-|-|-|
|El sistema debe de permitir el control de signos vitales para personas mayores.|El sistema debe permitir monitorear signos vitales de personas mayores (ej. frecuencia cardíaca, presión arterial, oxígeno en sangre) para alertar a familiares o servicios médicos ante anomalías.|RF1|
|-|-|-|
|El sistema debe permitir el detectar el abrir o cerrar puertas y ventanas.|El sistema debe detectar y registrar en tiempo real la apertura o cierre de puertas y ventanas en las ubicaciones monitoreadas, generando alertas si es necesario.|RF2|
|-|-|-|
|El sistema debe de controlar la temperatura de el lugar.|El sistema debe controlar variables ambientales como temperatura, humedad, niveles de CO₂, humo o gases para prevenir riesgos en los espacios.|RF3|
|-|-|-|
|El sistema debe de integrarse con las autoridades y servicios de emergencias.|El sistema debe poder enviar alertas automáticas a entidades como policía, bomberos o servicios médicos cuando se detecten eventos críticos.|RF4|
|-|-|-|
|Debe permitir el uso de un boton de panico Fisico o Virtual.|El sistema debe permitir a los usuarios activar un botón físico o desde la aplicación móvil para enviar una señal inmediata a la central de monitoreo.|RF5|
|-|-|-|
|El sistema debe permitir definir las reglas de monitoreo personalizadas.|
El sistema debe permitir a los usuarios configurar reglas específicas (ej. “si la puerta se abre de noche, enviar alerta”) para adaptar la seguridad a sus necesidades.|RF6|
|-|-|-|
|El sistema debe de generar reportes de monitoreo.|El sistema debe generar reportes históricos de los eventos registrados, permitiendo consultas en diferentes rangos de fechas.|RF7|
|-|-|-|
|////////////////////|//////////////////////|//////////////////////|
|-|-|-|
|Proceamiento de señales en menos de dos segundos.|El sistema debe procesar y registrar cada señal en un tiempo máximo de 2 segundos desde que es generada.|RNF1|
|-|-|-|
|Generacion de reportes en maximo 3 segundos.| Los reportes solicitados por los usuarios deben generarse en un tiempo no mayor a 3 segundos para garantizar eficiencia.|RNF2|
|-|-|-|
|Visualizacion de informacion en maximo 2 segunos.|El sistema debe mostrar en pantalla el estado de sensores, alarmas y ubicaciones en un tiempo máximo de 2 segundos.|RNF3|
|-|-|-|
|Confidencialidad e integridad absoluta de los datos del cliente.|El sistema debe garantizar que la información de los clientes esté protegida contra accesos no autorizados, utilizando mecanismos de cifrado y control de usuarios.|RNF4|
|-|-|-|
|Disponibilidad del sistema 7x24x365 con un 99.95% de uptime, esto hara estar siempre disponibles.|El sistema debe estar operativo permanentemente, con una tolerancia máxima de 4 horas de inactividad al año, para asegurar confiabilidad en la atención de emergencias.|RNF5|
|-|-|-|
|Escalabilidad para procesar hasta 50.000 señales por minuto en casos excepcionales.|El sistema debe ser capaz de aumentar su capacidad de procesamiento para manejar cargas de hasta 50.000 señales por minuto en situaciones excepcionales.|RNF6|
|-|-|-|