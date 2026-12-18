# Proyecto Nextcloud - IAW

## Paso 1: preparación del servidor
- Hostname danielgascon-nextcloud, acceso por SSH (192.168.50.10)
- Instalados los módulos PHP necesarios para Nextcloud y activados los módulos de Apache (rewrite, headers, env, dir, mime, ssl)
- Ampliado el volumen lógico de 10 GB a 18 GB con lvextend y subida la RAM de la VM

## Paso 2: instalación de Nextcloud
- Descargado Nextcloud en /var/www/nextcloud, Virtual Host con HTTPS autofirmado y dominio nextcloud-gascon.local
- Asistente completado con el usuario dgs_admin y la base de datos nextcloud
- Corregidos los avisos del panel: resolución del dominio en la VM, región telefónica, ventana de mantenimiento, caché APCu, migraciones MIME, índices de la BD, InnoDB y OPcache

## Paso 3: usuarios, grupos y cuotas
- Grupos Direccion y Desarrollo
- Usuarios laura y marta (Direccion, 5 GB) y pablo (Desarrollo, 2 GB)

## Paso 4: compartición de archivos
- Carpeta Documentos Direccion compartida con marta (edición)
- Normas.txt compartido con el grupo Desarrollo (solo lectura) y enlace público con contraseña y caducidad

## Calendario, Deck y Notas
- Calendario compartido con el grupo Direccion con 2 eventos.
- Instalada la app Deck: tablero con 3 columnas y tarjetas asignadas con fecha límite.
- Nota creada con la app Notes.

## Copia de seguridad
- Modo mantenimiento con occ, volcado de la base de datos con mariadb-dump y compresión de data y config con tar.
- Nextcloud Office no arrancó: coolforkit falla al iniciar el servidor integrado en esta versión de Ubuntu.
