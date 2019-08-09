# Modelo Conceptual

El Modelo Conceptual es la formalización del conjunto de datos complejos (a partir de ahora "Entidades") que gestionará una aplicación web,  cabe plantearse el trayecto que permite la consecución de su correcto almacenamiento en un SGBD (Sistema de Gestión de Bases de Datos), tal que permita su posterior tratamiento.

Inicialmente, existen dos caminos para alcanzar una organización de entidades,  que permita establecer conexiones semánticas entre ellas (lo que se conoce como relaciones).

1. Partiendo de un documento de especificaciones
1. Partiendo de interfícies gráficas, que se han generado a partir del diseño de prototipos, mediante herramientas de prototipaje, como por ejemplo Pidoco, Axure, InVision o Balsamiq Mockups.

Cuando se opta por el primer camino, se recorre una senda que lleva al diseño de un Modelo de Dominio, o de un Modelo Conceptual.
Mientras que cuando se opta por el segundo camino, el mejor destino posible es alcanzar (por la vía rápida) un Modelo Lógico.

## Modelo de Dominio vs Modelo Conceptual
Ambos versan sobre las mismas entidades (en el primer modelo se les llama clases, y en el segundo, conceptos), que son extraídas mediante análisis, durante la fase de Análisis de Requisitos, a partir de una Especificación inicial.

Mientras que el Modelo de Dominio, es un término arraigado a la fase del diseño de aplicaciones en  UML, y se asocia a la disposición de un conjunto de Diagramas de Clases en UML; el término Modelo Conceptual, es un término arraigado a la fase de especificación de aplicaciones, y que se asocia a la disposición de Mapas Mentales (o Mapas Conceptuales).

> En definitiva, el Modelo Conceptual y el Modelo de Dominio no son modelos distintos, sino que son las dos caras de la misma moneda; sólo que vista desde una y otra fases consecutivas del ciclo de vida del software  (Análisis y Diseño, respectivamente).

En la fase de Diseño, se superan las limitaciones propias de la fase de Análisis, en la que se usan, especialmente los Mapas Mentales.

Los mapas mentales, son diagramas en los que se conectan conceptos de manera jerarquizada.
> **Nota**: Algunas de las limitaciones más importantes de los Mapas Mentales, es la imposibilidad (o alta dificultad) de establecer relaciones semánticas entre Conceptos, tal que conecten circularmente,  formando un "anillo".
> 
> ![](https://upload.wikimedia.org/wikipedia/commons/thumb/8/8e/Diamond_inheritance.svg/220px-Diamond_inheritance.svg.png)

Lo que se hace en la fase de Diseño, es trascender a los Diagramas de Clases, como herramienta de diseño del Modelo de Dominio (en que se formaliza el Modelo Conceptual).

Para elaborarlos, se utilizan las técnias propias del UML (Lenguaje de Modelado Unificado).
Este tipo de Diagramas, permiten ir más allá del Concepto, y tratar las Entidades como Clases.

ara entender la diferencia formal (en términos de la ingeniería del software) entre Concepto, Entidad y Clase, es necesario contrastarlos en los tratamientos específicos que reciben, según la técnica de modelado empleada. 

Valga la siguiente ilustración para explicarlo visualmente

![](https://lh3.googleusercontent.com/fmywjY5fVAbQmNzOVKqxw07LqZorpu0gPuygd1YU6X_9SHrHWWhAmbEGrJiXFyQ50aLr__Wy5jwcPDYZ-xSwirHeQspOckgvFqMFuVkDPeO0rG1E-wGO3ZJ6EvDhB-Y3oBIkGnxeQJjKRss1stTe_zSQCAu9rsIWtUlTxVkj9VT6MmQhfdyEfSX15ACQM93-s1MtcQ3G17syAz2hnIa4m8703jeeebOVCpA-7oPyRMc1WhVr9ek1twKI7aaPVCVYJdyam9GnRer6p2OgmD-A806QoJU223STye-Ne3s_Bdes70AVwIm-ynuZFCWMEujlDiZ7c14gpx1pK7xzE4nBQ3ChR5DyVktubBGa4uSzehvLNZPhiX6Y1M9YhYgylSrcHhb4K6OO300mHzlX6253wCKjdKFti_oL94ipbgwmOkI1ZSP6bCpCp5Jn_x7Lh3Ff7DCvZAzq7MjbceJbc3xab7Cx8L55CVL9WrFZ4u3VM9Hpk6dH1Gp3bC4aSkiYR4cwZouo2lWF1PqvrCMxczX5zwTGcrD5NnhjtQACckr8oTgiIt-uOsXeKa2NEO7fZ-veOG0k=w862-h367-no)

Mientras que en los Mapas Mentales, los Conceptos están conectados entre sí, de un modo jerarquizado, y sin aportar mayor información visual que meramemte  el nombre del concepto, en los Diagramas Entidad-Relación, el término equivalmente de los conceptos: la Entidad,  aúna varios datos (formalmente llamados atributos o propiedades). En este tipo de diagramas (Entidad-Relación), se  establecen relaciones entre entidades, de un modo no-jerarquizado y a la vez "proporcional" (cuestión que se explicará mas adelante bajo los términos "cardinalidad" o "multiplicidad").

Finalmente, en los Diagramas de clases, en lugar de referirnos a Entidades, nos referimos a Clases, puesto que poseen acciones o métodos, a parte de atritubos o propiedades. En este último tipo de diagramas las relaciones entre clases pueden establecerse con mucha mas concreción semántica que en los dos casos anteriores.

## Modelo de Dominio (Domain Model)
### Diagrama de Clases en UML (Class Diagram)

Como se ha comentado, los diagramas de clases permiten formalizar las principales entidades de información que gestiona una aplicación y relaciones semánticas entre sí, formando en su conjunto lo que se conoce como Modelo de Dominio.

Para entender mejor los diagramas de clases, véanse a modo ilustrativo, los siguientes ejemplos de Diagrama de clases, en que las clases empleadas varian de menor a mayor complejidad, a medida que incorporan atributos y métodos  :

![Diagrama de clases (sin atributos ni métodos)](http://www.bouml.fr/doc/figs/classdiagramdrawing.png)
> Diagrama de clases (sin atributos ni métodos)

![Diagrama de clases (con atributos o propiedades)](https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/KP-UML-Generalization-20060325.svg/372px-KP-UML-Generalization-20060325.svg.png)
> Diagrama de clases (con atributos o propiedades)

![Diagrama de clases (con atributos, métodos o acciones, y relaciones semánticas identificadas)](http://agilemodeling.com/images/models/classDiagramInitial.jpg)
> Diagrama de clases (con atributos, métodos o acciones, y relaciones semánticas identificadas)

Cabe observar que el grado de complejidad de las relaciones puede incrementarse según la concreción que se aplique en el diseño del diagrama, siendo que, esta complejidad aparecerá en la medida en que se determinen:

* **Identificación**: Nombre asociado a la relación
* **Cardinalidad o Multiplicidad**: Grado de proporción de las clases en las relaciones entre sí
* **Tipología**: Concreción de la naturaleza de la relación entre las clases, según unas convenciones (provistas por el estándar UML) 

### Identificación
La identificación de una relación aparece formalizada en forma de etiqueta junto al conector (representación gráfica de la relación entre dos clases).

La identificación se emplea a efectos de describir o definir semánticamente la relación entre dos clases, y suele aparecer como un verbo expresado en la tercera persona del presente simple: es, almacena, pertenece, agrupa, indexa , paga, compra, vende, llama, recibe...

### Cardinalidad (Multiplicidad)
La cardinalidad, o multiplicidad, es la expresión formal de la proporción en que se sostiene una relación entre dos clases.

Por ejemplo si un profesor/a imparte una materia a un conjunto de alumnos/as, cuyo número puede variar de uno a un valor indefinido, la cardinalidad de la relación entre la clase Profesor y la clase Alumno, se formalizaría del siguiente modo:

![](https://lh3.googleusercontent.com/xj-x9zEst_S3MQWmsIVKHYGdQ4X8NUat9pKSLudUjC549Z_Vhz4UL7RaRqUSMO0L0zAmrkgRv1d4UGXR6cPXdlnCsbUMpj7YpZtAwgm_zwvQVX52FZOORbt9DSdGSZxO-DVympAmZ-lFQbZIvidKm6rasicGowz9L1qHUSMmejDDvHKj1rkVFOoy80bTHeFQ_-GQThtlD2DvcOLE41PQgQLdpOi3DCS9_A9iZNLUXV0fgM_ujZ1KulrDuOQyZSOenr5Z2KWPIjvnvsBFkvxDdAcmGw08qFXD2JcKXVTMZjecqePLb8VtqQtNkZ3rz01hEA5erx56Q8575AZe2axx3lqmt8XF1W4N5w045dYSUSg_3F691rsTe-QBIYCSPUNMz3YI24TaXc9zpTXzbfpe5xpZIThEGIE7FwFEuw7AsxyV0CE0xy9IfoQJOcezyXc1lCalS30FJshSwDHd0ePAixBQG-iB9kR_C-F9JPWtEwSOJA-UfG7yZdwSknr3sYe9yc-wHqnaZbV6vdO5D_a7haiIoWPSaoyfiZAF_jBnT4buUX3qm_WIQESqulsL-hk5Z6Wa=w379-h47-no)

> En el extremo del conector donde hallamos la clase Profesor se indica numéricamente la cantidad de profesores que imparten una materia a un conjunto de alumnos/as; mientras que en el otro extremo, donde hallamos la clase Alumno, se indica un rango que va de `1` a `*` , en referencia a que la cantidad de alumnos/as a quienes un profesor imparte una materia, oscila entre 1 único/a alumno/a,  y una cantidad indeterminada (expresada con el carácter asterisco: `*`).

Los valores más usuales en la expresión de la multiplicidad suelen ser:
* `0..*` : Cardinalidad de la relación, de cantidad variable e indeterminada en la que puede no existir ninguna ocurrencia de la clase afectada (por ejemplo, el/la pasajero/a en una relación de pasaje de un tren)
* `0..1`: Cardinalidad de la relación, de cantidad variable aunque determinada, en la que puede no existir ninguna ocurrencia de la clase afectada, o como mucho una (por ejemplo, la relación de registro entre una obra y la propiedad intelectual)
* `1`: Cardinalidad de la relación, de candidad determinada en la que forzosamente existe una única ocurrencia de la clase afectada en relación a la clase del otro extremo (por ejemplo la relación de designa entre un usuario/a y su médico de cabecera)
* `1..*`: Cardinalidad de idénticas características a la `0..*`, en que forzosamente debe existir al menos una ocurrencia (véase el ejemplo ilustrado entre las clases Profesor y Alumno) 

### Tipología
Los posibles tipos de relaciones disponibles, vienen provistas por el estándar UML, de entre las cuales, cabe destacar:
* **Asociación**: Que conecta dos clases semánticamente, pudiendo establecerse de modo direccional (p.e.: "hereda") o  bidireccional (p.e.: "comparte").
![](https://upload.wikimedia.org/wikipedia/commons/4/4d/UML_role_example.gif)

* **Agregación**: Que conecta dos clases en una relación de "pertenencia" o "correspondencia", en la que en un extremo la cardinalidad es forzosamente 0..1 o 1, y en otro forzosamente `0..*` o `1..*`.
![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/2a/KP-UML-Aggregation-20060420.svg/381px-KP-UML-Aggregation-20060420.svg.png)

* **Composición**: Que conecta dos clases en una relación del tipo "Parte-Todo", es decir en que una clase se compone de la otra, y por tanto la contiene; lo que obliga a que en un extremo la cardinalidad sea forzosamente `0..1` o `1`, y en el otro `1..*`.

![](http://agilemodeling.com/images/models/classDiagramComposition.jpg)