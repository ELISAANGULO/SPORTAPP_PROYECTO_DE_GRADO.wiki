En esta sección se encuentran las HU de arquitectura definidad: [Enlace](https://uniandes-eangulov.atlassian.net/jira/software/projects/KAN/boards/1/backlog)

### Requisito de Calidad: Calidad de Latencia

COMO usuario final, CUANDO realice una búsqueda en la aplicación DADO QUE se espera una respuesta rápida QUIERO que la latencia de búsqueda sea inferior a 1 segundo PARA proporcionar una experiencia de usuario ágil y satisfactoria, esto debe ocurrir en el 95% de las búsquedas.

COMO equipo de desarrollo, CUANDO realice pruebas de rendimiento en el sistema DADO QUE se busca garantizar una baja latencia QUIERO que el 99% de las transacciones del sistema se completen en menos de 300 milisegundos PARA asegurar un rendimiento óptimo del sistema bajo carga.

### Requisito de Calidad: Facilidad de Modificación

COMO desarrollador, CUANDO necesite realizar cambios en un microservicio DADO QUE se requiere un desarrollo ágil QUIERO que la arquitectura esté basada en microservicios y contenedores PARA facilitar la implementación de cambios y despliegues sin afectar otros componentes, esto debe ser posible en cada sprint.

COMO administrador del sistema, CUANDO necesite escalar horizontalmente un servicio DADO QUE se requiere una fácil escalabilidad QUIERO que la arquitectura permita agregar o quitar instancias de un servicio de forma automática PARA adaptarse dinámicamente a cambios en la demanda, esto debe ser posible en tiempo real.

### Requisito de Calidad: Disponibilidad

COMO usuario final, CUANDO acceda a la aplicación desde cualquier ubicación DADO QUE se espera una disponibilidad constante QUIERO que la aplicación esté disponible el 99.9% del tiempo PARA poder acceder a la funcionalidad de la aplicación en cualquier momento y lugar.

COMO administrador del sistema, CUANDO se produzca un fallo en un microservicio DADO QUE se busca mantener la disponibilidad QUIERO que el sistema de orquestación detecte el fallo y redirija el tráfico a instancias sanas PARA minimizar el impacto en la disponibilidad del servicio, esto debe ser realizado de forma automática.

### Requisito de Calidad: Integridad

COMO responsable de seguridad, CUANDO se realicen operaciones de escritura en la base de datos DADO QUE se requiere mantener la integridad de los datos QUIERO que se implementen mecanismos de control de transacciones y recuperación de fallos PARA asegurar la integridad de los datos almacenados, esto debe ser realizado en cada operación de escritura.

COMO administrador del sistema, CUANDO se produzca un fallo en un sistema de almacenamiento DADO QUE se busca mantener la integridad de los datos QUIERO que el sistema de respaldo se active automáticamente y restaure los datos a un estado consistente PARA garantizar la integridad de los datos, esto debe ser realizado en caso de fallo del sistema principal.

### Requisito de Calidad: Confidencialidad

COMO usuario final, CUANDO envíe datos sensibles a la aplicación DADO QUE se espera protección de la información QUIERO que los datos se transmitan de forma cifrada y segura PARA garantizar la confidencialidad de la información, esto debe ser realizado en cada transmisión de datos sensibles.

COMO administrador del sistema, CUANDO se implementen nuevos servicios que manejen datos sensibles DADO QUE se busca proteger la confidencialidad de la información QUIERO que se establezcan políticas de control de acceso y autenticación de usuarios PARA garantizar que solo personal autorizado pueda acceder a los datos sensibles, esto debe ser implementado en cada nuevo servicio.

