## Conclusiones intervalos de medidas y valores anómalos del grupo 1

Analizar los valores de las medidas (umbrales y anómalos)  desglosando por autor/tipo de entidad y por tipo de característica de la entidad de código (tamaño complejidad, herencia...) 


## Conclusiones intervalos de medidas y valores anómalos para TIC-TAC-TOE

1. **Para las métricas de paquetes**: Vemos que no tenemos atributos en el paquete según los intervalos de los percentiles, y casi todos los paquetes tienen pocas clases y métodos.

2. **Para las métricas de las clases:**

> 2.1 _Según Chidamber y Kemerer:_ El WMC, al no ser muy elevado, se entiende que las clases son relativamente fáciles de mantener. Para el DIT, vemos que la profundidad del árbol de herencia es muy baja, por lo que entendemos que las clases no son muy complejas, pero su reutilización es mejorable, cosa que también se concluye para la métrica NOC. También podemos observar por la CBO que casi no hay existencia de clases acopladas, y por la RFC que las clases son muy poco propensas a fallos y fáciles de comprender.

> 2.2 _Según Lorenz y Kidd:_ Por lo que vemos, las clases no tienen atributos (NA) y tienen entre 1 y 3 métodos (NM), pero el número de sobrecargas en las clases (NOS) para las líneas que se analizaron (TLLOC).

3. **Para las métricas de los métodos:** Vemos que la complejidad ciclomatica de los metodos es relativamente baja, por lo que entendemos que tienen pocas rutas de control de flujo independientes en cada metodo.

**Hoja de calculo con los intervalos:** https://universidaddeburgos-my.sharepoint.com/:x:/g/personal/mgl1025_alu_ubu_es/EZ7ToQ-nWsNJg00rb9BzQSgB_RnVBXLN_vC6wLfYh2Gsdw?e=5OiZk4

## Conclusiones intervalos de medidas y valores anómalos del grupo 3




## Conclusiones intervalos de medidas y valores anómalos del grupo 4




## Conclusión de general convergencia

Analizar los datos en común 