# REQUISITOS: 

- RF-01: El sistema debe gestionar una colección de tipos de prueba, cada uno con sus atributos. 

- RF-02: El sistema debe permitir a los pacientes consultar y gestionar sus citas programadas (confirmación, solicitud de cambio o cancelación). 

- RF-03: El sistema debe enviar a los pacientes notificaciones y recordatorios de citas, de preparación previa y de disponibilidad de informes. 

- RF-04: El sistema debe permitir a los pacientes consultar el historial de pruebas realizadas. 

- RF-05: El sistema debe permitir a los pacientes comunicar incidencias y responder encuestas de satisfacción. 

- RF-06: El sistema debe permitir a los pacientes acceder a información sobre pruebas de seguimiento y revisiones periódicas. 

- RF-07: El sistema debe permitir a los médicos solicitar o prescribir pruebas diagnósticas con indicación clínica, justificación y nivel de prioridad (urgente, preferente, ordinario). 

- RF-08: El sistema debe permitir a los médicos prescribir pruebas de seguimiento con periodicidad y generar automáticamente la necesidad de nuevas citas. 

- RF-09: El sistema debe permitir a los médicos gestiona el estado de sus solicitudes y de las agendas de realización disponibles. 

- RF-10: El sistema debe permitir a los médicos consultar el estado de sus solicitudes y de las agendas de realización disponibles. 

- RF-11: El sistema debe permitir a los médicos crear informes e imágenes de sus pacientes. 

- RF-12: El sistema debe permitir a los médicos consultar informes e imágenes de sus pacientes. 

- RF-13: El sistema debe permitir a los médicos registrar la realización de la prueba y las incidencias. 

- RF-14: El sistema debe permitir a los médicos consultar estadísticas de sus solicitudes (tiempos de espera, uso de recursos, adherencia al seguimiento). 

- RF-15: El sistema debe permitir al personal administrativo dar de alta, modificar y dar de baja pacientes. 

- RF-16: El sistema debe permitir al personal administrativo modificar pacientes. 

- RF-17: El sistema debe permitir al personal dar de baja pacientes. 

- RF-18: El sistema debe permitir al personal administrativo asignar citas de las pruebas solicitadas por los médicos. 

- RF-18: El sistema debe permitir al personal administrativo reprogramar citas de las pruebas solicitadas por los médicos. 

- RF-18: El sistema debe permitir al personal administrativo cancelar citas de las pruebas solicitadas por los médicos. 

- RF-19: El sistema debe permitir al personal administrativo gestionar las agendas de los médicos para cada día. 

- RF-20: El sistema debe permitir al personal administrativo gestionar listas de espera, prioridades y huecos de agenda. 

- RF-21: El sistema debe permitir al personal administrativo gestionar prioridades. 

- RF-22: El sistema debe permitir al personal administrativo gestionar huecos de agenda. 

- RF-23: El sistema debe permitir al personal administrativo generar informes operativos sobre ocupación de agendas, tiempos de espera y cancelaciones. 

- RF-24: El sistema debe permitir a los administradores configurar parámetros del sistema (tipos de prueba, protocolos, horarios, políticas de citación y prioridades). 

- RF-25: El sistema debe permitir a los administradores gestionar roles y permisos. 

- RF-26: El sistema debe permitir a los administradores auditar actividades y accesos a datos clínicos. 

- RF-27: El sistema debe integrarse con otros sistemas hospitalarios (SSO, HCE, admisión, RIS/PACS). 

- RF-28: El sistema debe permitir a los administradores generar estadísticas globales y reportes de uso.  

- RNF-01: El sistema debe permitir administrar de manera eficiente las pruebas diagnósticas, las agendas de trabajo, los recursos técnicos y las actividades del servicio.  

- RNF-02: El sistema debe facilitar la interacción entre los distintos tipos de usuarios.  

- RNF-03: El sistema debe optimizar el uso de los recursos.  

- RNF-04: El sistema debe seguir una arquitectura cliente-servidor.  

- RNF-05: El sistema debe dar cabida a distintas aplicaciones cliente. 

 

# CASOS DE USO:  

## PACIENTE: 

Consultar cita. Prioridad: 1 

Confirmar cita (<<include>>). Prioridad: 2 

Solicitar cambio de cita (<<include>>). Prioridad: 2 

Cancelar cita (<<include>>). Prioridad: 2 

Notificar. Prioridad: 3 

Notificar cita. Prioridad: 3 

Notificar informe. Prioridad: 3 

Comunicar incidencia. Prioridad: 4 

Responder encuesta de satisfacción. Prioridad: 4 

## USUARIO DE HISTORIAL (hereda de Paciente) 

Consultar historial pruebas. Prioridad: 1 

Consultar prueba seguimiento periódica. Prioridad: 1 

## MÉDICO (hereda de Usuario de historial) 

Solicitar prueba. Prioridad: 1 

Solicitar prueba diagnóstica. Prioridad: 1 

Solicitar prueba de seguimiento con periódica. Prioridad: 1 

Consultar estado solicitudes y agenda. Prioridad: 3 

Gestionar estado solicitudes y agenda (<<include>> Consultar estado solicitudes y agenda). Prioridad: 3 

Crear archivo paciente. Prioridad: 1 

Crear informe. Prioridad: 1 

Crear imagen. Prioridad: 1 

Consultar archivo paciente. Prioridad: 2 

Consultar informe. Prioridad: 2 

Consultar imagen. Prioridad: 2 

Registrar realización prueba. Prioridad: 2 

Consultar estadísticas solicitudes. Prioridad: 4 

## PERSONAL ADMINISTRATIVO 

Dar alta paciente. Prioridad: 1 

Modificar paciente. Prioridad: 3 

Dar de baja paciente. Prioridad: 4 

Asignar cita solicitada. Prioridad: 1 

Reprogramar cita. Prioridad: 2 

Cancelar cita solicitada. Prioridad: 2 

Gestionar agenda médico. Prioridad: 3 

Gestionar lista de espera. Prioridad: 3 

Gestionar prioridades. Prioridad: 3 

Gestionar huecos de agenda. Prioridad: 4 

Generar informes. Prioridad: 4 

## ADMIN 

Configurar parámetros. Prioridad: 4 

Configurar roles y permisos. Prioridad: 4 

Auditar actividades y acceso a datos. Prioridad: 4 

Generar estadísticas. Prioridad: 4 


Iniciar sesión: 4

**Prioridad:** El orden de las iteraciones no es arbitrario. Lo marca la prioridad de cada caso de uso, en una escala del 1 al 4 en la que 1 es la máxima. Esta escala es una de las cuatro decisiones de diseño que el equipo tomó al arrancar el proyecto y que se describen en el apartado 4. Hay 39 casos de uso en total: 9 de prioridad 1, 8 de prioridad 2, 9 de prioridad 3 y 13 de prioridad 4.

## Diagrama de casos de uso

<img width="661" height="774" alt="Diagrama casos de uso" src="https://github.com/user-attachments/assets/c16f48f2-1a5a-49b0-a15b-1a8bfc6c30e1" />

Cabe recalcar que aquí un caso de uso representa a un grupo funcional ya que son 
prácticamente iguales los del cliente y los del servidor cada uno se desarrolla así: 

<img width="1722" height="869" alt="Desarrollo Caso de Uso" src="https://github.com/user-attachments/assets/01294e7a-5196-4fc8-90c2-0db2db0e1567" />

Un caso de uso que representa aun grupo funcional es en realidad dos casos de uso: 
El del cliente se relaciona con el servidor de nuestro sistema y el actor (Paciente, Médico, 
Personal Administrativo, Administrador). 
El del servidor se relaciona con un actor que representa cliente de nuestro sistema que 
le permite al actor interactuar con el sistema y con los actores de sistemas externos 
(SSO, HCE, RIS/PACS, Admisión).

# Calidad

Tras la gestión de calidad realizamos la segunda versión realizada de la planificación en la que se incluyen los casos de uso provenientes de los requisitos funcionales derivados de la gestión de calidad:
- RF-29: El sistema debe guardar localmente informes en caso de que no se puedan enviar al servidor.
- RF-30: El sistema debe guardar localmente imágenes en caso de que no se puedan enviar al servidor. 
De los que se obtienen los casos de uso: 
- CdU 37: Guardar informe local 
- CdU 38: Guardar imagen local

<img width="710" height="250" alt="Diagrama Calidad" src="https://github.com/user-attachments/assets/886da3bc-44ea-4b07-ae1d-cbdd8bdd918a" />

Son casos de uso exclusivos del cliente.

Además, el tiempo de esfuerzo estimado a las disciplinas RADIP de cada caso de uso 
se ha visto aumentado ya que hay que tener en cuenta más requisitos no funcionales 
relacionados con la calidad a la hora de desarrollar cada una de las diciplinas de un 
caso de uso. 
