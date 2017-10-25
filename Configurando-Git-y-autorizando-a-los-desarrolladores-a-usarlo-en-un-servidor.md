#### Siga estas instrucciones para crear un usuario de git en un servidor en el que desee alojar repositorios de git.

[Crea un usuario de Git](https://git-scm.com/book/tr/v2/Git-on-the-Server-Setting-Up-the-Server)

Estas instrucciones incluyen la creación de un archivo authorized_keys, al que agregará las claves públicas de todos los desarrolladores que desee usar git con este servidor.

#### Siga estas instrucciones para agregar las claves privadas de los desarrolladores al servidor.

[Agregar usuarios autorizados](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)

Los desarrolladores cuyas claves están en los servidores ahora deberían poder clonar los repositorios de git en estos servidores y extraer el código, desplegar, etc.