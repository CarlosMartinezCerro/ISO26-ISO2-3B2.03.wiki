# Versionado
En la iteración 1 y parte de la 2 tuvimos problemas a la hora de realizar el versionado por dos motivos principales:
- Actualizabamos la versión teniendo en cuenta sólo la rama develop y no las pull request activas de otros compañeros. Por lo tanto, aunque actulizabamos la versión no se veía reflejado en develop una subida del minor por cada funcionalidad, porque cuando ibamos aceptando las pull request pendientes sólo hacia cambiar la versión la primera y el resto sobreescribian esa misma versión.
- Actualizabamos el minor del pom padre también al desarrollar una funcionalidad, no solo el de los módulos cliente y servidor. Más tarde, entendimos que el padre sólo se actualizaba al hacer una release.

**Solución**
Tras finalizar la iteración 2 hicimos la Release 0.1.0, y asignamos a los dos modulos la versión v0.12.0 ya que sería la que deberían tener tras desarrollar 12 funcionalidades. Esto lo tomamos como punto de partida para a partir de ahora hacer el versionado correctamente.
Nos empezamos a fijar no sólo en devlop sino en las pull request activas antes de actualizar la versión. Actualizabamos la versión tomando como base la mayor versión de las pull request activas. Además antes de hacer una pull request revisabamos y mergeabamos las activas su teniamos tiempo y era posible porque no había conflictos.

# Testing
Los tests de las dos primeras iteraciones no los realizamos correctamente. Ya que estaban sin la documentación necesaria y además algunos no seguían las técnicas dadas en teoría. Simplemente probaban la funcionalidad pero no de una manera metodológica.

**Solución**
Decidimos refactorizar la suite de tests de las iteraciones 1 y 2. Lo hicimos de tal manera que antes de implementar el test tuviesemos los casos de prueba documentados en docs/ del proyecto. Además, usamos todos los mismos criterios para realizarlos apoyandonos en el tema 4 de la teoría. Decidimos, tener cobertura pairwise (eachuse si sólo hay un parámetro o consideramos que no es necesario pairwise), cobertura de decisiones y MC/DC.

# Documentación en GitHub
Al principio trabajabamos con mucha documentación en local o en documentos compartidos por un grupo de MicrosoftTeams. Los requisitos, análisis y diseño los teníamos en documentos txt locales para que nuestra IA los pudiese implementar. Además la planificación, el plan de gestión de calidad y el plan de gestión de configuración. Pensabamos al finalizar la mayoría de las implementaciones ir actualizando la wiki. Sin embargo, cuando había casos de uso que se relacionaban con otros anteriormente implementados nos era más difícil analizar el problema. Ya que si lo había desarrollado otro no teníamos la documentación o había que pedirla y esperar a que te la envíen. Además, la profesora de prácticas nos dijo que teníamos que tener los documentos de la planificación, calidad y configuración en la wiki.

**Solución**
Ir actualizando la wiki con lo que fuesemos haciendo más a menudo. Tuvimos que pasar a la wiki todo lo que teníamos en local, ya además para considerar un caso de uso finalizado consideramos que tenía que setar subida a la wiki su documentación de las disciplinas RADIP en [Implementación por caso de uso](Implementación-por-Caso-de-Uso) y los [Informes de pruebas](Informes-de-Prueba)

# Replanificación
Debido a motivos personales nos atrasamos en la planificación lo cuál se sumo a que detectamos todos los errores anteriores y debíamos solucionarlos.

**Solución**
Realizamos una replanificación con menos días para cada iteración que la planificación inicial. Para solucionar la falta de días nos comprometimos a sólo dedicarnos a realizar el proyecto hasta ponernos al día con la planificación inicial. Además antes de ello tuvimos que refactorizar el proyecto para solucionar todos los errores anteriores.