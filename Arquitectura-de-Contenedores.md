La parte denominada como "cloud" (ya que reside e un servidor remoto) contiene una arquitectura de contenedores Docker que se compone de 3 partes:
- Un contenedor con la base de datos InfluxDB.
- Un contenedor con el servidor de Grafana.
- Un contenedor con la aplicación web MERN.

Dichos contenedores interactúan entre ellos de la siguiente forma:

      (envía datos)      (genera dashboard)
            |                   |
[Influx] <-----> [Grafana] <---------> [MERN web app]