La parte denominada como "cloud" (ya que reside e un servidor remoto) contiene una arquitectura de contenedores Docker que se compone de 3 partes:
- Un contenedor con la base de datos [InfluxDB](https://www.influxdata.com/).
- Un contenedor con el servidor de [Grafana](https://grafana.com/).
- Un contenedor con la aplicación web MERN.

Dichos contenedores interactúan entre ellos de la siguiente forma:

``
[Influx] --(obtiene datos)--> [Grafana] --(genera dashboard)--> [MERN web app]
``

Además, el servidor REST que hay en la Raspberry está alojado en un contenedor de Docker con una imagen de Node.js.

## Puesta en marcha de contenedores en la nube
Suponiendo que el servidor en la nube es un VPS al que podemos conectarnos vía SSH, tendremos que asegurarnos de que nos podemos conectar a él vía SSH. Una vez conectados, instalaremos Docker engine y Docker-compose. 

Copiaremos allí la carpeta _/backend_ y el fichero _/docker-compose.yml_ de este repositorio, nos situamos en dicho directorio (en el que estén _backend_ y _docker-compose.tml_) y lanzaremos los siguientes comandos:
1. `docker run -p 8086:8086 -v /influxdata:/var/lib/influxdb --name influx -d --restart unless-stopped influxdb`
2. `docker run -d --user $(id -u)  --volume "/grafanadata/data:/var/lib/grafana" -e GF_SECURITY_ALLOW_EMBEDDING=true -e GF_AUTH_ANONYMOUS_ENABLED=true  -p 3000:3000 --name grafana grafana/grafana`
3. `docker-compose up -d`