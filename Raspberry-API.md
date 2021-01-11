# Objetivo

El código desarrollado en este apartado cumple con 2 objetivos de la funcionalidad del proyecto:
1. Obtener la configuracion actual de la raspberry.
2. Modificar la configuracion actual de la raspberry. Concretamente el tiempo entre mediciones o sincronizacion con la nube, limite de Gas y HCHO antes de lanzar una señal erncender la luz).

#Peticiones
Para ello se ha creado una API que realiza los apartados anteriores gestionando las siguientes peticiones

##GET
`/get/edit` no incluye ningun `body`, el servidor lee los valores del archivo.json y los envia en una respuesta. 

Los campos enviados son:
- TES: Tiempo de espera para que la raspberry mande los datos recogidos a la base de datos InfluxDB
- TEM: Tiempo de espera entre las mediciones de la raspberry
- MAXHCHO: si el nivel de HCHO supera este valor se encenderá una luz en la raspberry.
- MAXGAS: si el nivel de gas supera este valor se encenderá una luz en la raspberry.