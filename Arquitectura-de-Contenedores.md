La parte denominada como "cloud" (ya que reside e un servidor remoto) contiene una arquitectura de contenedores Docker que se compone de 3 partes:
- Un contenedor con la base de datos InfluxDB.
- Un contenedor con el servidor de Grafana.
- Un contenedor con la aplicación web MERN.

Dichos contenedores interactúan entre ellos de la siguiente forma:

``
[Influx] --(obtiene datos)--> [Grafana] --(genera dashboard)--> [MERN web app]
``

Además, el servidor REST que hay en la Raspberry está alojado en un contenedor de Docker con una imagen de Node.js.