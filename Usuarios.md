Los usuarios en ppio deben estar asociados a empleados de una compañía y sólo deben tener acceso a los datos de esa compañía. 

La idea es que un nuevo usuario llegue al portal y dé de alta una nueva compañía y a su propio usuario. En ese momento queda como owner o admin de la compañía. Igual esta operación la podemos hacer nosotros también a manubrio una vez firmado algún tipo de contrato.

El owner básicamente debería ser un usuario con perfil admin pero ese perfil únicamente se le aplica a esa compañía en concreto (esto cómo se refleja en bbdd?), para el resto no es nadie en absoluto. Además deberían existir uno o varios usuarios con perfil superadmin que serían los que controlasen toda la instalación. 

# Perfiles
A priori deberían existir al menos:
- SuperAdmin --> uno o varios, pueden cambiar todo absolutamente
- SuperAudit --> tienen acceso a toda la info pero no pueden modificar nada en absoluto --> seguro que esto tiene utilidad??
- BusinessAdmin --> Controlan un business (o varios si encontramos la forma de asociarlos a varios)
- BusinessAudit --> Tienen acceso a toda la info de un business pero no pueden modificarla
- Logistician
- StoreManager  --> es necesario crear un vice-StoreManager supeditado al principal? o nos vale con que el segundo responsable de tienda tenga a su vez el mismo perfil de StoreManager que el primero?  Aquí el problema viene sobre todo de que el vice haga cambios sin notificar (sea por error o a mala leche) que puedan influir en la info o el control que tenga el principal 
- Cashier
- ??  --> seguro que necesitamos muchos más...