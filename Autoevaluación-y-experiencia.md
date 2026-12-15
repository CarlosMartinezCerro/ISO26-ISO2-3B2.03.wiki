# Autoevaluación grupal

**Nota esperada:** 8 

**Justificación:** En los casos de uso se cumple la trazabilidad:
Por ejemplo el caso de uso: 36 gestionar estadísticas

En su [issue](#179) vemos que se indica `CU 36 · RF 28 · Fase Construcción · Iteración 6`
Podemos llevar la traza hasta su requisito funcional ya que nos indica el RF 28 que está especificado en los [Requisitos y casos de uso](Requisitos-y-casos-de-uso) y vemos que es `RF-28: El sistema debe permitir a los administradores generar estadísticas globales y reportes de uso.`

En la issue vemos el estado del proyecto con los checkboxes podemos ver qué disciplinas RADIP y qué criterios de aceptación han sido completados. Vemos también quién lo ha realizado porque está asignado, que es coincide con lo que indica la [Planificacion](Planificacion). También coincide con la planificación la Fase e Iteración en la que se desarrolla el caso de uso. Cada issue tiene dos subissues pues el grupo funcional se divide en los casos de uso para el módulo [cliente](#185) y [servidor](#184).

La documentación de las disciplinas RADIP nos la encontramos en [Implementación por caso de uso](Implementación-por-caso-de-uso#cdu36--generar-estadisticas-rf-28). Desde el índice vemos que está en la iteración donde se desarrolla en la sección del propio caso de uso. También vemos el [Informe de las pruebas](Informes-de-prueba#CdU36). El informe de prueba te lleva a la implemetnación del caso de uso mendiante un link.

La rama la podemos identificar ya que tiene el nombre `feature/CU36-generar-estadisticas`, es decir que hace referencia al caso de uso que la desarrolla. Además en la [pull request](#189) de la rama a develop se explica que se hace y que caso de uso se implementa, ya que se indica los subissues que cierra la pull request y tiene un enlace hasta ellos.

En el [desarrollo de iteraciones](Planificacion#1-desarrollo-iteraciones) de la planificación podemos ver que el CU36 se desarrolla en la iteración 6 y que las funcionalidades de las iteraciones 5, 6 y 7 se agrupan en la [Release 1.0.0]().

Además, de la trazabilidad se puede ver en todo momento en qué momento del desarrollo estamos por la planificación y el tablero con las issues pendientes, las que se están desarrollando y las ya termiandas. Además de que en cada subissue está con cehckboxes específicado que parte de las disciplinas RADIP y qué criterios de acerptación han sido completados.

Sin embargo, el trabajo no es perfecto pues hemos tenido errores en las primeras iteraciones definidos en [Errores](Errores), aunque al final nos hemos podido adaptar y seguir más fielmente la metodología PUD.

# Evaluación individual
## Carlos
**Nota esperada** 8
He aprendido que es fundamental para que un proyecto colaborativo salga adelante, hay que comunicarse entre nosotros para establecer objetivos, técnicas y fechas de entrega claras. Ya que en la primera iteración el trabajo fue un poco caótico ya que a pesar de haber hecho reuniones nos encontramos problemas que su solución tenía que haber sido discutida por el equipo. Lo que nos forzaba a parar o implementar una solución que en la mayoría de los casos había que refactorizar porque más tarde al reunirnos se acordó hacer otra cosa.

## Alejandro
**Nota esperada** 7'5

He desarrollado los casos de uso CdU2, CdU4, CdU17, CdU23, CdU32, CdU34 y CdU40, siguiendo para cada uno el mismo ciclo: issue y subissues, rama `feature/`, disciplinas RADIP, diseño de pruebas con las técnicas de T.4, pull request a develop y documentación en la wiki (implementación, informe de pruebas, imputaciones y decisiones).

Lo que más he aprendido es a trabajar con Git en un equipo grande. Al principio cometí errores como crear una rama a partir de un develop desactualizado o subir un commit sin haber guardado el cambio de versión del `pom.xml`. Más adelante tuve que resolver conflictos al integrar mis ramas, porque otros compañeros habían cambiado los mismos ficheros (`Servidor.java`, `DECISIONS.md`, los `pom.xml`) o habían usado el mismo número de decisión. De ahí he sacado que hay que actualizar develop antes de empezar, integrar cuanto antes y avisar al grupo de los cambios que afectan a ficheros compartidos.

También he aprendido a diseñar las pruebas de forma sistemática (clases de equivalencia, valores límite, pairwise con PICT, MC/DC) en lugar de probar solo los casos que se me ocurrían. Gracias a eso encontré fallos que no habría visto, como el de la ventana de roles del CdU34.


## Lucas
**Nota esperada** 8

Al principio me costó bastante entender cómo funcionaba lo de las ramas y las pull request, y en las primeras iteraciones hice cosas mal, como subir el pom.xml cambiado sin querer. Con el tiempo lo fui entendiendo y en las últimas iteraciones (CdU28, CdU8, CdU31 y CdU37) ya seguía siempre el mismo orden: issues, rama desde develop actualizado, pruebas, pull request y luego la wiki.

Lo que más he aprendido es que en un proyecto así hay que hablar mucho con el equipo. Varias veces me encontré con conflictos al integrar mi rama o con que otro compañero había usado el mismo número de decisión o de versión que yo, y todo eso se habría evitado avisando antes al grupo de lo que iba a tocar cada uno. Cuando empezamos a comunicarnos mejor el trabajo fue mucho más fácil.

## David
**Nota esperada** 8
Este trabajo me ha enseñado lo primero a usar git, ya que era un herramienta que aunque ya había intentado utilizar antes siempre había desistido por no saber manejar conflictos y no saber utilizar correctamente las ramas y herramientas de subida, y por supuesto no sabía ni de la existencia de una pull request, lo que llevaba a perdidas de código y que prefiriera trabajar con compañeros pasando comprimidos del trabajo en lugar de poder trabajar simultaneamente. Así que aunque no ha sido fácil aprender he descubierto una nueva manera muy eficiente de trabajar. 

También he aprendido lo importante que es planificar un trabajo grande correctamente y con tiempo, ya que fuimos atrasando la planificación y le restamos importancia a cumplirla en plazo y luego se nos ha complicado mucho acabar el trabajo y darle la vuelta a tanto trabajo atrasado.


# Evaluación asignatura
- Positivo: El proyecto nos ha ayudado mucho a entender cómo trabajar en entornos de proyectos colaborativos de una manera que consideramos más realista a cómo realizabamos los trabajos en grupo de otras asignaturas. Hacer el proyecto nosotros nos ha ayudado a aprender cometiendo los errores, detectándolos y solucionándolos más que lo que habríamos aprendido simplemente entendiendo lo dado en las prácticas.
- Negativo: La fecha de entrega es justo la semana de los exámenes y al no haber parón de clases antes del examen nos es más complicado. Preferíamos que la entrega hubiese sido o después de las vacaciones de navidad o en navidad. Ya que aunque el proyecto lo hemos ido desarrollando a lo largo del curso hay detalles que hemos tenido que retocar antes de la entrega lo que nos consume tiempo.

# Consejos
No cometer los mismos [errores](Errores) que nosotros. Además, intentar empezar con el proyecto la antes posible. Ya que es muy probable que cometáis fallos. De esta manera los podréis detectar antes y corregirlos con tiempo, ya que tuvimos que hacer una replanificación y dedicarnos durante una semana sólo a este proyecto para llegar a la entrega.

## Roberto
**Nota esperada** 8

He desarrollado los casos de uso CdU22, CdU13, CdU26, CdU14, CdU30, CdU33 y CdU39, y en la parte de testing he implementado con Alejandro los tests en JUnit del Problema 1. En todos he seguido el mismo orden: issue y subissues, rama desde develop actualizado, implementación por fases, diseño de pruebas con T.4, pull request y luego la wiki (implementación, informe de pruebas, imputaciones y decisión).

Lo que más me ha costado ha sido integrar mi trabajo con el de los demás. Varias veces, al traerme develop, me encontré con conflictos en ficheros que tocábamos todos, como `AplicacionCliente.java`, `DECISIONS.md` o los `pom.xml`. En el CdU39, por ejemplo, había cogido la decisión D-028 y la versión 0.36.0, y cuando integré ya estaban usadas por otros compañeros, así que tuve que cambiarlas y resolver el conflicto sin tocar lo que habían escrito ellos. De ahí he aprendido que hay que actualizar develop antes de empezar y antes de abrir la pull request, y mirar qué números están libres antes de ponerlos.

También he aprendido a usar el agente de IA con control: dividir el trabajo en fases, revisar lo que hacía en cada una antes de pasar a la siguiente y no dejarle tocar los `pom.xml` ni las decisiones. Y diseñar las pruebas de forma sistemática me ha servido para encontrar fallos reales que no habría visto probando a mano, como que en el CdU30 dos operaciones a la vez podían dejar una solicitud citada otra vez como pendiente, o que en el CdU39 la fecha 31/04 se convertía sin avisar en 30/04.

### Ana
**Nota esperada:** 8

He aprendido lo importante que es organizarse bien con Git cuando varias personas trabajan a la vez sobre el mismo proyecto. Al principio me costaba: trabajaba en la carpeta equivocada o, mientras yo acababa mi caso de uso, mis compañeros actualizaban develop y tenía que mezclar cambios y volver a probarlo todo. Con las iteraciones me acostumbré a crear siempre la rama desde el develop actualizado, pasar las pruebas antes de subir nada e integrar mediante pull requests. Así dejamos de pisarnos el trabajo. También me he dado cuenta de que hacer buenas pruebas desde el principio ahorra mucho tiempo, porque los fallos aparecen antes de llegar a develop y no cuando ya los está usando otro compañero.