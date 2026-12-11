He corregido los espacios faltantes y algunos signos de puntuación menores para que el documento sea legible. Aquí tienes el texto corregido:

# Plan de Gestión de Calidad

## 1. Introducción

Este documento establece el Plan de Gestión de Calidad para el Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM. Su objetivo principal es definir las medidas, métricas y criterios necesarios para garantizar que el sistema cumpla tanto con los requisitos funcionales como con las características de calidad fundamentales en un entorno sanitario (disponibilidad, fiabilidad y mantenibilidad).

El plan sirve de guía al equipo de desarrollo bajo la metodología del Proceso Unificado de Desarrollo (PUD), asegurando el control sobre el diseño arquitectónico, la trazabilidad de requisitos y la calidad del código, especialmente al hacer uso de herramientas de asistencia por IA (Spec-Driven Development / AI4SE).

### 1.1. Referencias

- Norma ISO/IEC 25010: Modelo de calidad para la evaluación del software (características y subcaracterísticas de calidad).
- Enunciado del Proyecto de Curso (2026/2027): Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM, ESI-UCLM.
- Proceso Unificado de Desarrollo (PUD): Marco metodológico iterativo, incremental y dirigido por casos de uso.
- Estándares del sector sanitario: DICOM (gestión de imagen médica), HL7 y FHIR (intercambio de datos e interoperabilidad).
- Semantic Versioning (SemVer 2.0.0): Estándar empleado para la gestión de versiones de componentes.

## 2. Características de calidad

Vamos a tratar las características que hemos considerado más importantes para el sistema de gestión de SESCAM que vamos a desarrollar.

## 2.1. Adecuación funcional

### 2.1.1. Definición

Es el grado en el que el sistema proporciona funciones que satisfacen las necesidades implícitas o establecidas bajo ciertas condiciones de uso.

Implica:

- Completitud funcional: Grado con el que un conjunto de funciones cubre todas las tareas específicas y los objetivos de los usuarios.
- Corrección funcional: Grado en que un producto o sistema proporciona resultados correctos con el grado de precisión necesario.
- Adecuación funcional: Grado con el que las funciones facilitan el cumplimiento de una tarea específica y objetivos.

### 2.1.2. Justificación

Lo consideramos importante para el proyecto debido a que es fundamental que el sistema dé soporte a todas las funcionalidades necesarias para que el hospital continúe funcionando correctamente una vez desplegado el sistema. Si, por el contrario, una necesidad queda desatendida total o parcialmente, el sistema, en vez de agilizar y mejorar los procesos del hospital, los estaría ralentizando o incluso impidiéndolos totalmente. Esto podría poner en juego la salud de pacientes; por lo tanto, es crítico.

## 2.2. Fiabilidad

### 2.2.1. Definición

Grado con el que un sistema, producto o componente desarrolla funciones especificadas bajo condiciones específicas para un periodo de tiempo específico.

Implica:

- Madurez: Grado con el que un sistema, producto o componente satisface las necesidades para las que fue diseñado con fiabilidad bajo operación normal.
- Disponibilidad: Grado con el que un sistema, producto o componente es operacional y accesible cuando se requiere su uso.
- Tolerancia a fallos: Grado con el que un sistema, producto o componente opera como se preveía a pesar de la presencia de fallos de hardware o software.
- Recuperabilidad: Grado con el que, en caso de una interrupción o fallo, un producto o sistema puede recuperar los datos directamente afectados y restablecer el estado deseado del sistema.

### 2.2.2. Justificación

La fiabilidad es una característica de calidad importante para nuestro proyecto, ya que trata con datos relacionados con temas de la salud de los pacientes. Por lo tanto, es crítico que exista garantía (siempre que sea posible) de que las operaciones que se realizan con estos datos se ejecuten correctamente independientemente de la situación en la que se encuentre el sistema. Además, es fundamental que esté disponible cuando los usuarios finales necesiten usarlo.

Si no, alguien enfermo puede que no pudiese pedir cita o, debido a un fallo en el sistema, puede que alguien tuviese que repetir una radiografía recibiendo radiación no necesaria.

## 2.3. Mantenibilidad

### 2.3.1. Definición

Grado de efectividad y eficiencia con el que un producto puede ser modificado por los mantenedores.

Implica:

- Modularidad: Grado con el que un sistema o programa de ordenador está compuesto de componentes discretos de tal forma que un cambio a uno de esos componentes tiene un impacto mínimo sobre los otros componentes.
- Reusabilidad: Grado con el que un activo (valor) puede ser usado en más de un sistema o para componer otros activos (valores).
- Capacidad para ser analizado: Grado de eficiencia y efectividad con el que es posible valorar el impacto de un producto o sistema de cambio intencionado a una o más de sus partes, o para diagnosticar un producto de sus deficiencias o causas de fallos, o para identificar posibles partes para ser modificadas.
- Capacidad para ser modificado: Grado con el que un producto o sistema puede ser eficiente y efectivamente modificado sin introducir defectos o degradar la calidad actual del sistema.
- Capacidad para ser probado: Grado de eficiencia y efectividad con el que se pueden establecer criterios de pruebas para un sistema, producto o componente y que se pueden ejecutar los tests para comprobar si se satisfacen o no dichos criterios.

### 2.3.2. Justificación

Hemos calificado la mantenibilidad como una característica de calidad importante ya que estamos desarrollando la primera versión del producto y lo más probable es que tras integrarla en el hospital se encuentre algún fallo o el cliente nos solicite nuevas funcionalidades o algún cambio. Por lo tanto, es fundamental que en el futuro podamos analizar y detectar qué componentes hemos de cambiar para incluir o cambiar una funcionalidad, detectar qué componente falla y modificar un componente del sistema sin que otros dejen de funcionar.

Además, en el enunciado del problema se hace énfasis en desarrollar el sistema teniendo muy presente la mantenibilidad.

## 3. Aseguramiento de calidad

### 3.1. Adecuación funcional

Para prevenir que alguna necesidad del cliente acordada no sea cubierta por alguna función del sistema, existirá trazabilidad entre requisitos funcionales, los casos de uso y la iteración en la que se desarrollan. Representaremos estas relaciones en una tabla. Además, habrá trazabilidad entre un caso de uso, que será una issue en GitHub, y los diagramas y el código correspondientes.

Representaremos estas relaciones haciendo que los diagramas y los commits y pull request del código hagan alusión al identificador de la issue.

De esta manera nos aseguramos de que no quede ningún requisito funcional sin desarrollar.

Otra medida de aceptación es que un caso de uso, una issue en GitHub, no se considerará hecha hasta que no se cumplan sus criterios de aceptación.

### 3.2. Fiabilidad

Para prevenir fallos al desarrollar un caso de uso se deberá tener en cuenta posibles escenarios de error como que un mensaje no llegue al servidor. Se deberán gestionar las excepciones de manera adecuada teniendo en cuenta la gravedad de las consecuencias de cada fallo. Esto se deberá tener en cuenta en todo el desarrollo de las 5 disciplinas RADIP.

### 3.3. Mantenibilidad

Para prevenir problemas de mantenibilidad se seguirán los principios SOLID y se llevará a cabo un diseño centrado en interfaces. Se seguirá el patrón de arquitectura MVC. Con el objetivo de desarrollar un sistema con bajo acoplamiento y alta cohesión con buena reusabilidad y modificabilidad. Se respetará GitFlow para poder detectar fácilmente dónde se han realizado cambios si existe algún error con alguna funcionalidad.

## 4. Control de calidad

### 4.1. Adecuación funcional

Se realizarán tests unitarios para comprobar que el sistema proporciona los resultados correctos. Así controlamos que el sistema tenga corrección funcional.

No se podrá considerar completado un Caso de Uso si no pasa los tests además de que cumpla con los criterios de aceptación definidos.

- Métrica: % de cobertura de los tests. El sistema deberá pasar todos los tests y tener una cobertura del 70%.

Para controlar la completitud funcional al final del desarrollo el sistema debe dar soporte a todos los requisitos funcionales. Es esencial que cumplamos con la trazabilidad como hemos dicho previamente para poder controlar si un requisito funcional tiene implementación o no.

- Métrica: nº casos de uso desarrollados / nº casos de uso planificados. Al final del proyecto deberá ser del 100%.

### 4.2. Fiabilidad

El sistema debe controlar los fallos de tal manera que ningún informe ni imagen se pierda si el cliente no puede conectarse al servidor por algún fallo. Así controlamos la tolerancia a fallos.

- Métrica: nº documentos perdidos / nº pruebas de error del servidor. Debemos tener al menos un 70% de éxito al no perder archivos.

### 4.3. Mantenibilidad

Se respetará GitFlow y antes de añadir código a la rama main o develop, este deberá ser analizado por otro compañero. Para ello se realizará una pull request que debe ser aceptada por otro compañero antes de realizarse. Para poder aprobar el código este debe respetar los principios SOLID y el patrón MVC, ser legible y entendible, cumplir con Semantic Versioning y permitir su trazabilidad. Si el código no cumple con alguno de estos requisitos no será aprobada la pull request y se deberán solucionar los errores.

Se usarán analizadores estáticos de código duplicado para evitar este problema y así mejorar la mantenibilidad del código.

- Métrica: % código duplicado. No debe ser mayor al 30%.

## 5. Mejora de calidad

Durante el desarrollo del proyecto se llevará un ciclo de mejora continua. Se realizan reuniones cada semana donde se analiza lo hecho hasta el momento y se planifica lo que se hará. Esta planificación, en un principio, es seguir este plan de gestión de calidad y además aplicar un Spec-Driven Development con el objetivo de agilizar el desarrollo utilizando la IA. Tras planificar actuaremos, que será ir desarrollando el proyecto.

Al realizar reuniones se comprueba que la manera en la que se está desarrollando el proyecto no afecte negativamente a su calidad. Por ejemplo, que no se dispare la métrica de código duplicado, que se cumplan los principios SOLID, que no se den por terminados casos de uso que no terminan de cumplir con todos los criterios de aceptación y el resto de las medidas definidas en este documento. En caso de detectar problemas se actuará tomando acciones correctivas para solucionar el fallo de calidad. Y además se definirán acciones preventivas que aseguren que en el futuro no se vuelvan a cometer los mismos errores. Y se repetirá el ciclo.

## 6. Requisitos derivados

### 6.1. Requisitos funcionales

- RF-29: El sistema debe guardar localmente informes en caso de que no se puedan enviar al servidor.
- RF-30: El sistema debe guardar localmente imágenes en caso de que no se puedan enviar al servidor.

Ambos derivan de la fiabilidad del sistema, concretamente de tolerancia a fallos.

### 6.2. Requisitos no funcionales

- RNF-06: El sistema debe tener un 70% de cobertura en sus tests unitarios.
- RNF-07: El sistema debe implementar un 100% de los casos de uso planificados al final del desarrollo.
- RNF-08: El sistema debe pasar los tests devolviendo con un 100% de precisión las respuestas esperadas.
- RNF-09: El sistema gestionará posibles errores y fallos.
- RNF-10: El sistema debe tener menos de un 30% de código duplicado.
- RNF-11: El sistema debe ser desarrollado con diseño orientado a interfaces.
- RNF-12: El sistema debe cumplir los principios SOLID.

## 7. Cambios en la planificación

Una vez obtenidos los requisitos no funcionales sobre calidad, debemos incluir todos estos requisitos no funcionales cuando implementamos y realizamos las pruebas. Esto se va a ver reflejado en un aumento global en las horas de implementación y testing.