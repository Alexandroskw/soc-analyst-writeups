# TryHackMe — Windows Logging for SOC
**Dificultad** -> easy | **Date** -> 26-nov-2026 | **Type** -> Free \
**Sala** -> [Windows Logging for SOC](https://www.tryhackme.com/room/windowsloggingforsoc)

## Introducción
Sala enfocada en el monitoreo de sistemas Windows y entender cómo utilizar sus sistemas de logs para detectar amenazas.

## Solución
### What is Logged
Cada acción que se realice dentro del Sistema Operativo como abrir un programa, crear un archivo o solo iniciar sesión. El SO registra el evento y lo adjunta en el diario (journal), iniciando con la hora, qué acción se realizó y qué usuario la realizó.
Un registro adecuado ayuda a un SOC a:
- **Incident Response**: los logs pueden mostrar cuándo y cómo ocurrió un ataque
- **Threat hunting**: Permiten buscar señales de actividad maliciosa
- **Alerting and Triage**: Son un elemento fundamental de cualquier alerta o detección

#### La anatomía de una entrada de Log

> [!TIP]
> Los archivos de log dentro de Windows se almacenan en:
> `C:\Windows\System32\winevt\Logs` \
> Y la extensión es `.evtx`

Cada archivo de log corresponde a una categoría en específico, por ejemplo los **Application Logs** registran eventos de aplicaciones en modo de usuario, los **Security Logs** capturan eventos como intentos de inicio de sesión, actividad del proceso y administración de usuarios.

#### Cómo leer los eventos
Dentro de Windows existe la herramienta llamada **Event Viewer** y se divide en 4 partes fundamentales:
- **Log Source**: Cada archivo `evtx` corresponde a un elemento
- **Log List**: Cada fila es un único evento que contiene unas cuantas propiedades:
	- **Keywords**: Indica si la acción fue exitosa o no (para algunos eventos)
	- **Date and time**: La marca de tiempo de cuando ocurrió el evento
	- **Event ID**: Un número único fara el nombre del evento
- **Log Details**: El contenido actual del registro (puede ser en texto plano o en XML)
- **Filters Menu**: filtra los registros

### Security Log: Authentication

#### Dos de los más importantes Security Logs

| Event ID                    | Propósito                                                                                                    | Limitaciones                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| **4624** (Successful Logon) | Detecta inicios de sesión sospechosos a través de RDP o de la red e identifica el punto de inicio del ataque | Se registran cientos de intentos de inicio de sesión en servidores con alto tráfico        |
| **4625** (Failed Logon)     | Detecta ataques de fuerza bruta, password spraying                                                           | Los logs contienen muchas reservas que podrían llevar a interpretar erróneamente el evento |

> Un servidor de Windows puede generar decenas de eventos de login por minuto y cada uno de estos eventos puede componerse por muchos campos diferentes. Para leer acerca de más campos y tipos de inicio de sesión revisar [aquí](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia)

---
*Pregunta 1: Which IP performed a brute force of the THM-PC?* \
**Respuesta: `10.10.56.448`**

*Pregunta 2: Which user has been breached as a result of the attack?* \
**Respuesta: Administrador**

*Pregunta 3: What was the Logon ID of the malicious RDP login?* \
**Respuesta: `0x183C36D`**

> **NOTA** -> Filtrar por el Event ID `4624` y buscar la sección *New Logon*

### Security Log: User Management

| Event ID           | Descripción                                                   | Ataque malicioso                                                                                    |
| ------------------ | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| 4720 / 4722 / 4738 | Se ha creado/habilitado/cambiado una cuenta de usuario        | Los atacantes pueden crear una cuenta backdoor o habilitar una cuenta antigua para evitar detección |
| 4725/4726          | Una cuenta de usuario se ha inhabilitado/borrado              | Los actores maliciosos han deshabilitado cuentas SOC privilegiadas para retrasar sus acciones       |
| 4732/4733          | Un usuario ha sido agregado/removido de un grupo de seguridad | Los atacantes usualmente agregan sus cuentas backdoor a grupos privilegiados como "Administrators"  |

> [!NOTE]
> Todos los eventos de administración de usuarios tienen una estructura similar y pueden ser divididos en tres partes:
> - Quién hizo la acción (Sujeto)
> - Quién fue el objetivo (Objeto)
> - En dónde fueron realizados los cambios exactamente (Detalles)

### Sysmon: Process monitoring

> Existen dos formas de monitorear los eventos en Windows

| Código                                    | Propósito                                                                                                                    | Limitaciones                                                               |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| **4688** (Security Log: Process Creation) | Registra un evento cada vez que un nuevo proceso es lanzado incluyendo su línea de comandos y los detalles del proceso padre | Deshabilitado por defecto                                                  |
| **1** (Sysmon: Process Creation)          | Reemplaza al código 4688 y da campos más avanzados como el hash del proceso y su firma                                       | Sysmon es una herramienta externa que no se encuentra instalada en Windows |

> **Sysmon** es una herramienta gratuita de Microsoft Sysinternals que se ha vuelto el estándar para el monitoreo avanzado en conjunto con las herramientas ya incluidas.
> La ruta de Sysmon se encuentra en en Event Viewer: \
> `Applications & services -> Microsoft -> Windows -> Sysmon -> Operational`

Algunos de los campos mas relevantes son:
- **Process Info**: Contexto del proceso lanzado (incluyendo PID, ruta y comando)
- **Parent Info**: Contexto del proceso padre (útil al reconstruir una cadena de ataque)
- **Binary Info**: Hash del proceso, firma y los metadatos
- **User Context**: El usuario ejecutando el proceso (y su Logon ID)

> [!IMPORTANT]
> El monitoreo de procesos es la fuente más importante de logs para los equipos SOC

---

*Pregunta 1:* Which web browser does Sarah use to browse the web? \
**Respuesta: Google Chrome**

*Pregunta 2: Which file did Sarah download from the browser?* \
**Respuesta: C:\Users\sarah.miller\Downloads\ckjg.exe**

> **NOTA** -> Filtrar por la creación de procesos de Sysmon

*Pregunta 3: Which URL was the file downloaded from?* \
**Respuesta: `http://gettsveriff.com/bgj3/ckjg.exe`**

> **NOTA** -> Buscar mediante el Sysmon ID 15 y revisar el campo de `Contents`

### Sysmon: Files and networks

| Event ID                                      | Alternativa en Security Log                                                                          | Propósito                                                          |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| **11/13**<br>(File create/Registry value set) | **4656** para cambio en los archivos<br>**4657** cambios en el registro (deshabilitados por defecto) | Detecta archivos dejados por malware o si cambia el registro       |
| **3/22** (Network Connection/DNS query)       | No hay alternativa directa, requiere configuración en el firewall y configurar el DNS                | Detecta tráfico de procesos no confiables o de destinos maliciosos |

```toml
# Estructura general de los eventos de Sysmon
[Process Info]
ProcessId: 1922
Image: C:\Program Files\Program\program.exe
[User Info]
User: <PC-NAME>/Mi.usuario
```

> [!TIP]
> En Sysmon, se espera que se utilice el campo de `ProcessId` en lugar de `Logon ID` o la información del proceso padre para posteriormente correlacionar el event ID 1 correspondiente.

---

*Pregunta 1: Which file was created by the downloaded malware to persist on the host?* \
**Respuesta: C:\Users\sarah.miller\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\DeleteApp.url**

> **TIP** -> Filtrar por el ID de creación de archivos

*Pregunta 2: What is the Command & Control server malware connected to?* \
**Respuesta: `193.46.217.4:7777`**

> **TIP** -> Filtrar por las conexiones \
> **RECORDATORIO** -> Revisar los campos de destino de IP y puerto.

*Pregunta 3: which domain does the malicious IP correspond to?* \
**Respuesta: `hkfasfsafg.click`**

> **RECORDATORIO** -> Filtrar por las DNS y revisar el campo de `QueryName`

### PowerShell: Logging commands

> [!IMPORTANT]
> Al ejecutar comandos en PowerShell únicamente se verá un único event ID 1 correspondiente a ese PowerShell, mas no los comandos que se ejecutaron dentro.

```powershell
# Ruta al historial de PowerShell
C:\Users\<USER>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt
```

---

*Pregunta 1: Which PowerShell command was executed first?* \
**Respuesta: `Get-ComputerInfo`**

> **TIP** -> Utilizar el comando `type` para ver el contenido del archivo dentro de la terminal sin abrir el explorador de archivos

*Pregunta 2: When did the Administrator run the first PS command? (Format: April 18, 2025)* \
**Respuesta: May 18, 2025**

> **NOTA** -> Se debe de utilizar el explorador de archivos para ver las propiedades del archivo

*Pregunta 3: Can you find the flag stored in the PowerShell history? (Format: THM{...})* \
**Respuesta: THM{it_was_me!}**
```powershell
# Revisar cuantos usuarios hay
ls C:\Users
Administrator
Public
thm.alex
thm.bob

# Usar el comando 'type' para revisar el contenido de cada historial de PowerShell de los usuarios
type C:\Users\<USER>\AppData\..\..\..\..\..\ConsoleHost_history.txt
```

## Lecciones aprendidas
- Windows al igual que Linux tiene su propio sistema de registro de eventos, llamado **Event Viewer**
- La extensión de los archivos es `.evtx` y están separados por categorías
- Windows no activa por defecto ciertos eventos, es necesario activarlos manualmente
- Dos de los eventos más importantes de los eventos de Windows son **4624** y **4625** que registran un inicio de sesión exitosos y fallidos respectivamente
	- Los eventos pueden determinar si hay un intento de ataque de fuerza bruta o si se ha conectado correctamente una sesión RDP
- Los eventos **4720** y **4722** ayudan a identificar persistencia, ya que registran si se ha creado o habilitado un nuevo usuario respectivamente
- El evento **4738** registra si se ha cambiado una cuenta de usuario
- Los eventos **4732** y **4733** registran si un usuario ha sido agregado a algún grupo, también útil para identificar persistencia
- Windows tiene un sistema más avanzado para los registros de eventos llamado **Sysmon**
	- **Sysmon** no viene instalado por defecto, además se debe de configurar
- El registro de creación de procesos en Sysmon es el ID 1
- Sysmon da más campos para tener mayor contexto del proceso
	- Debido a este sistema, elimina otros campos como `Logon ID` y el parent process ID, ya que se espera que se utilice `ProcessId` en su lugar
- Al utilizar `ProcessId` se debe de correlacionar con el event ID 1 correspondiente
- A pesar de ser tan potente, Sysmon no registra los comandos que se ejecutan en la terminal de PowerShell
- PowerShell guarda los comandos utilizados en el archivo `ConsoleHost_history.txt` de cada usuario
