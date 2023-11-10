# INDICE

* Introducción
* Vectores de Infección
* Buenas prácticas para evitar ataques de tipo Ransomware
* Características de los Ataques tipo Ransomware
* Procedimiento de gestión de incidentes de tipo Ransomware
* Conclusiones
* Test de comprensión  




# Gestión de incidentes de tipo Ransomware

* Determinación del alcance del Incidente 
   * Información de contexto del incidente
   * Información técnica sobre la infección 
   * Información de la red en la que se ha producido la infección
* Líneas de actuación en la gestión de incidentes de Ransomware 
   * 1- Contención de la amenaza --> Asegurarse que no se propague por la Red o interrupción para evitar que se siga propagando , actuaciones a seguir:
       * Desconexión de los equipos de la red
       * Segmentación de la Red
       * Despliegue de solución EDR y vacuna CCN-CERT
   * 2- Detección de la amenaza --> Que equipos han sido afectados, labores con las que hay que proceder:
       *  Instalación de sonda CCN-CERT
       *  Instalación de microCLAUDIA
       *  Caracterización del código dañino
   * 3- Mitigación de la amenaza --> Neutralizar el malware de forma paralela a la contencción y detección, seguir los siguientes pasos:
       *  Actualización  y parcheo de equipos
       *  Rediseñar la red segmentando los entornos
       * Cambio de credenciales
   * 4- Recuperación de la información y servicios --> Fundamental establecer el alcance del impacto sufrido, evaluando que información se puede recuperar y que servicios han sido afectados: Valoración de escenarios
       * Escenario 1 --> se dispone de backup completo del equipo afectado 
       * Escenario 2 --> Existe una herramienta que permite el descifrado
       * Escenario 3 --> Se dispone de Shadow Volume Copy
       * Escenario 4 --> Se pueden recuperar los ficheros con SW forense
       * Escenario 5 --> Conservar los ficheros cifrados a buen recaudo

       * Inventario de los activos

   * 5- Prevención 




#  Test de comprensión

* 1 ¿Cuáles son los vectores de infección más comunes en incidentes de tipo Ransomware?
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/577331f4-700f-48e2-85e7-f38080343038)

* 2 Señale la Respuesta incorrecta
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/b19191f0-118a-4d5a-a174-30d047b9d93d)

* 3 ¿En qué consiste un ataque de diccionario?
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/4ea45c79-f639-4e76-a10b-8d9b9d1c70b1)

* 4 ¿Cuáles son las líneas de actuación sobre las que se trabaja en la gestión de incidentes de Ransomware?
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/4cd502cb-d69b-4ff9-bf19-05f93641a781)

* 5 ¿Qué aspectos se han de asegurar en la fase de contención de la amenaza de tipo Ransomware?
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/967cf322-d88a-42b8-ba8c-5bbb9e263ac4)

* 6 ¿Qué pasos se han de seguir en el momento de la detección de un Ransonware?
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/95d855f3-dd2d-4740-8e12-23736a86bf4b)

* 7 ¿Qué labores se llevan a cabo en la fase de detección del Ransomware?
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/2bfd5dee-f507-47a7-83d2-dfcdd492a969)

* 8 La Fase de mitigación de la amenaza consistente en neutralizar de forma efectiva el malware despegado por el atacante, se puede llevar a cabo en parallelo a la fase de coontencion y detección de la amenaza
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/d62c8459-eeea-46a6-a688-7295c694e1d9)


* 9 ¿Qué pasos han de seguirse en la fase de mitigación del ransonware?
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/e653844d-1783-4abd-ad7d-87c813d32d49)

* 10 ¿Con que objetivos un atacante trata de escalar privilegios en un equipo infectado por el Ransomware?
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/0afe5391-c4e7-4581-b6d3-f12c1c19021c)

* 11 ¿En qué consiste las políticas whitelist?
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/6f339a60-110c-4975-8632-cc35d69afef0)

* 12 Señale la respuesta correcta
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/44b33536-e08f-460b-9614-a5aaae2624e0)

* 13 ¿Qué es microCLAUDIA?
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/87042d28-4b11-4a8f-b21a-d62ea24f5516)

* 14 Señale la respuesta incorrecta
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/99881a2f-e3bd-47a5-b1f4-b465828bf77d)

* 15 En caso de ser victima de un incidente de Ransonware ... 
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/480ec8a8-4d66-4b96-a994-04f4da64655a)

* 16 ¿Cuáles son las recomendaciones que se han de seguir para llevar a cabo copias de seguridad en una organización?

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/38dede7c-783b-483a-bba2-81200de75c1a)

* 17 ¿Cuál de las siguientes medidas no corresponde a una política de seguridad a nivel de Red?
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/c481b26f-e551-4735-9e98-51d0585fd686)

* 18 ¿Qué pautas se han de establecer para prevenir una infección de tipo ransomware?
 
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/9736265b-0011-4741-81ae-d30e29ae339a)

* 19 ¿Que es el Sistema  de alerta temprana del CCN-CERT? 
![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/f4552ced-7a86-47b7-810a-db63dbcf645a)


* 20 ¿Cual de las siguientes no es considerada  una buena práctica para prevenir infecciones de tipo ransomware?

![image](https://github.com/amgomar/Analista-de-Ciberseguridad/assets/108897474/1acae2d5-e12d-4d87-a0e8-d2380d3b5770)







