## Conclusiones intervalos de medidas y valores anómalos para Tetris

1. **Para las métricas de paquetes**: En el análisis de las métricas de paquetes, se observa que no hay atributos. Además, se identifica un numero bajo de clases y métodos. Esto sugiere una posible simplicidad en la estructura y contenido de los paquetes. 

2. **Para las métricas de las clases:** 

> 2.1 _Según Chidamber y Kemerer: Con WMC podemos intuir que algunos métodos dentro de las clases pueden tener una complejidad notablemente variada. Con DIT y NOC, al ser ambos 0, vemos una estructura de herencia plana con poca jerarquía. Con RFC y CBO observamos que hay una interacción controlada y una dependencia limitada entre las clases al ser valores modestos. Por último, con LCOM5 vemos una variabilidad mínima, lo que indica consistencia en la relación entre atributos y métodos en las clases analizadas. 

> 2.2 _Según Lorenz y Kidd: No existen atributos en las clases, el número de métodos es bastante pequeño pero el número de sobrecargas en las clases puede ser algo elevado en base al número de líneas de código. 

3. **Para las métricas de los métodos:** La complejidad ciclomática de los métodos es muy baja, lo que indica una estructura de control simple y directa, sin rodeos y fácil de entender, lo cual es beneficioso.

**Hoja de calculo con los intervalos:** https://universidaddeburgos-my.sharepoint.com/:x:/g/personal/mlm1015_alu_ubu_es/EeQwbOaBw4ZJrRP6xuf1EuoBvjMh0Caa0vp_WSsfLSMFLQ?e=BwZtSv

## Conclusiones intervalos de medidas y valores anómalos para TIC-TAC-TOE

1. **Para las métricas de paquetes**: Vemos que no tenemos atributos en el paquete según los intervalos de los percentiles, y casi todos los paquetes tienen pocas clases y métodos.

2. **Para las métricas de las clases:**

> 2.1 _Según Chidamber y Kemerer:_ El WMC, al no ser muy elevado, se entiende que las clases son relativamente fáciles de mantener. Para el DIT, vemos que la profundidad del árbol de herencia es muy baja, por lo que entendemos que las clases no son muy complejas, pero su reutilización es mejorable, cosa que también se concluye para la métrica NOC. También podemos observar por la CBO que casi no hay existencia de clases acopladas, y por la RFC que las clases son muy poco propensas a fallos y fáciles de comprender.

> 2.2 _Según Lorenz y Kidd:_ Por lo que vemos, las clases no tienen atributos (NA) y tienen entre 1 y 3 métodos (NM), pero el número de sobrecargas en las clases (NOS) para las líneas que se analizaron (TLLOC).

3. **Para las métricas de los métodos:** Vemos que la complejidad ciclomatica de los metodos es relativamente baja, por lo que entendemos que tienen pocas rutas de control de flujo independientes en cada metodo. 

**Hoja de calculo con los intervalos:** https://universidaddeburgos-my.sharepoint.com/:x:/g/personal/mgl1025_alu_ubu_es/EZ7ToQ-nWsNJg00rb9BzQSgB_RnVBXLN_vC6wLfYh2Gsdw?e=5OiZk4

## Conclusiones intervalos de medidas y valores anómalos del Quantik
1. **Para las métricas de paquetes**: En cuanto a las métricas de paquetes, se observa que el número de clases (NA) está en el rango de 0-0, lo que sugiere que el proyecto no está dividido en múltiples paquetes. La complejidad de los paquetes (NCL) varía entre 0-1.75, lo que indica que algunos paquetes pueden tener una complejidad moderada. El número medio de métodos por clase (NM) oscila entre 3 y 22.5, lo que sugiere una variedad en la complejidad de las clases.
2. **Para las métricas de las clases**: 

>2.1 Según Chidamber y Kemerer: El Weighted Methods per Class (WMC) sugiere que las clases son relativamente fáciles de mantener, ya que no tienen una complejidad excesiva en términos de métodos. La baja Depth of Inheritance Tree (DIT) indica que las clases no son muy complejas en términos de herencia, aunque la reutilización podría mejorarse. Esto se refuerza con el bajo número de Children per Class (NOC). La falta de acoplamiento entre clases (CBO) sugiere un bajo nivel de dependencia entre estas, y la Relative Complexity (RFC) indica que las clases son fáciles de entender y menos propensas a fallos.

>2.2 Según Lorenz y Kidd: Las clases no presentan atributos (NA) y tienen un número reducido de métodos (NM), con un número variable de sobrecargas (NOS) para las líneas analizadas (TLLOC).

3. **Para las métricas de los métodos**: La baja complejidad ciclomática de los métodos sugiere que tienen un número limitado de rutas de control de flujo independientes, lo que los hace más fáciles de entender y mantener.

**Hoja de calculo con los invervalos**
https://universidaddeburgos-my.sharepoint.com/:x:/g/personal/jim1002_alu_ubu_es/EUaG3NOzbNVJltD1XLly72ABMB2U9LGc9sQiojWVZDdoRA?e=bacnil


## Conclusiones intervalos de medidas y valores anómalos para Atari Go 2.0

1. **Para las métricas de paquetes**: En el análisis de las métricas de paquetes, se observa que hay clases con una estructura de herencia poco flexible. Sin embargo hay otras que tienen muchas subclases complejas

2. **Para las métricas de las clases:** 

> 2.1 _Según Chidamber y Kemerer: Es destacable el valor de la métrica LCOM5. Hay clases con métodos altamente relacionados, pero sin embargo hay otras en las que los métodos no están relacionados, indicado por el alto valor 22,5.

> 2.2 _Según Lorenz y Kidd: La métrica NM nos indica que hay clases que tienen hasta casi 14 métodos, lo que es un valor bastante elevado.

3. **Para las métricas de los métodos:** La métrica de complejidad ciclomática nos indica en este caso que los metodos son simples y faciles de mantener y entender.

**Hoja de calculo con los intervalos:** https://universidaddeburgos-my.sharepoint.com/:x:/g/personal/xvs1001_alu_ubu_es/EbStlpRTSIpGnJ5J4kFmr-wBH98iAIIabgxyfcbWup7Zbw?e=dlHzJU

## Conclusiones intervalos de medidas y valores anómalos para Parchis
1. **Para las métricas de paquetes**: Los paquetes no tienen atributos y la mayoría tienen pocas clases y métodos. Los intervalos de los percentiles para NA, NCL, NM y TLLOC son 0-0, 0-1.25, 0-8 y 814-814 respectivamente.

2. **Para las métricas de las clases:**

> 2.1 _Según Chidamber y Kemerer:_  las clases son fáciles de mantener (WMC bajo), no son muy complejas (DIT bajo), pero su reutilización es mejorable (NOC bajo). Además, hay poca existencia de clases acopladas (CBO bajo) y son poco propensas a fallos y fáciles de comprender (RFC bajo). Los intervalos de los percentiles para WMC, RFC, CBO, LCOM5, DIT, NOC y TLLOC son 2-26, 3-15, 0-3, 1-7, 0-0, 0-0 y 71-171 respectivamente

> 2.2 _Según Lorenz y Kidd:_ las clases no tienen atributos (NA) y tienen entre 1 y 3 métodos (NM). El número de sobrecargas en las clases (NOS) para las líneas que se analizaron (TLLOC). Los intervalos de los percentiles para NA, NM, NOS y TLLOC son 0-0, 2-9, 31-105 y 71-171 respectivamente

3. **Para las métricas de los métodos:**  La complejidad ciclomática de los métodos es relativamente baja, lo que indica que tienen pocas rutas de control de flujo independientes en cada método. Los intervalos de los percentiles para McCC y TLLOC son 1-2.25 y 1-21 respectivamente. 

**Hoja de calculo con los intervalos:** 
https://universidaddeburgos-my.sharepoint.com/:x:/g/personal/erp1004_alu_ubu_es/EWjp0yWWbalEpDlGdzHGYNcBsfA17vJfADFjM573mQyyng?e=uYdGAZ


## Conclusión de general convergencia

**¿Convergen los estadísticos Q1 y Q3 en los diferentes proyectos seleccionados? ¿Ocurre lo mismo con la media aritmética y la mediana?**
Sí, los estadísticos Q1 y Q3 convergen en los diferentes proyectos, lo que significa que los datos se distribuyen de manera similar en cada uno. Esto también ocurre con la media aritmética y la mediana.

**¿Es posible la evaluación automatizada de un proyecto a través de valores estadísticos de sus métricas?**
Sí, es posible evaluar automáticamente un proyecto utilizando valores estadísticos de métricas. Sin embargo, estas métricas deben interpretarse junto con otras consideraciones para obtener una imagen completa de la calidad del software.

**¿Los valores de las métricas pueden depender de los tipos de software?**
Sí, los valores de las métricas pueden variar dependiendo del tipo de software. Esto se debe a que diferentes tipos de software tienen diferentes requisitos y complejidades.

**¿El proceso puede influir en la calidad del producto? ¿Crees que sería interesante añadir al estudio métricas de proceso? ¿Cuáles?**
Sí, el proceso de desarrollo de software puede influir en la calidad del producto final. Sería interesante añadir métricas de proceso, como el tiempo de planificación o el número de revisiones de código, para comprender mejor cómo afecta el proceso a la calidad del software.