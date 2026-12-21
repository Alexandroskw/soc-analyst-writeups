# TryHackMe — Intro to Cyber Threat Intel
**Dificultad** -> easy | **Date** -> 21-dic-2026 | **Type** -> Free \
**Sala** -> [Intro to Cyber Threat Intel](https://www.tryhackme.com/room/cyberthreatintel)

## Introducción
Sala enfocada en la introducción a la inteligencia de ciberamenazas y los temas relacionados como los estándares y frameworks relacionados.

## Solución
### Cyber threat Intelligence

> [!TIP]
> La inteligencia de amenazas provee el contexto que ayuda a un analista a tomar la decisión de qué alerta (de las cientos que puede haber) representa un riesgo real.

> El CTI (Cyber Threat Intelligence) no es exclusivo de los especialistas en inteligencia, es una herramienta de primera línea que hace que la evaluación del SOC en una acción calculada.

El CTI debería responder las preguntas:
- **¿Quién o qué está del otro lado del indicador de la alerta?**
- **¿Cómo se comportaba en el pasado?**
- **¿Cómo es que mi organización responde y qué puedo hacer ahora?**

#### From raw data to usable intelligence

| Capa         | Definición                                       | Ejemplo                                                          | Acción SOC L1           |
| ------------ | ------------------------------------------------ | ---------------------------------------------------------------- | ----------------------- |
| Datos        | Un observable sin procesar                       | Una IP (`45.155.205.3:443`)                                      | Capturar el artefacto   |
| Información  | Datos y anotaciones basadas en hechos            | *IP registrada por Hetzner, vista por primera vez en 2023-07-14* | Registrar sus atributos |
| Inteligencia | Información analizada que responde *¿Ahora qué?* | *Pertenece al C2 Bumblebee. Bloquear inmediatamente*             | Escalar o suprimir      |

> [!IMPORTANT]
> Un analista L1 es el encargado de hacer que los artefactos sean usables y enriquecerlos hasta que califique como inteligencia o demostrar que no lo es.

Mientras los datos se vuelven inteligencia:
- **Indicator of Compromise (IoC)**: Evidencia de la brecha
- **Indicator of Attack (IoA)**: Una acción maliciosa
- **Tactics, Techniques and Procedures (TTP)**: Metodologías detalladas de un adversario expresadas en las descripciones e IDs de MITRE ATT&CK

#### Indicator types essential to first-line triage

> [!TIP]
> Memorizar las herramientas es menos importante que reconocer qué tipo de indicador proporciona la alerta y saber donde observar

| Indicador        | Ejemplo                              | Recursos                                                                                       | Ejemplos de IoA o TTP asociados                                           |
| ---------------- | ------------------------------------ | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| IPv4/6           | `45.155.205.3`                       | - WHOIS (ASN, año de alojación)<br>- VirusTotal (Relaciones, escaneo con Shodan)               | IoA: repetidas fallas de SSH<br>TTP: `T1110.003`                          |
| Dominio /FQDN    | `sitio-malicioso[.]net`              | - WHOIS (año), RiskIQ o SecurityTrails<br>- urlscan.io                                         | IoA: oleada de consultas DNS a un dominio de un día de antiguedad         |
| URL              | `hxxp://sitio-malicioso[.]net/login` | - Reputación de URLhaus o AbuseIPD<br>- Comportamiento en urlscan.io<br>- Ejecución en Any.run | IoA: Solicitud `POST` desde el navegador a `/gateway.php` con una payload |
| Hash del archivo | `daff89qhhkaya...`                   | - Puntuación en VirusTotal o Hybrid-Analysis                                                   | TTP: `T1055` Process injection into `regsvr32.exe`                        |
| E-mail           | `biling@fake-email.com`              | - Análisis de los headers con MXToolBox                                                        | IoA: Fallo del SPF y registro reciente del dominio                        |
| Artefacto local  | `HKCU\Software\Run\updater.exe`      | - Reglas de sigma<br>- Consulta sobre la prealencia del EDR                                    | TTP: `T1060.001` Registry Run Keys                                        |

> Mantener una carpeta de favoritos en el navegador o un panel de inicio en el SIEM que abra las búsquedas favoritas con el indicador resaltado ya prellenado

#### Feeds, platforms and why the distinction matters
- **Feed**: una transmisión programada de indicadores usualmente entregados en varios formatos como CSV, JSON, STIX (o a través de TAXII)
- **Platform**: Un repositorio estructurado que almacena indicadores, registra enriquecimiento, mapas de relaciones y asegura los permisos compartidos. (MISP y OpenCTI lideran los ejemplos de Open-Source)

> [!NOTE]
> Las buenas practicas de CTI introducen fuentes gradualmente confirmando que están alineadas con el modelo de amenazas de la organización y las promueve dentro de la plataforma solo después de asegurar su viabilidad.
> La plataforma se convierte en la única fuente de fiabilidad. (El analista primero la consulta, garantizando que las descripciones de los indicadores evolucionen en lugar de bifurcarse)

#### Sources of cyber threat intelligence
Un analista debe de conocer y notar de donde se originó un indicador. Hay 4 fuentes de búsqueda donde un analista se encontrará durante su práctica:
- **Telemetría interna**: logs del SIEM, detecciones del EDR, envíos a la bandeja de entrada de phishing proveen la relevancia más inmediata
- **Servicios comerciales**: fuentes premium de proveedores, sandboxes de pago y analíticas de fuentes privadas. (Tienen alta fidelidad pero pueden tener límites en la exportación y el uso compartido basado en su licencia)
- **Open-Source Intelligence (OSINT)**: AbuseIPD, URLhaus, blogs públicos con IoCs y investigaciones académicas. (Deben ser confirmadas primero antes de ser aplicadas)
- **Comunidades e ISACs**: Listas específicas de un sector marcadas con etiquetas y ricas en contexto

#### Threat Intelligence Classification
- **Strategic Intel**: Inteligencia de alto nivel que revisa dentro del panorama de las amenazas de la organización y mapea las áreas de riesgo basadas en tendencias, patrones y amenazas emergentes que pueden impactar en las decisiones del negocio.
- **Tactical Intel**: Evaluaciones del comportamiento de los adversarios mediante el análisis de tácticas, técnicas y procedimientos (TTPs).
- **Operational Intel**: Detalles específicos de la campaña sobre los motivos y el intento de realizar un ataque.
- **Technical Intel**: Indicadores atómicos y artefactos como IPs, hashes relacionados a un ataque.

## Lecciones aprendidas
