# TryHackMe — Log Analysis with SIEM
**Dificultad** -> medium | **Date** -> 22-dic-2026 | **Type** -> Free \
**Sala** -> [Log analysis with SIEM](https://www.tryhackme.com/room/loganalysiswithsiem)

## Introducción
Sala enfocada a cómo un SIEM puede ser utilizado para detectar y analizar comportamientos maliciosos

## Solución
### Benefits of SIEM for analysis

| Beneficio            | Descripción                                                                                                                                                                                                      |
| :------------------: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Centralización       | El SIEM permite obtener los datos de dispositivos de red, servicios en la nube, etc., en un solo lugar. El analista solo tiene que buscar en un solo lugar en vez de cambiar de sistema durante la investigación |
| Correlación          | Permite a un analista enlazar eventos separados en uno solo para completar la línea de tiempo de los eventos                                                                                                     |
| Histórico de eventos | Permite ver eventos pasados además de la actividad reciente; permitiendo avistar patrones o amenazas que pudieron ser iniciadas anteriormente pero no se avistaron en su momento                                 |

### Log sources overview

| Origen         | Descripción                                                                                                                                                          | Ejemplos                    |
| :------------: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| Basado en Host | Dispositivos individuales dentro de una organización. Una cantidad significativa de datos es enviada al SIEM desde estos dispositivos                                | Workstations y servidores   |
| Basado en red  | Dispositivos de red en la organización. Pueden proveer información valiosa cuando se correlacionan datos de diferentes fuentes                                       | Firewalls, routers, IDS/IPS |
| Basado en red  | Los atacantes obtienen acceso al entorno de la organización a través de vulnerabilidades web, es esencial monitorear los logs de las aplicaciones de la organización | Aplicación web              |
> [!IMPORTANT]
> Un desafío al que se enfrenta un analista cuando trabaja con un SIEM es el tiempo. Sobre todo el cómo es registrado a través de diferentes fuentes ya que los logs pueden venir de sistemas en diferentes zonas horarias.

> [!TIP]
> La **normalización** es el convertir los diversos formatos de los logs en uno solo. Así es más fácil analizar cuando se está haciendo correlación de eventos

### Windows logs

| Sistema      | Descripción                                                                                                                                                                                                 |
| :----------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sysmon       | Registra una gran cantidad de actividades que pueden ayudar a identificar procesos maliciosos en ejecución, conexiones de red, posibles procesos de inyección, cambios en el registro, entre otros eventos. |
| WinEventLogs | Contienen una gran cantidad de archivos de logs únicos. Sin embargo los más populares son los de seguridad, sistema y aplicación                                                                            |

> [!NOTE]
> **Sysmon** es una herramienta secundaria, pero en algunos casos es la herramienta principal de logs en Windows.

> [!TIP]
> A pesar de que los logs de seguridad, sistema y aplicación son los más populares, Windows Event Logs contiene más de 200 canales de logs diferentes.

---

````spl
```Consulta para buscar la dirección IP y la imagen principal```
EventCode=3 ComputerName=WIN-105 DestinationPort=5678
| table _time ComputerName Image SourceIp DestinationIp DestinationPort
````

````spl
```Consulta para buscar el Hash MD5 del proceso```
EventCode=1 ComputerName=WIN-105 *SharePoInt.exe*
| table _time ComputerName Image Hashes ParentImage
````

````spl
```Consulta para buscar la tarea programada para persistencia```
EventCode=1 *cmd* ComputerName=WIN-105 *SharePoInt.exe*
| table _time ComputerName ParentImage ParentCommandLine Image CommandLine Hashes
````

### Linux Logs
## Lecciones aprendidas
