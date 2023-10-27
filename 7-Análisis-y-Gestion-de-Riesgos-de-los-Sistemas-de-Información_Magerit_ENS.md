## Indice de contenidos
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

##  1 Gestión de Riesgos --> Conceptos generales 
   * 1.1 Riesgos
      *¿Por qué nos debe preocupar la Gestión de Riesgos?
      * ¿Qué aporta la Gestión de Riesgos? --> Analizar - Gestionar - Tratar el Riesgo
      * La Gestión del Riesgos como Proceso
      * ¿Qué entendemos por riesgo? Riesgo = Incertidumbre 
   * 1.2 ¿Cómo percibimos el riesgo?
   * 1.3 Propiedad del Riesgo --> El propietario del Riesgo = toma las decisiones (es tema de negocio, no es decision tecnica)
   * 1.4 Sistemas de información --> conjunto elementos de informatica y comunicaciones que desplegamos para almacenar, tratar y distribuir datos electrónicos
   * 1.5 Seguridad TIC --> Capacidad de las redes o servicios de los Sistemas de Informacion de Resistir, con un determinado nivle de confianza, los accidentes o acciones ilicitas que comprometan: la Triada CID + A de los Datos (almacenados o en transito) y los servicios que dichas redes ofrecen o hacen accesibles
   * 1.6 Resilencia --> Es la Capacidad de los sistemas para seguir operando pese a estar sometidos a un Ataque (capacidad para restaurar funciones esenciales y Resistir para ofrecer un servicio minimo)
   * 1.8 El contexto de la organizacion sobre el Riesgo ---> ¿En que medida puede afectar un incidente a las partes interesadas y como van a reaccionar a estas? Proveedores - Contratistas - Aseguradores - Reguladoras - Medioa - Comunidad - Clientes
   * 1.9 Objetivos de la Seguridad TIC Proteger la triada CID + A + T
   * 1.10 Asegurar todos los niveles --> Información - Procesos - Aplicaciones - Hardware/Software - Comunicaciones - Instalaciones - Personal)
   * 1.11 Proceso de Gestión de Riesgo --> Proyecto de Gestion de Riesgo (metodo Magerit) - Plan de Seguridad (tratamiento)

   * 1.12 Roles y Funciones --> Direccion - Propietario del riesgo - RSEG o CISO - RSIS - OP
   * 1.13 ISO 31000 --> Normas sobre la Gestión de Riesgos
   * 1.14 Conclusiones --> Cuantifica el riesgo y demuestra que esta bajo control y es fundamental para la gestion de la seguridad


##  2 Análisis de Riesgos

   * 2.0 Introducción
      * ¿Cómo gestionar el riesgo de forma eficaz? --> Analizandolo para conocer los posibles problemas 
      * Estudio de los Riesgos --> Identificar - Analizar - Evaluar
      * ISO 15408 Common Criteria --> Modelo de conceptos y relaciones de seguridad y evaluación ISO/IEC 15408
   
   * 2.2 Elementos de Trabajo     
 
      * Análisis potencial --> definir -->  los Activos --  Valor -- impacto -- Amenaza -- Degradación -- Probabilidad - = Riesgo
      *  Análisis Residual --> Riesgo que quedad --> tras aplicar las salvaguardas (medidas de protección)
      * Tipos de Protección --> Medidas Preventivas y A Posteriori 
 
   * 2.3 Resumen --> Magerit = Contexto (ámbito actuación y Responsabilidades) Inventario Activos - Detectar amenazas - Calcular el Riesgo - Elegir medidas de protección y Evaluar las salvaguardas

   * 2.4 Contexto 
      * Contexto --> Define el marco o escenario en el que trabaja nuestro sistema de información
      * Nosotros mismos --> Tarea (critica, no se puede proteger lo que no se conoce y Laboriosa) Desglose de actividad-Magerit ( determina como los incidentes en cada activo dañarían a la misión de la organización
      * Nosotros mismo --> establecer un contrato entre los órganos de gestión y los equipos técnicos --> Que hay que proteger(órgano gestión) y que podría pasar (equipo técnico)
      *

   * 2.5 Activos
      * Definición de Activo --> según Magerit- según ISO  - según EBIOS  
      * Tipos de Activos ---> Esenciales (informacion/datos) - Productivos ( servicios, Hardware, Personal) - de Protección (Aplicaciones/software, Redes de comunicacions , soportes informáticos ..)
      * Unos dependen de otros (dependencias entre activos)
      * Acumulación y repercusión  --> Valor acumulado de los activos - 
      * Valoración ¿Si ocurre un incidente ¿Qué consecuencias tiene en mi organización?
      * Valoración Cuantitativa --> Valoración de costes en €
      * Valoración cualitativa --> Cosas intangibles que no tienen precio (Perdida de Reputación, imagen, oportunidades)
      * Resumen 

   * 2.6 Amenazas
      * ¿Qué son? Tipos (accidentales o deliberadas)
      * análisis de amenazas --> Identificación y Cuantificación 
      * Probabilidad de ocurrencia --> 
         * Probabilidad (es muy probables que ocurra) y Potencialidad ( Es posible que ocurra X de media 1vez/2mese) 
         * Frecuencia (en que puede ocurrir la amenaza)
         * Modelo ARO (Anual rate of occurrence)- (Tasa anual de ocurrencia)(tamaño del riesgo / Probabilidad / frecuencia)
         * Es facil de estimar --> en ataques no deliberados (naturales - industriales - fallos humanos)  Y en Si nos basamos en series historicas (analisis estadistico)
         * Es difícil de estimar --> En ataques deliberados, en sistemas nuevos ...
         * Probabilidad de ocurrencia --> conoce a tu enemigo , ¿Es una amenaza natural - industrial - personal?
         * Consecuencias --> 2 elemento para caracterizar una amenaza es calibrar sus consecuencias. Magerit usa la Degradación
      * Degradación --> Pérdida de valor de un activo como consecuencia de la materialización de una amenaza Tabla valores(1% sin perjuicio- 10% apreciable- 50% Incrtidumbre - 100% activo destruido
         * Mide nuestra vulnerabilidad frente al ataque --> Agravantes y Atenuantes 

   * 2.7 Vulnerabilidades
      * Definición 
      * Incidente _ amenaza x vulnerabilidad

   * 2.8 Indicador de impacto y Riesgo --> mide lo que puede pasar
      * Formula de Magerit --> 
      * Estimación cuantitativa --> Tabla estimación entre el impacto y la probabilidad
      * Calculo de los indicadores de impacto y riesgo --> valores acumulados (interesan a los técnicos) y valores repercutidos (interesa a los gestores)
      * 

   * 2.9 Salvaguardas
      * Definición 
      * Madurez --> sirve para evaluar la calidad de las medidas de protección desplegadas 
      * Evaluación  --> tabla que mide la eficacia (escala %) - Nivel (NA-L0-L1-L2...L5) - Madurez (NA-inexistente,inicial,reproducible,defiunido,gestionadoymedible,optimizado) 

   * 2.10 Alcance y profundidad
      * Delimitación del análisis de riesgos--> alcance y profundidad del análisis ...
      * Alcance determinado por -->  Dominio de Seguridad, D. Responsabilidad y Objetivo del análisis
      * Profundidad en dos niveles --> High level (servicios y grandes subsistemas) y Low Level (equipamientos)  
      * Hay que ser practicos no tro se puede prevenir --> empezar análisis a alto nivel y luego ir bajando a puntos más críticos
      * Cada cuándo se revisa el análisis --> Ciclos largos(anualmente)= Análisis de riesgos clásico 
      * Cada cuándo se revisa el análisis --> Ciclos diarios, Reacción rápida, Gestión de crisis = Análisis de riesgos dinámico    
      * El análisis de riesgo NO es simple ¿Por qué? --> Muchos activos y de muchos tipos, muchas amenazas y muchas salvaguardas.
         * Lleva tiempo, cuesta diario y no vale una vez y para siempre, 
      * Metodología de análisis de riesgos 
   * Resumen y Test
      * El riesgo es una medida de --> Un daño ponderado por la probabilidad estimada de q ocurra la amnenaza.
      * Impacto derivado de q se queme un servidor BBDD debemos tener en cuenta --> El coste de la interrupción del servicio más el coste de volver a ponerlo en marcha.
      * Para realizar un analisis de riesgos lo optimo es --> empezar lor las amenazas más probables y con unas consecuencias notables.
      * Arbol dependencia donde los Ac superiores dependen de los inferiores es imprescindible --> Valorar los activos superiores  




### 3 Tratamiento del Riesgo 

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



