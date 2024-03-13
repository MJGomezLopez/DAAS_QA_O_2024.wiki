
| Nombre medida 1      | 	Lenguaje de programación sobre los que trabajan					  |
|----------------------|--------------------------|
| Propósito            |          ¿Número de lenguajes soportados?                |
| Método de aplicación |               Obtener el número de lenguajes soportados por la herramienta           |
| Medición fórmula     |              NL = Número lenguajes soportados. L = lenguaje            |
| Interpretación       |              0 <= NL Cuanto mayor sea NL mejor.            |
| Tipo escala          |              Absoluta            |
| Tipo medida          |              NL = count L            |
| Fuente de medición   |          Revisión de la última versión de la herramienta y su documentación                |


| Nombre medida 2      | 	Integración de la herramienta con repositorios					  |
|----------------------|--------------------------|
| Propósito            |    ¿Cuántos servicios de control de repositorios están integrados con la herramienta?                      |
| Método de aplicación |    Conocer el numero de servicios que esta integrado con la herramienta                      |
| Medición fórmula     |  IC: Número de servicios de control de repositorios integrados con la herramienta. S: Número total de servicios de control de repositorios disponibles.                         |
| Interpretación       |   II = IC / S              |
| Tipo escala          |    Escala ordina                      |
| Tipo medida          |     Cuantitativa                     |
| Fuente de medición   |   Documentación de la herramienta, análisis de la herramienta.                  |


| Nombre medida 3      | Tipo de herramienta					  |
|----------------------|--------------------------|
| Propósito            | Independiente o cloud                     |
| Método de aplicación | Verificar si la herramienta se ejecuta de forma independiente en el entorno del usuario o si opera en la nube a través de servicios en línea.                    |
| Medición fórmula     | No aplica (es una característica binaria)                        |
| Interpretación       | Una herramienta independiente se instala y ejecuta localmente en el entorno del usuario, mientras que una herramienta de nube se accede y utiliza a través de servicios en línea.                      |
| Tipo escala          | Nominal (binaria)                      |
| Tipo medida          | Cualitativa                          |
| Fuente de medición   | Documentación del proveedor o experiencia del usuario.                        |

| Nombre medida 4      | 	Número de métricas de código que calcula.					  |
|----------------------|--------------------------|
| Propósito            |        ¿Cuántas métricas diferentes para medir la calidad del código pueden emplearse en la herramienta?                  |
| Método de aplicación |        Obtiene, mediante conteo, el total de métricas soportadas por la herramienta.                  |
| Medición fórmula     |        NM = Número de métricas soportadas. M = Métrica.                  |
| Interpretación       |         0 <= NM. Será mejor cuanto mayor sea el valor de NM.                 |
| Tipo escala          |         Absoluta                 |
| Tipo medida          |           NM = count M               |
| Fuente de medición   |           Disponible consultando la documentación de la herramienta en función de la versión.               |


| Nombre medida 5      | Número de características ISO/IEC 25000					  |
|----------------------|--------------------------|
| Propósito            | Determinar cuántas características definidas en la norma ISO/IEC 25000 son abordadas por la herramienta.                       |
| Método de aplicación | Contar el número de características relevantes de la norma ISO/IEC 25000 que la herramienta ofrece o cubre en su funcionalidad.                       |
| Medición fórmula     | No aplica (es una cuenta simple del número de características cubiertas)                       |
| Interpretación       | Cuanto mayor sea el número de características cubiertas, más completo será el análisis proporcionado por la herramienta en términos de calidad de software.                      |
| Tipo escala          | Escala discreta (número entero)                     |
| Tipo medida          | Cuantitativa                          |
| Fuente de medición   | Documentación oficial de la herramienta o especificaciones proporcionadas por el proveedor.                       |


| Nombre medida 6      | Configuración Reglas/issues/heurísticas					  |
|----------------------|--------------------------|
| Propósito            | Determinar si la herramienta permite a los usuarios configurar las reglas, issues y heurísticas según las necesidades del proyecto o equipo.                      |
| Método de aplicación | Revisar la documentación y funcionalidades de la herramienta para verificar si ofrece opciones de configuración para reglas, issues y heurísticas.                      |
| Medición fórmula     | No aplica (es una característica binaria, sí o no)                      |
| Interpretación       | Una herramienta que permite la configuración de reglas y heurísticas ofrece flexibilidad para adaptarse a los estándares y prácticas específicas del equipo de desarrollo.                      |
| Tipo escala          | Nominal (binaria)                      |
| Tipo medida          | Cualitativa                          |
| Fuente de medición   | Documentación oficial de la herramienta, experiencia del usuario o pruebas prácticas.                       |

| Nombre medida 7     | Exportación					  |
|----------------------|--------------------------|
| Propósito            | Determinar la cantidad de formatos de exportación que ofrecen las herramientas para los informes generados.                      |
| Método de aplicación | Identificar y contar todos los formatos de exportación compatibles proporcionados por las herramientas para exportar informes de análisis de código.                     |
| Medición fórmula     | No aplica (es una cuenta simple del número de formatos de exportación)                     |
| Interpretación       | Cuantos más formatos de exportación estén disponibles, mayor será la flexibilidad para compartir y trabajar con los informes de análisis de código en diferentes contextos y herramientas.                      |
| Tipo escala          | Escala discreta (número entero)                      |
| Tipo medida          | Cuantitativa                          |
| Fuente de medición   | Documentación oficial de la herramienta o especificaciones proporcionadas por el proveedor.                       |

| Nombre medida 8     | Indicadores gráficos					  |
|----------------------|--------------------------|
| Propósito            | Determinar la cantidad de indicadores gráficos disponibles en las herramientas para visualizar y analizar la calidad del código.                    |
| Método de aplicación | Identificar y contar todos los indicadores gráficos proporcionados por las herramientas para visualizar métricas, tendencias y análisis de calidad del código.                   |
| Medición fórmula     | No aplica (es una cuenta simple del número de indicadores gráficos)                   |
| Interpretación       | Cuantos más indicadores gráficos estén disponibles, más rica será la visualización y comprensión de la calidad del código proporcionada por la herramienta.                    |
| Tipo escala          | Escala discreta (número entero)                    |
| Tipo medida          | Cuantitativa                        |
| Fuente de medición   | Documentación oficial de la herramienta o especificaciones proporcionadas por el proveedor.                     |

| Nombre medida 9     | Deuda técnica					  |
|----------------------|--------------------------|
| Propósito            | Identificar y cuantificar la cantidad de deuda técnica presente en el código evaluado por las herramientas.                     |
| Método de aplicación | Utilizar las funcionalidades de análisis de deuda técnica de las herramientas para identificar los problemas y áreas del código que contribuyen a la deuda técnica.                    |
| Medición fórmula     | No aplica (la deuda técnica se mide en función de los problemas identificados en el código)                    |
| Interpretación       | Cuanto mayor sea la cantidad y gravedad de los problemas identificados, mayor será la deuda técnica acumulada en el código, lo que indica un mayor esfuerzo necesario para mejorar su calidad.                     |
| Tipo escala          | Escala discreta (número entero o valores continuos)                     |
| Tipo medida          | Cuantitativa o cualitativa, dependiendo de cómo se mida y represente la deuda técnica en la herramienta.                      |
| Fuente de medición   | Datos proporcionados por las herramientas de análisis de código estático o métricas de calidad del código.                      |

| Nombre medida 10     | Revisiones manuales y falsos positivos					      |
|----------------------|--------------------------|
| Propósito            | Identificar si las herramientas ofrecen funcionalidades para gestionar revisiones manuales de problemas de código y marcar falsos positivos.                      |
| Método de aplicación | Revisar las características y documentación de las herramientas para determinar si proporcionan herramientas para que los usuarios revisen y gestionen manualmente los problemas de código identificados, y para marcar falsos positivos.                      |
| Medición fórmula     | No aplica (es una característica binaria, sí o no)                      |
| Interpretación       | Las herramientas que ofrecen la capacidad de gestionar revisiones manuales y marcar falsos positivos permiten a los usuarios mejorar la precisión y relevancia de los análisis de calidad del código.                      |
| Tipo escala          | Nominal (binaria)                      |
| Tipo medida          | Cualitativa                          |
| Fuente de medición   | Documentación oficial de la herramienta o experiencia del usuario.                      |

| Nombre medida 11     | Tipo de licencia					  |
|----------------------|--------------------------|
| Propósito            | Determinar si la herramienta está disponible bajo una licencia de pago o de código abierto.                     |
| Método de aplicación | Revisar la documentación y los términos de uso de la herramienta para identificar si requiere un pago o si es de código abierto.                     |
| Medición fórmula     | No aplica (es una característica binaria, de pago o de código abierto)                     |
| Interpretación       | Las herramientas bajo licencia de pago generalmente requieren una suscripción o pago único para acceder a todas las funcionalidades, mientras que las de código abierto pueden ser gratuitas y ofrecer acceso completo al código fuente.                      |
| Tipo escala          | Nominal (binaria)                     |
| Tipo medida          | Cualitativa                          |
| Fuente de medición   | Documentación oficial de la herramienta o términos de uso proporcionados por el proveedor.                      |

