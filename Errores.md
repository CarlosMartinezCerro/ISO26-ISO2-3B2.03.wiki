# Versionado
En la iteración 1 y parte de la 2 tuvimos problemas a la hora de realizar el versionado por dos motivos principales:
- Actualizabamos la versión teniendo en cuenta sólo la rama develop y no las pull request activas de otros compañeros. Por lo tanto, aunque actulizabamos la versión no se veía reflejado en develop una subida del minor por cada funcionalidad, porque cuando ibamos aceptando las pull request pendientes sólo hacia cambiar la versión la primera y el resto sobreescribian esa misma versión.
- Actualizabamos el minor del pom padre también al desarrollar una funcionalidad, no solo el de los módulos cliente y servidor. Más tarde, entendimos que el padre sólo se actualizaba al hacer una release.
**Solución**