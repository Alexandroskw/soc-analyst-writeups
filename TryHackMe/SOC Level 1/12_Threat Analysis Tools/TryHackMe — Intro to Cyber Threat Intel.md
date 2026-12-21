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

| Indicador        | Recursos                                                                                       | Ejemplo                              | Ejemplos de IoA o TTP asociados                                           |
| ---------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------ | ------------------------------------------------------------------------- |
| IPv4/6           | - WHOIS (ASN, año de alojación)<br>- VirusTotal (Relaciones, escaneo con Shodan)               | `45.155.205.3`                       | IoA: repetidas fallas de SSH<br>TTP: `T1110.003`                          |
| Dominio /FQDN    | - WHOIS (año), RiskIQ o SecurityTrails<br>- urlscan.io                                         | `sitio-malicioso[.]net`              | IoA: oleada de consultas DNS a un dominio de un día de antiguedad         |
| URL              | - Reputación de URLhaus o AbuseIPD<br>- Comportamiento en urlscan.io<br>- Ejecución en Any.run | `hxxp://sitio-malicioso[.]net/login` | IoA: Solicitud `POST` desde el navegador a `/gateway.php` con una payload |
| Hash del archivo | - Puntuación en VirusTotal o Hybrid-Analysis                                                   | `daff89qhhkaya...`                   | TTP: `T1055` Process injection into `regsvr32.exe`                        |
| E-mail           | - Análisis de los headers con MXToolBox                                                        | `biling@fake-email.com`              | IoA: Fallo del SPF y registro reciente del dominio                        |
| Artefacto local  | - Reglas de sigma<br>- Consulta sobre la prealencia del EDR                                    | `HKCU\Software\Run\updater.exe`      | TTP: `T1060.001` Registry Run Keys                                        |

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

### CTI lifecycle

> [!NOTE]
> El CTI sigue un ciclo de vida de 6 fases que transforma los datos sin procesar en información contextualizada y orientada a la acción. Su objetivo es clasificar los incidentes de seguridad

##### Traffic Light Protocol (TLP)
Es un esquema de colores desarrollado por FIRST.org. Es una guía de cómo es que la inteligencia debe ser compartida.

| Etiqueta | Límite compartido                                                                                | Comportamiento típico de un L1                                                                  |
| -------- | ------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| CLEAR    | No hay resticción                                                                                | Publicar en la wiki interna o en la plataforma                                                  |
| GREEN    | Compartir con la comunidad interna pero no pública                                               | Subir a MISP/Slack restringida a compañeros SOC                                                 |
| AMBER    | A toda la organización, compartir externamente únicamente con los clientes que necesiten saberlo | Mantener dentro de la plataforma de CTI de la organización, referencialo, no copiar, en tickets |
| RED      | Solo a destinatarios asignados                                                                   | Almacenarlo en una nota cifrada: no publicar en el sistema de tickets sin autorización previa   |
> [!IMPORTANT]
> Mientras se investiga, el L1 debe asegurarse que la etiqueta TLP de un IoC viaje con el indicador dentro de cualquier plataforma o nota de triaje (solo si se da la etiqueta).

> [!CAUTION]
> Violar la etiqueta puede llevar a una brecha en las obligaciones contractuales y erosionar la fiabilidad con los patrones de inteligencia.

Los analistas se pueden encontrar inteligencia en diferentes formatos y protocolos. Es su responsabilidad compartir y actualizar a otros analistas sobre nuevos hallazgos acerca de técnicas de ataque.

> [!NOTE]
> El formato más habitual de encontrar inteligencia de amenazas es en el formato **STIX** (Structured Threat Information Expression). Este esquema fue desarrollado para describir y especificar indicadores de amenaza, relaciones y contexto en formato máquina.

#### Paso 1: Dirección — Definir la misión
Reunión de planificación con el líder de CTI y el administrador de la base de datos:
1. **Activo primario**: la base de datos de producción de PostreSQL
2. **Riesgos del negocio**: multas por violaciones de datos y pérdida de confianza de los clientes
3. **Controles disponibles**: el NGFW es capaz de bloquear direcciones IP y dominios (El EDR puede poner en cuarentena archivos con base en su hash)
4. **Objetivo inicial del CTI**: usar indicadores de la fuente de amenazas:
	1. Bloquear o alertar de direcciones IP sospechosas al firewall
	2. Detectar hashes de archivos maliciosos en la capa del EDR

**Formulando las preguntas**:
- *¿Qué IPs externas y dominios están siendo usados actualmente para explotar los servicios de PostgreSQL o filtrar los registros de la base de datos?*
- *¿Qué familias de malware apuntan a los drivers o credenciales de PostgreSQL y cuáles son sus archivos de hash?*

#### Paso 2: Recolección — Recolección de materia prima

| Fuente                                                                     | Fundamento                                     | Ejemplo                                                                        |
| -------------------------------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------ |
| **Fuente comercial** (proveedor del NGFW)                                  | Mismos modelos de firewall, alta confiabilidad | 37 IPv4 marcadas como filtradores de bases de datos C2 en las últimas 24 horas |
| **Open-Source** (AbuseIPDB filtrado por etiqueta *PostgreSQL-brute-force*) | Rápido, actualizaciones por la comunidad       | 15 IPs, 4 dominios                                                             |
| **MISP** (Interno a la compañía)                                           | Histórico de los incidentes                    | 2 hashes SHA-256 de robadores de credenciales de PgSQL                         |
| **Reportes de amenazas del proveedor**                                     | Perspectiva estratégica en los IoC claves      | Un nuevo hash de malware, 3 dominios de C2                                     |
#### Paso 3: Procesado — Normalización y correlación de datos
La normalización se asegura de que los datos sobre amenazas de varias fuentes se estandarice en un formato único para un análisis consistente. \
La correlación involucra la identificación de conexiones y enlaces entre los datos de diferentes fuentes y amenazas (también ayuda a identificar contradicciones).

El procesar la inteligencia de amenazas puede involucrar la ejecución de scripts en Python ya programados para:
1. Normalizar la sintaxis de los indicadores, como comprimir las IPv6, escribir los dominios en minúscula o eliminar las máscaras de subred
2. Correlación y elimina los duplicados comparando la tabla de indicadores dentro de la plataforma
3. Etiqueta cada entrada con su fuente, fecha y la etiqueta TLP
4. Convierte el conjunto final de inteligencia en dos archivos de acción:
	1. `firewall_blocklist.csv`. Reglas para el firewall que cubre el indicador, acción y comentarios
	2. `edr_hash_rules.yar`. Regla YARA para el EDR para bloquear por el hash

> [!IMPORTANT]
> La etiqueta TLP más estricta prevalece, el registro combinado hereda la etiqueta con más peso (por ejemplo `TLP: AMBER`)

#### Paso 4: Análisis — Volver la información en un juicio

> [!NOTE]
> Bloquear cada indicador o artefacto sospechoso de ser malicioso puede crear una sala de falsos positivos. Se podría requerir evaluar la relevancia y empatar entre la inteligencia obtenida y el estado actual de la investigación.

**Respondiendo preguntas de la fase 1**:
- *Indicadores del Firewall*: \
  *Verificación cruzada*: Una consulta de Splunk sobre los últimos 30 días muestra que una de las IPs del firewall intentó pero fracasó en abrir el puerto TCP 5432 contra la subred de producción. Se valida la aplicación del indicador
- *Indicadores de Hash*: \
  *Búsqueda reversa*: OpenCTI enlaza el nuevo hash a la familia de malware *PgSteal*. Las pruebas en Any.run demuestran un robo de credenciales. El hash es marcado como alta prioridad y la relevancia se confirma

#### Paso 5: Difusión —  Llevar la información a los consumidores adecuados

| Información         | Formato                                                                  | Por qué lo necesita                                                                     |
| ------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| Equipo del firewall | CSV + cambio de ticket                                                   | Establecen las reglas de bloqueo. Se documenta el riesgo y el indicador TLP             |
| Equipo de Endpoint  | Reglas YARA puestas en la consola del EDR                                | Carga las reglas en las políticas                                                       |
| Plataforma CTI      | Objetos de indicación con etiquetas completas                            | Mantiene el historial de artefactos, soporta futuras correlaciones y se apoya en el TLP |
| Administración      | Resumen de 200 palabras en el boletín semanal sobre riesgos cibernéticos | El reporte muestra la devolución de la inversión del proceso                            |

#### Paso 6: Retroalimentación — Ajuste y refinación del ciclo

> Las métricas y los informes del firewall y del EDR, muestran el avance en el establecimiento de un flujo de trabajo eficaz de inteligencia sobre amenazas

### CTI standars & frameworks
#### [MITRE ATT&CK](https://attack.mitre.org/versions/v12/matrices/enterprise/)
Provee una etiqueta a cada técnica (Por ejemplo `T1059.001` *PowerShell*). Da el contexto necesario a proveedores, compañeros de equipo y auditores sobre los comportamientos hostiles

> [!TIP]
> [MITRE D3FEND](https://d3fend.mitre.org/) \
> Lo opuesto al ataque. Cataloga cómo es que los defensores responden. Cada entrado corresponde a tácticas defensivas

#### Cyber Kill Chain
Fue desarrollada por Lockheed-Martin. Desglosa las acciones de un adversario en pasos.

> [!TIP]
> Para más detalles sobre Cyber Kill Chain, revisar [aquí](<../04_Cyber defence frameworks/TryHackMe — Cyber kill chain.md>)

#### CVE, CVSS y NVD
- **CVE (Common Vulnerabilities and Exposures)**: Provee un catálogo de vulnerabilidades descubiertas
- **CVSS (Common Vunlerability Scoring System)**: Una escala de severidad de 0 a 10 con modificadores temporales y ambientales para las vulnerabilidades
- **NVD (National Vulnerability Database)**: El repositorio canónico que enlaza los números CVE con las puntuaciones CVSS, exploits y productos afectados

#### Sharing and processing intel
Cuando una organización publica indicadores frescos, cada par que revisa y valida fortalece la defensa colectiva y contribuye a su mejora.

## Lecciones aprendidas
- El CTI es la primera línea de defensa, ya que obtiene la información de las amenazas
- Con base en la información recabada, el analista puede tomar una decisión sobre qué alerta merece ser la prioritaria
- El CTI debe ser consiente contra quien está actuando, si ya había habido otro comportamiento parecido y el qué debe de hacer la empresa
- Los datos en crudo no se pueden utilizar directamente, deben ser estandarizados y normalizados para su debido análisis
- Los indicadores de compromiso (IoC) son la evidencia de cómo el adversario irrumpió en la red
- Los indicadores de ataque (IoA) son la evidencia del comportamiento del adversario
- El memorizar una herramienta no es fundamental (y es irrelevante hasta cierto nivel), se debe reconocer el indicador de la alerta para saber donde observar
- Un buen CTI introduce fuentes confiables gradualmente para posteriormente ser la plataforma primaria de consulta de un analista
- El analista puede utilizar herramientas externas para obtener la información necesaria, por ejemplo Hybrid-Analysis o Any.Run
- Un analista debe de conocer de donde se originó cada indicador, por ejemplo si se originó de la telemetría interna o de algún otro servicio
- El TLP es un protocolo para saber cómo (y con quien) compartir la información de amenazas
- El CTI tiene un ciclo de vida de 6 etapas. En cada una se llega a una transformación de los datos obtenidos para, al final, clasificar los incidentes de seguridad
- Existen frameworks que ayudan a estandarizar y "hablar" el mismo idioma, por ejemplo MITRE ATT&CK, que proporciona una etiqueta a cada comportamiento hostil