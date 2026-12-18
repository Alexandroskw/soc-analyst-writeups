# TryHackMe — Linux Logging for SOC
**Dificultad** -> easy | **Date** -> 16-dic-26 | **Type** -> Free
**Sala** -> [Linux Logging for SOC](https://www.tryhackme.com/room/linuxloggingforsoc)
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

### Common Linux Logs

| Archivo                                   | Descripción                                                           |
| ----------------------------------------- | --------------------------------------------------------------------- |
| `/var/log/kern.log`                       | Mensajes y errores del kernel                                         |
| `/var/log/syslog` (o `/var/log/messages`) | Resumen de varios eventos relacionados con Linux                      |
| `/var/log/dpkg.log` (o `/var/log/apt`)    | Registros del administrador de paquetes en sistemas basados en Debian |
| `/var/log/dnf.log` (o `/var/log/yum.log`) | Registros del administrador de paquetes en sistemas basados en RHEL   |

> Los logs anteriores son más útiles durante la Investigación y Respuesta a Incidentes de Seguridad (DFIR) que en un SOC debido al ruido que contienen y a lo complicados que son de analizar

> [!NOTE]
> Cada programa genera su propio archivo de logs, que registra todos los eventos relacionados a el. Esto es muy útil para un SOC, ya que se puede enfocar en un solo programa. (e.g. `/var/log/nginx/access.log`)

### Runtime monitoring

> [!IMPORTANT]
> Por defecto, Linux no registra la creación de procesos, cambios de archivos o eventos relacionados a la red. A todos los eventos anteriores se les conoce como **Eventos en tiempo de ejecución (runtime events)**.

> [!TIP]
> Las llamadas al sistema (**System calls**) ocurren cada que se hace una petición al Sistema Operativo, por ejemplo, abrir un archivo o crear un proceso. \
> En Linux existen mas de [300 llamadas al sistema](https://man7.org/linux/man-pages/man2/syscalls.2.html)

### Audit daemon

> [!TIP]
> **Audit** es una solución de auditoria que se encuentra en el sistema. Su archivo de configuración se encuentra en `/etc/audit/rules.d`. El archivo define qué llamadas al sistema se van a monitorear y qué filtros aplicar.

> Se pueden ver los logs generados en `/var/log/audit/audit.log` aunque es más fácil utilizar el comando `ausearch` ya que le da formato a la salida y soporta opciones de filtrado

##### Líneas relevantes del comando `ausearch`

> Las líneas son con relación a la ejecución de un programa como `wget`

| Línea       | Qué es                                                                     |
| ----------- | -------------------------------------------------------------------------- |
| `PROCTITLE` | muestra la línea de comandos del proceso                                   |
| `CWD`       | reporta el actual directorio de trabajo                                    |
| `EXECVE`    | Muestra la marca de tiempo de cuando se ejecutó el programa                |
| `SYSCALL`   | Muestra detalles de la llamada al sistema como `pid`, `auid`, `exe`, `key` |

Debido a la verbosidad del archivo de **auditd**, los equipos SOC no lo suelen utilizar además es difícil de ingerir por un SIEM, es por eso que buscan otras alternativas:
- [Sysmon for Linux](https://www.github.com/microsoft/Sysmon-Linux): útil si ya se conoce Sysmon en Windows
- [Falco](https://www.falco.org/): Una solución moderna de código abierto. Ideal para monitorear sistemas en contenedores
- [Osquery](https://www.osquery.io/): Una herramienta de seguridad multipropósito 
- [EDR](../03_Core%20SOC%20Solutions/TryHackMe%20—%20Introduction%20to%20EDR.md): Varios EDR pueden registrar y monitorear varios eventos en tiempo de ejecución

> [!TIP]
> Las herramientas mencionadas anteriormente trabajan monitoreando las llamadas al sistema.

---

*Pregunta 1: When was the **secret.thm** file opened for the first time? (MM/DD/YY HH:MM:SS)* \
**Respuesta: 08/13/25 18:36:54**

> Usar `ausearch -i | grep 'thm'`. 

*Pregunta 2: What is the original file name downloaded from GitHub via wget?* \
**Respuesta: naabu_2.3.5_linux_amd64.zip**

> Utilizar el comando que aparece en el ejemplo `ausearch -i -k proc_wget` y filtrar con `grep 'github`

*Pregunta 3: Which network range was scanned using the downloaded tool?* \
**Respuesta: `192.168.50.0/24`**

> Filtrar por medio de la herramienta encontrada en la pregunta anterior utilizando `grep`

## Lecciones aprendidas
- Gracias a la IA, muchos ataques han aumentado y los sistemas Linux no están exentos a ser atacados.
	- Debido a que gran parte de la infraestructura de la nube está en servidores Linux, han aumentado los ataques a sistemas Linux
- A diferencia de Windows, los logs en Linux se almacenan en texto plano y se puede usar cualquier editor de texto para leerlos (por ejemplo Vim o nano)
- La mayoría de los logs se almacenan en `/var/log`, aunque el usuario puede definir donde almacenarlos
	- Dependiendo de la distribución, los logs se almacenan en `auth.log` para distribuciones basadas en Debian o `secure` para distribuciones basadas en RHEL
- Cada programa registra sus propios logs, por ejemplo `/var/log/nginx/access.log`
- En el archivo `auth.log` se registran los inicios de sesión, idependientemente si son mediante SSH, localmente o mediante `sudo`
- A pesar de que los archivos de log son importantes para un analista SOC, no suelen ser utilizados debido a la gran cantidad de ruido que almacenan, además de que son complicados de leer
- Al igual que [Windows](TryHackMe%20—%20Windows%20Logging%20for%20SOC.md), Linux se debe de valer de herramientas externas para registrar los eventos en tiempo de ejecución (**runtime events**)
	- Sysmon existe tanto para Windows como para Linux
- Las llamadas al sistema ocurren cuando se 'invoca' al Sistema Operativo, es decir, cuando se abre un archivo o se crea un proceso
- Herramientas como los EDR o Sysmon son una forma 'elegante' de ver las llamadas al sistema. Ya que funcionan monitoreando dichos registros.
- El 'equivalente' de Sysmon en Linux es Auditd
	- Auditd no es tan ampliamente usado ya que su salida es demasiado verbosa con el comando `ausearch`

#### Referencias
[TryHackMe — Intro to logs](../../Logs/Intro%20to%20Logs/TryHackMe%20—%20Intro%20to%20logs.md)
[TryHackMe — Log Operations](../../Logs/Log%20operations/TryHackMe%20—%20Log%20Operations.md)
[TryHackMe — Intro to Log Analysis](../../Logs/Intro%20to%20log%20analysis/TryHackMe%20—%20Intro%20to%20Log%20Analysis.md)