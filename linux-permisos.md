# Guía de Permisos en Linux

### Conceptos Básicos
* **Usuario:** Es la identidad que utiliza una persona o servicio para interactuar con el sistema. Cada usuario tiene un UID (User ID) único.
* **Grupo:** Colección de usuarios que comparten permisos comunes sobre archivos o directorios.
* **chmod:** Comando para cambiar los permisos de acceso de archivos y carpetas.
* **chown:** Comando para cambiar el propietario (user) y/o el grupo (group) de un archivo o carpeta.

### ¿Qué significa 755?
Es una representación numérica de permisos:
- **7 (Propietario):** rwx (Lectura, escritura y ejecución).
- **5 (Grupo):** r-x (Lectura y ejecución).
- **5 (Otros):** r-x (Lectura y ejecución).

### Comandos de Administración
* **Crear usuario:** `sudo adduser nombre_usuario`
* **Crear grupo:** `sudo addgroup nombre_grupo`
* **Cambiar permisos:** `chmod 755 archivo` o `chmod u+rwx archivo`
