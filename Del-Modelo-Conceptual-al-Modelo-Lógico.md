## Del Modelo Conceptual al Modelo Lógico
El Modelo Conceptual, constituye la primera piedra para disponer de un Modelo de Dominio, pues el Mapa Conceptual, puede concretarse como un Diagrama de Clases.

Partiendo de esta primera piedra, puede empezar a edificarse el Modelo de Datos de cualquier aplicación; para ello deberá seguirse una metodología estricta de pasos que llevan a la consecución de un Modelo Lógico, que es el punto intermedio previo a la obtención de un Modelo de Datos.

Esta metodología consiste en trabajar el incremento de concreción del Modelo Conceptual inicial pasando por dos fases principales.

1. Addición de
    * Atributos o Propiedades a las clases creadas
    * Identificación a las relaciones
    * Cardinalidad o Multiplicidad a las relaciones

1. Definición de
    * Tipología de los Atributos o Propiedades añadidos
    * Tipología de las relaciones Identificadas

Ello nos permite alcanzar un Modelo resultante, que sin dejar de ser el Modelo de Dominio, podremos considerar, prácticamente,  a todos los efectos un Modelo Lógico.

> NOTA: Sin embargo, no todas las escuelas consideran un modelo Lógico "acabado", el que resulta de superar las dos fases anteriores.
> Sin ir mas lejos en los siguientes dos ejemplos se espera constituir atributos "clave" (o identificadores)  en las clases (que son fruto de la herencia de los sistemas SGBD clásicos), así como  del aplicación de "líneas maestras" o de estándares (véanse los puntos 3.3 y 3.5 en el segundo ejemplo) 
> 1. https://www.visual-paradigm.com/support/documents/vpuserguide/3563/3564/85378_conceptual,l.html
> 1. http://agiledata.org/essays/dataModeling101.html