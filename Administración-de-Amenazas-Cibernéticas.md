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

* 6.2 La cadena de Eliminación CibernÉtica

* 6.3 El modelo de diamante del Análisis de Intrusiones

* 6.4 Respuesta ante desastres

* 6.5 Recuperación ante desastres

* 6.6 Resumen y Test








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


  ###  Integridad y preservación de los Datos


  ###  Atribución del Ataque



  ###  Marco MITRE ATT&CK



6.2 La cadena de Eliminación Cibernética

6.3 El modelo de diamante del Análisis de Intrusiones

6.4 Respuesta ante desastres

6.5 Recuperación ante desastres

6.6 Resumen y Test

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

