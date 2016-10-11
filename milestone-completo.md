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