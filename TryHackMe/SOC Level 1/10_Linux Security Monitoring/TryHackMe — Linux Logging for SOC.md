# TryHackMe — Linux Logging for SOC
**Dificultad** -> easy | **Date** -> 16-dic-26 | **Type** -> Free
**Sala** -> [Linux Logging for SOC](https://www.tryhackme.com/linuxloggingforsoc)
## Introducción
Sala enfocada en el monitoreo de sistemas Linux y entender cómo utilizar los archivos de logs para detectar amenazas.

## Solución

> Debido al incremento de la adopción de la nube se han incrementado la investigación de alertas e incidentes con Linux o en contenedores en la nube

### Working with text logs
Al contrario de la creencia común, las distribuciones basadas en Linux no son inmunes al malware, es más ha ido en aumento los ataques a sistemas Linux. \
A diferencia de Windows, en Linux los logs se almacenan en texto plano, por lo tanto se pueden leer con cualquier editor de texto.

> [!TIP]
> Muchos de los logs de Linux se almacenan en `/var/log`.

### Authentication logs
Es el registro que almacena los eventos de autenticación, aunque puede almacenar eventos relacionados a la administración de usuarios o comandos `sudo` ejecutados.

> [!NOTE]
> Con base en la distribución (Debian o RHEL), el nombre del archivo cambia
> - `/var/log/auth.log` para distribuciones Debian
> - `/var/log/secure` para distribuciones RHEL

> [!NOTE]
> Existen varias formas para que un usuario inicie sesión: localmente, ssh, usando `sudo` o `su`. Cada inicio o cierre de sesión es registrado.

> [!TIP]
> Los inicios de sesión con SSH son registrados por separado dentro del archivo `auth.log` (`secure` en RHEL) con un formato ligeramente diferente al resto.

> La administración de usuarios también es registrada en el archivo `auth.log`. Por ejemplo si se agrega un nuevo usuario, si se modifica un usuario o si se borra uno

---
*Pregunta 1: Which IP address failed to log in on multiple users via SSH?* \
**Respuesta: `10.14.94.82`**

> Revisar la autenticación de SSH utilizando `| grep 'Failed'`

*Pregunta 2: Which user was created and added to the "sudo" group?* \
**Respuesta: xerxes**

> El usuario se modificó, no se creó desde cero. Revisar con `usermod`

## Lecciones aprendidas