# TryHackMe — Windows Threat Detection 1
**Dificultad** -> medium | **Date** -> 03-dic-2026 | **Type** -> Free \
**Sala** -> [Windows Threat Detection 1](https://www.tryhackme.com/room/windowsthreatdetection1)

## Introducción
Sala enfocada en la detección de los métodos de acceso iniciales en Windows y el uso de técnicas enfocadas en la detección utilizando Event Viewer

## Solución
### Intro to Initial Access
El acceso inicial (Initial Access) se refiere a cuando un actor malicioso logra crear o aprovechar una brecha para ingresar a la red.

> Existen dos métodos principales para obtener el Acceso Inicial: A través de **servicios expuestos** y los que **esperan interacción humana**.

#### Exposed services

> [!WARNING]
> Entre más servicios estén expuestos, por ejemplo RDP, SMTP, HTTP/S, más amplia es la [superficie de ataque](TryHackMe%20—%20Network%20Discovery%20Detection.md) de los actores maliciosos buscando cualquier oportunidad para obtener un Acceso Inicial.

> Técnicas **MITRE** relacionadas
> - [External Remote Services — T1133](https://attack.mitre.org/techniques/T1133/)
> - [Exploit Public-facing applications — T1190](https://attack.mitre.org/techniques/T1190/)

#### User-Driven Methods
Ya que Windows es el Sistema Operativo más popular, es más usual que los actores maliciosos ataque principalmente a estos dispositivos. Sin embargo los actores maliciosos necesitan la ayuda de los usuarios para poder infectar los sistemas, esto se logra gracias a los descuidos de los usuarios al abrir archivos adjuntos en correos desconocidos, software ilegal, una USB desconocida, etc.

> Técnicas **MITRE** relacionadas
> - [Phishing — T1566](https://attack.mitre.org/techniques/T1566/)
> - [Removable media — T1091](https://attack.mitre.org/techniques/T1091/)

> [!IMPORTANT]
> Los analistas SOC deben saber que los actores maliciosos usarán cualquier oportunidad para hacer una brecha en el objetivo.

### Initial access via phishing
De acuerdo con el reporte de **HoxHunt Phishing Trends Report** de 2025, ha incrementado 41 veces más desde el lanzamiento de ChatGPT en 2022. Y su tasa de éxito sigue siendo elevada, lo que significa que los usuarios siguen cayendo en esta trampa.

#### Binarios adjuntos
Windows tiene varias extensiones ejecutables, usualmente los usuarios tienen cuidado de abrir archivos con extensión `.exe` sin embargo no la tienen con archivos `.com`, `.scr` o `.dll`. Y por defecto, Windows oculta la extensión del archivo por defecto, ayudando a que los actores maliciosos abusen de ello cambiando la extensión e icono (por ejemplo: `ticket.pdf.exe` o `cute_kitty.mp4.dll`).

#### `lnk` adjuntos
Algunos actores maliciosos prefieren adjuntar scripts PowerShell, Visual Basic o BAT para eludir las detecciones del Antivirus, escondiendo estos scripts detrás de atajos `lnk` (los íconos del escritorio). En el campo **Target** del `lnk` se puede incluir cualquier comando y cambiar el ícono también.

#### Detectar descargas maliciosas
En el caso más simple puede ser directamente un `.exe` adjunto en el correo de phishing, pero por lo general se verán archivos con la extensión `.zip` o `.rar`; en estos casos, **Sysmon** es de gran ayuda ya que registrará cada etapa del ataque.

---
*Pregunta 1: Which file did the user download via the web browser?* \
**Respuesta: `C:\Users\Administrator\Downloads\top-cats.zip`**

> Identificar el archivo creado por el Sysmon ID **15**, creación de un archivo (`FileCreateStreamHash`)

*Pregunta 2: In which folder did the user unarchive the suspicious file?* \
**Respuesta: `C:\Users\Administrator\Pictures`**

> El usuario extrajo el archivo, por lo tanto se creó un nuevo archivo. Identificar por el Sysmon ID **15**

*Pregunta 3: What is the process ID of the launched phishing malware?* \
**Respuesta: 5484**

> Se ha creado un nuevo proceso ya que el usuario ha 'ejecutado' la imagen, buscar por el Sysmon ID **1**. El archivo `best-cat.jpg` no es una imagen.

*Pregunta 4: Finally, which malicious domain did the malware try to connect to?* \
**Respuesta: `rjj.store`**

> El archivo está intentando establecer conexión, buscar una petición DNS. El Sysmon ID **22** registra las peticiones DNS.

### Initial access via USB
Los accesos iniciales a través de una USB infectada se pueden saltar el firewall como algunos phishing e inician una cadena de ataque expandiéndose sin la intervención del usuario. La detección de acceso inicial a través de USB es similar ya que ambos métodos confían en que el usuario ejecutará el binario malicioso a través del explorador de archivos (explorer.exe).

---

*Pregunta 1: Which USB file was launched by the user?* \
**Respuesta: `E:\Open Sandisk 4GB USB.exe`**

> Buscar por el Sysmon ID 11 o 13. El ID 11 corresponde a la creación de un nuevo archivo en la USB. El ID 13 corresponde a la modificación del registro. Se ha modificado una llave en el registro una vez que se ha introducido la USB en el puerto.

*Pregunta 2: Which suspicious file did the malware drop to the disk?* \
**Respuesta: `C:\Users\Public\Documents\winupdate.exe`**

> Una vez introducida la USB, se copia dentro del sistema. Buscar por el Sysmon ID 11 (`FileCreate`), ya que se ha creado un nuevo archivo. Utilizar el ProcessId para tener una referencia.

*Pregunta 3: To which other USB did the malware propagate?* \
**Respuesta: `F:`**

> Ya creada la llave del registro, se comienza a propagar a otros dispositivos USB.

### Initial access via RDP

> [!CAUTION]
> Un ataque de fuerza bruta a RDP es tan común que en el momento que se deja expuesto sin un firewall, las botnets al rededor del mundo intentarán un ataque de fuerza bruta.

## Lecciones aprendidas
- El acceso inicial es el punto de apoyo de los atacantes
- El principal punto de entrada a un sistema es por el descuido de los usuarios que abren archivos desconocidos
- Gracias a la IA, el phishing ha incrementado y se ha mantenido desde la aparición de ChatGPT desde 2022
- Con el auge de la IA es mas fácil la creación de correos de naturaleza maliciosa
- Si bien los usuarios tienen precaución de no ejecutar archivos con la extensión `.exe`, no es la única extensión peligrosa en Windows. Existen muchos tipos de extensiones que pueden afectar al sistema
- Aunque exista la nube, las USB siguen siendo un vector de ataque muy importante a la fecha
- Debido a que los usuarios pueden traer consigo malware, los actores maliciosos se pueden saltar las reglas del firewall y empezar su cadena de ataque
- Las USB son el segundo punto de acceso inicial más común después del phishing
- Sysmon es de gran utilidad en la detección de amenazas en Windows, ya que registra más eventos que el visor de eventos tradicional de Windows

### Referencias
[TryHackMe — Windows Logging for SOC](TryHackMe%20—%20Windows%20Logging%20for%20SOC.md)
