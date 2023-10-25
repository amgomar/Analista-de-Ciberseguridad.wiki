# ÍNDICE CONTENIDOS
***
1 Gestión y CumplimientO

* 1.0 Introducción

* 1.1 Gobernanza

* 1.2 La Ética en Ciberseguridad

* 1.3 Marco de Trabajo para la administración de la seguridad de TI

2 PRUEBAS DE SEGURIDAD DE LA RED

* 2.0 Introducción

* 2.1 Evaluación de seguridad

* 2.2 Técnicas de pruebas de Seguridad de la Redacción

* 2.3 Herramientas de pruebas de seguridad de la Redacción

* 2.4 Pruebas de penetración

3  INTELIGENCIA CONTRA AMENAZAS

* 3.0 Introducción

* 3.1 Fuentes de información

* 3.2 Servicios de inteligencia de amenazas

4  Evaluación de vulnerabilidades de terminales

* 4.0 Introducción

* 4.1 Perfiles de redes y servidores

* 4.2 Sistema común de puntuación de Vulnerabilidades CVSS

* 4.3 Administración segura de dispositivos



5 ADMINISTRACIÓN DE RIESGOS Y CONTROLES  DE SEGURIDAD

* 5.0 Introducción

* 5.1 Administración de Riesgos

* 5.2 Evaluación de Riesgos

* 5.3 Controles de Seguridad

* 5.4 Resumen

 6 ANALISIS FORENSE Y ATRIBUCIÓN DEL ATAQUE 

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


7 ENLACES DE INTERES 


8 LABORATORIOS DE PRÁCTICA

* Laboratorio - Recopilación de Información del Sistema Después de un Incidente
* Laboratorio - Análisis del Ataque
* Laboratorio - Manejo de Incidentes
* Laboratorio - Recomendar Medidas de Recuperación tras un Desastre



# 1 Gestión y Cumplimiento
***

1.0 Introducción

1.1 Gobernanza

1.2 La Ética en Ciberseguridad

1.3 Marco de Trabajo para la administración de la seguridad de TI




# 2 PRUEBAS DE SEGURIDAD DE LA RED
***


2.0 Introducción

2.1 Evaluación de seguridad

2.2 Técnicas de pruebas de Seguridad de la Redacción

2.3 Herramientas de pruebas de seguridad de la Redacción

2.4 Pruebas de penetración




# 3  INTELIGENCIA CONTRA AMENAZAS
***


3.0 Introducción

3.1 Fuentes de información

3.2 Servicios de inteligencia de amenazas



# 4  Evaluación de vulnerabilidades de terminales
***


3.0 Introducción

3.1 Perfiles de redes y servidores

3.2 Sistema común de puntuación de Vulnerabilidades CVSS

4.3 Administración segura de dispositivos



# 5 ADMINISTRACIÓN DE RIESGOS Y CONTROLES  DE SEGURIDAD
***


5.0 Introducción

5.1 Administración de Riesgos

5.2 Evaluación de Riesgos

5.3 Controles de Seguridad

5.4 Resumen





#  6 ANALISIS FORENSE Y ATRIBUCIÓN DEL ATAQUE 
***

## 6.1 Manejo de evidencia y atribución del Ataque

  ###  Informática Forense Digital

¿Qué se debe hacer con las pruebas?

**La informática forense digital** consiste en la recuperación e investigación de la información que se encuentra en dispositivos digitales en relación con actividades delictivas.

 **Los indicadores de compromiso** son la evidencia de que se ha producido un incidente de ciberseguridad. Esta información puede consistir en datos en dispositivos de almacenamiento, en la memoria volátil de la computadora, o los rastros de ciberdelincuencia que se conservan en los datos de la red, como pcaps y registros. Es esencial que se conserven todos los indicadores de compromiso para futuros análisis y atribución de ataques.

Los **resultados de la investigación forense** pueden ayudar a identificar las medidas que deben tomarse.

**Los analistas deben conocer los requisitos relativos a la preservación y el manejo de dicha evidencia.** Si no lo hacen correctamente, esto podría ocasionar sanciones penales para la organización y hasta para el analista de ciberseguridad si se establece que hubo intención de destruir pruebas

  

###  Proceso Forense Digital

Es importante que una organización desarrolle procesos y procedimientos bien documentados para el análisis forense digital.

La publicación especial **800-86 de NIST Guía para la Integración de Técnicas Forenses en Respuesta a Incidentes** es un recurso valioso para las organizaciones que requieren orientación en el desarrollo de planes forenses digitales. Por ejemplo, recomienda que la informática forense se realice mediante el proceso de cuatro fases.

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/8e510f23-aec3-41aa-b2cf-27d1de9a35d4)

```
Proceso Forense Digital de 800-86 de NIST Guía para la Integración de Técnicas Forenses en Respuesta a Incidentes

   1 . Recolección** : Esta es la identificación de posibles fuentes de datos forenses y la obtención, el manejo y el almacenamiento de esos datos. Esta etapa es fundamental porque se debe tener especial cuidado para no dañar, perder u omitir datos importantes. 


   2. Examen **: Esto implica evaluar y extraer información relevante de los datos recopilados. Esto puede implicar la descompresión o el descifrado de los datos. Es posible que sea necesario eliminar información irrelevante para la investigación. La identificación de evidencia real en grandes recopilaciones de datos puede ser un proceso muy difícil y lento.

   3. Anásis**: Esto implica sacar conclusiones de los datos Se deben documentar las características salientes; por ejemplo: personas, lugares, horas y eventos, entre otras. Este paso puede implicar también la correlación de datos de múltiples fuentes.

   4. Informes** Esto implica preparar y presentar la información que resulte del análisis. La elaboración de informes debe ser imparcial y se deben ofrecer explicaciones alternativas si corresponde. Deben incluirse las limitaciones del análisis y los problemas que se enfrentaron. También deben hacerse sugerencias para profundizar la investigación y tomar medidas adicionales. 
```



  ###  Tipos de Evidencia


En los procedimientos legales y en términos generales, **la evidencia se clasifica como directa o indirecta.**

**La evidencia directa es** aquella consta de la evidencia que indudablemente poseía el acusado o de afirmaciones de un testigo presencial que vio directamente el comportamiento delictivo.

```
La evidencia se clasifica del siguiente modo:

1. Mejor evidencia:** Esto es evidencia de que está en su estado original. Esta evidencia podrían ser los dispositivos de almacenamiento utilizados por un acusado o archivos que se pueda probar que no fueron alterados.

2. Evidencia corroborativa:** Esta es evidencia que respalda una afirmación que se desarrolla a partir de la mejor evidencia.

3. Evidencia indirecta** Esta es una evidencia que, en combinación con otros hechos, establece una hipótesis. También se conoce como evidencia circunstancial. Por ejemplo, la existencia de pruebas que demuestren que un individuo ya cometió delitos similares puede respaldar la afirmación de que la persona cometió el delito del que se la acusa.
```


  ###  Orden de Recolección de las evidencias

IETF RFC 3227 proporciona pautas para la recolección de evidencia digital. Describe un orden para la recolección de evidencia digital según la volatilidad de los datos. 

Los datos almacenados en la memoria RAM son los más volátiles y se perderán cuando se apague el dispositivo. Además, podría suceder que los datos importantes en la memoria volátil se sobrescriban mediante procesos rutinarios de la máquina. 

Por lo tanto, **la recolección de evidencia digital debe comenzar con las pruebas más volátiles hasta llegar a las menos volátiles**, 



Orden de Recolección de las evidencias desde la más volátil a la menos volátil

    • Registros de memoria, memoria caché
    • Tabla de routing, caché de ARP, tabla de procesos, estadísticas del núcleo, memoria RAM
    • Sistemas de archivos temporales
    • Medios no volátiles, fijos y extraíbles
    • Registros remotos y datos de monitoreo
    • Topologías e interconexiones físicas
    • Medios de archivado, cinta u otros tipos de copias de respaldo

Deben registrarse detalles de los sistemas desde los que se recopiló la evidencia, lo que incluye quién tiene acceso a los sistemas y en qué nivel de permisos. Estos detalles deben incluir configuraciones de hardware y software para los sistemas desde los que se obtuvieron los datos.


  ###  Cadena de Custodia

Aunque es posible que la evidencia se haya recopilado de fuentes que respaldan la atribución del delito a un individuo acusado, puede cuestionarse la veracidad de las pruebas aduciendo que podrían haberse alterado o fabricado después de la recopilación. Para contrarrestar este argumento, debe definirse y respetarse una rigurosa cadena de custodia.

La cadena de custodia implica la recolección, el manejo y el almacenamiento seguro de la evidencia. Deben mantenerse registros detallados de lo siguiente:

        CADENA DE CUSTODIA 

    • ¿Quién descubrió y recopiló la evidencia?
    • Todos los detalles sobre el manejo de la evidencia, incluidos momentos, lugares y personal involucrado.
    • ¿Quién era el responsable principal de la evidencia, cuándo se le asignó la responsabilidad y cuándo 
      cambió la custodia?
    • Quién tiene acceso físico a la evidencia mientras está almacenada. El acceso debe limitarse solamente al 
     personal esencial.



  ###  Integridad y preservación de los Datos


Al recopilar datos, es importante que:
 
 * se conserven en su estado original. 

 * La marca de hora de los archivos debe conservarse. 

 * debe copiarse la evidencia original y los análisis deben realizarse solamente en las copias del original. Esto permite evitar la pérdida o modificación accidental de las pruebas. Dado que las marcas de hora pueden formar parte de la evidencia, se debe evitar abrir archivos desde el medio original.

 * Deberá registrarse el proceso utilizado para crear copias de la evidencia que se utiliza en la investigación. 

 * Siempre que sea posible, las copias deben ser copias directas de nivel de bit de los volúmenes de almacenamiento originales. 

 *  Debería ser posible comparar la imagen del disco archivado y la imagen del disco investigada para identificar si se ha manipulado el contenido del disco investigado. Por esta razón, es importante archivar y proteger el disco original para mantenerlo en su condición original, sin alteraciones.

La memoria volátil podría contener evidencia forense, por lo que deben utilizarse herramientas especiales para preservar dicha evidencia antes de que el dispositivo se apague y las pruebas se pierdan. Los usuarios no deben desconectar, desenchufar ni apagar máquinas infectadas, a menos que el personal de seguridad lo indique explícitamente.

El seguimiento de estos procesos garantizará que se conserven todas las pruebas de conducta ilícita y que se puedan identificar indicadores de avenencia.


  ###  Atribución del Ataque

Después de que se ha evaluado el nivel del ciberataque y se ha recopilado y preservado la evidencia, **el equipo de respuesta ante los incidentes** puede comenzar a identificar el origen del ataque.

La atribución de una amenaza hace referencia a la acción de determinar a la persona, organización o nación responsable de una intrusión o ataque exitosos.

En las investigaciones con base en evidencias, **el equipo de respuesta ante los incidentes** correlaciona las tácticas, las técnicas y los procedimientos (TTP, Tactics, Techniques and Procedures) empleados en el incidente con los de otros ataques conocidos. 

Los ciberdelincuentes, tienen características específicas que se repiten en la mayoría de sus delitos. Las fuentes de inteligencia de amenazas pueden ayudar a relacionar las TTP identificadas por una investigación con fuentes conocidas de ataques similares.

Para las amenazas internas, la administración de activos desempeña un papel fundamental. Descubrir los dispositivos desde donde se inició un ataque puede llevar directamente al agente de amenaza. Las direcciones IP, las direcciones MAC y los registros de DHCP pueden ayudar a rastrear las direcciones usadas en el ataque hasta llegar a un dispositivo específico. Los registros de AAA son muy útiles en este sentido, ya que detallan quién tuvo acceso a los recursos de red, en qué momento lo hizo y qué recursos eran.

  ###  Marco MITRE ATT&CK

https://attack.mitre.org/

* permite detectar tácticas, técnicas y procedimientos del atacante como parte de la defensa de amenazas y la atribución de ataques.** 

Esto se hace mapeando los pasos de un ataque a una matriz de tácticas generalizadas y describiendo las técnicas que se utilizan en cada táctica.

* **Las tácticas consisten en los objetivos técnicos** que un atacante debe lograr para ejecutar un ataque** 

* **las técnicas son los medios por los que se realizan las tácticas**.

* **los procedimientos son las acciones específicas** tomadas por los actores de amenazas en las técnicas identificadas. **Los procedimientos son el uso documentado de técnicas** en el mundo real por parte de los actores de amenazas.

El marco MITRE ATT&CK es una base de conocimiento global sobre el comportamiento de los actores de amenazas. Se basa en la observación y el análisis de ataques en el mundo real con el propósito de describir el comportamiento del atacante, no el ataque en sí. Está diseñado para permitir el intercambio automatizado de información mediante la definición de estructuras de datos para el intercambio de información entre su comunidad de usuarios y MITRE.

La figura muestra un análisis de una explotación de ransomware de la excelente caja de arena en línea ANY.RUN. Las columnas muestran las tácticas de matriz de ataque empresarial, con las técnicas que utiliza el malware dispuestas debajo de las columnas. Al hacer clic en la técnica, se enumeran los detalles de los procedimientos que utiliza la instancia específica de malware con una definición, explicación y ejemplos de la técnica.

## Laboratorio - Recolección de Información del Sistema Después de un Incidente

Extracción de evidencias de una máquina

1 Creamos un archivo para guardar evidencias de todos los datos extraídos de la máquina investigada:
```
Recopilación de Información volatil de la RAM del sistema comprometido 

* Inicio reporte Fecha y hora del analisis -> Date 
* System Information -> uname -a 
* Network Interfaces -> ifconfig
* Processes -> ps -au
* Routing Table -> route -n 
* Fin reporte Fecha y hora del analisis -> Date 
```

Ejemplo :

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/03d31057-891c-4051-b9da-10453ceb850e)

Para ver la info almacenada del report.txt  --> cat report.txt | less

2 Analizar los diferentes archivos del registro y apreder su importancia. 

Otros regiistros que debemos ver y guardar son :  
* Registro de Autentificación -> `cat /var/log/auth.log | less`
* Registro btmp -> muestra los intentos de inicio de sesión fallidos.-> `last -f /var/log/btmp `
* Registro wtmp -> muestra quien esta conectado actuialmente al sistema -> `last -f /var/log/wtmp `

pare ello ejecutar los siguientes comandos:
```
cat /var/log/auth.log | less
last -f /var/log/btmp
last -f /var/log/wtmp 
```
ejemplo: 

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/cfa6609c-a6ae-4d63-9bfd-2bf566bc6c91)

Laboratorio practico Recopilación de Información del Sistema Después de un Incidente

[6.1.12 Lab - Recopilación de Información del Sistema Después de un Incidente.odt](https://github.com/amgomar/Analista-de-Ciberseguridad/files/13164418/6.1.12.Lab.-.Recopilacion.de.Informacion.del.Sistema.Despues.de.un.Incidente.odt)




## 6.2 the Cyber Kill Chain / La cadena de Eliminación Cibernética

   * Pasos de la Cadena de eliminación Cibernetica
   * Reconocimiento
   * Armamentización 
   * Entrega
   * Explotación 
   * Instalación
   * Comando y Control
   * Acciones sobre Objetivos

   ### Pasos de la Cadena de eliminación Cibernetica


   ### Reconocimiento  


   ### Armamentización 


   ### Entrega


   ### Explotación 


   ### Instalación


   ### Comando y Control



   ### Acciones sobre Objetivos





## 6.3 El modelo de diamante del Análisis de Intrusiones

## 6.4 Respuesta ante desastres

## 6.5 Recuperación ante desastres

## 6.6 Resumen y Test

Pregunta 1 ci¿Qué técnica involucra la evaluación y extracción de información relevante de la información recolectada? Examen

Pregunta 2 ¿Qué técnica implica sacar conclusiones de los datos? Análisis

Pregunta 3¿Cuál es la técnica que incluye la identificación del posible origen de datos forenses y adquisición, manejo, y almacenamiento de los datos? Recolección

Pregunta 4¿Qué técnica incluye la preparación y presentación de la información que resulta del análisis? Informes

Pregunta 1    ¿Qué tipo de evidencia estaba indiscutiblemente en posesión del acusado?
evidencia directa  La evidencia directa es la evidencia que estuvo indiscutiblemente en posesión del acusado 

Pregunta 2           ¿Qué tipo de evidencia respalda una afirmación que se desarrolla a partir de la mejor evidencia? Evidencia corroborativa 
respaldan una afirmación desarrollada a partir de la mejor evidencia. 

Pregunta 3
Es¿Qué tipo de evidencia es evidencia circunstancial que, en combinación con otros factores, establece una hipótesis? Evidencia indirecta
 es evidencia circunstancial que, en conjunto con otros factores, establece una hipótesis. 

Pregunta 4¿Qué tipo de evidencia está en su estado original? LA mejor evidencia  
son las que se encuentran en su estado original. 



#  7 Enlaces de interés 

https://attack.mitre.org/


#  8 Laboratorios de práctica

[6.1.12 Lab - Recopilación de Información del Sistema Después de un Incidente.odt](https://github.com/amgomar/Analista-de-Ciberseguridad/files/13164418/6.1.12.Lab.-.Recopilacion.de.Informacion.del.Sistema.Despues.de.un.Incidente.odt)