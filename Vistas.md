Las vistas se organizaran de la siguiente manera:

## URLs
### Resumen

* /login
* /crearusuario
* /articulos
* /fichaArticulo?idart=#id
* /espacios
* /perfil
* /reservas

### /login
Pagina en la que el usuario iniciara sesion.

Requisitos relacionados: R2, R4

### /crearusuario
Pagina en la que el usuario podra crear una cuenta.

Requisitos relacionados: R1

### /articulos
Pagina que permite buscar articulos.

Requisitos relacionados: R5, R16, R17

### /fichaArticulo?idart=#id
Ficha de un articulo.

Las reservas se realizan aqui.

Incluye versiones diferentes para administrador y persona natural.

Requisitos relacionados: R12, R14, R37, R38, R39, R40

### /espacios
Pagina que permite realizar reservas de espacios y revisar su disponibilidad actual.

Requisitos relacionados: R18, R19, R20, R51

### /perfil
Perfil de un usuario.

Incluye versiones diferentes para administrador y persona natural.

Requisitos relacionados: R25, R26, R28

### /reservas
Parte del landing page del administrador.

Permite monitorear y aceptar/rechazar las resevas hechas por los usuarios.

Requisitos relacionados: R7, R8, R54, R55, R56

## Vistas adicionales
### baseGeneric.html
Template base del que deben extender todas las paginas.

Incluye el header.

Requisitos relacionados: R23