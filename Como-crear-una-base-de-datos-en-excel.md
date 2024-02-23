
# Introducción
* Las hojas de cálculo son omnipresentes en la investigación y la gestión de datos, pero conllevan notables riesgos.  
* Las tasas de error en hojas de cálculo del mundo real pueden ser alarmantemente altas.  
* La consistencia, claridad y estructura son fundamentales para reducir errores y mantener la integridad de los datos.  


# Prácticas de codificación consistentes para introducir datos.
## 1. Ser Consistente  

* Utilizar códigos uniformes para variables categóricas (por ejemplo, siempre usar "masculino" o "femenino" sin variaciones).  
* Mantener nombres de variables e identificadores de sujetos consistentes en todos los conjuntos de datos.  

## 2. Nombres de las variables

* Evitar espacios y caracteres especiales en nombres de variables y archivos; optar por guiones bajos o medios.
* Nombres cortos pero descriptivos para prevenir confusión y facilitar la comprensión.
* Utilizar solo la primera fila para los nombres de las variables.  

![Nombres de variables](https://github.com/arbones/teaching/blob/main/figs/names.png)

## 3. Manejar Correctamente las Fechas

* Usar preferiblemente el formato ISO 8601 (AAAA-MM-DD) para todas las fechas para evitar conflictos de formato regional (USA/Europa) y problemas de ordenación.

## 4. Simplificar el Contenido de las Celdas

* Asegurarse de que cada celda contenga solo una pieza de información para evitar confusión y facilitar el procesamiento de datos.
* Nunca combinar celdas.
* No usar colores o distintos tipos de letra para señalar datos en las celdas

## 5. Organizar los Datos de Manera Eficiente

* Estructurar los datos en un formato rectangular con filas que representen sujetos y columnas para variables.
* Mantener la misma estructura rectangular para datos longitudinales  

![Datos longitudinales](https://github.com/arbones/teaching/blob/main/figs/tidy.jpeg)

* Guardar las hojas de cálculo en formatos de texto plano como CSV cuando sea posible para asegurar compatibilidad y prevenir corrupción de datos.
* Hacer un diccionario de datos. Explicar cada una de las variables, las unidades de medida utilizadas y las distintas categorías de las variables categóricas.  

![Ejemplo de diccionario](https://github.com/arbones/teaching/blob/main/figs/dictionary.jpg)
* Hacer copias de seguridad

***
Traducido y resumido de Broman, Karl W., and Kara H. Woo. “Data Organization in Spreadsheets.” The American Statistician 72, no. 1 (January 2, 2018): 2–10. https://doi.org/10.1080/00031305.2017.1375989.
***
[Historias de horror con excel :skull:](https://eusprig.org/research-info/horror-stories/)