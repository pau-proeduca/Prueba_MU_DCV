---
pandoc-filter: styles.lua
---

::: {custom-style="Ntema"}
Tema 3
:::

::: {custom-style="TtuloTema"}
Inteligencia competitiva aplicada a la dirección comercial
:::

::: {custom-style="TtuloAsignatura"}
Sistemas de Información para la Toma de Decisiones Comerciales
:::

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

::: {custom-style="Nº tema"}
Tema 3
:::

::: {custom-style="Título Tema"}
Inteligencia competitiva aplicada a la dirección comercial
:::

::: {custom-style="Título Asignatura"}
Sistemas de Información para la Toma de Decisiones Comerciales
:::

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

::: {custom-style="Sección Índice"}
Índice
:::

::: {custom-style="toc 1"}
[Ideas clave](#_Toc122080909)
:::

::: {custom-style="toc 2"}
[3.1. Introducción y objetivos](#_Toc122080910)
:::

::: {custom-style="toc 2"}
[3.2. *Data mining* e inteligencia de negocio](#_Toc122080911)
:::

::: {custom-style="toc 2"}
[3.3. *Big data*](#_Toc122080912)
:::

::: {custom-style="toc 2"}
[3.4. Almacenamiento y tratamiento de datos: *datawharehouse* y *data lake*](#_Toc122080913)
:::

::: {custom-style="toc 2"}
[3.5. Integración de la inteligencia de negocio con los sistemas ERP, CRM y SRM](#_Toc122080914)
:::

::: {custom-style="toc 2"}
[3.6. Referencias bibliográficas](#_Toc122080915)
:::

::: {custom-style="toc 1"}
[A fondo](#_Toc122080916)
:::

::: {custom-style="toc 1"}
[Test](#_Toc122080917)
:::

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

::: {custom-style="Secciones Nivel"}
[]{#_Toc122080909 .anchor}Ideas clave
:::

::: {custom-style="Titulo Apartado 1"}
[]{#_Toc122080910 .anchor}3.1. Introducción y objetivos
:::

El mundo de los negocios requiere la toma de decisiones estratégicas de forma correcta y oportuna para garantizar el éxito empresarial, especialmente cuanto más competitivos y dinámicos sean los mercados en los que opera la empresa. Para poder llevar a cabo esta actividad es esencial contar con **información adecuada** y **en el momento preciso** que fundamente la toma de decisiones de forma ágil y rápida.

Las **tecnologías de información** juegan un papel muy relevante en este punto dado que permiten la **recolección, almacenamiento y procesamiento de datos** generados por la actividad de la empresa. No obstante, aunque la información en sí misma es muy importante, lo es igualmente saber manejarla e interpretarla. Para esto existen herramientas muy útiles como la inteligencia de negocios, también llamada ***business intelligence.*** Desarrollar correctamente la capacidad de obtener inteligencia de negocio es un factor estratégico que otorga un **mayor poder sobre los datos** y una **mayor confianza** a la hora de la toma de decisiones. Por lo tanto, la inteligencia de negocios supone una importante ventaja competitiva siempre y cuando la empresa logre gestionar el acopio del *big data* —o datos masivos— que genera su actividad, garantizar su calidad y aplicar las técnicas debidas de análisis de datos.

Para las empresas de comercio electrónico esta actividad adquiere una dimensión estratégica especialmente relevante, dado que cifran su actividad en los datos que obtienen a partir de sus clientes en transacciones no presenciales. Por este motivo, la habilidad de extraer conocimiento a partir de los datos estructurados y no estructurados que se generan en la actividad debe suplir especialmente cualquier otra forma de conocimiento que se puede alcanzar en la interacción directa con los clientes.

Los **objetivos** **de aprendizaje** de este tema son los siguientes:

::: {custom-style="Viñeta primer nivel"}
Presentar una visión general de lo que es la inteligencia de negocios y los principales objetivos que permite alcanzar.
:::

::: {custom-style="Viñeta primer nivel"}
Comprender las características del *big data* y la diferentes formas de tratar y almacenar el dato.
:::

::: {custom-style="Viñeta primer nivel"}
Comprender en qué consiste la gestión de la calidad de los datos.
:::

::: {custom-style="Viñeta primer nivel"}
Comprender la necesidad de integrar los sistemas de procesamiento de la información disponibles en la empresa.
:::

::: {custom-style="Titulo Apartado 1"}
[]{#_Toc122080911 .anchor}3.2. *Data mining* e inteligencia de negocio
:::

El crecimiento y la evolución del dato ha hecho necesaria una evolución también en su manejo, pasando del *data mining* al *business intelligence* (o inteligencia de negocio). A continuación, clarificamos estos conceptos.

::: {custom-style="Título Apartado 2"}
*Data mining*
:::

El *data mining* es el conjunto de técnicas y tecnología que permite explorar grandes bases de datos, de manera automática o semiautomática, con el objetivo de encontrar **patrones repetitivos o tendencias** que expliquen el comportamiento de los datos y, con base en ello, **tomar decisiones.** En los años 60, los estadísticos ya manejaban este término;

::: {custom-style="Ejemplos"}
**Ejemplo de *data mining***
:::

::: {custom-style="Ejemplos"}
Un estudio detectó que los viernes había una cantidad inusualmente elevada de clientes que adquirían a la vez pañales y cerveza. Se detectó que se debía a que dicho día solían acudir al supermercado padres jóvenes cuya perspectiva para el fin de semana consistía en quedarse en casa cuidando de su hijo y viendo la televisión con una cerveza en la mano. El supermercado pudo incrementar sus ventas de cerveza colocándolas próximas a los pañales para fomentar las ventas compulsivas.
:::

::: {custom-style="Título Apartado 2"}
Del *data mining* al *business intelligence*
:::

La diferencia del *business intelligence* (BI) con el *data mining* es la tecnología: los principios se mantienen, pero ahora somos capaces de **unir las diferentes fuentes** de entradas de datos en una misma plataforma y **analizar la gran cantidad** de datos y, no solo eso, sino **predecirlos.** El *data mining* ya no es solo extraer información de varias fuentes de datos y tratarla para sacar *insights;* ahora incluye otros campos como la inteligencia artificial, *machine learning, data room virtual base, pattern recognition, data visualization,* etc.

La inteligencia de negocio o *business intelligence* (BI) se puede definir como el conjunto de procesos, aplicaciones y tecnologías que facilitan la **obtención rápida y sencilla de datos** provenientes de los sistemas de gestión empresarial para su **análisis e interpretación,** de manera que puedan ser aprovechados para la **toma de decisiones** y se conviertan en **conocimiento** para los responsables del negocio (Joyanes, 2019).

Con relación a esta definición es necesario tener en cuenta diferentes aspectos. En **primer lugar,** hay elementos que están muy correlacionados con la inteligencia de los negocios, pero que es necesario distinguir claramente. Estos elementos son los datos, que se transforman en información y esta, a su vez, en conocimiento:

::: {custom-style="Viñeta primer nivel"}
Los **datos** se corresponden con elementos primarios de información que por sí solos son irrelevantes como apoyo a la toma de decisiones. Los datos simplemente representan un conjunto discreto de valores, que por sí mismos no dicen nada sobre el porqué de las cosas y no son orientativos para la acción. Por ejemplo, un dato es el número de visitantes que recibe cada día una página web. Los datos se pueden almacenar en muchos soportes, desde un trozo de papel hasta en la mente de una persona, aunque hoy en día todas las organizaciones almacenan algún tipo de datos mediante el uso de tecnologías de la información. Pero los datos por sí solos nunca dirán lo que hay que hacer, lo que es importante o lo que no lo es para la empresa. A pesar de todo, los datos son necesarios porque constituyen la base para la creación de información.
:::

::: {custom-style="Viñeta primer nivel"}
La **información** se puede definir como un conjunto de datos procesados y que tienen un significado, por lo tanto, son de utilidad para quien debe tomar decisiones al disminuir su incertidumbre. Por ejemplo, los datos sobre el número de visitantes al día en una web se convierten en información cuando se utilizan en un gráfico que muestra la evolución de las visitas a lo largo del tiempo. A diferencia de los datos, la información alcanza relevancia porque se añade significado o valor (ordenando los datos, haciendo cálculos, comparando magnitudes) y está organizada para algún propósito, por lo que permite disminuir la incertidumbre al respecto.
:::

::: {custom-style="Viñeta primer nivel"}
El **conocimiento** es una mezcla de información, experiencia, valores y *know-how* útil para la toma de decisiones y sirve como marco de referencia para la incorporación e interpretación de nuevas experiencias e información. En este ejemplo el conocimiento consistiría en saber cómo actuar ante la información proporcionada por el gráfico anterior. Es decir, el conocimiento permitiría determinar si se requiere modificar la oferta comercial, si existen implicaciones en la gestión del *stock,* si es necesario modificar la planificación logística, etc. El conocimiento, en otras palabras, se puede definir como la capacidad de las personas para tomar decisiones que les permitan alcanzar los objetivos planteados. Así, para que la información se transforme en conocimiento es necesario comparar información, analizar sus consecuencias, realizar conexiones, desarrollar enfoques alternativos de interpretación, etc. En definitiva, actividades propias de la condición humana. Por tanto, el conocimiento es un activo intangible que existe en su mayor parte dentro de las personas (aunque la evolución de la inteligencia artificial es un aspecto que tener en cuenta); que se nutre de la experiencia previa del decisor, de la información y la formación a la que puede acceder; y que, en las organizaciones, también se refleja en los procedimientos, rutinas y normas que se aplican. La inteligencia de negocio trata de **contribuir al desarrollo del conocimiento** de la organización.
:::

![](tema3_media/image1.png){width="5.567361111111111in" height="2.973611111111111in"}

::: {custom-style="Pie de foto-tabla"}
Figura 1. Datos, información y conocimiento. Fuente: adaptado de Ingram et al., 2015.
:::

En **segundo lugar,** no se debe confundir el concepto de inteligencia de negocio con las bases de datos o el almacenamiento de grandes cantidades de datos de información. Tampoco existe una correspondencia directa entre la inteligencia de negocio y el *software* de recogida y análisis de datos. El ***software* de gestión empresarial** es una herramienta que **nutre el desarrollo** de la inteligencia de negocio. Algunos de los *software* más populares en este ámbito son los dedicados a la planificación de los recursos de la organización (*Enterprise Resource Planning* o ERP), el *software* de gestión de relaciones con los clientes (*Customer Relationship Management* o CRM) o el *software* para la administración de la cadena de suministro (*Supply Relationship Management* o SRM).

En **tercer lugar,** es posible identificar el propio ***software* para la inteligencia de negocio** (*software* BI) que, aunque basa su funcionamiento en la información que se recoge a través del ***software* de gestión empresarial** (ERP, CRM, SRM), también puede incorporar **datos publicados externamente a la empresa.** Su objetivo es el análisis integrado de toda esta información para ofrecer criterios de decisión; es decir, el *software* BI trata de **estructurar toda la información** de la empresa **y presentarla** en un formato que sea fácil de manejar y de interpretar. Para ello, muchas veces se genera nueva información mediante **algoritmos o predicciones.**

La diferencia más notoria entre el *software* para la inteligencia de negocio y de gestión empresarial está en que estos últimos aportan fundamentalmente **datos operativos,** mientras que el *software* de inteligencia de negocio permite a la empresa realizar análisis profundos de toda la información manejada y mostrar esa información en forma de **cuadros de mando, o *dashboards,*** y en informes específicos para una comunicación más simple y directa de la situación de la empresa. Al tener la posibilidad de crear distintos informes, los decisores pueden centrarse en los datos más relevantes sin necesidad de revisar grandes cantidades de información. Algunas de las herramientas más utilizadas son Tableau, SAP BI, Microsoft Power BI o MicroStrategy.

La inteligencia de negocio, por tanto, es el puente para que las empresas puedan hacer útil toda su información. Así, la inteligencia de negocio tiene como objetivo fundamental **integrar y transformar toda la información en inteligencia procesable** para nutrir a los sistemas de la organización de este conocimiento y permitir una mejor toma de decisiones tácticas y estratégicas de una organización.

La inteligencia de negocios contribuye a la toma de decisiones y a la mejora de los procesos organizativos a **tres niveles** fundamentales en la organización:

::: {custom-style="Viñeta primer nivel"}
Apoyo a los procesos de negocio a **nivel operativo:** por ejemplo, para registrar las compras de los clientes, tener al día el inventario, la nómina o las compras. Así, la inteligencia de negocio contribuye a la toma de decisiones diarias acerca de las transacciones que se realizan en el funcionamiento ordinario de la actividad de la empresa.
:::

::: {custom-style="Viñeta primer nivel"}
Apoyo a los procesos de negocio a **nivel táctico:** la inteligencia de negocio aporta **información clave para los mandos medios** que les permite llevar a cabo un análisis más a largo plazo y tomar **decisiones en las políticas funcionales** de la empresa. Por ejemplo, decisiones acerca de qué producto o líneas de productos lanzar o retirar de la cartera o qué tipo de inversión requiere cada una de ellas.
:::

::: {custom-style="Viñeta primer nivel"}
Apoyo a los procesos de negocio a **nivel estratégico para obtener ventajas competitivas:** a este nivel las decisiones son de mayor impacto en la compañía y la principal usuaria de la inteligencia de negocio es la alta dirección. Por ejemplo, instalar en una cadena de tiendas pantallas digitales para la consulta en tiempo real del *stock* o la compra *online* podría atraer nuevos clientes, creando lealtad entre estos sobre todo si la competencia no ha desarrollado esta iniciativa. Este tipo de decisiones suponen una transformación en los procesos de la empresa a distintos niveles, pueden modificar su posicionamiento y afectar a su estrategia competitiva. En este sentido, la inteligencia de negocio permite ayudar a desarrollar nuevos modelos de negocio, productos y servicios que dan a la empresa una ventaja competitiva sobre sus competidores.
:::

Algunas de las **ventajas** derivadas de utilizar la inteligencia de negocios son las siguientes:

::: {custom-style="Viñeta primer nivel"}
**Incremento de la eficiencia:** al contar con los datos de manera accesible y ágil, se puede generar información de valor centralizada para aprovecharla en la toma de decisiones.
:::

::: {custom-style="Viñeta primer nivel"}
**Respuestas rápidas a situaciones de negocio:** para poder tomar decisiones en el momento indicado es importante contar con la información de manera sencilla y no perder tiempo en buscar y consolidar datos. La inteligencia de negocio permite tener las respuestas en minutos de manera clara y concisa por medio de reportes de indicadores y tableros de datos.
:::

::: {custom-style="Viñeta primer nivel"}
**Control de las áreas funcionales de la empresa:** en todas las áreas de la empresa se genera información de valor día a día. Tenerla actualizada permite aprovecharla de la mejor manera para conocer tendencias, proyectar datos, analizar escenarios, etc.
:::

> En el **comercio electrónico** la inteligencia de negocio permite estudiar con mayor detalle el comportamiento de los clientes con base en sus datos de navegación, historial de los segmentos compras *online* o listas de deseos, e identificar de forma más precisa los distintos segmentos de compradores, lo que es fundamental para realizar una comunicación personalizada y campañas específicas para impactar a cada consumidor según sus preferencias. También permite establecer patrones de compra de los clientes y, mediante modelos predictivos, anticipar la demanda, anticipar oportunidades de negocio y prever el *stock* de un producto en un almacén concreto, para facilitar la entrega del pedido *online.* En compras, permite acceder a datos del mercado, vinculándolos con la información básica necesaria para hallar las relaciones entre coste y beneficio. En producción, proporciona un mecanismo que permite analizar el rendimiento de cualquier tipo de proceso operativo, ya que comprende desde el control de calidad y la administración de inventarios hasta la planificación y el registro histórico de la producción.

::: {custom-style="Viñeta primer nivel"}
**Mejora del servicio al cliente:** al contar con información sobre hábitos de compra, productos más vendidos o características de los compradores en tiempo real, se puede ofrecer a los clientes un servicio de mayor calidad desde el pedido hasta el servicio posventa.
:::

El uso adecuado de las herramientas de la inteligencia de negocios puede **marcar la gran diferencia** entre una empresa que logra el crecimiento y una que no lo hace, entre un servicio al cliente de excelencia o uno deficiente, entre un manejo de inventarios eficiente y la pérdida de dinero y recursos, entre el éxito o fracaso de una organización. Por tanto, el objetivo último de la inteligencia de negocio es **favorecer el logro de ventajas competitivas** en las empresas y la **mejora de sus resultados.**

::: {custom-style="Titulo Apartado 1"}
[]{#_Toc122080912 .anchor}3.3. *Big data*
:::

***Big data,* macrodatos** o **datos masivos** es un concepto que hace referencia a conjuntos de datos tan grandes que las aplicaciones informáticas tradicionales de procesamiento de datos no son suficientes para tratar con ellos, pues no disponen de los procedimientos para encontrar patrones repetitivos dentro de esos datos. Por este motivo, se han desarrollado tecnologías y herramientas especializadas capaces de capturar, almacenar y procesar grandes cantidades de datos en tiempo y coste asumibles para una organización. La inteligencia de negocio no se centra en capturar y almacenar estos datos o en someterlos a un procesamiento básico, sino en los procesos de análisis de dichos datos para convertirlos en conocimiento y tomar las decisiones de negocio oportunas (Casas et al., 2019).

La importancia del *big data* adquiere toda su relevancia si se reflexiona sobre el crecimiento exponencial que ha experimentado la información disponible en el ámbito mundial en los últimos tiempos. Para comprender un poco mejor este fenómeno es preciso tener en cuenta que existen múltiples fuentes en las que se originan los datos. Dichas fuentes, o la **procedencia de los datos,** se puede clasificar en dos grandes categorías:

::: {custom-style="Viñeta primer nivel"}
**Las personas.** Toda la actividad humana genera datos: mandar un *e-mail,* escribir un comentario en Facebook, contestar a una encuesta telefónica, hacer clic en un enlace de Internet, dar los datos de contacto de cliente, la reserva de un billete de avión, el patrón de navegación que se sigue en una página web, añadir un artículo a un carrito de compra virtual o cualquier transacción. Todos los movimientos en Internet están sujetos a mediciones que tienen como objeto el análisis de comportamiento. Por añadidura, existen cada vez más aparatos que llevan a cabo mediciones biométricas (como los sensores de temperatura, de huellas dactilares, escáneres de retina, sensores de reconocimiento facial o reconocimiento de voz) y que se suman a todos los demás datos que genera la actividad cotidiana al margen de Internet.
:::

::: {custom-style="Viñeta primer nivel"}
**Las máquinas.** También generan y comparten datos directamente, en lo que se conoce igualmente como lenguaje M2M o *machine to machine.* Así, los termómetros, parquímetros y sistemas de riego automático de las ciudades, los GPS de vehículos y teléfonos móviles, las máquinas expendedoras de bebidas y alimentos en un hospital, los contadores de electricidad de las viviendas o muchísimos tipos de maquinaria industrial, por poner unos pocos ejemplos, se comunican a través de dispositivos con otros aparatos a los que transmiten los datos que van recogiendo.
:::

Ante la avalancha de datos de distinta naturaleza, es fácil comprender que las organizaciones necesitan una **estrategia de gobierno de los datos** para extraer todo su potencial y que comprende la calidad de los datos, su protección y la gestión del ciclo de vida de la información. Por ello, la gestión del *big data* está íntimamente relacionada con la **gestión de la calidad de los datos.** Para comprender los desafíos de dicha gestión es preciso comprender las **características o propiedades** del *big data.* Estas características suelen denominarse popularmente como las V del *big data.* No hay un consenso sobre cuántas uves han de ser tomadas en consideración, pero se puede afirmar que las 6V del *big data* más extendidas son:

::: {custom-style="Viñeta primer nivel"}
**Volumen:** la cantidad de datos generados está también aumentando y para medirlos es necesario usar magnitudes como los *terabytes* o superiores como los *petabytes.* A medida que crecen las bases de datos, también lo han de hacer las aplicaciones y la arquitectura construida para soportar la recogida y almacenamiento de datos cada vez más variados.
:::

::: {custom-style="Viñeta primer nivel"}
**Velocidad:** los datos se están formando a una velocidad sin precedentes y deben de ser tratados de manera oportuna. La velocidad de análisis requerida por la sociedad actual es una de las características fundamentales de los datos a gran escala. Se trata de datos en constante movimiento, que deben ser procesados a gran velocidad o en tiempo real, ejecutando algoritmos cada vez más complejos en menos tiempo.
:::

::: {custom-style="Viñeta primer nivel"}
**Variedad:** los datos sobre los que trabajan las técnicas de análisis de *big data* son diversos y se encuentran en distintos formatos. Además, continúa en aumento la cuantía de datos no estructurados, lo que requiere nuevos métodos y tecnologías de tratamiento de la información.
:::

::: {custom-style="Viñeta primer nivel"}
**Veracidad:** la fiabilidad de la información recogida es importante para tener unos datos de calidad e, incluso, dependiendo de las aplicaciones que se le vaya a dar a esta, se convierte en fundamental. No es siempre fácil de garantizar, pero sí es un factor que puede influir mucho en conseguir una ventaja competitiva en la explotación del *big data.*
:::

::: {custom-style="Viñeta primer nivel"}
**Valor:** la densidad del valor de los datos suele ser inversamente proporcional al tamaño total de los datos. Cómo conseguir dicha información de manera eficiente es uno de los retos que afronta día a día el área de la inteligencia de negocio.
:::

::: {custom-style="Viñeta primer nivel"}
**Volatilidad:** en un entorno tan cambiante como el actual, los datos varían rápidamente y tienen una validez muy corta. Y también han de hacerlo los modelos o tratamientos que se aplican a los datos.
:::

::: {custom-style="Título Apartado 2"}
Gestión de la calidad de los datos
:::

La falta de **calidad de los datos** es uno de los principales problemas de los sistemas de información y un hecho persistente en muchas empresas. Disponer de datos fiables, sin inconsistencias y libres de error es uno de los mayores retos a los que se enfrentan las empresas en la era del *big data.* Sin embargo, el estudio de los estándares de la calidad de los datos no comenzó hasta los años 90 y no fue hasta 2011 cuando ISO publicó por primera vez las **normas de calidad de los datos ISO 8000.** Hoy en día, todavía no existen criterios unificados sobre lo que representa exactamente la calidad de los datos, menos aún en el contexto del *big data.*

La **gestión de la calidad de los datos (*Data Quality Management* o DQM)** hace referencia al establecimiento de los procedimientos adecuados para la adquisición, mantenimiento, disposición, distribución y garantía suficiente de supervisión de los datos de una empresa. La gestión de la calidad de los datos **conforma la base** en la que se sustentan los demás esfuerzos de inteligencia empresarial, dado que sin calidad de los datos los esfuerzos de procesamiento para obtener información y generar conocimiento valioso para la empresa resultan infructuosos. Para desarrollar una adecuada gestión de la calidad de los datos es preciso, además, disponer de las personas, los procesos y las tecnologías adecuadas. De este modo, un marco DQM bien establecido garantiza que la calidad de los datos se mantenga durante todo el ciclo de vida de los datos.

La gestión de la calidad de los datos se puede analizar, además, como parte de un concepto más amplio: la **gobernanza o gobierno de los datos.** El gobierno de datos hace referencia a la estructura interna organizativa, los procesos y los sistemas que una organización necesita para gestionar sus datos de forma adecuada y coherente, y como un activo valioso. Incluye la definición de qué datos son relevantes para la empresa, la gestión de la propia calidad de los datos, la asignación de los recursos (humanos y económicos) necesarios para poder llevar a cabo las tareas correspondientes, el control de acceso a los datos y la seguridad, garantizando la propiedad de la información, y la definición de los procesos y las responsabilidades que garantizan la calidad y la seguridad. En resumen, define quién puede tomar qué acción, sobre qué datos, en qué situaciones y usando qué métodos.

En definitiva, la gobernanza o gobierno de los datos se encarga de especificar los procesos, roles, políticas, estándares y métricas para establecer cómo alcanzar el **valor óptimo** de los datos que permitan maximizar el beneficio de la actividad empresarial. La gestión de la calidad de los datos es solo una parte de la gobernanza de los datos, que comporta un enfoque estratégico de la empresa y afecta a sus procedimientos y estructura.

Para poder desarrollar una buena gestión de la calidad de los datos en un entorno de *big data* se requiere definir, en primer lugar, los **criterios de calidad del *big data.***

La calidad de los datos depende no solo de sus propias características, sino también del **entorno empresarial** que utiliza los datos, incluidos los procesos y los usuarios. Algunas organizaciones como la **Data Administration Management Association** (DAMA) o el **Data Warehousing Institute** (TDWI) han aportado sus propias clasificaciones y definiciones de la calidad de los datos. A partir de las aportaciones de diversos autores, en la Tabla 1 se recogen los principales **estándares jerárquicos de calidad para *big data:*** cada dimensión se puede dividir en varios elementos típicos asociados a ella y cada elemento tiene sus propios indicadores de calidad correspondientes.

La mala calidad de los datos puede conducir a una baja eficiencia de utilización de los datos e incluso dar lugar a serios errores en la toma de decisiones. El uso y análisis de *big data* debe basarse en **datos exactos,** ya que se trata de una condición necesaria para la generación de valor. Así, las empresas que le dan importancia a la calidad de sus datos pueden **obtener beneficios claves** para mejorar sus resultados y diferenciarse del resto de sus competidores como, por ejemplo:

::: {custom-style="Viñeta primer nivel"}
Minimizar los riesgos en sus proyectos, especialmente en los relacionados con tecnologías de la información.
:::

::: {custom-style="Viñeta primer nivel"}
Ahorro de tiempo y recursos, haciendo un mejor uso de la infraestructura tecnológica y sistemas para explotar su información.
:::

::: {custom-style="Viñeta primer nivel"}
Toma de decisiones de negocio oportunas, con base en información confiable, validada y limpia.
:::

::: {custom-style="Viñeta primer nivel"}
Adaptación a estándares o regulaciones internacionales sobre el manejo de información.
:::

::: {custom-style="Viñeta primer nivel"}
Mejorar la confianza, buenas relaciones e imagen de la empresa ante sus clientes frente a la competencia.
:::

![](tema3_media/image2.png){width="5.700694444444444in" height="9.080555555555556in"}![](tema3_media/image3.png){width="5.700694444444444in" height="1.4465277777777779in"}

::: {custom-style="Pie de foto-tabla"}
Tabla 1. Criterios de calidad de los datos. Fuente: adaptado de Ingram et al., 2015.
:::

::: {custom-style="Titulo Apartado 1"}
[]{#_Toc122080913 .anchor}3.4. Almacenamiento y tratamiento de datos: *datawharehouse* y *data lake*
:::

La forma de almacenar y tratar el dato es clave en las organizaciones, mucho más en aquellas que desean crear una ventaja competitiva con base en los datos.

Se pueden identificar dos formas principales de almacenamiento y tratamiento de datos:

::: {custom-style="Viñeta primer nivel"}
**ETL *(Extract-Transform-Load):*** este proceso, como sus siglas en inglés indican, consiste en extraer los datos de las diferentes fuentes que la empresa esté utilizando y tratarlos, es decir, organizar el dato en función de los parámetros o taxonomías que se hayan definido. De esta forma, los datos ya estarán preparados para cargarse en las aplicaciones que la empresa utiliza para visualizar los datos.
:::

::: {custom-style="Viñeta primer nivel"}
**ELT *(Extract-Load-Transform):*** este proceso se diferencia del anterior en que, una vez extraídos los datos de las fuentes correspondientes, en vez de tratarse en función de unos parámetros concretos, se almacenan en bruto *(raw)* y se tratan en tiempo real en función del tipo de solicitudes que el usuario realice en las aplicaciones de visualización de los datos.
:::

Este tipo de tratamiento es más moderno que el *data wharehouse,* trabaja con datos que no son estructurados y, al trabajar en tiempo real según las peticiones, necesita mucho más poder de computación.

![](tema3_media/image4.png){width="5.406944444444444in" height="2.9402777777777778in"}

::: {custom-style="Pie de foto-tabla"}
Figura 2. Representación de ETL y ELT. Fuente: Fragmadata, 2020.
:::

El **enfoque actual del almacenamiento y el tratamiento de datos están basados en la nube** y ya no es necesario invertir en *hardware,* en potentes conexiones a Internet o disponer de capital humano capaz de gestionar estos sistemas. Los inicios de este modelo en la nube comenzaron con el servicio AWS (Amazon Web Services) en 2006. A esta tendencia se sumaron rápidamente Microsoft (Microsoft Azure) y Google (Google Cloud) para aprovechar sus centros de datos y su capacidad tecnológica en estos servicios.

::: {custom-style="Titulo Apartado 1"}
[]{#_Toc122080914 .anchor}3.5. Integración de la inteligencia de negocio con los sistemas ERP, CRM y SRM
:::

Los **sistemas de información para la gestión empresarial** se dividen en dos tipos: los procesos transaccionales y los procesos estratégicos. Los primeros son aquellos que se encargan de gestionar la información de forma muy detallada, Por ejemplo: la parte contable de una empresa, que almacena y trata la información financiera. Los procesos estratégicos son los que se encargan de gestionar la información de forma más agregada e integrada, con la finalidad de interpretar y decidir a partir de los resultados obtenidos de las diversas operaciones claves de la empresa. Como se ha señalado al comienzo de este tema, los *software* de gestión empresarial ERP, RCM o SRM desarrollan procesos transaccionales que acopian datos de tipo operacional, por lo cual no son capaces de ofrecer análisis, tendencias o visiones del mercado. Son herramientas que ofrecen conocimientos operativos que permiten incrementar la eficiencia y el ahorro de costes, pero sobre los que se debe desarrollar la inteligencia de negocio para obtener conocimiento.

Las características principales de los principales *software* de gestión empresarial existentes en el mercado (ERP, CRM y SRM) son las siguientes:

::: {custom-style="Viñeta primer nivel"}
**ERP:** es el ***software* de gestión empresarial por excelencia.** Cuenta con una serie de módulos diseñados especialmente para automatizar, facilitar e integrar las tareas relacionadas con los diferentes departamentos de los que se compone una empresa (como el de recursos humanos, producción, logística o finanzas). Es un programa perteneciente a la categoría de los denominados ***back office,*** ya que el usuario final no entra en contacto con las herramientas y funcionalidades que ofrece, aunque sí se beneficia de ellas.
:::

::: {custom-style="Viñeta primer nivel"}
**CRM:** este *software* de gestión se centra, principalmente, en la gestión de los clientes. Es, en términos más técnicos, un ***front office,*** ya que de su gestión depende buena parte del trato que reciban los clientes. Los sistemas CRM no solo ayudan a fidelizar a los usuarios que ya han probado un determinado producto, sino que ayudan a encontrar a nuevos y potenciales clientes que puedan requerir los servicios de la compañía que lo use. La base de datos centralizada, así como la posibilidad de segmentar al público, facilita enormemente la actividad comercial y aumenta las posibilidades de éxito de todas las campañas de *marketing.*
:::

::: {custom-style="Viñeta primer nivel"}
**SRM:** permite **mejorar los mecanismos de suministro de los proveedores.** El propósito del SRM es mejorar la comunicación con los proveedores y compartir una metodología de trabajo que afiance sus relaciones comerciales.
:::

Hoy en día, el ERP incluye en muchos casos módulos específicos para gestionar las **relaciones con el cliente** (CRM) y la administración de la **cadena de suministros** (SRM), además de las utilidades tradicionales para la gestión de proyectos, control y planificación de la producción, adquisición de materias primas, inventario, gestión de capital humano y otros módulos.

Por tanto, una buena integración de los sistemas de información transaccional, en muchos casos globales como el ERP, con la inteligencia de negocio permitirá a las empresas combinar toda la información e historial posible de su actividad, con las capacidades predictivas que incorpora la inteligencia de negocio para anticipar, prever, avanzar y evaluar el cambio. El potencial es tan enorme que es posible que muchas de las decisiones relacionadas con la gestión de los procesos productivos, la aceptación de órdenes de compraventa, la gestión de la logística, la aprobación de los pagos y cobros, la liquidación de impuestos o la entrega de pedidos, entre otros, no dependan de una decisión humana.

El uso de inteligencia artificial con los datos que aporta el sistema concreto de CRM permitirá, además, aprender de las interacciones y datos del cliente, para prever sus necesidades, identificar oportunidades y priorizar los mejores *leads.* Los equipos de atención al cliente tendrán instrumentos para desarrollar un comportamiento proactivo, por ejemplo: respondiendo a preguntas frecuentes en una comunidad de clientes antes de que se tornen en reclamaciones. Se podrán crear **recorridos predictivos** para todos los clientes, personalizando experiencias como nunca antes.

La inteligencia de negocio integrada con el SRM contribuye a desarrollar **cadenas de suministro** que funcionan de forma transparente y más eficiente. Aunque la idea de una cadena de suministro completamente autónoma es aún muy lejana, la inteligencia de negocio permite aumentar, complementar, asistir, predecir, mejorar y medir el desempeño optimizando tiempos y recursos para obtener mayor productividad en el aprovisionamiento y en las relaciones con los proveedores.

::: {custom-style="Título Apartado 2"}
CRM como estrategia de negocio
:::

Aunque el CRM se estudia en profundidad en la asignatura dedicada a este, en este punto es importante repasar la importancia que el CRM tienen dentro de la estrategia de negocio y las implicaciones que tiene el hecho de implantar este sistema en la empresa.

La decisión de implantar o no este tipo de estrategia es un proceso delicado y que puede marcar el futuro de la empresa. Por ello, antes de iniciar su implantación deberemos llevar a cabo un **análisis profundo del propio proyecto,** partiendo de la idea de que no todas las empresas lo necesitan y, dentro de las que sería adecuado implantarlo, no todas lo necesitan con la misma amplitud.

Este análisis no es más que un paso previo y necesario que no debemos obviar y que constituye realizar un análisis de **viabilidad** del propio proyecto, cuya conclusión deberá ser considerada y tenida en cuenta a la hora de tomar la decisión final.

En un principio, a la hora de evaluar la necesidad o no de este tipo de proyectos es necesario **identificar y analizar** los siguientes elementos:

::: {custom-style="Viñeta primer nivel"}
Los **beneficios** que nos va a aportar. En el caso concreto de una estrategia CRM, los beneficios asociados ya han sido abordados anteriormente.
:::

::: {custom-style="Viñeta primer nivel"}
Los **costes** en los que vamos a incurrir, ya sean directos, indirectos o recurrentes. Presentan una gran variabilidad que dependerá de aspectos tales como el propio tamaño de la empresa, la dimensión del propio proyecto, los cambios organizativos necesarios o la solución o soluciones tecnológicas necesarias según la estructura tecnológica presente en la empresa.
:::

> Desde el punto de vista económico, la decisión de llevar a cabo o no este tipo de proyectos dependerá de la relación **beneficios vs. costes;** es decir, si los beneficios que se obtienen superan los costes derivados de su desarrollo. En este sentido, la ecuación no es fácil de realizar, puesto que, si bien los costes son cuantificables de una manera más o menos sencilla, la cuantificación económica de algunos de los beneficios no resulta sencilla (¿cómo impacta, desde el punto de vista monetario, una mejora notable en la satisfacción de nuestros clientes?).
>
> Desde el punto de vista organizativo, implantar este tipo de estrategia acarrea cambios de gran calado que no finalizan a corto plazo, sino que, en el caso de grandes empresas multinacionales, se pueden dilatar durante años. Estos cambios son relativos tanto al **factor humano** (selección de nuevos perfiles de empleados o consultoría externa que desarrolle el propio proceso de implantación) como a la **reestructuración** de las distintas áreas (lo que conlleva la redefinición de las funciones y una readecuación de las personas a sus nuevas funciones) o a los **procesos internos** (no solo operativos, sino también relacionados con la formación recibida por los empleados relativa a sus nuevas funciones, nuevas herramientas informáticas, etc.).

::: {custom-style="Viñeta primer nivel"}
Los **posibles errores o peligros** que debemos evitar a la hora de llevar a cabo el proceso de implantación. La posibilidad de evitarlos parte de la premisa de su conocimiento desde el inicio, pudiendo así tomar previamente las acciones correctoras necesarias para evitarlos. Es evidente que conocer estos riesgos o errores nos podrá en una situación ideal a la hora de implantar con éxito esta estrategia. Con respecto a los errores que usualmente se cometen en este tipo de proyectos, se pueden clasificar en cuatro grandes dimensiones:
:::

::: {custom-style="Viñeta segundo nivel"}
**Errores estratégicos:** hay empresas que ponen en marcha una estrategia CRM sin haber diseñado previamente la estrategia de relación que van a llevar a cabo con sus clientes y sin definir claramente la propuesta de valor que van a comunicar.
:::

::: {custom-style="Viñeta segundo nivel"}
**Errores en la organización:** empresas que no consideran los cambios organizativos y de cultura empresarial que se deben realizar, sin considerar tampoco las nuevas competencias que sus empleados deben adquirir ni la reevaluación o redefinición de los actuales procesos que se desarrollan en la compañía.
:::

::: {custom-style="Viñeta segundo nivel"}
**Errores con la tecnología:** en algunas ocasiones se implantan soluciones tecnológicas que no aportan nada a la nueva proposición de valor. En otras ocasiones la componente tecnológica es de la única de la que se nutre la estrategia CRM, haciendo prevalecer así los procesos tecnológicos sobre los procesos de negocio.
:::

::: {custom-style="Viñeta segundo nivel"}
**Errores en la estrategia de *marketing* y comercial:** la empresa no tiene en consideración los distintos procesos de comunicación que hay que implantar para evitar la saturación de los clientes, haciendo desaparecer la relevancia de nuestros mensajes entre un sinfín de mensajes enviados sin ningún tipo de planificación.
:::

De manera esquemática, los **aspectos adicionales a estos errores** se muestran en la Figura 3:

![](tema3_media/image5.png){width="5.040277777777778in" height="5.173611111111111in"}

::: {custom-style="Pie de foto-tabla"}
Figura 3. Errores comunes al implantar CRM. Fuente: elaboración propia.
:::

Por último, desde el punto de vista del propio análisis de viabilidad de este tipo de estrategias, esta viabilidad será posible en función de las respuestas a determinadas cuestiones, relativas cada una de ellas a un **objetivo de negocio.** Estos objetivos y las respuestas asociadas son.

::: {custom-style="Viñeta primer nivel"}
**Identificar:** si disponemos de los datos de contacto de los clientes o si existe la posibilidad de obtenerlos de una manera coste/eficiente, tendrá sentido implantar una estrategia CRM. En caso contrario, se hará necesario pensar en otro tipo de estrategias.
:::

::: {custom-style="Viñeta primer nivel"}
**Informar y atraer:** si la empresa, así como sus productos o servicios, tiene una posición relevante en el mercado, el CRM será beneficioso. En otro caso, será un obstáculo difícilmente salvable.
:::

::: {custom-style="Viñeta primer nivel"}
**Generar ventas:** si existen importantes dificultades internas que constituyan una dificultad insalvable, será motivo suficiente para desechar esta opción.
:::

::: {custom-style="Viñeta primer nivel"}
**Satisfacer las necesidades de los clientes:** si la empresa está orientada al producto y no al cliente, la posibilidad de cambio o no en esta orientación será un aspecto a tener presente a la hora de tomar una decisión.
:::

::: {custom-style="Viñeta primer nivel"}
**Fidelizar a los clientes:** si por razones de negocio existen o no razones por las que los clientes puedan o no repetir la compra realizada, debemos plantearnos la necesidad real de este tipo de estrategias.
:::

::: {custom-style="Viñeta primer nivel"}
**Desarrollar a los clientes:** una estrategia CRM es más útil cuanto más probable sea que podamos desarrollar a los clientes en el entorno de nuestro negocio. Si esta posibilidad no existe, no tendrá sentido emprender este camino.
:::

::: {custom-style="Viñeta primer nivel"}
**Crear vínculos con los clientes:** la posibilidad de crear apóstoles, una comunidad de clientes convencidos de la utilidad que nuestra marca tiene en la consecución de sus objetivos, será un elemento importante a la hora de tomar una decisión positiva.
:::

::: {custom-style="Título Apartado 2"}
Los principales sistemas de CRM del mercado
:::

La Figura 4 muestra los CRM que tuvieron mayor presencia en el mercado en 2021. Como se puede apreciar, los CRM que lideran el mercado son Salesforce, Oracle, Dynamics 365 de Microsoft y SugarCRM.

En un plano distinto encontramos a HubSpot, que trabaja mucho por tener una buena usabilidad y facilitar la experiencia de usuarios con menos técnica.

![comparacion mejores crm para empresas 2021](tema3_media/image6.png){width="5.708661417322834in" height="5.224409448818897in"}

::: {custom-style="Pie de foto-tabla"}
Figura 4. Los mejores CRM del mercado en 2021. Fuente: Hint Inbound Marketing, 2021.
:::

Aunque la tecnología avanza muy rápidamente, a continuación, vamos a repasar las principales características de los más relevantes.

::: {custom-style="Título Apartado 2"}
HubSpot
:::

Aunque HubSpot es un CRM relativamente nuevo en el mercado, se ha hecho un hueco gracias a su facilidad de uso. Es una herramienta muy intuitiva en la que destaca la automatización y la personalización del uso de la herramienta.

Cuenta con una plataforma de soporte técnico, centro de conocimiento y certificaciones.

Está más enfocada a negocios pequeños y medianos. Esta herramienta es gratuita, pero para tener acceso a funcionalidades más avanzadas, necesitaremos la versión *premium.*

::: {custom-style="Título Apartado 2"}
Salesforce
:::

Es una herramienta muy completa que permite la gestión integral del departamento de ventas.

Se distingue especialmente por su herramienta de analítica enfocada a fidelización. Esto se logra mediante su sistema flexible, que permite configurar la plataforma utilizando diferentes integraciones de tipo API.

Esta fortaleza, al mismo tiempo, hace que la plataforma sea más compleja de programar y manejar. Por otro lado, ofrece un excelente soporte.

::: {custom-style="Título Apartado 2"}
Zoho
:::

Es un CRM que está en la nube y está dirigido a pequeñas empresas que no pueden permitirse uno de pago, es decir, una opción de pago. Es gratuito para tres usuarios, a partir de ahí sí tiene coste.

Algunas desventajas son que no todo está en español y la atención al cliente tiene áreas de mejora.

Zoho tiene una mayor presencia en Estados Unidos y su principal fortaleza es la integración con otros productos de los mismos desarrolladores para crear un ecosistema digital interno para tu empresa.

::: {custom-style="Título Apartado 2"}
Dynamics 365 de Microsoft
:::

Este CRM está dirigido a empresas más grandes y especialmente para el uso por parte de directivos y puestos de gerencia. Destaca por su enfoque en finanzas y operaciones.

La interfaz es completa y poco intuitiva, aunque una de sus grandes ventajas es que está integrada con el resto del *software* de Microsoft.

::: {custom-style="Título Apartado 2"}
Zendesk
:::

Ofrece un *software* muy simple pero potente a la hora de gestionar *leads.* Es intuitivo y fácil de manejar. En ocasiones, sufre fallos técnicos que pueden afectar al flujo de trabajo.

Tiene una primera versión gratuita y, como la mayoría, para acceder a funcionalidades más avanzadas hay que pagar una cuota. Indicado para empresas pequeñas.

::: {custom-style="Título Apartado 2"}
Oracle Sales Cloud
:::

Este CRM funciona en la nube y está especialmente enfocado en mejorar la productividad del equipo de ventas de forma interna.

Además de las funciones básicas de almacenamiento de datos, ofrece la posibilidad de personalizar el *dashboard* de cada uno de los usuarios y sistematizar las diferentes fases que deben seguir para conseguir la venta.

Comparado con otros CRM más modernos, su interfaz se ha quedado obsoleta..

::: {custom-style="Título Apartado 1"}
[]{#_Toc122080915 .anchor}3.6. Referencias bibliográficas
:::

Casas, J., Nin, J. y Julbe, F. (2019). *Big data. Análisis de datos en entornos masivos.* Editorial UOC.

Fragmadata. (8 de diciembre de 2020). Are data lakes the future of the data warehouse. *Fragmadata.* [[https://fragmadata.com/are-data-lakes-the-future-of-the-data-warehouse/]{.hyperlink custom-style="Hyperlink"}](https://fragmadata.com/are-data-lakes-the-future-of-the-data-warehouse/)

Hint Inbound Marketing. (15 de junio de 2021). Mejores CRM en 2022: todo lo que necesitas saber. *Hint.* [[https://www.hint.mx/blog/mejores-crm-en-2021-todo-lo-que-necesitas-saber]{.hyperlink custom-style="Hyperlink"}](https://www.hint.mx/blog/mejores-crm-en-2021-todo-lo-que-necesitas-saber)

Ingram, T. N., LaForge, R. W., Avila, R. A., Schwepker Jr., C. H. y Williams, M. R. (2015). *Sales management. Analysis and decision making.* Routledge.

Joyanes, L. (2019). *Inteligencia de negocios y analítica de datos.* Marcombo.

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

::: {custom-style="Secciones Nivel"}
[]{#_Toc122080916 .anchor}A fondo
:::

::: {custom-style="Título A fondo"}
¿Cómo sobrevivir a la pandemia? Las grandes empresas están usando más *big data* en sus estrategias de *marketing*
:::

::: {custom-style="Cuadro «Cómo estudiar» y Referencias"}
Redacción PuroMarketing. (3 de noviembre de 2020). ¿Cómo sobrevivir a la pandemia? Las grandes empresas están usando más big data en sus estrategias de marketing. *PuroMarketing.* [[https://www.puromarketing.com/101/34417/como-sobrevivir-pandemia-grandes-empresas-estan-usando-mas-big-data-estrategia.html]{.hyperlink custom-style="Hyperlink"}](https://www.puromarketing.com/101/34417/como-sobrevivir-pandemia-grandes-empresas-estan-usando-mas-big-data-estrategia.html)
:::

Salir adelante de la pandemia del coronavirus y sus efectos es un gran reto para cualquier marca o empresa. Por este motivo, las organizaciones deben optimizar sus estrategias para adaptarse a la velocidad de los cambios producidos en la sociedad por esta gran crisis que ha catapultado a los modelos de negocio de *e-commerce.* Para poder conseguirlo, las empresas están recurriendo más que nunca a los datos y a la tecnología asociada a su análisis. El *big data* ya formaba parte de la operativa de la mayoría de las empresas, pero después de la pandemia no quedará duda de su utilidad.

::: {custom-style="Título A fondo"}
Acciones claves para construir un ecosistema de datos
:::

::: {custom-style="Cuadro «Cómo estudiar» y Referencias"}
Aaser, M., Kanagasabai, K., Roth, M. y Tavakoli, A. (23 de noviembre de 2020). Four ways to accelerate the creation of data ecosystems. *McKinsey & Company.* [[https://www.mckinsey.com/business-functions/mckinsey-analytics/our-insights/four-ways-to-accelerate-the-creation-of-data-ecosystems]{.hyperlink custom-style="Hyperlink"}](https://www.mckinsey.com/business-functions/mckinsey-analytics/our-insights/four-ways-to-accelerate-the-creation-of-data-ecosystems)
:::

En este artículo, McKinsey pone de manifiesto la importancia del dato dentro de las compañías como palanca para crear ventaja competitiva y cómo la COVID ha acelerado el desarrollo de la estrategia de datos en el tejido empresarial.

Tres áreas en las que el ecosistema del dato ofrece valor a las empresas son:

::: {custom-style="Viñeta primer nivel"}
El crecimiento: el análisis de datos puede proveer de mayor visibilidad ante oportunidades en el mercado.
:::

::: {custom-style="Viñeta primer nivel"}
Productividad: mejorando las operaciones y creando procesos más eficientes.
:::

::: {custom-style="Viñeta primer nivel"}
Reducción de riesgos: por ejemplo, en empresas como bancos o aseguradoras.
:::

McKinsey nos muestra los diferentes tipos de ecosistemas de datos que existen en el mercado y las palancas aceleradoras para ponerlos en marcha.

::: {custom-style="Título A fondo"}
*Big data in cloud computing review and opportunities*
:::

::: {custom-style="Cuadro «Cómo estudiar» y Referencias"}
Muniswamaiah, M., Agerwala, T. y Tappert, C. (2019). Big data in cloud computing review and opportunities. *International Journal of Computer Science & Information Technology, 11*(4), 43-57. [[https://aircconline.com/ijcsit/V11N4/11419ijcsit04.pdf]{.hyperlink custom-style="Hyperlink"}](https://aircconline.com/ijcsit/V11N4/11419ijcsit04.pdf)
:::

El gran volumen de los datos que genera la actividad empresarial, que crece exponencialmente, no puede ser almacenado en bases de datos convencionales. En muchos casos estos grandes datos requieren, además, un preprocesamiento para convertir los datos en bruto en un conjunto de datos limpios y factibles para su análisis. La computación en la nube ha mejorado la capacidad de procesamiento, la accesibilidad, la escalabilidad, la seguridad, la virtualización de los recursos y la integración de las bases de datos, junto con la reducción de los costes de la infraestructura. El principal objetivo de este trabajo es proporcionar un análisis detallado de las oportunidades y los desafíos de la computación en la nube y favorecer la comprensión de cómo gestionar este recurso en las empresas.

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

::: {custom-style="Secciones Nivel"}
[]{#_Toc122080917 .anchor}Test
:::

::: {custom-style="Lista numerada (TEST)"}
Indica cuál de los siguientes enunciados es falso:
:::

> A. *Software* BI utiliza datos externos a la empresa.
>
> B. *Software* BI elabora cuadros de mando.
>
> \_ C. *Software* BI sustituye al ERP.
>
> D. *Software* BI genera nueva información mediante algoritmos.

::: {custom-style="Feedback"}
El *software* BI recoge la información que suministra el ERP, el CRM o el SRM, así como datos externos, y genera nueva información y conocimiento utilizando algoritmos, presentando toda esa información de una manera sencilla en cuadros de mando.
:::

::: {custom-style="Lista numerada (TEST)"}
¿Cuál de los siguientes enunciados es falso?
:::

> A. La inteligencia de negocio contribuye a la toma de decisiones a nivel estratégico.
>
> B. La inteligencia de negocio contribuye a la toma de decisiones cotidianas de carácter operativo.
>
> C. La inteligencia de negocio contribuye a la toma de decisiones a nivel táctico o funcional.
>
> \_ D. La inteligencia de negocio contribuye a la toma de decisiones a nivel teórico.

::: {custom-style="Feedback"}
La toma de decisiones en la organización tiene lugar a nivel estratégico, a nivel funcional y a nivel operativo.
:::

::: {custom-style="Lista numerada (TEST)"}
¿Cuál de las siguientes propiedades no es una de las 6V del *big data*?
:::

> A. Velocidad.
>
> \_ B. Virtualidad.
>
> C. Variedad.
>
> D. Valor.

::: {custom-style="Feedback"}
Las 6V son: volumen, velocidad, variedad, veracidad, valor y volatilidad.
:::

::: {custom-style="Lista numerada (TEST)"}
Las normas de calidad de los datos son las ISO:
:::

> A. 9000.
>
> B. 27 000.
>
> \_ C. 8000.
>
> D. 14 000.

::: {custom-style="Feedback"}
Las ISO 9000 hacen referencia a los sistemas de calidad; las ISO 27 000, a la protección de datos; y las ISO 14 000, al medioambiente.
:::

::: {custom-style="Lista numerada (TEST)"}
El concepto de *data mining* y el concepto de inteligencia de negocio se refiere a lo mismo.
:::

> A. Verdadero.
>
> \_B. Falso.

::: {custom-style="Feedback"}
La diferencia del BI con el *data mining* es la tecnología: los principios se mantienen, pero ahora somos capaces de unir las diferentes fuentes de entradas de datos en una misma plataforma y analizar la gran cantidad de datos y, no solo analizar, sino predecirlos.
:::

::: {custom-style="Lista numerada (TEST)"}
El proceso de almacenamiento y tratamiento de procesos de datos ELT requiere más capacidad de computación que el proceso ETL.
:::

> A. Falso.
>
> \_ B. Verdadero.

::: {custom-style="Feedback"}
El proceso ELT requiere mayor capacidad de computación, ya que necesita ser capaz de tratar en tiempo real el dato para responder a las solicitudes concretas de los usuarios.
:::

::: {custom-style="Lista numerada (TEST)"}
Selecciona la afirmación más correcta:
:::

> A. La función del CRM es acumular los datos de los clientes.
>
> \_ B. El CRM guarda el histórico del cliente con la empresa: sus datos y las diferentes interacciones que el usuario ha realizado con la empresa.
>
> C. El CRM guarda los datos de las transacciones de los clientes, pero no sus datos personales.
>
> D. El CRM y una base de datos es lo mismo.

::: {custom-style="Feedback"}
El CRM *(Customer Relationship Management)* tiene como principal objetivo guardar y tratar los datos de los clientes, tanto personales como sus interacciones con la empresa. Uno de sus beneficios es poder personalizar las actividades de *marketing* según el perfil del cliente.
:::

::: {custom-style="Lista numerada (TEST)"}
El ERP es un *software* que pertenece a la categoría de los denominados *back office.*
:::

> A. Falso.
>
> \_ D. Verdadero.

::: {custom-style="Feedback"}
En este tipo de *software* el usuario final no entra en contacto con las herramientas y funcionalidades que ofrece, aunque sí se beneficia de ellas.
:::

::: {custom-style="Lista numerada (TEST)"}
Las plataformas modernas de datos *(moderm data platform)* basan todo su funcionamiento en una capa de servicios en la nube ofrecidos por uno o varios proveedores. Sin embargo, el cambio fundamental se centra en aspectos vitales, entre los que se encuentran: recogida de datos, entornos de almacenamiento, servicios de transformación y análisis y \_\_\_\_\_\_\_\_.
:::

> A. aparición de nuevas herramientas.
>
> \_ B. diferentes capas de consumo de información.
>
> C. inteligencia artificial.
>
> D. flexibilidad.

::: {custom-style="Feedback"}
Cualquier plataforma de datos ya dispone de diferentes mecanismos para facilitar el acceso y consumo de los datos que gestiona mediante la sincronización y automatización de las fuentes de datos. Algunos ejemplos de aplicaciones son: StitchData, Blendo o Alooma.
:::

::: {custom-style="Lista numerada (TEST)"}
Una buena implantación de una cultura de datos permite a las organizaciones disponer de información que les ayuda en la toma de decisiones y en una mejora constante de la actividad del modelo de negocio.
:::

> \_ A. Verdadero.
>
> B. Falso.

::: {custom-style="Feedback"}
La afirmación es verdadera. En la actualidad, la capacidad para gestionar datos y convertirlos en valor marcará la diferencia en cualquier sector empresarial.
:::
