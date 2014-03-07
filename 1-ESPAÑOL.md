capm
====

`capm` es un paquete para [R](http://www.r-project.org/), un software de código abierto para computación estadística y gráfica.


`capm` hace referencia a las siglas en inglés de **M**anejo **P**oblacional de **A**nimales de **C**ompañía (**C**ompanion **A**nimal **P**opulation **M**anagement). Es una iniciativa para guiar y automatizar análisis cuantitativos que dan soporte al manejo poblacional de animales de compañía.

La versión actual ofrece funciones que permiten implementar el siguiente flujo de trabajo:

1. Selección de unidades muestrales para diseños muestrales (piloto/final) simples y complejos.
2. Mapeamiento de unidades primarias de muestreo a ser visitadas (diseños complejos).
3. Cálculo del tamaño y composición muestral (diseños complejos).
4. Repetición de los pasos 1 y 2 para la muestra final, si se comenzó con una muestra piloto.
5. Estimación de características demográficas (totales, proporciones, medias y razones).
6. Construcción de pirámides poblacionales, condicionadas por el sexo, la edad y otra variable categórica como el estado reproductivo.
7. Evaluación de los efectos producidos por intervenciones de manejo poblaciónal, a través de modelaje matemático.
8. Priorización de las intervenciones de acuerdo con el efecto que producen, a través de análisis de sensibilidad.  

El flujo de trabajo actual se enfoca en poblaciones de perros pero también sirve para poblaciones de gatos. Versiones futuras probablemente incluirán funciones enfocadas en particularidades de poblaciones de gatos.

Para instalar la versión inestable, ejecute `install_github('capm', 'oswaldosantos')` en (idealmente) RStudio. El paquete `devtools` deve ser cargado previamente.

Para instalar la versión estable, ejecute `install.packages('capm')` en la consola de R (idealmente en RStudio).

Si usted encuentra algún error o tiene sugerencias para mejorar o incluir funcionalidad en el `capm`, será un placer saberlo. Por favor entre en contacto para conocer mejor sus necesidades.

**Versión inestable actual:** 0.3.2

**Versión estable actual:** 0.3

***
[Web page of the package](http://oswaldosantos.github.io/capm/)  
[1.1 Guía rápida](https://github.com/oswaldosantos/capm/wiki/1.1-Gu%C3%ADa-r%C3%A1pida)  
[1.2 Libro](https://github.com/oswaldosantos/capm/wiki/1.2-Libro)  
[1.3 Funciones](https://github.com/oswaldosantos/capm/wiki/1.3-Funciones)  