# Milestone 1: Versión Inicial

En forma automática genera los scripts para crear la tabla e insertar los datos. 

Alcance:

* Automáticamente deduce el separador
* Automáticamente deduce el tipo de los campos entre: integer, bigint, numeric, text
* Automáticamente deduce la PK como los n primeros campos que sean Pk (con n lo mínimo posible)
* Dos separadores seguidos son tomados como valor null
* Genera los scripts para PostgreSQL
* Supone que la entrada es ASCII7 o UTF8
* Supone que la primera fila tiene los nombres de los campos y en los scripts los pasa a minúsculas
* Soporta nombres de campo con espacios, palabras reservadas o caracteres especiales (al entrecomillarlos)
* No tiene buen informe de error