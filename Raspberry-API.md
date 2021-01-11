# Objetivo

El código desarrollado en este apartado cumple con 2 objetivos de la funcionalidad del proyecto:
1. Obtener la configuración actual de la raspberry.
2. Modificar la configuración actual de la raspberry. Concretamente el tiempo entre mediciones o sincronización con la nube, limite de Gas y HCHO antes de lanzar una señal encender la luz).

# parametros.json

Este archivo contiene los parámetros que la raspberry usará como referencia a la hora de realizar sus funciones. Los campos del mismo son:
- **TES**: Tiempo de espera para que la raspberry mande los datos recogidos a la base de datos InfluxDB.
- **TEM**: Tiempo de espera entre las mediciones de la raspberry.
- **MAXHCHO**: si el nivel de HCHO supera este valor se encenderá una luz en la raspberry.
- **MAXGAS**: si el nivel de gas supera este valor se encenderá una luz en la raspberry.

# Peticiones
Para ello se ha creado una API que realiza los apartados anteriores gestionando las siguientes peticiones:

## GET
Las peticiones a la ruta`/get` no incluye ningún _body_, el servidor lee los valores del _parametros.json_ y los envía en una respuesta. 

## POST
Las peticiones a la ruta `/edit` tendrán los nuevos parámetros en el `body`. El formato será el siguiente:
```
{
 "TES":"valor",
 "TEM":"valor",
 "MAXGAS":"valor",
 "MAXHCHO":"valor"
}
```