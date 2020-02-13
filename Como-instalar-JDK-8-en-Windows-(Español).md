# Como instalar JDK en windows?

## Descargar e instalar:
1. [Descargá el JDK](https://www.oracle.com/java/technologies/javase-jdk13-downloads.html)
2. Ejecutar el .exe para comenzar la instalación: Guardar ubicación para usar luego.

## Crear/Actualizar variable de entorno JAVA_HOME (algunos IDE o plugins de Gradle lo piden):
Desde command line:
1. Inicio
2. Ejecutar > cmd.exe
3. Ejecutar comando con la ubicacion, por ejemplo: `set JAVA_HOME=C:\Program Files\Java\jdk-13.0.2`
> NOTA: Deben poner la ubicación del JDK **SIN EL `\bin`**

Desde la interfaz grafica:
1. Inicio -> Panel de control -> Sistema -> Configuración Avanzada -> Variables de Entorno
2. Agregar la ubicación de la instalación de la JDK (carpeta bin) a la variable PATH, de forma que quede algo como:
> 'C:\WINDOWS\system32;C:\WINDOWS;C:\Program Files\Java\jdk-13.0.2\bin'

## Actualizar variable de entorno PATH (agregar la ubicación de la jdk):
Desde command line:
1. Inicio
2. Ejecutar > cmd.exe
3. Ejecutar comando con la ubicacion, por ejemplo: `set PATH=%PATH%;C:\Program Files\Java\jdk-13.0.2\bin` 

Desde la interfaz grafica:
1. Inicio, Panel de control, Sistemas.
2. Ir a configuración avanzada, luego a Variables de Entorono.
3. Agregar la ubicación de la instalación de la JDK (carpeta bin) a la variable PATH, de forma que quede algo como: ';C:\Program Files\Java\jdk-13.0.2\bin'

> **NOTA: Todas las ubicaciones de la variable de entorno PATH estan separadas con `;`**