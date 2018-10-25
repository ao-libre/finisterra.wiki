# Como instalar JDK en windows?

## Descargar e instalar:
1. Ir a https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html o la pagina de downloads de java.
2. Click en Accept License Agreement (o similar en español) dentro la seccion "Java SE Development Kit 8u191"
3. Luego descargar la correspondiente version de Windows. (x64 o x86)
4. Ejecutar exe para comenzar la instalación: Guardar ubicación para usar luego.
 
## Actualizar variable de entorno PATH (agregar la ubicación de la jdk):
Desde command line:
1. Inicio
2. Ejecutar > cmd.exe
3. Ejecutar comando con la ubicacion, por ejemplo: `set PATH=%PATH%;C:\Program Files\Java\jdk1.8.0_191\bin` 

Desde la interfaz grafica:
1. Inicio, Panel de control, Sistemas.
2. Ir a configuración avanzada, luego a Variables de Entorono.
3. Agregar la ubicación de la instalación de la JDK (carpeta bin) a la variable PATH, de forma que quede algo como:
> 'C:\WINDOWS\system32;C:\WINDOWS;C:\Program Files\Java\jdk1.8.0_191\bin'