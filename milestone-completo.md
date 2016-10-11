# Milestone Completo

txt-to-sql tiene una versión para línea de comandos. 

## Instalación
```sh
npm install txt-to-sql -g
```

## Uso simple
```sh
txt-to-sql archivo.txt
```

Lee las opciones de `archivo.yaml` (o del `.json` o deduce el formato si el archivo no existe) y genera como salida los siguientes archivos:

nombre de archivo  |descripción
----------------|----------------------------------------------------------
`archivo.sql`  | archivo con los scripts de creación de tabla e inserción
`archivo.yaml` | archivo con las opciones deducidas o usadas para la generación del SQL (si no existe lo genera, si existe no lo pisa

## Solo deducir
```sh
txt-to-sql --prepare archivo.txt
```

Analiza el archivo y genera `archivo.yaml`

## Para cambiar los valores por defecto:
```sh
txt-to-sql --export-defaults
```
genera un archivo, en la carpeta actual, llamado `txt-to-sql-defaults.yaml` con los valores por defecto

`txt-to-sql` lee las opciones con la función readConfig de mini-tools, setea primero los valores por defecto internos, luego lee `txt-to-sql-defaults.yaml` de la carpeta global (donde reside `txt-to-sql.js`), luego `txt-to-sql-defaults.yaml` de la carpeta actual y por último `archivo.yaml` de la misma carpeta donde esté `archivo.txt` o como se llame el archivo de entrada. 

## Manejo de archivos grandes

```sh
txt-to-sql --fast
```

Determina un procesamiento rápido usando streams de entrada y de salida, de modo de no leer el archivo de entrada en forma completa. Procesa línea por línea. Genera (además del archivo de opciones) tres archivos `.sql`, uno con los `insert` y otro con el `create table` y otro con la creación de la clave primaria. 

nombre de archivo |uso
------------------|--------------------------------
`archivo.sql`     | archivo con los `insert`
`archivo-create.sql` | archivo con el `create table`
`archivo-pk.sql`     | archivo con el `alter table add primary key`
`archivo.yaml`       | archivo con las opciones (generado o leído)

### Características:
  1. El `archivo.sql` con los `insert` se va generando a medida que se lee el `archivo.txt` usando streams. 
  2. El resto de los archivos son generados al final después de haber leído todos los registros. 
  3. La detección de tipos de campos, logitudes, separadores y encoding es perfecto (porque se puede ir acumulando el resultado)
  4. La detección de la PK es imperfecta, se usarán solo 32000 registros (ese valor se puede cambiar escribiendo `--fast 1000` o el número que se desee). Para elegir cuáles de los 32000 (o N si se especificó otro número) registros usar se utiliza el siguiente algoritmo:
    1. Los primeros `N/2` registros del archivo se usan directamente
    2. se calcula `T = tamaño que falta leer / tamaño total del archivo` y `R = cantidad de registros a samplear la PK que faltan para llegar a N / N`. Se tira un número al azar `A` entre 0 y 1. Se calcula Si `A`*`T` < `R` es True el registro se samplea.
    3. para calcular el número al azar (y que sea reproducible) se usa mt19937() de https://www.npmjs.com/package/random-js
  5. La detección y conversión de encoding se hace línea a línea (separando las líneas con `\n`)