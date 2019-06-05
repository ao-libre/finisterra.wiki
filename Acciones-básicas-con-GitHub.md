# Actualizar el repositorio sin necesidad de clonar
**IMPORTANTE:** Solo válido para repositorios locales de testeos, en el caso que hayas hecho una modificación de código, podría perderse.

Más de uno somos los que estamos empezando a familiarizarnos con GitHub. Comúnmente sin conocer los comandos deberíamos volver a descargar el repositorio completo (alrededor de 500mb) y así probar las actualizaciones. 
Para acelerar el proceso y solo descargar las modificaciones recientes usamos el siguiente comando desde consola:
`git pull origin master`

# Revertir un cambio (commit)
Es posible que cuando realices una actualización con `git pull origin master` la nueva versión tenga fallos. Si esta versión esta entorpeciendo tu tarea de testeo o desarrollo, puede volver atrás los últimos cambios haciendo:`git checkout NroDeCommit`, donde NroDeCommit es un valor que lo puedes encontrar en https://github.com/ao-libre/ao-java/commits/master entrando al commit en cuestión en la parte derecha del encabezado encontrarás el identificador `commit 9f3b38f003f253621eb4372a496b28bb7f7f7c65`
