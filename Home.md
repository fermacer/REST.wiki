-Solo para la vista producto : 
* Crear un campo extra en la tabla producto llamado estado (varchar de tamaño 1) puede tomar 2 valores A o B ->Activo y Baja
* Se modifico la entidad producto (se agrego el atributo estado)
* Se creo un query method para mostrar solo los productos activos (anterioriormente mostraba todos)
* Al momento de crear un producto en el controlador se setea la propiedad estado a activo (A)
* Al momento de dar de baja un producto se setea la propiedad estado a baja (B)
* Las mejoras son bienvenidas con mas nota.
