Welcome to the Analista-de-Ciberseguridad wiki!

Esta wiki contiene la Ruta de Aprendizaje pasar ser  Analista en Ciberseguridad. 

https://skillsforall.com/es/career-path/cybersecurity?courseLang=es-XL

# Índice de contenidos
***
* 1 Introducción a la Ciberseguridad
* 2 Conceptos básicos de redes
* 3 Dispositivos de Red y Configuración Inicial
* 4 Seguridad en Terminales
* 5 Defensa de la Red
* 6 Administración de Amenazas Cibernéticas
* 7 Gestión de Incidentes de Ciberseguridad
* 8 Análisis y Gestión de Riesgos de los Sistemas de Información metodología Magerit-ENS



# 1 Introducción a la Ciberseguridad
***


# 2 Conceptos básicos de redes
***


# 3 Dispositivos de Red y Configuración Inicial
***


# 4 Seguridad en Terminales
***


# 5 Defensa de la Red
***

* 1 Comprendiendo que es Defensa
* 2 Defensa del sistema y de la Red
* 3 Control de Acceso
* 4 Listas de control de acceso
* 5 Tecnologías de Firewall
* 6 Firewalls de política  basados en zonas
* 7 Seguridad en la nube
* 8 Criptografía
* 9 Tecnologías y protocolos
   * 9.1 Monitoreo de protocolos comunes
      * SysLog y NTP
         * SysLog --> se usa para registrar mensajes de eventos provenientes de terminales y dispositivos de red UDP 514
      * NTP --> protocolo de tiempo de red usados por todos los dispositivos para los mensajes de syslog tengan la misma marca de tiempo
      * DNS --> servicio de nombres de dominio Las consultas de DNS para nombres de dominio generados aleatoriamente o subdominios extremadamente largos que aparecen aleatorios se deben considerar sospechosas.  Otra opción es usar servicios, como el servicio de DNS pasivo Cisco Umbrella, para bloquear solicitudes a dominios sospechosos de CnC y ataque.
      * HTTP y HTTPS --> Un ataque común de HTTP se denomina inyección de iFrame (inline Frame), Para hacer frente a la alteración o la interceptación de datos confidenciales, muchas organizaciones comerciales han adoptado HTTPS o implementado políticas exclusivas de HTTPS para proteger a quienes visitan sus sitios web y servicios. 
      * HTTPS agrega una capa de cifrado al protocolo HTTP mediante el uso de Capa de conexión segura (SSL),el tráfico HTTPS encriptado complica el monitoreo de seguridad de la red. HTTPS añade complejidad a las capturas de paquetes debido a la mensajería adicional implicada en el establecimiento de la conexión encriptada
      * Protocolos de correo electronico -->  SMTP, POP3 e IMAP, pueden usarse para propagar malware, exfiltrar datos u ofrecer canales a servidores de CnC de malware
         * El SMTP envía datos desde un host hacia un servidor de correo y entre servidores de correo Dado que hay tanto tráfico de SMTP, no siempre se monitorea
         * IMAP y POP3 se usan para descargar mensajes de correo electrónico de un servidor de correo a una computadora host. Por esto, son los protocolos de aplicaciones responsables de traer malware al host. El monitoreo de la seguridad puede identificar cuándo ingresa un archivo adjunto con malware en la red y qué host se infecta primero.
      * ICMP -->  ICMP también se ha utilizado para crear varios tipos de exploits. ICMP puede emplearse para identificar los hosts de una red o la estructura de una red, y determinar los sistemas operativos utilizados en la red. También puede usarse como vehículo para varios tipos de ataques de DoS y para la exfiltración de datos
      * IMAP puede transportar cargas de malware a la red.
      * HTTPS presenta desafíos para decodificar capturas de paquetes.
      * DNS puede utilizarse para exfiltrar datos ocultos en los mensajes de consulta.
      * Los sellos NTP pueden estar corruptos y complicar la correlación de eventos.
  
   

   * 9.2 Tecnologías de seguridad
      * ACL Access Control List --> uso de ACL para autorizar solamente determinados tipos de tráfico de protocolo de mensajería de control de Internet (ICMP) al exterio permitido an interiode la red denegado. Los atacantes pueden determinar qué direcciones IP, protocolos y puertos están autorizados por las ACL. Esto se puede hacer mediante escaneo de puertos, pruebas de penetración o mediante otras formas de reconocimiento. Los atacantes pueden crear paquetes que utilicen direcciones IP de orígenes falsificados. 
      * NAT y PAT --> La traducción de direcciones de red (NAT) y la traducción de direcciones de puerto (PAT) pueden complicar el monitoreo de la seguridad.  Estas direcciones internas y externas están en una red que usa NAT para comunicarse con un destino en Internet. Si PAT está en efecto, y todas las direcciones IP que salen de la red utilizan la dirección global interna 209.165.200.226 para el tráfico a Internet, podría ser difícil registrar el dispositivo interno específico que solicita y recibe el tráfico cuando ingresa a la red.      Este problema puede ser particularmente importante con los datos de NetFlow. Los flujos de NetFlow son unidireccionales y se definen por las direcciones y puertos que comparten. Básicamente, NAT romperá un flujo que pase por un gateway de NAT y hará que la información del flujo no esté disponible desde ese momento en adelante. Cisco ofrece productos de seguridad que “cosen” los flujos para unirlos, incluso si NAT reemplazó las direcciones IP.

      * Encriptación, encapsulación y tunelización --> la encriptación puede presentar desafíos para el monitoreo de la seguridad tornando ilegibles los detalles de un paquete. La encriptación es parte de las tecnologías de VPN, protocolo común (como IP) se utiliza para transportar tráfico encriptado, Una tecnología similar se puede utilizar para crear una conexión virtual de punto a punto entre un host interno y los dispositivos del agente de amenaza.

      * Redes Peer-to-Peer (P2P) y Tor
         * redes peer-to-peer (P2P) uso compartido de archivos, uso compartido de procesadores y mensajería instantánea, **No** se deben permitir aplicaciones P2P de intercambio de archivos en redes corporativas. La actividad de redes P2P puede sortear las protecciones de firewall y es un medio habitual para propagar malware. La mensajería instantánea (IM) también se considera una aplicación P2P
         * Tor es una plataforma de software y una red de hosts P2P, el navegador construye una ruta de extremo a extremo en capas a través de la red del servidor Tor que está encriptada, como se muestra. Tor se ha utilizado como un canal de comunicaciones para CnC de malware
      * Balance de carga -->  implica la distribución del tráfico entre dispositivos o rutas de redes para no sobrecargar los recursos de redes con demasiado tráfico. Puede hacer que aparezcan características sospechosas en las capturas de paquetes.** LBM, Load Balancing Manager** **puede enviar sondas a los diferentes servidores** en los que equilibra la carga para detectar si los servidores están funcionando. **Estas sondas pueden parecer tráfico sospechoso si el analista de ciberseguridad no está al tanto de que este tráfico es parte del funcionamiento del dispositivo de LBM**
      * Identifique el impacto de la tecnología en la seguridad y el monitoreo
         * P2P propaga archivos infectados con malware y crea vulnerabilidades en una red.
         * ACL puede ser derrotada por paquetes que contengan direcciones IP falsas.
         * Encriptación Hace que el contenido de los mensajes y los archivos adjuntos sea ilegible
         * TOR oculta los datos de identidad de los usuarios que navegan por la web.
   * 9.3 Resumen
      
      * ¿Cómo utilizan los ciberdelincuentes un iFrame malicioso? El iFrame permite que el navegador cargue una página web de otra fuente.
      * ¿De qué manera el uso de HTTPS aumenta los desafíos relacionados con el monitoreo de seguridad dentro de redes empresariales? El tráfico HTTPS permite la encriptación punto a punto
      * ¿Qué servicio de red sincroniza el tiempo en todos los dispositivos en la red? NTP
      * ¿Qué tipo de daemon de servidor acepta mensajes enviados por dispositivos de red para crear una colección de entradas de registro? SysLog
      * ¿Qué número de puerto se utilizaría si el actor de una amenaza estuviera usando NTP para dirigir ataques DDoS? UDP 123 
      * ¿Para comunicarse con qué tipo de servidor pueden los actores responsables de una amenaza usar DNS? ¿?CnC 
      * ¿Qué tipo de servidor admitiría los protocolos SMTP, POP e IMAP? Correo electrónico
      * ¿Qué método permite que el tráfico VPN permanezca confidencial? encriptación
      * Para facilitar el proceso de solución de problemas, ¿qué mensaje ICMP entrante se debe permitir en una interfaz externa? echo reply
      * ¿Qué afirmación describe la función que ofrece la red Tor? Permite que los usuarios naveguen por Internet de forma anónima.
      * ¿Cómo puede NAT/PAT dificultar el monitoreo de la seguridad de la red si se utiliza NetFlow? Oculta las direcciones IP internas al permitirles que compartan una o varias direcciones IP externas.
      * Cuáles tres tipos de tráfico ICMP deben permitirse acceder a una red interna desde Internet? Respuesta - Destino inalcanzablre y ¿?
      *    Los mensajes de sondeo LBM pueden aparecer como tráfico sospechoso.  


* 10 Datos de seguridad de red
   * 10.1 Tipos de datos de seguridad
      * Datos de alerta --> son mensajes generados por sistemas de  (IPS) o (IDS) para responder al tráfico que viola una regla o coincide con la firma de un ataque conocido. Un IDS de red (NIDS), como Snort, viene configurado con reglas para ataques conocidos. Las alertas son generadas por **Snort** y es posible leerlas y buscarlas por las **aplicaciones de Sguil y Squert**, las cuales son parte de la Security Onion suite de la herramienta NSM. Un sitio de prueba que se utiliza para determinar si el Snort que está operando es del sitio **tesmyids**
      * Datos de sesión y de la transacción --> 
      * Capturas de paquetes completos
      * Datos estadísticos
      * Identifica tipos de datos de supervisión de la red
   * 10.2 Registros de terminales
   * 10.3 Registros de Redes
   * 10.4 Resumen 
* 11 Evaluar Alertas
* 12 Cuestionario para asimilar conceptos

# 6 Administración de Amenazas Cibernéticas
***

# 7 Gestión de Incidentes de Ciberseguridad

1 Bienvenida y objetivos --> Gestión de Ciberincidentes ENS

2 Conceptos básicos

3 Equipos especializados --> SOC -- CSIRT -- CERT --  CSIRT.es --  RNS -- CCN-CERT   --   INCIBE-CERT  --  ESP-DEF-CERT

4 Ciberamenazas

5 Ciberincidente y tipos

6 Peligrosidad o clasificación de ciberincidentes

7 Impacto potencial --> Niveles de impacto de los ciberincidentes 

8 Gestión de incidentes --> ¿Que , Cuales , Donde , Cuando , Como , porque o cual es su origen?

9 CCN-CERT --> CIRC Computer Incident Response Capability --  ERI “Computer Emergency Response Team” (CERT) o “Computer Security Incident Response Team” 
(CSIRT) -- CCN-CERT Capacidad de Respuesta a Incidentes de Seguridad de la Información del Centro Criptológico Nacional (CCN) - - Servicios esenciales e infraestructuras críticas y estratégicas -- Principales amenazas -- Autoridades competentes  y ámbitos de competencia --  Estructura de la ciberseguridad en el sistema de Seguridad Nacional -- Gobernanza en España - Directiva NIST 

10 Fases de la gestión de incidentes --> ( Preparación - Identificación - Contención - Mitigación - Recuperación - Post-Incidente)

11 Fase 1. Preparación --> Grado madurez de la organización --> Implantacion de medidas para detectar brechas de seguridad --> Playbooks y su importancia --> Elaboración de playbooks

12 Fase 2. Identificación y confirmación Sistema de Alerta temprana (SAT-SARA   --   SAT- INET   --   SAT-ICS )  --> Soporte de respuesta a incidentes

13 Fase 3. Contención --> PAsos a realizar Que hacer para contener incidente

14 Fase 4. Mitigación --> Pasos a realizar 

15 Fase 5. Recuperación --> Recomendaciones  --> Recuperación de la información y servicios en caso de ransomware --> herramientas y utilidades online existentes, que permiten el descifrado de ciertos especímenes de ransomware ordenadas por familia

16 Fase 6. Post-Incidente --> las lecciones aprendidas.

17 Fase 7. Prevención --> Establecer políticas: (de seguridad en el dominio -- de seguridad en la red -- Actuaciones en los antispam --  Realización de copias de seguridad)

18 Notificación e intercambio de información con el CERT de referencia

19 LUCIA (Listado Unificado de Coordinación de Incidentes y Amenazas) herramienta de gestión de tickets que permite al organismo del ámbito de aplicación del ENS gestionar cada uno de sus ciberincidentes, --> etapa de seguimiento  

20 Tickets y su clasificación -> 4 tipos de ticket 

21 Gestión de tickets -> Ciclo de vida de un ticket - Fechas de los tickets - Gestión de incidentes SAT - Gestión de incidentes en instancias de LUCIA - notificación de incidentes a otros organismos,

22 Caso 1. Universidad de Barcelona en 2019 --> virus a través de un correo electrónico con un virus

23 Caso 2. Servicio Canario de la Salud en 2020 --> correo electrónico de phishing que le llevó a descargar malware en su equipo

24 Caso 3. Ministerio de Educación y Formación Profesional --> ataque reciente a una administración pública española -> infiltrarse en el sistema mediante un exploit en una aplicación web mal parcheada.

25 Caso 4. Agencia gubernamental --> ataque de ransomware --> vulnerabilidad en el software del servidor de archivos para infiltrarse en la red

26 Caso 5. Administración pública --> recibe un correo electrónico sospechoso que le pide hacer clic en un enlace

27 Caso 6. Servidor de la red de una administración pública --> hackers utiliza una técnica de ingeniería social para obtener credenciales de acceso a un servidor de la red --> software utilizado por la administración pública tiene una vulnerabilidad que les permite instalar software malicioso en los equipos de la red.

28 Caso 7. Ataque al Ayuntamiento de Jerez de la Frontera en 2019 --> Vector de entrada: Ransomware Ryuk.

29 Caso 8. Ataque al SEPE en 2021 --> Vector de entrada: Ransomware Ryuk --> afectó a sus sistemas informáticos y paralizó temporalmente la atención al público y la gestión de prestaciones y subsidios

30 Caso 9. Ataque a la Junta de Castilla y León en 2020 --> Vector de entrada: Ransomware --> ataque de ransomware que afectó a sus sistemas informáticos y causó interrupciones en algunos servicios públicos

31 Caso 10. Ataque de ransomware en un hospital público --> Vector de entrada: Ransomware --> ataque de ransomware que afecta a todos sus sistemas informáticos

32 Caso 11. Robo de datos personales en una base de datos pública --> información personal de ciudadanos españoles es atacada y se roban los datos personales de millones de personas

33 Caso 12. Ataque de phishing dirigido a una institución financiera --> atacada por un correo electrónico de phishing que aparenta ser legítimo y engaña a varios empleados para que revelen información confidencia

34 Caso 13. Ataque de denegación de servicio a una empresa de telecomunicaciones --> atacada por un ciberataque de denegación de servicio que afecta a sus servicios de Internet y telefonía.

35 Caso 14. Ataque a un operador de servicios de salud --> ataque de malware que compromete los sistemas de registro médico y la privacidad de los pacientes. --> Impacato :El ataque compromete los sistemas de registro médico y la privacidad de los pacientes, lo que puede poner en riesgo su información personal y su salud.  --> Activos afectados  10.000 registros médicos comprometidos.

36 Conclusión





***

# 7 Análisis y Gestión de Riesgos --> Magerit | Pilar
* 1 Gestión de Riesgos 
   * 1.0 Conceptos generales 
   * 1.1 Riesgos
   * 1.2 ¿Cómo percibimos el riesgo?
   * 1.3 Propiedad del Riesgo 
   * 1.4 Sistemas de información 
   * 1.5 Seguridad TIC
   * 1.6 Resilencia 
   * 1.8 El contexto de la organizacion sobre el Riesgo 
   * 1.9 Objetivos de la Seguridad TIC Proteger la triada CID + A + T
   * 1.10 Asegurar todos los niveles 
   * 1.11 Proceso de Gestión de Riesgo
   * 1.12 Roles y Funciones
   * 1.13 ISO 31000 
   * 1.14 Conclusiones
* 2 Análisis de Riesgos
   * 2.0 Introducción
   * 2.2 Elementos de Trabajo     
   * 2.3 Resumen
   * 2.4 Contexto 
   * 2.5 Activos
   * 2.6 Amenazas
   * 2.7 Vulnerabilidades
   * 2.8 Indicador de impacto y Riesgo --> mide lo que puede pasar
   * 2.9 Salvaguardas
   * 2.10 Alcance y profundidad
      
* Tratamiento del Riesgo 

   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *





