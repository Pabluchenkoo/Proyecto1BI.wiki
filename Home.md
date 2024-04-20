# Proyecto #1 Grupo17
# Etapa 1
## Entendimiento del negocio y enfoque analítico

**Oportunidad/problema Negocio**

La oportunidad de negocio consiste en mejorar la atracción turística en Colombia mediante el análisis de las características de los sitios turísticos. El problema radica en identificar qué aspectos hacen atractivos a estos sitios para los turistas y cuáles son aquellos que reciben bajas recomendaciones, afectando así el número de visitantes. Además, se busca determinar la calificación que tendrá un sitio turístico por parte de los turistas, lo que permitirá aplicar estrategias para mejorar su popularidad y fomentar el turismo.

**Enfoque analítico (descripción desde el punto de vista de aprendizaje automático) técnicas y algoritmos propuestos**

Un algoritmo de clasificación es una técnica de aprendizaje automático que se utiliza para categorizar o etiquetar datos en diferentes clases o categorías. Este modelo se utiliza luego para asignar automáticamente clases a nuevos ejemplos basándose en sus características. En este caso, queremos asignar la calificación de cada uno de los reviews recibidos dentro de un rango de 1-5.

Técnicas usadas:
- Evaluar caracteres sin representación ASCII & puntuación
- Unicidad, Completitud, Consistencia y Validez
- Tokenización
- Lematización
- Normalización

A lo largo del documento word se harán comentarios de para qué se usaron esas técnicas.

Algoritmos usados:
- Logistic Regression
- Random Forest
- Neural Networks

A lo largo del documento word se explicará por qué se definieron estos algoritmos y cómo funcionan.

**Organización y rol dentro de ella que se beneficia con la oportunidad definida**

- **Ministerio de Comercio, Industria y Turismo de Colombia:** Podría utilizar los resultados del análisis para comprender mejor qué características de los sitios turísticos atraen a los turistas y cómo estas características pueden influir en el turismo en diferentes regiones del país.
- **Cadenas hoteleras como Hilton, Hoteles Estelar, Holiday Inn y hoteles pequeños:** Estas empresas podrían utilizar los resultados del análisis para optimizar su marketing y promoción, adaptando sus mensajes y servicios para atraer a los turistas que están interesados en las características específicas que ofrecen.
- **Asociación Hotelera y Turística de Colombia (COTELCO):** Podría utilizar la información obtenida para identificar tendencias y patrones en las preferencias de los turistas y ajustar sus servicios y ofertas para satisfacer mejor las necesidades de los visitantes.
- **Turistas locales y extranjeros:** Los turistas podrían beneficiarse de la información generada por el análisis para tomar decisiones más informadas sobre qué sitios turísticos visitar y qué experiencias buscar durante sus viajes.

**Contacto con experto externo al proyecto y detalles de la planeación**

En este caso, trabajamos de la mano con Sofia Vargas Cuitiva y Yanin Lorena Figueroa Vega, que son estudiantes del curso de Estadística. 
Las reuniones se dieron el 01 de abril y 06 de abril. En la primera reunión se definió el cómo se manejaría el proyecto. Se definieron los roles y fechas para poder mostrar la solución al caso. En la última fecha, como equipo, mostramos los resultados de nuestro modelo a través de explicar desde qué es un enfoque de clasificación, por qué limpiamos los datos de la manera que lo hicimos hasta llegar a explicar lo más sencillo posible, cada uno de los algoritmos usados. Al final de esa última recibimos feedback por parte de ambas chicas. 

Por un lado, nos comentaron que les gustaron los ejemplos cotidianos. Por otro lado, comentaron que podemos mejorar un poco el lenguaje y no mostrar el notebook sino solo gráficas o cosas más sencillas de leer para facilitar el entendimiento de nuestra solución.

## Trabajo en equipo

La limpieza y procesamiento de los datos fue hecha en conjunto. Las decisiones del qué hacer y cómo hacerlo las hicimos juntos con el fin de que cada integrante pueda implementar el algoritmo, teniendo en cuenta mismo formato de los datos. Tiempo tomado: 3-5 hrs no continuas. 
**Algoritmos **
- Logistic Regression – Juan Pablo Junco
- Random Forest – Cristian Caro
- Neural Networks – Juan José Montenegro

**Roles de equipo**
* Líder de proyecto: Juan Pablo Junco 
* Líder de negocio: Cristian Caro
* Líder de datos: Juan Pablo Junco
* Líder de analítica: Juan José Montenegro

**Retos**

* Ver exactamente cómo se realizaba la lematización. La duda que tuvimos fue si era hecha de manera correcta y si el lenguaje generado era mejor o no. 
* Nos dimos cuenta que desde los diferentes algoritmos nunca pasamos una precisión conjunta de 0.6. Nos pareció bajo, pero después de muchos intentos no parecía subir mucho.
* Era complejo de entender el hecho que definir de la forma más ajustada posible los hiperparámetros no ayudaba al modelo. 
* Al hacer búsquedas por intentet de qué hacer y cómo, hay tantas cosas y formas de. Esto aplica para la parte de entendimiento y procesamiento, en donde se podían usar cosas como: smote para desbalanceo de clases, lasso para regularizar modelos añadiendo penalizaciones a modelos con resultados de clasificación extremadamente malos, ej: clasificar un comentario como 1 cuando es 5.
* El uso de librerías fue un reto ya que encontramos varias formas de hacer ciertos métodos y cada forma tenía su leve diferencia.

**Resolución de retos**
* No pudimos resolver el bajo resultado de las métricas para los diferentes modelos, pero planteamos un posible camino de mejora basado en los resultados de cada modelo.
* Los problemas de librerías los solucionamos viendo las más usadas.
* Para el tema de decidir qué y cómo hacerlo. Tratamos de mantener las cosas simples sin probar la infinidad de posibles soluciones que hay afuera sino las más usadas.
* Para evaluar la calidad de los algoritmos se probaron variando los rangos de definición de los hiperparámetros y cambiando el método tokenizador y de lematización. Al final, nos quedamos con los que nos dieron mejores métricas.

**Mejoras para la siguiente entrega**
* Seguir las recomendaciones de nuestras validadoras de Estadística: Usar más gráficas para presentar los resultados y mantener un lenguaje no muy técnico.
* Preguntar a expertos como los profesores o monitores si las métricas de nuestros modelos tienen sentido. 
* Explorar en la documentación cómo mejorar este tipo de algoritmos.

Video Etapa 1: https://youtu.be/xHs-veX8CaA

[Documento Word Etapa 1](https://github.com/Pabluchenkoo/Proyecto1BI/files/14900096/Proyecto1-Entrega1-BI.docx)

# Etapa 2

Video Etapa 2: https://youtu.be/qipxlpbE0TU

[PDF Entrega Etapa 2](https://github.com/Pabluchenkoo/Proyecto1BI/files/15049821/2024_1_Proyecto1.2.pdf)

Presentación usada en Etapa 1 & 2 para mostrar las conclusiones
[Presentación de conclusiones](https://github.com/Pabluchenkoo/Proyecto1BI/files/15050001/pttx_BI_ryan_reinolds.pdf)


## Front: [Repositorio](https://github.com/Pabluchenkoo/PipelineBI_P1)
## Back: [Repositorio](https://github.com/Pabluchenkoo/PipelineBI_P1)
## Enlace despliegue GCP: [Pipeline](http://34.125.133.69/)
