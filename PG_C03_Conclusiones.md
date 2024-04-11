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

## Conclusiones intervalos de medidas y valores anómalos del grupo 3




## Conclusiones intervalos de medidas y valores anómalos para Parchís
1. **Para las métricas de paquetes**: Los paquetes no tienen atributos y la mayoría tienen pocas clases y métodos. Los intervalos de los percentiles para NA, NCL, NM y TLLOC son 0-0, 0-1.25, 0-8 y 814-814 respectivamente.

2. **Para las métricas de las clases:**

> 2.1 _Según Chidamber y Kemerer:_  las clases son fáciles de mantener (WMC bajo), no son muy complejas (DIT bajo), pero su reutilización es mejorable (NOC bajo). Además, hay poca existencia de clases acopladas (CBO bajo) y son poco propensas a fallos y fáciles de comprender (RFC bajo). Los intervalos de los percentiles para WMC, RFC, CBO, LCOM5, DIT, NOC y TLLOC son 2-26, 3-15, 0-3, 1-7, 0-0, 0-0 y 71-171 respectivamente

> 2.2 _Según Lorenz y Kidd:_ las clases no tienen atributos (NA) y tienen entre 1 y 3 métodos (NM). El número de sobrecargas en las clases (NOS) para las líneas que se analizaron (TLLOC). Los intervalos de los percentiles para NA, NM, NOS y TLLOC son 0-0, 2-9, 31-105 y 71-171 respectivamente

3. **Para las métricas de los métodos:**  La complejidad ciclomática de los métodos es relativamente baja, lo que indica que tienen pocas rutas de control de flujo independientes en cada método. Los intervalos de los percentiles para McCC y TLLOC son 1-2.25 y 1-21 respectivamente. 

**Hoja de calculo con los intervalos:** 
https://universidaddeburgos-my.sharepoint.com/:x:/g/personal/erp1004_alu_ubu_es/EWjp0yWWbalEpDlGdzHGYNcBsfA17vJfADFjM573mQyyng?e=uYdGAZ


## Conclusión de general convergencia

Analizar los datos en común 