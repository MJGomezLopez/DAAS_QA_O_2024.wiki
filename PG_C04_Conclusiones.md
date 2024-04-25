## ¿Es objetiva la identificación de defectos mediante reglas de detección? Es decir ¿la regla de detección puede identificar falsos positivos en las entidades de código?

La identificación de defectos mediante reglas de detección puede ser objetiva, pero su efectividad puede variar según la complejidad del código, el contexto del proyecto y la configuración de las reglas. La reglas de detección puede generar falsos positivos al identificar problemas inexistentes en el código, debido a limitaciones en la comprensión del contexto o errores en la implementación de las reglas. 

## ¿Ayudan las métricas a localizar defectos de código?

Si, las métricas de código ayudan a detectar defectos al ofrecer datos cuantitativos sobre aspectos como complejidad y tamaño. Estos datos indican áreas problemáticas para enfocar los esfuerzos de revisión y prueba.


## ¿Todos los defectos de código pueden ser localizados con métricas de código? Indica algún ejemplo de los obtenidos después de realizar la práctica.

No, las métricas de código no pueden detectar todos los defectos. Aunque ofrecen datos sobre aspectos como complejidad y tamaño, no abordan problemas de lógica sutiles o relacionados con el diseño. Además, no sustituyen la revisión manual del código y las pruebas exhaustivas.  

## Respecto a la herramienta Incode ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?
 
Incode realiza un análisis exhaustivo del código, detectando una amplia variedad de problemas, como errores de sintaxis, vulnerabilidades de seguridad y malas prácticas de codificación. Proporciona en una interfaz gráfica informes detallados con las ubicaciones donde se encuentran los problemas, sugerencias y métricas de calidad de código. Por contra, incode no permite cualquier tipo de lenguajes sino mas bien un número reducido. La versión gratuita solo permite analizar hasta 100.000 líneas de código.



## Respecto a la herramienta PMD ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?

PMD ofrece reglas predefinidas en la codificación, el rendimiento y la mantenibilidad. Además, se pueden personalizar las reglas existentes o crear nuevas. PMD se puede integrar fácilmente en el proceso de construcción del proyecto, y proporciona informes detallados sobre los problemas encontrados, incluyendo información sobre la ubicación en el código y sugerencias para la corrección. Por el contrario, algunas reglas de PMD pueden generar falsos positivos. Aunque es eficaz para identificar problemas de código comunes, puede tener limitaciones en la detección de problemas más complejos. Por último, solo está diseñado específicamente para proyectos Java.
