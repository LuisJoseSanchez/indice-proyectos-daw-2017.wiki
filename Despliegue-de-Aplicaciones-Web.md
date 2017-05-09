* En caso de no disponer de un proyecto propio en la empresa, se detallan a continuación los
requerimientos mínimos que se piden para el proyecto:
* El proyecto estará alojado en un hosting compartido .
* El proyecto estará incluido en un directorio llamado /proyecto, dentro del directorio raíz.
* Al escribir el nombre de dominio (el que se cree en el hosting) se deberá abrir la página de
índice que se establezca por defecto.
* Dentro de 'proyecto' se creará un directorio denominado "/documentacion" protegido por
contraseña "basic" y usuario, el que nos haya dado el hosting compartido o,
altermativamente, el que el usuario elija, que contendrá todo la documentación que
se genere para el desarrollo del proyecto, una copia de seguridad del sitio y la base de
datos mysql. Se facilitará al usuario la navegación web por ese directorio, pero que no
pueda salir de él hacia arriba.
* Investiga y aplica lo que es la técnica del 'hotlinking' para incrementar el rendimiento al
usar imágenes en el sitio.
* Si se dispone de la posibilidad de administrar un ftp, crear un usuario que se llame
'profesor' que al acceder lo hará directmente al directo /documentación.
* Antes de subir el proyecto a hosting gratuito, probarlo en el servidor DEBIAN virtualizado
en PROXMOX que se pondrá al servicio de cada alumno, en la infraestructura de CITIC.
Deberá "mapear" DNS, nombres de usuarios, etc, en su infraestructura PROXMOX para que
funcione desde la red local virtual que dispondrá cada alumno en la infraestructura CITIC.
Habrá que procurar que el proyecto esté alojado y operativo por duplicado (en el hosting
gratuito y en la infraestructura de CITIC).
* Todos los pasos para elaborar los pasos anteriores serán debidamente documentados y
guardados en el directorio anteriormente citado. En este documento se
completará la siguiente información: Nombre del dominio seleccionado, nombre de
usuario y contraseña del hosting y nombres de usuarios y contraseñas del servidor ftp.