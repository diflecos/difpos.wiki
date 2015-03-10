Tras el login de un usuario lo primero que se debe hacer es recuperar un conjunto de datos que se almacenarán localmente y que servirán de soporte para toda la sesión (esto implica que la modificación de estos datos desde un perfil tipo admin no será tenida en cuenta hasta la siguiente vez que el usuario se logue --> podemos tener algún problema si algún usuario evita de alguna manera que se produzca el logout durante un tiempo que abarque días, ya que así podría mantener sus privilegios  --> además qué pasa si el propio usuario modifica esos datos en local de alguna manera? podría atribuirse un perfil diferente del que tiene por ejemplo? --> el tema de los permisos debería verificarse a cada paso en el servidor, igual se puede poner la tabla de perfiles y usuarios en algún tipo de caché ya que la vamos a usar tanto)

Datos a tener siempre accesibles en local:
- los datos propios del usuario --> su usuario + pwd encriptado 
- el business al que tenga acceso y los datos concretos de ese business
- el perfil --> aunque en el servidor siempre se deba comprobar que tiene acceso a cada cosa lo suyo es tener esta info en local y adaptar la interfaz para ocultar los menús, links, botones, etc que den acceso a cosas a las que no tiene permiso para acceder
- los datos de la persona asociada al usuario
- los datos del puesto POS desde el que se conecta (si es el caso de un puesto POS)
