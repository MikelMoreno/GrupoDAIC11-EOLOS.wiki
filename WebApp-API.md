El servidor en la nube cuenta con una aplicación web (desarrollada utilizando el stack MERN), que sirve tanto para servir el _frontend_ estático que los usuarios finales cargarán desde su navegador web, como para hacer proporcionar _endpoints_ REST que permitan la interacción con el sistema de forma programática. El _frontend_, desarrollando utilizando React.js, hace uso de esta API REST para proveerse de la información que debe visualizar.

Por su parte, el _backend_, desarrollado utilizando MongoDB como SGDB y el _framework_ Express.js (ejecutándose en node.js), hace uso del siguiente esquema para gestionar sus peticiones entrantes:

- **/api**
  - **/device/create** :arrow_right: permite crear un nuevo dispositivo. Actualmente no está implementado en el _frontend_, ya que, para poder utilizar un dispositivo, se requiere de una Raspberry Pi adicional configurada correctamente y con los sensores correspondientes. En un entorno de producción real, habría que idear una manera de añadir dispositivos de forma dinámica.
    - **Método**: POST
    - **Recibe**: un objeto _device_ con los detalles del dispositivo a crear. El formato de dicho objeto debe corresponderse con la definición del modelo Device que utiliza Mongoose (ODM para MongoDB en Node.js) para interactuar con la base de datos.
    - **Devuelve**: un objeto _user_ con el usuario actualizado, incluido el dispositivo nuevo creado. En caso de haber algún error (por ejemplo, identificador de dispositivo ya en uso), se devolverá un objeto _error_ con un mensaje explicativo del mismo en su interior.
  - **/device/update/room** :arrow_right: permite actualizar el objeto _room_ asociado a un dispositivo concreto. Ya que los datos correspondientes al habitáculo en el que se encuentra el dispositivo se almacenan únicamente en la base de datos Mongo, basta con actualizar el contenido de esta para que los cambios se vean reflejados.
    - **Método**: POST
    - **Recibe**: un objeto _device_ que incluya, como mínimo, el identificador del dispositivo y el objeto _room_ actualizado. El formato de dicho objeto debe corresponderse con la definición del modelo Device que utiliza Mongoose (ODM para MongoDB en Node.js) para interactuar con la base de datos.
    - **Devuelve**: un objeto _user_ con el usuario actualizado, incluido el dispositivo cuyo habitáculo ha sido actualizado. En caso de haber algún error (por ejemplo, al proporcionar un identificador de dispositivo inválido), se devolverá un objeto _error_ con un mensaje explicativo del mismo en su interior.
  - **/device/get** :arrow_right: permite obtener todos los detalles de un dispositivo proporcionando el identificador del mismo. Actualmente, esta petición no se usa en el _frontend_ ya que la vía estándar de obtener los dispositivos de un usuario es la de obtener el objeto _user_ al completo, sin requerir de peticiones individuales para cada uno de los dispositivos.
    - **Método**: POST
    - **Recibe**: un _string_ llamado _identifier_, que contiene el identificador del dispositivo a buscar. 
    - **Devuelve**: un objeto _device_, que incluye toda la información relativa al dispositivo buscado. En caso de haber algún error (por ejemplo, al proporcionar un identificador inválido), se devolverá un objeto _error_ con un mensaje explicativo del mismo en su interior.
  - **/deviceurl** :arrow_right: permite a cada uno de los dispositivos (Raspberry Pi's) dar a conocer su actual URL pública (generada automáticamente utilizando la herramienta _ngrok_). Esta URL pública es asociada al dispositivo, y es almacenada en la base de datos.
    - **Método**: POST
    - **Recibe**: dos _strings_: _identifier_ y *tunnel_url*. _identifier_ contiene el identificador del dispositivo cuya URL pública se quiere actualizar, y _tunnel_url_ contiene la dirección (incluyendo el protocolo pero no el puerto, debido a la naturaleza de _ngrok_) del túnel al dispositivo.
    - **Devuelve**: un _booleano_ _success_ en caso de que la petición se haya podido ejecutar correctamente, o un objeto _error_ con un mensaje explicativo del motivo por el que la petición ha fallado.
  - **/device/params/edit** :arrow_right: permite actualizar los parámetros de un dispositivo concreto, haciendo uso de la API que ofrece la Raspberry Pi y que es accedida mediante la URL pública del túnel _ngrok_, generada al arrancar la Raspberry.
    - **Método**: POST
    - **Recibe**:  un _string_ _identifier_ (que identifica al dispositivo cuyos parámetros se quieren actualizar) junto con los cuatro valores numéricos que representan los parámetros de cada dispositivo (_TES, TEM, MAXGAS, MAXHCHO_).
    - **Devuelve**: un _booleano_ _success_ con valor Verdadero en caso de que la operación se haya ejecutado satisfactoriamente, o un objeto _error_ con un mensaje explicativo del mismo.
  - **/device/params/get** :arrow_right: permite obtener los parámetros actuales de un dispositivo concreto, haciendo uso de la API que ofrece la Raspberry Pi y que es accedida mediante la URL pública del túnel _ngrok_, generada al arrancar la Raspberry.
    - **Método**: POST
    - **Recibe**: un *string* *identifier* que permite identificar al dispositivo cuyos parámetros se quieren obtener.
    - **Devuelve**: los cuatro valores numéricos que representan los parámetros del dispositivo (_TES, TEM, MAXGAS, MAXHCHO_).
- **/auth**
  - **/whoami** :arrow_right: devuelve un objeto _user_ cuyo contenido dependerá de si la petición entrante contaba con una token de autenticación válido y activo. Es utilizada exclusivamente por el _frontend_ de React.js para conocer el estado de autenticación del usuario.
    - **Método:** GET
    - **Recibe**: nada, únicamente la cookie de la sesión en la cabecera de la petición (en caso de tenerla)
    - **Devuelve**: un objeto _user_, con toda la información y dispositivos del usuario correspondiente (en caso de que el usuario no esté autenticado, el valor de user es _null_)
  - **/signup** :arrow_right: sirve para registrar un nuevo usuario en el sistema. No es accesible mediante el _frontend_ ya que, durante el desarrollo del prototipo, al únicamente contar con una Raspberry Pi funcional (con los sensores, etc.), no tenía mucho sentido el permitir el registro de nuevos usuarios. De cara a un escenario de producción, este es un aspecto que debe ser implementado. A la hora de hacer el registro, el email a utilizar no puede existir en el sistema (tiene que utilizarse uno que esté sin usar).
    - **Método**: POST
    - **Recibe**: tres _strings_ con las credenciales del usuario a crear (_email, password y repassword_). Debe coincidir con la estructura del modelo de datos User, que es utilizado por Mongoose (ODM para MongoDB en Node.js) para interactuar con la base de datos.
    - **Devuelve**: un objeto _user_ con los datos datos iniciales del usuario ya creado. En caso de haber algún error, se devolverá un objeto _error_ con un mensaje explicativo del error.
  - **/login** :arrow_right: sirve para autenticar un usuario mediante un par email-contraseña. Es utilizado por el _frontend_ al hacer click en el botón de Login.
    - **Método**: POST
    - **Recibe**:  dos _strings_, _email_ y _password_, con los credenciales que se tratarán de autenticar.
    - **Devuelve**: un objeto _user_ con los datos del usuario autenticado. En caso de que las credenciales sean válidos, se devolverá un objeto _error_ con un mensaje explicativo del mismo.
  - **/logout** :arrow_right: permite efectuar la operación de cierre de sesión en la parte servidora. Es utilizado por el _frontend_ al hacer click en el botón de Logout.
    - **Método**: GET
    - **Recibe**: nada, únicamente la cookie de la sesión en la cabecera de la petición (en caso de tenerla)
    - **Devuelve**: nada

Todas las peticiones que no encajen en el anterior esquema serán interpretadas por Express como peticiones del _frontend_, por lo que se devolverá el código HTML, CSS Y JS correspondiente para poder renderizar la página web de la aplicación.

Para poder servir la aplicación React.js dentro de Express, es preciso compilar el proyecto de React (utilizando el comando *npm run build*), copiar el contenido del directorio _build_ (dentro del proyecto de React), y pegarlo en la carpeta _react-build_ dentro del directorio del proyecto de Express.js.