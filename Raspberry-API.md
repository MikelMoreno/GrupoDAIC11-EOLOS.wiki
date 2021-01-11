# Objetivo

El código desarrollado en este apartado cumple con 2 objetivos de la funcionalidad del proyecto:
1. Obtener la configuración actual de la raspberry.
2. Modificar la configuración actual de la raspberry. Concretamente el tiempo entre mediciones o sincronización con la nube, limite de Gas y HCHO antes de lanzar una señal encender la luz).

# parametros.json

Este archivo contiene los parámetros que la raspberry usará como referencia a la hora de realizar sus funciones. Los campos del mismo son:
- **TES**: Tiempo de espera para que la raspberry mande los datos recogidos a la base de datos InfluxDB
- **TEM**: Tiempo de espera entre las mediciones de la raspberry
- **MAXHCHO**: si el nivel de HCHO supera este valor se encenderá una luz en la raspberry.
- **MAXGAS**: si el nivel de gas supera este valor se encenderá una luz en la raspberry.

# Peticiones

Para ello se ha creado una API que realiza los apartados anteriores gestionando las siguientes peticiones

## GET

`/get` no incluye ningun `body`, el servidor lee los valores del archivo.json y los envia en una respuesta. 

## POST
`/edit` la peticion HTTP tedrá los nuevos parametros en el body. El formato será el siguiente:
```
{
 "TES":"valor",
 "TEM":"valor",
 "MAXGAS":"valor",
 "MAXHCHO":"valor"
}
```