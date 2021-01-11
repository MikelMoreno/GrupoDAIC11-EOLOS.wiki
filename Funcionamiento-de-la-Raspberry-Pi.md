La Raspberry Pi cuenta con un servicio que se ejecuta al arrancar el dispositivo, que lanza un script de Python. Dicho script pasa por las siguientes fases:

1. Apaga los leds, tanto el blanco como el rojo, en caso de que estén encendidos
2. Crea, utilizando [Ngrok](https://ngrok.com/), un túnel HTTP al puerto 8081, obteniendo la URL pública correspondiente haciendo uso de la API REST que expone el propio Ngrok en el dispositivo.
3. Intenta dar a conocer la nueva URL pública del túnel al servidor en la nube. Para ello, realiza varios intentos (actualmente está configurado para que se realicen un máximo de cinco intentos).
4. Se leen los parámetros del dispositivo (a partir del fichero *parametros.json* explicado en la sección de la API de la Raspberry). 
5. Comienza la lectura de los sensores, cuyos valores se irán añadiendo al final del fichero */mediciones/room_data.csv*.
6. Tras cada medición, se comprobará que los valores leídos no sobrepasan los máximos establecidos por el usuario. En caso de que haya algún máximo que se supere, el led rojo se encenderá. En caso contrario, se apagará.
7. Cuando haya llegado el momento de sincronizar con la nube, se intentará enviar el contenido del fichero */mediciones/room_data.csv* a la base de datos influx, en el servidor, haciendo uso del cliente Influx para Python. Si lo consigue, vaciará el contenido de dicho fichero.
8. Además, cada vez que se sincronice con la nube, en caso de que no se haya conseguido notificar la URL del túnel HTTP, se volverá a intentar tras la sincronización con la nube, hasta que se consiga notificarla satisfactoriamente.

Además de todo esto, de forma paralela, se lanzará un contenedor Docker con el servidor REST que permite consultar y modificar los parámetros de la Raspberry (el contenedor está configurado para que se reinicie siempre que no se esté ejecutando, de tal forma que su ejecución comenzará de forma totalmente autónoma).

Prerrequisitos:
- Tener _ngrok_ instalado
- Tener Docker engine y docker-compose instalados
- Tener Python 3 instalado