# Run
Go to folder and use following commands to run client `./gradlew desktop:run` or server `./gradlew server:run`
Or generate distribution jars `./gradlew desktop:dist` `./gradlew server:dist`

## Server

If you want to run server in local machine and don't want to open ports, add following property to VM Options:

`-Dserver.useLocalhost=true`
