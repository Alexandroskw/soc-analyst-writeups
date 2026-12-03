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
> Entre más servicios estén expuestos, por ejemplo RDP, SMTP, HTTP/S, más amplia es la [superficie de ataque](<../07_Network Security Monitoring/TryHackMe — Network Discovery Detection.md>) de los actores maliciosos buscando cualquier oportunidad para obtener un Acceso Inicial.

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

## Lecciones aprendidas
