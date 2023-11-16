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
  
   * 8.1 Confidencialidad 
      * Confidencialidad de los datos
      * Cifrado simétrico
      * Cifrado Asimétrico
      * Cifrado Asimétrico - Confidencialidad     * 
      * Cifrado Asimétrico - Autenticación
      * Cifrado Asimétrico - Integridad
      * Diffie-Helman
      * Laboratorio - Uso de algoritmos de cifrado clásicos y modernos
      * Laboratorio - Cifrar y descifrar datos con OpenSSL
      * Laboratorio - Examinar Telnet y SSH en Wiresark
      * Laboratorio - Determinar el algoritmo de cifrado que se utiizará

   * 8.2 Ocultamiento de Datos
      * Técnicas de enmascaramiento de datos
      * Esteganografía
      * Video Laboratorio : Uso de esteganografía para ocultar datos
      * Laboratorio: Uso de esteganografia para ocultar datos

   * 8.3 Integridad y Autenticidad
      * Protección de las comunicaciones
      * Funciones hash criptográficas
      * MD5 y SHA
      * Autenticación de origen

   * 8.4 Uso de Hashes
      * Hashing de archivos y medios digitales
      * Hashing de contraseñas
      * Descifrado de hashes
      * Identificación de la terminilogía de hashing
      * Salting
      * Implementación de Salting
      * Prevención de Ataqes
      * Laboratorio - Convertir elementos en hashes (hashing)

   * 8.5 Criptografía de Clave Pública
      * Uso de la Firma digital
      * Firmas digitales para la firma de código
      * Firmas digitales para certificados digitales
      * Video - Generación y uso de una firma digital
      * Laboratorio - Generación y uso de una firma digital

   * 8.6 Las autoridades y el sistema de confianza de PKI
      * Gestión de la clave pública
      * La infraestructura de clave pública
      * El sistema de autoridades PKI
      * El sistema de confianza PKI
      * Interoperabilidad de los distintos proveedores de PKI
      * Inscripción, autenticación y revocación de certificados
      * Evaluación de PKI
      * laboratorio: Almacenes de la autoridad de certificación

   * 8.7 Aplicaciones e impactos de la Criptografía
      * Aplicaciones PKI
      * Transacciones de red encriptadas
      * Cifrado y supervisión de la seguridad
      * Recomendar cifrado

   * 8.8 Resumen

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


### 1 Gestión y Cumplimient0

* 1.0 Introducción
* 1.1 Gobernanza
* 1.2 La Ética en Ciberseguridad
* 1.3 Marco de Trabajo para la administración de la seguridad de TI

### 2 Pruebas de seguridad de la red

* 2.0 Introducción
* 2.1 Evaluación de seguridad
* 2.2 Técnicas de pruebas de Seguridad de la Redacción
* 2.3 Herramientas de pruebas de seguridad de la Redacción
* 2.4 Pruebas de penetración

### 3  Inteligencia contra amenazas

* 3.0 Introducción
* 3.1 Fuentes de información
* 3.2 Servicios de inteligencia de amenazas

### 4  Evaluación de vulnerabilidades de terminales

* 4.0 Introducción
* 4.1 Perfiles de redes y servidores
* 4.2 Sistema común de puntuación de Vulnerabilidades CVSS
* 4.3 Administración segura de dispositivos

### 5 Administracion de Riesgos y Controles de Seguridad

* 5.0 Introducción
* 5.1 Administración de Riesgos
* 5.2 Evaluación de Riesgos
* 5.3 Controles de Seguridad
* 5.4 Resumen

### 6 Análisis Forense y Atribución del Ataque
 * 6.1 Manejo de evidencia y atribución del Ataque
   * Informática Forense Digital
   * Proceso Forense Digital
   * Tipos de Evidencia
   * Orden de Recolección de las evidencias
   * Cadena de Custodia
   * Integridad y preservación de los Datos
   * Atribución del Ataque
   * Marco MITRE ATT&CK

* 6.2 The Cyber Kill Chain /  La cadena de Eliminación Cibernética
   * Pasos de la Cadena de eliminación Cibernetica
   * Reconocimiento
   * Armamentización 
   * Entrega
   * Explotación 
   * Instalación
   * Comando y Control
   * Acciones sobre Objetivos

* 6.3 El modelo de diamante del Análisis de Intrusiones
   * Descripción general del modelo de diamante
   * Como desplazarse por modelo de diamante
   * El modelo de diamante y la Cadena de Eliminación Cibernetica
   * Laboratorio Análisis del Ataque

* 6.4 Respuesta ante desastres
   * Establecer una Capacidad de Respuesta a Incidentes
   * Partes Interesadas en la Respuesta a Incidentes
   * Ciclo de Vida de Respuesta a Incidentes del NIST
   * Preparación
   * Detección y Análisis
   * Contención, Erradicación y Recuperación
   * Actividades Posteriores al Incidente
   * Recolección y Retención de Datos de Incidentes
   * Requisitos de Informes e Intercambio de Información
   * Laboratorio - Manejo de Incidentes


* 6.5 Recuperación ante desastres

* 6.6 Resumen y Test


### 7 ENLACES DE INTERES 


### 8 LABORATORIOS DE PRÁCTICA

* Laboratorio - Recopilación de Información del Sistema Después de un Incidente
* Laboratorio - Análisis del Ataque
* Laboratorio - Manejo de Incidentes
* Laboratorio - Recomendar Medidas de Recuperación tras un Desastre





