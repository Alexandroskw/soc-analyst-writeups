# TryHackMe — File and hash threat intel
**Dificultad** -> easy | **Date** -> 22-dic-2026 | **Type** -> Free \
**Sala** -> [File and Hash Threat Intel](https://www.tryhackme.com/room/fileandhashthreatintel)

## Introducción
Sala enfocada en el enriquecimiento y obtención de los hashes de los artefactos usando la inteligencia de amenazas.

## Solución
### Filenames and paths

> [!NOTE]
> Al encontrarse un archivo sospechoso, se puede obtener tanta información como sea posible, como cadenas legíbles para los humanos o rutas de archivos son las eurísticas más próximas que un analista tiene disponible.

#### Filepath analysis
Un atacante puede esconder sus huellas ocultando sus acciones en diferentes locaciones del disco para así reducir su visibilidad. Las rutas de los archivos y sus nombres son la pista en la escena del crimen.

> [!TIP]
> Los adversarios pueden utilizar otras formas de distribución de malware como: utilizar el directorio `C:\Windows\Temp\` para payloads temporales o utilizar `C:\ProgramData\` para obtener persistencia de forma sigilosa.

Los atacantes pueden eludir la detección a través de la implementación de varios tipos de indicadores eurísticos:
- Archivos con doble extensión (`mi_archivo.pdf.exe`)
- Suplantación de binarios del sistema
- Cadenas con alto nivel de entropía (`4YuHYfg.exe`)
- Enmascaramiento

### File hash lookup

> [!IMPORTANT]
> Los hashes de los archivos identifican de manera única a los archivos y al malware, incluso si se cambia de nombre. Los hashes son como las huellas dactilares de los archivos.

```PowerShell
# Obtención de hash en Windows
PS> Get-Filehash -Algorithm SHA256 'file_name'
```

```shell
# Obtención de hash en sistemas Linux
$ sha256sum 'file_name'
```

Algunos consejos para trabajar con hash:
- Almacenar los hash en minúscula para evitar diferencias innecesarias
- Obtener el hash de lo que importa en la investigación (por ejemplo, obtener el hash del archivo ZIP y del binario descomprimido)
- No dejar cadenas sin el contexto de dónde y cuándo fueron encontradas
- Cualquier byte cambiado alterará el resultado del hash

#### Campos relevantes en VirusTotal

| Sección                                | Pregunta                                                 | Red flag                                                                                                                 | Consideraciones                                                                                                                                                                                |
| -------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Puntuación de la detección y etiquetas | ¿Cuántos proveedores detectan el archivo como malicioso? | - cinco o mas lo marcan<br>- Clasificaciones conflictivas<br>- No hay consenso entre los tres principales proveedores    | - Malware nuevo tiene una baja detección inicial<br>- Revisar después de 24 hrs por resultados actualizados<br>- Revistar la clasificación del nombre del malware o del nombre de la capacidad |
| Fecha de subida                        | ¿Cuándo fue que el archivo fue subido por primera vez?   | - Cargado hace 7 días con más de 10 detecciones<br>- Aumento repentino en los casos detectados después de días o semanas | - Los proveedores necesitan entre 48 a 72 hrs para un análisis completo<br>- El crecimiento histórico de las detecciones indica que el malware está obsoleto                                   |
| Firmas                                 | ¿El archivo está propiamente firmado?                    | - Certificado inválido o faltante<br>- El certificado expedido a una entidad no relacionada                              | - Incluso los certificados válidos pueden ser robados o abusados<br>- Revisar la cadena de expiración del certificado                                                                          |
| Propiedades                            | ¿Hay anomalías en los datos del archivo?                 | - fecha de compilación en horas extrañas<br>- Alta entropía en archivos que no son multimedia                            | - Algunos empaquetadores legítimos incrementan la entropía<br>. Comparar con versiones bien conocidas                                                                                          |
| Relaciones                             | ¿A qué infraestructura se conecta el malware?            | - IPs conocidas como maliciosas<br>- Dominios similares a los de DGA                                                     | - CDN legítimos pueden alojar malware<br>- Revisar las IPs en Shodan por puertos abiertos                                                                                                      |
| Comportamiento                         | ¿Qué acciones post ejecución ocurren?                    | - Modifica llaves críticas del registro<br>- Intenta inyección de procesos                                               | - Algunas herramientas de administrador modifican los registros de manera legítima<br>- Correlacionar con los logs del endpoint                                                                |

> [!TIP]
> [MalwareBazaar](https://bazaar.abuse.ch/) es una base de datos todo en uno de recopilación y análisis de malware

### Sandbox analysis
Los sandbox (entornos de prueba) proveen una máquina virtual (VM) con las herramientas para capturar cada proceso, escritura en el registro y los paquetes de red asociados con la muestra de malware siendo investigada.

Un sandbox le ayuda a un analista a:
- **Confirmar la ejecución**: Si nada ocurre, la alerta puede ser una trampa
- **Extraer IoCs en tiempo de ejecución**: Dominios, mutexes, payloads dejadas, búsquedas de presas y detecciones
- **Mapa de correspondencia con ATT&CK**: Muchos sandboxes auto etiquetan el comportamiento con el ID de la técnica para agilizar el reporte

> [!IMPORTANT]
> Las dos herramientas más usadas son:
> - [Hybrid-Analysis](https://hybrid-analysis.com/): Enfocada en árboles de comportamiento y un mapa de calor claro de MITRE ATT&CK. (Útil para un resumen ejecutivo rápido)
> - [Joe Sandbox](https://www.joesandbox.com/): Cubre llamadas al sistema, cadenas y volcados de memoria. (Útil para ingeniería reversa e ingenieros de detección).

> [!WARNING]
> Confiar ciegamente en los resultados de un sandbox puede llevar a falsos negativos, detecciones ignoradas o conclusiones incorrectas.

Un sandbox tiene limitaciones, que pueden ser, pero no se limitan a:
1. **Técnicas de evasión**: los actores maliciosos pueden diseñar sus payloads para detectar y evadir sandboxes:
	- Revisiones de concientización ambiental: el malware puede revisar por signos de entornos virtualizados o aislados
	- Trucos contra la depuración y el sandbox: el malware detecta si se está usando un depurador y verifica si hay identificadores únicos de hardware
2. **Tiempo de ejecución y cobertura limitados**: Muchos sandbox terminan su análisis después de 2 a 5 minutos, lo que puede significar que muchas etapas del malware no se ejecutan del todo, además ataques con retraso de tiempo pueden evadir la detección
3. **Tráfico cifrado y ofuscado**: muchos sandboxes no descifran el tráfico SSL/TSL, que lleva a puntos ciegos; puede llevar a resultados donde el tráfico C2 por HTTPS aparezca sin ninguna payload visible o el malware utilizando DNS tunneling para ocultar datos en peticiones DNS
4. **Malware sin archivos y 'Living-off-the-land' (LotL)**: Algunas amenazas nunca tocan el disco, saltándose el análisis de sandbox tradicional empleando ataques de PowerShell y Persistencia por medio de WMI (Windows Management Instrumentation)

## Lecciones aprendidas
- Los hashes son las huellas dactilares de los archivos, ya que no cambian a menos que se modifique el archivo original
- Los atacantes pueden distribuir sus huellas por todo el disco para ocultar su actividad y dificultar el análisis
	- Algunas de las carpetas más comúnes son: `C:\Windows\Temp` y `C:\ProgramData`
- La obtención de un hash debe ser de todo lo que sea relevante en la investigación. Obtener hashes de archivos no relevantes es una pérdida de tiempo y puede llevar a un callejón sin salida
- En un entorno real, VirusTotal es de gran ayuda ya que indexa información relevante para el análisis de un archivo potencialmente malicioso
- Un sandbox (entorno de prueba) es una máquina virtual que se puede desechar. Contiene herramientas necesarias que ayudan a un analista a realizar un reporte
- No se debe confiar plenamente en los resultados de un sandbox ya que existe malware capaz de eludirlos y puede llevar a falsos negativos
- Dos de los sandbox más conocidos son **Hybrid-Analysis** y **Joe Sandbox**. Ambos se enfocan en tópicos diferentes
#### Referencias
- [Análisis de posible correo de phishing orientado al robo de credenciales bancarias](<../../../Investigaciones/Invest_Cloud payment declined/Análisis de posible correo de phishing orientado al robo de credenciales bancarias.md>)
- [TryHackMe — Intro to Cyber Threat Intel](<./TryHackMe — Intro to Cyber Threat Intel.md>)
- [TryHackMe — Network Traffic Basics](<../06_Network Traffic Analysis/TryHackMe — Network Traffic Basics.md>)