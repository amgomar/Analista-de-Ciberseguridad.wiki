# Indice de contenidos guía del CCN-CERT

* 1 Bienvenida y objetivos --> Gestión de Ciberincidentes ENS

* 2 Conceptos básicos

* 3 Equipos especializados --> SOC -- CSIRT -- CERT --  CSIRT.es --  RNS -- CCN-CERT   --   INCIBE-CERT  --  ESP-DEF-CERT

* 4 Ciberamenazas

* 5 Ciberincidente y tipos

* 6 Peligrosidad o clasificación de ciberincidentes

* 7 Impacto potencial --> Niveles de impacto de los ciberincidentes 

* 8 Gestión de incidentes --> ¿Que , Cuales , Donde , Cuando , Como , porque o cual es su origen?

* 9 CCN-CERT --> CIRC Computer Incident Response Capability --  ERI “Computer Emergency Response Team” (CERT) o “Computer Security Incident Response Team” 
* (CSIRT) -- CCN-CERT Capacidad de Respuesta a Incidentes de Seguridad de la Información del Centro Criptológico Nacional (CCN) - - Servicios esenciales e infraestructuras críticas y estratégicas -- Principales amenazas -- Autoridades competentes  y ámbitos de competencia --  Estructura de la ciberseguridad en el sistema de Seguridad Nacional -- Gobernanza en España - Directiva NIST 

* 10 Fases de la gestión de incidentes --> ( Preparación - Identificación - Contención - Mitigación - Recuperación - Post-Incidente)

* 11 Fase 1. Preparación --> Grado madurez de la organización --> Implantacion de medidas para detectar brechas de seguridad --> Playbooks y su importancia --> Elaboración de playbooks

* 12 Fase 2. Identificación y confirmación Sistema de Alerta temprana (SAT-SARA   --   SAT- INET   --   SAT-ICS )  --> Soporte de respuesta a incidentes

* 13 Fase 3. Contención --> PAsos a realizar Que hacer para contener incidente

* 14 Fase 4. Mitigación --> Pasos a realizar 

* 15 Fase 5. Recuperación --> Recomendaciones  --> Recuperación de la información y servicios en caso de ransomware --> herramientas y utilidades online existentes, que permiten el descifrado de ciertos especímenes de ransomware ordenadas por familia

* 16 Fase 6. Post-Incidente --> las lecciones aprendidas.

* 17 Fase 7. Prevención --> Establecer políticas: (de seguridad en el dominio -- de seguridad en la red -- Actuaciones en los antispam --  Realización de copias de seguridad)

* 18 Notificación e intercambio de información con el CERT de referencia

* 19 LUCIA (Listado Unificado de Coordinación de Incidentes y Amenazas) herramienta de gestión de tickets que permite al organismo del ámbito de aplicación del ENS gestionar cada uno de sus ciberincidentes, --> etapa de seguimiento  

* 20 Tickets y su clasificación -> 4 tipos de ticket 

* 21 Gestión de tickets -> Ciclo de vida de un ticket - Fechas de los tickets - Gestión de incidentes SAT - Gestión de incidentes en instancias de LUCIA - notificación de incidentes a otros organismos,

* 22 Caso 1. Universidad de Barcelona en 2019 --> virus a través de un correo electrónico con un virus

* 23 Caso 2. Servicio Canario de la Salud en 2020 --> correo electrónico de phishing que le llevó a descargar malware en su equipo

* 24 Caso 3. Ministerio de Educación y Formación Profesional --> ataque reciente a una administración pública española -> infiltrarse en el sistema mediante un exploit en una aplicación web mal parcheada.

* 25 Caso 4. Agencia gubernamental --> ataque de ransomware --> vulnerabilidad en el software del servidor de archivos para infiltrarse en la red

* 26 Caso 5. Administración pública --> recibe un correo electrónico sospechoso que le pide hacer clic en un enlace

* 27 Caso 6. Servidor de la red de una administración pública --> hackers utiliza una técnica de ingeniería social para obtener credenciales de acceso a un servidor de la red --> software utilizado por la administración pública tiene una vulnerabilidad que les permite instalar software malicioso en los equipos de la red.

* 28 Caso 7. Ataque al Ayuntamiento de Jerez de la Frontera en 2019 --> Vector de entrada: Ransomware Ryuk.

* 29 Caso 8. Ataque al SEPE en 2021 --> Vector de entrada: Ransomware Ryuk --> afectó a sus sistemas informáticos y paralizó temporalmente la atención al público y la gestión de prestaciones y subsidios

* 30 Caso 9. Ataque a la Junta de Castilla y León en 2020 --> Vector de entrada: Ransomware --> ataque de ransomware que afectó a sus sistemas informáticos y causó interrupciones en algunos servicios públicos

* 31 Caso 10. Ataque de ransomware en un hospital público --> Vector de entrada: Ransomware --> ataque de ransomware que afecta a todos sus sistemas informáticos

* 32 Caso 11. Robo de datos personales en una base de datos pública --> información personal de ciudadanos españoles es atacada y se roban los datos personales de millones de personas

* 33 Caso 12. Ataque de phishing dirigido a una institución financiera --> atacada por un correo electrónico de phishing que aparenta ser legítimo y engaña a varios empleados para que revelen información confidencia

* 34 Caso 13. Ataque de denegación de servicio a una empresa de telecomunicaciones --> atacada por un ciberataque de denegación de servicio que afecta a sus servicios de Internet y telefonía.

* 35 Caso 14. Ataque a un operador de servicios de salud --> ataque de malware que compromete los sistemas de registro médico y la privacidad de los pacientes. --> Impacato :El ataque compromete los sistemas de registro médico y la privacidad de los pacientes, lo que puede poner en riesgo su información personal y su salud.  --> Activos afectados  10.000 registros médicos comprometidos.

* 36 Conclusión

***


##  2 Conceptos básicos

* Activo --> Cualquier recurso necesario para que la institución pueda proveer de manera correcta los servicios de la información.
* Evento --> Acontecimiento inesperado que modifica el funcionamiento normal y esperado de los sistemas. Por sí mismo no tiene por qué ser un suceso negativo, puede ser neutro o incluso positivo.
* Vulnerabilidad --> Es una debilidad que presentan los activos o sistemas que puede ser atacada, produciendo daños o materializando una amenaza.
* Amenaza --> Circunstancia desfavorable con cierta probabilidad de que ocurra. En caso de que esta amenaza se materialice, puede provocar consecuencias negativas sobre los activos. Las amenazas pueden ser muy variadas:

De origen natural: inundaciones, incendios, terremotos, etc.
Incidencias en la infraestructura de respaldo: suministro eléctrico, refrigeración, conectividad
Fallos en los sistemas informáticos y de comunicaciones: errores de escritura de código que producen alteraciones en el funcionamiento de las aplicaciones, fallos en el hardware, en los sistemas, en las medidas de control
Errores de origen humano: pueden ser accidentales o deliberados. Algunos de ellos pueden ser errores en el uso del software, robo de información, espionaje, robo de credenciales (usuario y contraseña), incidencias producidas por desconocimiento, etc.
* Riesgo --> Es la posibilidad de que un sistema sufra un incidente de seguridad y que la amenaza se materialice.
* Impacto o consecuencia --> Conjunto de potenciales efectos negativos sobre los activos y/o la institución que se pueden dar como consecuencia de un incidente de ciberseguridad.
* Probabilidad --> Posibilidad de que se produzca un hecho, suceso o acontecimiento, en nuestro contexto, la posibilidad de que se materialice la amenaza
* Nivel de riesgo --> Es un indicativo o estimación de lo que puede suceder y es el producto del impacto que provocaría un incidente de ciberseguridad por la probabilidad de que este suceda.
* IoAs (Indicadores de ataque) --> Son señales que indican una actividad potencialmente maliciosa en curso o un patrón de comportamientos que podrían indicar un ataque en sus fases tempranas.
```
Se centran en el porqué o intención de un actor o de un grupo de amenazas. Por tanto, no se basan en firmas conocidas, sino que analizan las tácticas, técnicas y patrones de comportamiento típicas de los atacantes. 
Constituyen cualquier evidencia física o digital que indica que es probable que ocurra un ciberataque. Son dinámicas

Ejemplos: metadatos de ejecución de código, secuencia de eventos. 
```

* IoCs (indicadores de compromiso) --> Son evidencias específicas y concretas que demuestran que un sistema o red ha sido comprometido. 

```
Los IoCs se basan en firmas y patrones conocidos asociados con virus, malware u otras amenazas que suelen figurar en bases de datos públicas. 
Ejemplos: hashes, direcciones IP.
```
##  3 Equipos especializados --> SOC -- CSIRT -- CERT --  CSIRT.es --  RNS -- CCN-CERT   --   INCIBE-CERT  --  ESP-DEF-CERT

SOC Security Operations Center
```
Centro de Operaciones de Seguridad es un equipo de profesionales de seguridad TI que supervisa la infraestructura de sistemas de tecnologías de la información 24/7 para detectar incidentes o eventos inesperados de ciberseguridad en tiempo real.
Funciones:
- Preparación, planificación y prevención.
- Supervisión, detección y respuesta.
- Recuperación y mejoras.
```

CSIRT Computer Security Incident Response Team 

```
Equipo de Respuesta a Incidentes de Seguridad informática. Es una entidad o equipo que tiene la responsabilidad de coordinar y respaldar la respuesta a un evento o incidente de seguridad informática.

Funciones:

Información de seguridad y gestión de incidentes.
Análisis de eventos: monitorización y detección.
Gestión de vulnerabilidades: descubrimiento, investigación, análisis, coordinación y respuesta.
Transmisión del conocimiento, consultoría técnica y sobre políticas y comunicación.
```

CERT Computer Emergency Response Team

```
Equipo de Respuesta ante Emergencias Informáticas. Término que es marca registrada por la Universidad Carnegie Mellon, Pensilvania (EE.UU.).

Opera como un “socio con el gobierno, la industria, el cumplimiento de la ley y el mundo académico para mejorar la seguridad y la capacidad de recuperación de los sistemas y redes informáticos... “Un CERT estudia “problemas que tienen implicaciones generalizadas de ciberseguridad y desarrolla métodos y herramientas avanzados”.

Funciones:

Prevención
Gestión
Respuesta a incidentes
```

CSIRT.es
```
Plataforma independiente de coordinación compuesta por CERT/CSIRT de ámbito nacional y cuyo objetivo es la protección del ciberespacio español, intercambiando información y actuando frente a problemas de seguridad informática en las redes españolas.

Miembros:

Ámbito estatal: CCN-CERT, INCIBE, MMCCE
Ámbito regional: CSIRT-CV (primer CERT autonómico), Andalucía-CERT, Basque Cybersecurity Centre, CSIRT CARM-Región de Murcia, CSIRT.gal-Galicia…
Representantes de la comunidad educativa: IRIS-CERT
Fuerzas y Cuerpos de Seguridad del Estado: Policía Nacional, Guardia Civil
Empresas privadas y clientes finales
```

RNS Red Nacional de SOC
```
Impulsada por el Centro Criptológico Nacional.  
Integra y coordina los Centros de Operaciones de Ciberseguridad (SOC) del sector público.
Finalidad: mejorar la protección y defensa del ciberespacio español mediante la coordinación de los SOC de las Administraciones Públicas.
```

Equipos de Respuesta ante Emergencias Informáticas (CERT) de Referencia:
* CCN-CERT
* INCIBE-CERT
* ESP-DEF-CERT


##  4 Ciberamenazas

¿Sabes cuáles son las principales ciberamenazas?

1- Ciberespionaje --> Robo de información en beneficio propio o de un tercero, pudiendo ser un Estado o una organización.

2- Ciberdelito --> Busca un beneficio económico, extorsionar, ocasionar daños reputacionales, explotación sexual…

3- Ciberterrorismo --> Busca generar terror o miedo generalizado en una población, clase dirigente o gobierno. Ataque a infraestructuras críticas.

4- Ciberactivismo --> Tiene como objetivo algún tipo de reivindicación ideológica.

5- Ciberguerra -->  Uso de las vulnerabilidades técnicas y tecnológicas de un país por parte de otro para atacarlo y destruir sus infraestructuras críticas

##  5 Ciberincidente y tipos

* Definiciones : 
```
1-Todo hecho que tenga efectos adversos reales en la seguridad de las redes y sistemas de información. 
2- Acción desarrollada a través del uso de redes de ordenadores u otros medios, que se traducen en un efecto real o potencialmente adverso sobre un sistema de información y/o la información que trata o los servicios que presta.
3- Incidente relacionado con la seguridad de las Tecnologías de la Información y las Comunicaciones que se produce en el Ciberespacio. Este término engloba aspectos como los ataques a sistemas TIC, el fraude electrónico, el robo de identidad, el abuso del Ciberespacio, etc.
4-  Es un evento adverso a los Sistemas de Información que aunque se haya materializado puede haberlos dañado o no dependiendo del entorno y el contexto. Cabe decir que no siempre es causado de manera intencionada, sino que en algún caso es fruto del azar, negligencias o desconocimiento de usuarios o administradores, etc.
```

* Tipos de Ciberincidente: Contenido abusivo - Código dañino - Obtención de información - Intentos de intrusión - Intrusión -Disponibilidad - Compromiso de la información - Fraude - APT: Amenazas Persistentes Avanzadas

```
1- Contenido abusivo --> Spam. - Delitos de odio. - Pornografía infantil o contenido sexual inadecuado.- Violencia. - Ciberbullying. - Chantajes. - Acoso.

2 Código dañino
* Infección del sistema con algún tipo de virus o malware.
* Servidor de Command and Control: hacerse con el control remoto de sistemas.
* Distribución de malware: utilización de vectores como el correo electrónico, enlaces maliciosos, archivos, webs fraudulentas.

3 Obtención de información
* Escaneo de redes: conocer la configuración y componentes de una red.
* Análisis de tráfico o paquetes (sniffing) de la red.
* Ingeniería social.

4 Intentos de intrusión
* Explotación de vulnerabilidades conocidas de las tecnologías.
* Intentos de acceso por robo o vulneración de credenciales.
* Ataque desconocido: utiliza código o exploit que no se había utilizado ni identificado previamente.

5 Intrusión
* Compromiso de cuenta con privilegios: el atacante ha conseguido entrar en un sistema con una cuenta o usuario con privilegios.
* Compromiso de cuenta sin privilegios.
* Compromiso de aplicaciones por medio de una vulnerabilidad o fallo de software.
* Robo: entrada física y robo de algún sistema o componente tecnológico.

6 Disponibilidad

* Denegación de Servicio (DoS) o Denegación de Servicio Distribuida (DDoS): envío masivo de solicitudes a un sistema, desbordándolo y produciendo un enlentecimiento o interrupción de un servicio.
* Mala configuración: una configuración incorrecta de software o un error al escribir el código puede producir una interrupción o caída del sistema o servicio.
* Sabotaje.
* Interrupciones por causas ajenas: desastres naturales.

7 Compromiso de la información
* Acceso no autorizado a información.
* Modificación no autorizada de información.
* Pérdida de datos por un fallo o por una actividad maliciosa intencionada

8 Fraude
* Uso no autorizado de recursos.
* Ataques de insiders: trabajadores descontentos, despedidos…
* Vulneración de los derechos de autor: por ejemplo, instalación de software sin licencia.
* Suplantación de identidad.
* Phishing, smishing y vishing.

9 APT: Amenazas Persistentes Avanzadas
* Ataques dirigidos y sofisticados.
* Capacidad de ataque persistente de forma continuada en el tiempo
* Tácticas de anonimato y persistencia avanzadas.
* Realizados por grupos muy organizados (grupos delictivos, empresas, estados…)

```

## * 6 Peligrosidad o clasificación de ciberincidentes

No todos los ciberincidentes poseen las mismas características ni la misma peligrosidad, es necesario disponer de una taxonomía de los ciberincidentes, lo que ayudará posteriormente a su análisis, contención y erradicación. 

Los factores que podemos considerar a la hora de establecer criterios de clasificación son, entre otros:
```
Factores para establecer criterios de clasificación
* Tipo de amenaza: código dañino, filtrado de información…
* Origen de la amenaza: interna o externa.
* Categoría de seguridad de los sistemas afectados.
* Perfil de los usuarios afectados.
* Número y tipo de los sistemas afectados.
* Impacto en la institución: protección del dato, prestación de servicios, reputación o implicaciones legales.
* Requerimientos legales o regulatorios.
```
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/4b939095-56ab-44f3-b36f-5b7bb6e9374a)





## * 7 Impacto potencial --> Niveles de impacto de los ciberincidentes 

## * 8 Gestión de incidentes --> ¿Que , Cuales , Donde , Cuando , Como , porque o cual es su origen?

## * 9 CCN-CERT --> CIRC Computer Incident Response Capability --  ERI “Computer Emergency Response Team” (CERT) o “Computer Security Incident Response Team” 
## * (CSIRT) -- CCN-CERT Capacidad de Respuesta a Incidentes de Seguridad de la Información del Centro Criptológico Nacional (CCN) - - Servicios esenciales e infraestructuras críticas y estratégicas -- Principales amenazas -- Autoridades competentes  y ámbitos de competencia --  Estructura de la ciberseguridad en el sistema de Seguridad Nacional -- Gobernanza en España - Directiva NIST 

## * 10 Fases de la gestión de incidentes --> ( Preparación - Identificación - Contención - Mitigación - Recuperación - Post-Incidente)



## Test evaluación 

1- Posibilidad de que u sistema sufra un inciodente de seguridad y de que la amenaza se materializé.
Riesgo 

2- Un soc es 

3- Principales ciber amenazas 

4- 

5 

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/fb594f6e-42f9-4a2b-9775-70491e073267)

6- Son autoridades competentes en materia de seguridsad de las redes y los sistemas de información las siguientes 


![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/60c0b29f-a836-4fb7-b2e9-6bc7dad5ebf2)

7 Que organismo es el encargaso de la asistencia al presidente 


![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/38208429-f331-413a-823f-bd82d89c93ca)


8 

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/63e9881d-dc42-48f8-8e34-fbe63c754b70)

9 
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/5f3d3c63-894b-4a80-8687-169c8fe8349b)


10 

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/d663de2a-db8e-4fb3-a339-0ab5f3f5cff8)

11

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/12ff4c44-a10d-4c46-afc8-0e56f2f056e2)


12 

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/d256d3b0-a7e3-494c-afdd-df3305dca230)

13 

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/b32af699-497d-401c-8bb2-633df066cce4)


14 

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/4199b566-104d-4487-8b9e-28768b2f2b97)


15 

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/6a576f53-e290-47e5-88e3-a0503ec91136)


16 

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/cf39427e-20e2-4278-8cfe-56fcdd74d32f)


17 


![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/144c0d05-56d6-41e0-a1ed-c293714334bb)


18 

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/5798a631-1de4-4cc4-a27b-9cafe82b2f99)

19 

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/86a775a2-7856-4a75-b1d8-e09dc31c3897)

20 


![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/d61085c0-90fb-4bdd-9b4e-cf8927815221)


# Sistemas de detección y prevención de intrusiones (IDS/IPS)
```
Contenidos
Conceptos generales de gestión de incidentes, detección de intrusiones y su prevención
Identificación y caracterización de los datos de funcionamiento del sistema
Arquitecturas más frecuentes de los sistemas de detección de intrusos
Relación de los distintos tipos de IDS/IPS por ubicación y funcionalidad
Criterios de seguridad para el establecimiento de la ubicación de los IDS/IPS
Conceptos generales de gestión de incidentes, detección de intrusiones y su prevención
Identificación y caracterización de los datos de funcionamiento del sistema
Arquitecturas más frecuentes de los sistemas de detección de intrusos
```

## IDS
Definición de IDS
Un IDS es un dispositivo de hardware o aplicación de software que usa firmas de intrusión conocidas para detectar y analizar el tráfico de red entrante y saliente en busca de actividades anormales. un IDS puede detectar al momento un ataque cibernético o una intrusión en la red, por lo general no tienen la capacidad de detener el ataque. Se puede comparar a una alarma digital que alerta de un peligro pero no hace para mitigarlo.

Esta monitorización se realiza a través de:

La comparación de archivos del sistema contra firmas de malware
Procesos de escaneo que detectan signos de patrones maliciosos
Monitoreo del comportamiento del usuario para detectar intenciones maliciosas
Monitoreo de configuraciones y configuraciones del sistema
Monitoreo del tráfico de red entrante y saliente de los dispositivos.
Cuando se detecta una violación de la política de seguridad, un virus o un error de configuración, un IDS puede expulsar a un usuario infractor de la red y enviar una alerta al personal de seguridad. Sin embargo, un IDS tiene inconvenientes inherentes, como la imposibilidad de detectar amenazas recientemente descubiertas 0 Day debido a su dependencia de firmas de intrusión previamente conocidas y la incapacidad de detectar ataques entrantes.

 Tipos de IDS

```
Tipos de IDS

 * Sistema de detección de intrusos en la red (NIDS): NIDS supervisa el flujo de tráfico que entra y sale de los dispositivos, lo compara con ataques conocidos y señala las sospechas.

 * Sistema de detección de intrusos basado en host (HIDS): Supervisa y ejecuta archivos importantes en dispositivos independientes (hosts) para paquetes de datos entrantes y salientes y compara las instantáneas actuales con las tomadas anteriormente para comprobar si se han eliminado o modificado.
```


Metodologías de detección

```
Normalmente se utilizan tres metodologías de detección por parte de los IDS para detectar incidentes:

* La detección basada en firmas compara las firmas con los eventos observados para identificar posibles incidentes. Se trata del método de detección más sencillo, ya que compara únicamente la unidad de actividad actual (como un paquete o una entrada de registro con una lista de firmas) mediante operaciones de comparación de cadenas.
* La detección basada en anomalías compara las definiciones de lo que se considera actividad normal con los eventos observados para identificar desviaciones significativas. Este método de detección puede ser muy eficaz para detectar amenazas desconocidas hasta ahora.
* El análisis de estados del protocolo compara perfiles predeterminados de definiciones generalmente aceptadas para la actividad benigna del protocolo para cada estado del protocolo con eventos ya observados con el fin de identificar desviaciones.
```


## IPS
¿Qué es un IPS?
Un IPS, complementa a las funciones de los IDS, llevando a cabo una inspección proactiva del tráfico entrante para detectar y eliminar solicitudes maliciosas. Para proteger las aplicaciones, una configuración típica de IPS utiliza firewalls de aplicaciones web y soluciones de filtrado de tráfico.

El IPS es capaz de evitar ataques mediante la eliminación de paquetes maliciosos, bloqueando direcciones IP ofensivas y alertando al personal de seguridad sobre posibles amenazas. Este sistema utiliza una base de datos preexistente para el reconocimiento de firmas y puede programarse para reconocer ataques basados [​](https://www.puntadelanza.eu/IFCT0109/docs/MF0488_3/ids_ips#contenidos)​en el tráfico y anomalías de comportamiento.

A pesar de su efectividad en la detección de vectores de ataque conocidos, algunos sistemas IPS tienen limitaciones debido a su dependencia excesiva de reglas predefinidas, lo que los hace susceptibles a falsos positivos.

Tipos de Amenazas IPS

```
Posibles ataques detectados y prevenidos por IPS

* Suplantación del Protocolo de Resolución de Direcciones (ARP): Este ataque redirige el tráfico de un sistema legítimo al atacante. Los mensajes ARP falsos enviados por un atacante crean un vínculo entre la dirección MAC del atacante y la dirección IP de un sistema atacado.
* Desbordamiento del búfer: Este ataque utiliza vulnerabilidades en el desbordamiento del búfer para sobrescribir la memoria y corromper la ejecución de una aplicación.
* Denegación de servicio distribuida (DDoS): Un ataque DDoS es una inundación masiva de tráfico desde ordenadores distribuidos con la intención de saturar un sistema haciéndolo no disponible para peticiones legítimas.
* Fragmentación IP: Este ataque explota los mecanismos de fragmentación de datagramas confundiendo al sistema objetivo sobre cómo reensamblar los datagramas TCP/UDP.
* Huellas digitales del sistema operativo (SO): Estos ataques aprovechan las vulnerabilidades del sistema operativo.
* Ping de la muerte: Utilizando un comando ping, un atacante envía paquetes sobredimensionados o malformados que bloquean un sistema.
* Escaneo de puertos: Se trata de un ataque a un puerto, buscando un puerto abierto y desprotegido para explotarlo.
* Sondas de bloque de mensajes de servidor (SMB): Se trata de una captura de peticiones de autenticación del protocolo SMB para retransmitirlas al host del atacante.
* Smurf: Se trata de un ataque DDoS que utiliza paquetes del Protocolo de Mensajes de Control de Internet (ICMP) para saturar un sistema.
* Evasión de Capa de Conexión Segura (SSL): Se aprovecha del cifrado SSL y de la seguridad de la capa de transporte (TLS) para ocultar contenido malicioso con el fin de evitar su detección y burlar la seguridad de la red.
Inundación SYN: En este ataque, un volumen considerable de paquetes SYN (de sincronización) enviados como solicitudes de conexión saturan un servidor o cortafuegos.
```

```
Tipos de IPS

* NIPS - Network-based intrusion prevention system
Un sistema de prevención de intrusiones basado en la red se implementa en línea en la infraestructura de la red y examina todo el tráfico en toda la red.

* WIPS - Wireless intrusion prevention system
Un sistema de prevención de intrusiones inalámbrico forma parte de la infraestructura de la red inalámbrica y examina todo el tráfico inalámbrico. Supervisa el espectro de radio para comprobar el acceso no autorizado y toma medidas para encontrarlo. Puede detectar y prevenir amenazas como puntos de acceso comprometidos, falsificación de MAC, ataques de denegación de servicio, configuración incorrecta en los puntos de acceso, honeypot, etc.

* HIPS - Host-based intrusion prevention system
Un sistema de prevención de intrusiones basado en el husped reside en los dispositivos finales del cliente, el ordenador o el servidor, y se encarga de monitorear los eventos y archivos que se encuentran en ellos. Los HIPS funcionan mejor en tándem con un NIPS y sirven para bloquear las amenazas que han conseguido pasar el NIPS.

* NBA - Network behavior analysis
Un sistema basado en el aná lisis de red forma parte de la infraestructura de la red y examina todo el tráfico en busca de patrones y conductas inusuales en toda la red. Se centra en detectar movimientos y flujos extraños que podrían estar asociados a ataques distribuidos de denegación de servicio (DDoS).

```

## IPS Vs IDS

Los sistemas IPS e IDS pueden proteger cualquier red como módulos de seguridad independientes, o pueden funcionar en tándem simultáneamente para crear un conjunto de seguridad de red mucho más completo. Los IPS e IDS también pueden funcionar conjuntamente con un cortafuegos. Estas combinaciones suelen denominarse cortafuegos de nueva generación o gestión unificada de amenazas - UTM (Unified Threat Management).

Diferencias IPS/IDS/Firewall
```
Es fundamental entender la diferencia entre IPS/IDS/Firewall.
* Un cortafuegos bloquea o permite el tráfico, 
* un IPS detecta y bloquea el tráfico y 
* un IDS detecta y da la alarma. La mayoría de las veces, cuando se despliegan, ambas tecnologías se colocan detrás del cortafuegos, que está en la parte perimetral de la red.
```


Estas capas de sistemas UTM trabajan juntas a la perfección para garantizar que la red esté protegida las 24 horas del día. Si una capa del sistema de seguridad funciona de manera incorrecta o se desconecta, otras capas de seguridad pueden llenar el vacio.

Relación de los distintos tipos de IDS/IPS por ubicación y funcionalidad
Criterios de seguridad para el establecimiento de la ubicación de los IDS/IPS
Las amenazas conocidas por lo general se detectan comparando los patrones de tráfico con los patrones característicos. Las bases de datos que se actualizan con frecuencia contienen numerosas firmas que caracterizan a las amenazas existentes. Los sistemas de IDS/IPS buscan continuamente coincidencias con las firmas conocidas.

Las amenazas desconocidas son patrones maliciosos que nunca se han visto antes (a veces se trata de variaciones evasivas de las amenazas conocidas) y son mucho más difíciles de detectar. Los IDS/IPS usan los análisis conductuales para localizar patrones de tráfico potencialmente anómalos. Se establecen y actualizan modelos de redes “comunes” mediante el uso del aprendizaje automático, la heurística y la AI. Los IDS/IPS comparan continuamente el tráfico real de las redes con estos modelos para reconocer conductas potencialmente inconsistentes que podrían indicar una intrusión.

```
Recursos
https://www.incibe.es/protege-tu-empresa/blog/son-y-sirven-los-siem-ids-e-ips
https://geekflare.com/es/ids-vs-ips-network-security-solutions/
https://www.slideserve.com/redford/ids-ips-definition-and-classification-powerpoint-ppt-presentation
https://www.slideshare.net/santoshkhadsare/ids-and-ips
https://geekflare.com/es/best-ids-and-ips-tools/
https://www.spiceworks.com/it-security/network-security/articles/ids-vs-ips/
https://csrc.nist.gov/csrc/media/publications/sp/800-94/rev-1/draft/documents/draft_sp800-94-rev1.pdf
```


# 2. Implantación y puesta en producción de sistemas IDS/IPS

Contenidos
```
Contenidos
* Análisis previo de los servicios, protocolos, zonas y equipos que utiliza la organización para sus procesos de negocio.
* Definición de políticas de corte de intentos de intrusión en los IDS/IPS
* Análisis de los eventos registrados por el IDS/IPS para determinar falsos positivos y caracterizarlos en las políticas de corte del IDS/IPS
* Relación de los registros de auditoría del IDS/IPS necesarios para monitorizar y supervisar su correcto funcionamiento y los eventos de intentos de intrusión
* Establecimiento de los niveles requeridos de actualización, monitorización y pruebas del IDS/IPS
```


Recursos

SNORT
* https://www.snort.org/
* https://github.com/sumi1K/Network_Security/blob/main/Snortsetup.md
* https://github.com/videxrealone/Snort3-IDS-IPS-PoC
* https://github.com/John-Lin/docker-snort
* https://github.com/martimy/clab_ids_snort
* https://github.com/joanbono/Snorter
* https://github.com/Cisco-Talos/snort-faq


Suricata

* https://suricata.io/
* https://github.com/sumi1K/Network_Security/blob/main/Suricatasetup.md
* https://github.com/satta/awesome-suricata
* https://keepcoding.io/blog/que-es-suricata-en-ciberseguridad/


SELKS


* https://github.com/StamusNetworks/SELKS

S - Suricata IDPS/NSM - https://suricata.io/

E - Elasticsearch - https://www.elastic.co/products/elasticsearch

L - Logstash - https://www.elastic.co/products/logstash

K - Kibana - https://www.elastic.co/products/kibana

S - Scirius - https://github.com/StamusNetworks/scirius

EveBox - https://evebox.org/

Arkime - https://arkime.com/

CyberChef - https://github.com/gchq/CyberChef

ContainerLab
https://containerlab.dev/install/



