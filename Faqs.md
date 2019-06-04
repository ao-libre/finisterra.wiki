# ¿Cómo hago una "variable" global donde puedo obtener un valor json de cualquier parte del código?
A las variables "globales" las solemos evitar.
En este caso, manejamos sistemas, cada sistema conoce el "world" que contiene todos los sistemas.
Puedes obtener dichos datos , haciendo
` Dato config = world.getSystem(ClaseQueQuieroObtener.class)` en la clase Server en el método initWorld
