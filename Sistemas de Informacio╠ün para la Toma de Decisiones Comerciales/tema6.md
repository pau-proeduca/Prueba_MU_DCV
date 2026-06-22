---
pandoc-filter: styles.lua
---

::: {custom-style="Ntema"}
Tema 6
:::

::: {custom-style="TtuloTema"}
El uso de datos para predecir ventas
:::

::: {custom-style="TtuloAsignatura"}
Sistemas de Información para la Toma de Decisiones Comerciales
:::

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

::: {custom-style="Nº tema"}
Tema 6
:::

::: {custom-style="Título Tema"}
El uso de datos para predecir ventas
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
[Ideas clave](#_Toc122515951)
:::

::: {custom-style="toc 2"}
[6.1. Introducción y objetivos](#_Toc122515952)
:::

::: {custom-style="toc 2"}
[6.2. Análisis de series temporales de ventas](#_Toc122515953)
:::

::: {custom-style="toc 2"}
[6.3. Cuantificación de la tendencia](#_Toc122515954)
:::

::: {custom-style="toc 2"}
[6.4. Cuantificación de la estacionalidad](#_Toc122515955)
:::

::: {custom-style="toc 2"}
[6.5. Clasificación de los modelos cuantitativos de previsión de ventas](#_Toc122515956)
:::

::: {custom-style="toc 1"}
[A fondo](#_Toc122515957)
:::

::: {custom-style="toc 1"}
[Test](#_Toc122515958)
:::

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

::: {custom-style="Secciones Nivel"}
[]{#_Toc122515951 .anchor}Ideas clave
:::

::: {custom-style="Titulo Apartado 1"}
[]{#_Toc122515952 .anchor}6.1. Introducción y objetivos
:::

Las series temporales más utilizadas en *marketing* son las series históricas de ventas, aunque también es habitual el análisis temporal de otro tipo de variables, como los precios, el *stock* en almacén o datos procedentes de estudios de mercado continuos (notoriedad, imagen de marca, hábitos de consumo, etc.), entre otros. En este tema nos centramos en el análisis de las ventas, con especial énfasis en el estudio de su comportamiento a lo largo del tiempo.

::: {custom-style="Destacados"}
Las series temporales más utilizadas son las series históricas de ventas.
:::

En concreto, en este tema cubriremos los siguientes **objetivos** específicos:

::: {custom-style="Viñeta primer nivel"}
Analizar las características de una serie temporal de ventas a partir de la identificación de sus componentes.
:::

::: {custom-style="Viñeta primer nivel"}
Cuantificar la tendencia y estacionalidad de una serie temporal de ventas.
:::

::: {custom-style="Viñeta primer nivel"}
Aprender a identificar el mejor modelo de previsión de ventas en función de los componentes que caracterizan a una serie temporal de ventas.
:::

::: {custom-style="Titulo Apartado 1"}
[]{#_Toc122515953 .anchor}6.2. Análisis de series temporales de ventas
:::

En términos generales, podemos definir una serie temporal como una **sucesión de valores observados en una variable en diferentes momentos del tiempo.** En particular, cuando nos referimos a una serie temporal de ventas, estos valores representan las ventas de un producto o servicio específico observadas a lo largo del tiempo (días, semanas, meses, etc.).

Las series históricas de ventas son de gran utilidad, ya que nos permiten **predecir las ventas futuras.** Esta predicción la realizamos utilizando los datos del pasado. Suponemos, por tanto, que el tiempo es una buena variable de síntesis de todo lo que ocurre en el mercado.

La mejor forma de iniciar el análisis de una serie temporal es representar la serie histórica de ventas mediante un **gráfico de líneas** que nos muestre la **evolución de las ventas a través del tiempo** (Figura 1). Para ello, representamos los valores de la variable ventas en el eje de ordenadas y el tiempo (días, semanas, meses, etc.) en el eje de abscisas.

![t6_imagen1.jpg](tema6_media/image1.jpeg){height="2.625984251968504in" width="4.043307086614173in"}

::: {custom-style="Pie de foto-tabla"}
Figura 1. Serie temporal de ventas.
:::

El gráfico de una serie histórica de ventas nos permite **analizar visualmente lo que está pasando con nuestras ventas.** Sin embargo, para no realizar un análisis simplista basado en argumentos de bajo valor añadido del tipo «parece que aumentan las ventas», «presentan algunos picos», etc.; es recomendable **sustentar el análisis en la identificación de los componentes de la serie temporal.** De este modo, realizamos un análisis del comportamiento histórico de las ventas bastante más riguroso y detallado.

Los componentes de una serie temporal son características que pueden o no presentar las series históricas de datos y que nos ayudan a explicar su comportamiento en el tiempo. Estos **componentes** son cuatro:

::: {custom-style="Viñeta primer nivel"}
**Tendencia (T~t~).** Patrón de comportamiento sostenido en el tiempo que refleja la evolución a medio y largo plazo de la serie temporal y cuantifica la tendencia y estacionalidad de una serie temporal de ventas.
:::

::: {custom-style="Viñeta primer nivel"}
**Estacionalidad (E~t~).** Oscilaciones de la serie temporal en torno a la tendencia que se completan al cabo de un año y se repiten de forma más o menos invariable en años sucesivos.
:::

::: {custom-style="Viñeta primer nivel"}
**Ciclo (C~t~).** Oscilaciones periódicas de la serie temporal de una amplitud superior a un año y que reflejan cambios de tendencia.
:::

::: {custom-style="Viñeta primer nivel"}
**Irregular (I~t~).** Variaciones esporádicas de la serie temporal producidas de forma aleatoria, ya sea por acontecimientos inesperados o por falta de datos, por ejemplo.
:::

**Identificar los componentes de una serie temporal es fundamental;** de ello depende que podamos realizar una previsión de ventas más o menos certera. Dicha previsión es más o menos sencilla en función del número de componentes que tenga nuestra serie de ventas. En este sentido, nos podemos encontrar con series temporales complejas que presentan los cuatro componentes y, por tanto, son difíciles de proyectar en el tiempo. Sin embargo, otras series son más simples, pues solo presentan alguno de los componentes y la previsión de ventas requiere menos esfuerzo.

En la práctica, **lo más habitual es distinguir en una serie temporal los componentes de tendencia y estacionalidad.** Aun así, no es suficiente con su identificación, es decir, afirmar que nuestras ventas presentan o no tendencia y/o estacionalidad; también es de gran utilidad su cuantificación para la toma de decisiones.

::: {custom-style="Titulo Apartado 1"}
[]{#_Toc122515954 .anchor}6.3. Cuantificación de la tendencia
:::

La primera identificación de los componentes de una serie temporal en general, y de la tendencia T~t~ en particular, debemos realizarla mediante la simple observación del gráfico de ventas correspondiente a dicha serie temporal.

La **representación visual** suele darnos una buena información de la **evolución de la serie,** es decir, de **su tendencia.** En este sentido, podemos «describir» la evolución de las ventas pasadas, que pueden presentar un comportamiento creciente, decreciente o estable. No obstante, este método de análisis visual parece insuficiente, ya que solo nos permite describir qué tipo de tendencia tenemos (creciente, decreciente o estable), pero no determinar «cuánta» tendencia tenemos o si nuestra tendencia es mayor o menor que la de otro producto de la competencia, por ejemplo. Por tanto, además de la identificación visual de la tendencia, es recomendable su cuantificación o determinación numérica mediante ecuaciones matemáticas o indicadores.

Existen varios **métodos para determinar o cuantificar la tendencia.** Los principales son los siguientes:

::: {custom-style="Viñeta primer nivel"}
**Métodos paramétricos.** Nos permiten cuantificar la tendencia mediante el ajuste de ecuaciones de regresión lineal (Figura 2) o no lineal (cuadrática, logística, exponencial, etc.) sobre la serie de ventas.
:::

![t6_imagen2.jpg](tema6_media/image2.jpeg){height="2.625984251968504in" width="4.043307086614173in"}

::: {custom-style="Pie de foto-tabla"}
Figura 2. Cuantificación de la tendencia lineal.
:::

::: {custom-style="Viñeta primer nivel"}
**Métodos no paramétricos.** Nos permiten «visualizar» la tendencia mediante un suavizado de las ventas utilizando promedios móviles (Figura 3). Con este método, al no haber ecuación matemática, realmente no podemos cuantificar la tendencia, pero es una forma más real de visualizar la tendencia de una serie cuando esta presenta ciclos y/o una alta volatilidad.
:::

![t6_imagen3.jpg](tema6_media/image3.jpeg){height="2.625984251968504in" width="4.043307086614173in"}

::: {custom-style="Pie de foto-tabla"}
Figura 3. Suavizado mediante promedio móvil.
:::

::: {custom-style="Titulo Apartado 1"}
[]{#_Toc122515955 .anchor}6.4. Cuantificación de la estacionalidad
:::

La **estacionalidad o variación estacional** de una serie temporal de ventas es uno de los patrones estadísticos más importantes para mejorar nuestros pronósticos de ventas. Conocer el comportamiento estacional de la demanda de nuestro producto o servicio es fundamental, sobre todo a la hora de **desarrollar tareas de planificación estratégica y anticiparnos así a las necesidades del mercado.** Por ejemplo, conocer los períodos del año en los que nuestro producto o servicio presenta un comportamiento estacional nos permite adaptar nuestra plantilla o requerimiento de materias primas en función de la demanda. De este modo podemos hacer frente a los picos o caídas de ventas que se producen a lo largo del año de un modo más eficiente.

Al igual que ocurre con la tendencia, podemos identificar visualmente el componente estacional de una serie temporal, E~t~, mediante la observación del gráfico de ventas (Figura 4). Sin embargo, lo que nos es realmente útil es su **cuantificación.** La mayoría de las empresas conocen perfectamente cuál es el patrón estacional que presentan las ventas de su producto o servicio. Sin embargo, lo que muchas no son capaces de determinar es «cuánta estacionalidad» tienen; es decir, cuánto más o menos venden en un período concreto respecto al promedio del año.

![t6_imagen4.jpg](tema6_media/image4.jpeg){height="2.531496062992126in" width="4.043307086614173in"}

::: {custom-style="Pie de foto-tabla"}
Figura 4. Comportamiento estacional.
:::

El «factor de estacionalidad» es la herramienta que nos permite **cuantificar el componente estacional de una serie de ventas mediante la construcción de un índice.** Este factor o índice de estacionalidad, expresado en tanto por ciento, recoge el incremento o la disminución porcentual de las ventas que se produce en un período (meses, por ejemplo) respecto al promedio anual (Figura 5).

![t6_imagen5.jpg](tema6_media/image5.jpeg){height="2.677165354330709in" width="4.043307086614173in"}

::: {custom-style="Pie de foto-tabla"}
Figura 5. Factor estacional.
:::

El cálculo matemático para obtener el índice de variación estacional a partir de nuestra serie original de ventas es complejo, pero podemos utilizar el **módulo de descomposición estacional de SPSS** para obtener los valores del índice de un modo sencillo (analizar/series temporales/descomposición estacional).

::: {custom-style="Titulo Apartado 1"}
[]{#_Toc122515956 .anchor}6.5. Clasificación de los modelos cuantitativos de previsión de ventas
:::

Identificar la tendencia y estacionalidad en una serie histórica de ventas, además de para la realización de un análisis *per se,* también nos sirve para **establecer una clasificación de los métodos cuantitativos univariantes de previsión de ventas** en función de si nuestra serie presenta uno u otro de estos componentes o ambos. Esta clasificación nos ayudará a saber qué técnica de previsión debemos utilizar de acuerdo con el comportamiento histórico de nuestras ventas.

::: {custom-style="Título Apartado 2"}
Series temporales de ventas sin tendencia ni estacionalidad
:::

Cuando nuestras ventas históricas presentan un comportamiento casi aleatorio, es decir, ni crecen ni decrecen (con una tendencia clara) y no presentan patrón estacional, podemos emplear los **métodos ingenuos** como técnica de previsión de ventas.

Los métodos ingenuos son un **conjunto de técnicas no paramétricas muy simples para la proyección de las ventas a corto plazo,** en concreto un período más, ${\widehat{Y}}_{t + 1}$. Los principales métodos ingenuos o *naive* son los siguientes:

::: {custom-style="Viñeta primer nivel"}
Última observación: ${\widehat{Y}}_{t + 1} = Y_{t}$.
:::

::: {custom-style="Viñeta primer nivel"}
Media histórica: ${\widehat{Y}}_{t + 1} = {\overline{Y}}_{t}$.
:::

::: {custom-style="Viñeta primer nivel"}
Media móvil (orden $\alpha = 3$): ${\widehat{Y}}_{t + 1} = M_{t}^{a} = \frac{Y_{t - 2} + Y_{t - 1} + Y_{t}}{3}$.
:::

::: {custom-style="Título Apartado 2"}
Series temporales de ventas con tendencia y sin estacionalidad
:::

Cuando nuestras ventas históricas solo presentan tendencia y esta es de tipo lineal, podemos utilizar la **ecuación de la recta y los modelos autorregresivos** como técnicas de previsión de ventas.

::: {custom-style="Viñeta primer nivel"}
**Ecuación de la recta.** Utilizamos la ecuación $Y_{t} = \ a + bX_{t}$,, ajustada a nuestros datos de ventas históricas, para estimar las ventas a corto plazo (un período más), $Ŷ_{t + 1}$.
:::

::: {custom-style="Viñeta segundo nivel"}
$Ŷ_{t + 1} = a + bX_{t + 1}$, donde $X_{t + 1}$ es el período de tiempo (mes, semana, etc.) que deseamos pronosticar.
:::

> Cuando las ventas presentan una tendencia no lineal, realizamos el pronóstico de ventas de igual manera, pero utilizando la ecuación de tendencia no lineal que mejor se ajuste a nuestros datos (exponencial, logarítmica, cuadrática, etc.).

::: {custom-style="Viñeta primer nivel"}
**Métodos autorregresivos (AR).** Modelo lineal que nos permite estimar las ventas a corto plazo (un período más), $Ŷ_{t + 1}$, a partir de datos de ventas anteriores. Cuando realizamos la previsión de ventas utilizando solo el dato de ventas inmediatamente anterior, tenemos un modelo autorregresivo de orden 1, AR (1) con ecuación $Y_{t} = \ a + bY_{t - 1}$.
:::

::: {custom-style="Viñeta segundo nivel"}
$Ŷ_{t + 1} = \ a + bY_{t}$, donde $Y_{t}$ son las ventas del período anterior.
:::

::: {custom-style="Título Apartado 2"}
Series temporales de ventas con tendencia y estacionalidad
:::

En el escenario más complejo, cuando nuestras ventas históricas presentan tendencia y estacionalidad podemos recurrir al alisado de series por **medias móviles centradas o a los modelos ARIMA** como técnicas de previsión de ventas.

::: {custom-style="Viñeta primer nivel"}
**Alisado de series por medias móviles centradas.** Procedimiento que nos permite estimar las ventas a medio plazo (hasta un año más). Para ello, necesitamos aislar los componentes tendencial y estacional de nuestra serie temporal de ventas. Una vez cuantificados ambos componentes, podemos utilizarlos para estimar las ventas futuras.
:::

::: {custom-style="Viñeta primer nivel"}
**Modelos ARIMA.** Los métodos de pronóstico ARIMA son los más complejos y difíciles de calcular. Su ecuación matemática nos permite estimar las ventas futuras a partir de la combinación lineal de datos de ventas pasadas, como en los modelos autorregresivos (AR), pero incorporando ahora en la misma ecuación los errores de predicción cometidos también en períodos anteriores.
:::

Dada la complejidad de estos modelos, merece la pena utilizarlos cuando las series temporales presentan tendencia y estacionalidad, aunque en realidad pueden emplearse sobre cualquier tipo de serie. Un modelo ARIMA nos permite realizar **pronósticos de ventas a medio plazo** (hasta un año con cierta fiabilidad).

Todas las técnicas mencionadas hasta ahora son de tipo univariante, es decir, están basadas en series de tiempo en las que solo disponemos de una variable para realizar el pronóstico de ventas, las ventas históricas ($Y_{t}$). Cuando además de la variable ventas tenemos acceso a otro tipo de información externa que puede influir sobre el comportamiento de nuestras ventas (por ejemplo, datos macroeconómicos o información de la competencia), podemos emplear los modelos cuantitativos multivariantes para explicar el comportamiento de nuestras ventas y, de manera adicional, pronosticarlas.

Los principales métodos cuantitativos multivariantes para la previsión de ventas son los **modelos de regresión lineal múltiple** ($Y_{t} = a + bX_{1t} + cX_{2t} + \ldots + nX_{nt}$), capaces de incorporar en su ecuación matemática todas aquellas variables externas susceptibles de influir sobre las ventas de nuestro producto o servicio.

::: {custom-style="List Paragraph"}
$${\widehat{Y}}_{t + 1} = a + bX_{1t + 1} + cX_{2t + 1} + \ldots + nX_{nt + 1}$$
:::

En resumen, teniendo en cuenta el número de variables de las que disponemos para el análisis de las ventas y de cuál es el comportamiento pasado de las mismas, podemos clasificar los principales métodos cuantitativos de previsión de ventas de acuerdo con el siguiente esquema (Figura 6).

![](tema6_media/image6.png){height="4.350393700787402in" width="5.200787401574803in"}

::: {custom-style="Pie de foto-tabla"}
Figura 6. Métodos cuantitativos de previsión de ventas.
:::

::: {custom-style="Título Apartado 2"}
Métodos ingenuos
:::

De acuerdo con la clasificación anterior, utilizamos los métodos ingenuos como técnica de previsión de ventas cuando nuestra serie histórica de ventas no presenta tendencia ni estacionalidad.

![t6_imagen7.jpg](tema6_media/image7.jpeg){height="2.437007874015748in" width="4.043307086614173in"}

::: {custom-style="Pie de foto-tabla"}
Figura 7. Serie temporal de ventas sin tendencia ni estacionalidad.
:::

Los métodos ingenuos o *naive* de previsión de ventas son **métodos no paramétricos** muy sencillos que nos permiten realizar **previsiones de ventas a corto plazo** un período más, ${\widehat{Y}}_{t + 1}$. La principal ventaja de estos métodos, aparte de su simplicidad, es que **no requieren de amplias series históricas** de datos para su utilización.

Los principales métodos ingenuos son el método de la última observación, la media histórica y la media móvil de orden 3. La previsión de ventas para un período más, ${\widehat{Y}}_{t + 1}$, con cada uno de estos métodos se realiza del siguiente modo:

::: {custom-style="Viñeta primer nivel"}
Última observación: ${\widehat{Y}}_{t + 1} = Y_{t}$.
:::

::: {custom-style="Viñeta primer nivel"}
Media histórica: ${\widehat{Y}}_{t + 1} = {\overline{Y}}_{t}$.
:::

::: {custom-style="Viñeta primer nivel"}
Media móvil (orden $\propto = 3$): ${\widehat{Y}}_{t + 1} = M_{t}^{\propto} = \frac{Y_{t - 2} + Y_{t - 1} + Y_{t}}{3}$.
:::

::: {custom-style="Título Apartado 2"}
Caso práctico 1
:::

A partir de los datos de ventas representados en la Figura 1, la estimación de ventas para el período «febrero de 2018» empleando los métodos ingenuos sería del siguiente modo (Figura 8):

![t6_imagen8.jpg](tema6_media/image8.jpeg){height="2.0008114610673666in" width="4.043307086614173in"}

::: {custom-style="Pie de foto-tabla"}
Figura 8. Estimación de ventas con métodos ingenuos.
:::

Como podemos observar, cada método nos ofrece un valor estimado de ventas para el mes de febrero de 2018 diferente. Para ofrecer un único dato como solución a nuestro problema, debemos elegir la mejor de las tres técnicas. En este sentido, seleccionaremos como mejor técnica aquella que sea capaz de minimizar el error de predicción.

El error de predicción que cometemos en un período de tiempo es la diferencia que existe entre las ventas reales y las estimadas por el modelo de previsión en ese período.

::: {custom-style="List Paragraph"}
$$e_{t} = Y_{t} - {\widehat{Y}}_{t}$$
:::

Para calcular el error de predicción asociado a cualquier modelo de previsión de ventas, debemos pedirle al modelo una estimación de las ventas pasadas (interpolación) y comparar esta estimación con el dato real de ventas que ya conocemos. Solo confiaremos en las previsiones futuras (extrapolación) realizadas por aquellos modelos que sean capaces de reproducir con poco error lo que ya conocemos.

En nuestro caso, disponemos de una serie histórica formada por 13 valores de ventas (de enero de 2017 a enero de 2018), lo que implica que, al estimar las ventas pasadas con cualquiera de nuestros modelos, vamos a obtener 13 errores de predicción (uno por período). Para poder comparar entre modelos y determinar cuál es el más preciso, es más sencillo si trabajamos con un único dato de error asociado a cada modelo, en lugar de 13. Para ello, agregamos los errores cometidos en cada período calculando el error medio de predicción.

Los métodos más habituales para el cálculo del error medio de predicción son los siguientes:

::: {custom-style="Viñeta primer nivel"}
Error medio (EM) $= \frac{\sum_{t}^{}{(Y_{t} - {\widehat{Y}}_{t})}}{n}$.
:::

::: {custom-style="Viñeta primer nivel"}
Error cuadrático medio (ECM) $= \frac{\sum_{t}^{}{(Y_{t} - {\widehat{Y}}_{t})}^{2}}{n}$.
:::

::: {custom-style="Viñeta primer nivel"}
Error absoluto medio (EAM) $= \frac{\sum_{t}^{}\left| Y_{t} - {\widehat{Y}}_{t} \right|}{n}$.
:::

::: {custom-style="Viñeta primer nivel"}
Porcentaje de error absoluto (PEA) $= \sum_{t}^{}{\left| \frac{e_{t}}{Y_{t}} \right|\frac{100}{n}}$.
:::

En nuestro ejercicio, utilizamos el PEA para comparar el grado de precisión entre modelos porque, al estar expresado en porcentaje, es más fácil de interpretar (Figura 9). A la vista de los resultados ofrecidos por este indicador, el método de la media histórica es el que arroja un menor error (7,6 %), es decir, es el más preciso. Por tanto, consideramos el valor 5,74 como el dato más probable para las ventas del mes de febrero de 2018.

![t6_imagen9.jpg](tema6_media/image9.jpeg){height="2.9368055555555554in" width="5.708333333333333in"}

::: {custom-style="Pie de foto-tabla"}
Figura 9. Cálculo del PEA: métodos ingenuos.
:::

::: {custom-style="Título Apartado 2"}
Ecuación de la recta y modelos AR (1)
:::

Cuando las ventas históricas de nuestro producto o servicio solo presentan tendencia (creciente o decreciente) y esta es de tipo lineal (Figura 10), podemos utilizar la **ecuación de la recta y los modelos autorregresivos (AR)** como técnicas de previsión de ventas.

![t6_imagen10.jpg](tema6_media/image10.jpeg){height="2.4375in" width="4.041666666666667in"}

::: {custom-style="Pie de foto-tabla"}
Figura 10. Serie temporal de ventas con tendencia y sin estacionalidad.
:::

Al igual que ocurría con los métodos ingenuos, tanto la ecuación de la recta como los modelos AR son **relativamente fiables para realizar estimaciones a corto plazo;** es decir, un período más, ${\widehat{Y}}_{t + 1}$. Además, estos métodos también tienen como **principal ventaja que no requieren de amplias series históricas** de datos para su utilización.

Por el contrario, una **diferencia** importante con los métodos ingenuos es que la ecuación de la recta y los modelos AR son **métodos de tipo paramétrico.** Esto significa que ambos son modelos de regresión en cuya ecuación matemática aparecen una serie de parámetros o coeficientes que deben estimarse mediante el método de mínimos cuadrados a partir de la información histórica de ventas.

::: {custom-style="Viñeta primer nivel"}
**Ecuación de la recta.** Con este método realizamos la estimación de las ventas futuras, ${\widehat{Y}}_{t + 1}$, ajustando la ecuación de la recta, $Y_{t} = a + bX_{t}$, a nuestros datos de ventas históricas. De tal modo que ${\widehat{Y}}_{t + 1} = a + bX_{t + 1}$, donde $X_{t + 1}$ es el período de tiempo (mes, semana, etc.) que deseamos pronosticar.
:::

::: {custom-style="Viñeta primer nivel"}
**Métodos autorregresivos (AR).** Con este modelo lineal realizamos la estimación de las ventas futuras ${\widehat{Y}}_{t + 1}$, ajustando la ecuación $Y_{t} = a + bY_{t - 1}$ a nuestros datos de ventas históricas. En este caso, al utilizar solo las ventas inmediatamente anteriores, $Y_{t - 1}$, el modelo recibe el nombre de AR (1). De tal modo que ${\widehat{Y}}_{t + 1} = a + bY_{t}$, donde ahora la variable explicativa $Y_{t}$ son las ventas del período anterior.
:::

::: {custom-style="Título Apartado 2"}
Caso práctico 2
:::

A partir de los datos de ventas representados en la Figura 7, la estimación de ventas para el período «febrero de 2018» empleando la ecuación de la recta y un modelo AR (1) sería como mostramos en las Figuras 11 y 12.

Ambos métodos nos ofrecen un valor estimado de ventas para el mes de febrero de 2018 diferente. Por tanto, recurrimos al cálculo del error de predicción (PEA) para seleccionar el modelo más preciso (Figura 12), ya que el nivel de ajuste (fiabilidad) de los dos modelos es muy alto y similar \[R2= 92,32 % para la recta y R2= 92,27 % para el AR (1)\].

![t6_imagen11.jpg](tema6_media/image11.jpeg){height="2.03125in" width="4.041666666666667in"}

::: {custom-style="Pie de foto-tabla"}
Figura 11. Estimación de ventas mediante la ecuación de una recta.
:::

![t6_imagen12.jpg](tema6_media/image12.jpeg){height="1.8333333333333333in" width="4.041666666666667in"}

::: {custom-style="Pie de foto-tabla"}
Figura 12. Estimación de ventas mediante un AR (1).
:::

De acuerdo con el criterio del error de predicción medio, elegimos el modelo AR (1) como mejor método de estimación para las ventas del mes de febrero de 2018, ya que arroja el menor PEA (4,0 %). Por tanto, consideramos el valor 11,13 como el dato más probable para las ventas de febrero de 2018.

![t6_imagen13.jpg](tema6_media/image13.jpeg){height="3.0in" width="4.041666666666667in"}

::: {custom-style="Pie de foto-tabla"}
Figura 13. Cálculo del PEA: ecuación de la recta y AR(1).
:::

**Nota:** cuando las ventas presenten una tendencia no lineal, realizaremos el pronóstico de ventas de un modo similar, pero empleando varias ecuaciones de tipo no lineal (exponencial, logarítmico, cuadrática, etc.) para proyectar nuestras ventas futuras. De igual modo, elegiremos la mejor ecuación para el pronóstico de ventas observando los niveles de fiabilidad (R2) y el error de predicción medio (PEA). El mejor modelo será aquel que tenga el R2 más alto y el PEA más bajo.

::: {custom-style="Título Apartado 2"}
Alisado de series (medias móviles centradas)
:::

En aquellos casos en los que nuestra serie temporal de ventas presenta tendencia y estacionalidad, necesitamos recurrir a procedimientos o técnicas de previsión que **tengan en cuenta ambos componentes** a la hora de realizar el **pronóstico de ventas.** Los **modelos ARIMA** y el **alisado de series por medias móviles centradas** (A-MMC) son dos técnicas apropiadas para llevar a cabo la previsión de ventas cuando nos encontramos en este escenario. En concreto, en este tema nos centraremos en el estudio del A-MMC como procedimiento de estimación de ventas para **series con tendencia y estacionalidad.**

El **A-MMC** es un procedimiento que nos permite **estimar las ventas a medio plazo** (un año más) **con cierta fiabilidad.** Para ello, necesitamos al menos tres años de información histórica y desarrollar un proceso de cálculo compuesto por cuatro grandes etapas que nos permitirán cuantificar la tendencia y estacionalidad de nuestros datos de ventas para su posterior uso en la previsión.

De manera resumida, estos son los **cuatro pasos** que seguir para pronosticar las ventas mediante el método A-MMC:

::: {custom-style="Viñeta primer nivel"}
**Cálculo de la tendencia.** La tendencia es el comportamiento a largo plazo de nuestra serie de ventas o, lo que es lo mismo, el comportamiento medio de la serie. En este sentido, utilizamos la media móvil centrada con orden anual (MMC 12, si los datos son mensuales, o MMC 6, si los datos son bimestrales, por ejemplo) como método para representar la tendencia de la serie.
:::

::: {custom-style="Viñeta primer nivel"}
**Cálculo de la estacionalidad.** Cuantificamos la estacionalidad de nuestros datos dividiendo los valores de ventas reales por los de tendencia para cada período. De este modo, obtenemos las variaciones estacionales en cada período expresadas en porcentaje. Posteriormente, para construir el factor de estacionalidad para un año cualquiera (estacionalidad media), calculamos la media aritmética de las estacionalidades de cada período.
:::

::: {custom-style="Viñeta primer nivel"}
**Proyección de la tendencia.** Ajustamos sobre la línea de tendencia el mejor modelo de regresión (el que tiene R2 más alto) para que represente su evolución. La ecuación de regresión nos permitirá extrapolar la tendencia para los períodos sobre los que queremos estimar las ventas.
:::

::: {custom-style="Viñeta primer nivel"}
**Pronóstico de las ventas.** Para conseguir las cifras de ventas de los períodos futuros, multiplicamos los valores de la tendencia prevista por las estacionalidades medias correspondientes a cada uno de los períodos en los que queremos realizar la previsión.
:::

::: {custom-style="Título Apartado 2"}
Caso práctico 3
:::

Para una marca de gran consumo, disponemos de información bimestral de sus ventas para el período de enero/febrero de 2012 a noviembre/diciembre de 2016 (Figura 14). Con esta información, y dado que las ventas presentan una tendencia creciente y un marcado comportamiento estacional, la marca desea realizar una previsión de sus ventas para todo el año 2018 utilizando el método A-MMC.

![t6_imagen14.jpg](tema6_media/image14.jpeg){height="2.5in" width="4.041666666666667in"}

::: {custom-style="Pie de foto-tabla"}
Figura 14. Serie temporal de ventas con tendencia y estacionalidad.
:::

Para realizar el pronóstico de ventas para el período de enero/febrero a noviembre/diciembre del año 2018, llevaremos a cabo los siguientes pasos:

::: {custom-style="Viñeta primer nivel"}
**Cálculo de la tendencia.** Cuantificamos la tendencia utilizando una media móvil centrada de orden igual al período estacional. Como nuestros datos presentan estacionalidad anual, tomamos un orden 6 para el cálculo de la media móvil, ya que nuestros datos tienen periodicidad bimestral (Figura 15).
:::

![t6_imagen15.jpg](tema6_media/image15.jpeg){height="3.106299212598425in" width="3.1968503937007875in"}

::: {custom-style="Pie de foto-tabla"}
Figura 15. Cuantificación de la tendencia.
:::

::: {custom-style="Viñeta primer nivel"}
**Cálculo de la estacionalidad.** Cuantificamos la estacionalidad dividiendo cada dato de venta real por su valor estacional período a período. Posteriormente, calculamos la estacionalidad media realizando la media aritmética de las estacionalidades de cada período, en nuestro caso, bimestres (Figura 16).
:::

![t6_imagen16.jpg](tema6_media/image16.jpeg){height="3.106299212598425in" width="3.720472440944882in"}

::: {custom-style="Pie de foto-tabla"}
Figura 16. Estacionalidades medias.
:::

::: {custom-style="Viñeta primer nivel"}
**Proyección de la tendencia.** Ajustamos sobre la línea de tendencia un modelo polinómico de orden 3 (R2 = 0,9964), que utilizamos para extrapolar la tendencia para los períodos 28 a 33 correspondientes al año 2018 (Figura 17).
:::

![t6_imagen17.jpg](tema6_media/image17.jpeg){height="3.106299212598425in" width="3.905511811023622in"}

::: {custom-style="Pie de foto-tabla"}
Figura 17. Tendencia prevista.
:::

::: {custom-style="Viñeta primer nivel"}
**Pronóstico de las ventas.** Calculamos las cifras de ventas para el año 2018 multiplicando los valores de la tendencia prevista por las estacionalidades medias correspondientes a cada uno de los períodos en los que queremos realizar la previsión, enero/febrero a noviembre/diciembre del 2018 (Figura 18).
:::

![t6_imagen18.jpg](tema6_media/image18.jpeg){height="2.761194225721785in" width="3.4746576990376203in"}

::: {custom-style="Pie de foto-tabla"}
Figura 18. Pronósticos de ventas para el año 2018.
:::

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

::: {custom-style="Secciones Nivel"}
[]{#_Toc122515957 .anchor}A fondo
:::

::: {custom-style="Título A fondo"}
Plantilla para proyección de ventas
:::

::: {custom-style="Cuadro «Cómo estudiar» y Referencias"}
Raeburn, A. (2 de julio de 2022). Cómo crear una plantilla para proyección de ventas en 5 sencillos pasos (con ejemplos). *Asana.* [[https://asana.com/es/resources/sales-forecast-template]{.hyperlink custom-style="Hyperlink"}](https://asana.com/es/resources/sales-forecast-template)
:::

Este artículo incide en la importancia de realizar una proyección de ventas y muestra cómo el hecho de tener organizado todo este proceso en una plantilla nos ayuda a establecer objetivos, definir presupuestos y perfeccionar el ciclo de ventas.

::: {custom-style="Título A fondo"}
Métodos para pronosticar ventas
:::

::: {custom-style="Cuadro «Cómo estudiar» y Referencias"}
Conduce Tu Empresa. (21 de abril de 2021). *¿Cuáles son los Métodos para pronosticar ventas? \| Técnicas de predicción comercial* \[Vídeo\]. YouTube. [[https://www.youtube.com/watch?v=lJky7TA7lUw]{.hyperlink custom-style="Hyperlink"}](https://www.youtube.com/watch?v=lJky7TA7lUw)
:::

Este vídeo presenta de una forma didáctica y sencilla diferentes variables que debemos tener en cuenta para realizar la planificación de ventas de nuestra empresa.

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

::: {custom-style="Secciones Nivel"}
[]{#_Toc122515958 .anchor}Test
:::

::: {custom-style="Lista numerada (TEST)"}
¿Qué es una serie temporal?
:::

> A. Datos de corte transversal recogidos en un momento específico del tiempo.
>
> \_ B. Una sucesión de valores observados en una variable en diferentes momentos del tiempo.
>
> C. Un grupo de observaciones atemporal.
>
> D. Una sucesión de valores tomados para una variable de una muestra mayor de observaciones.

::: {custom-style="Feedback"}
Una serie temporal es la observación de una variable a lo largo del tiempo.
:::

::: {custom-style="Lista numerada (TEST)"}
Los métodos ingenuos de previsión de ventas aplican para series:
:::

> A. Con tendencia y estacionalidad.
>
> B. Con tendencia y sin estacionalidad.
>
> \_ C. Sin tendencia y sin estacionalidad.
>
> D. Con componentes cíclico e irregular.

::: {custom-style="Feedback"}
Se utilizan los métodos ingenuos como técnica de previsión de ventas cuando nuestra serie histórica de ventas no presenta tendencia ni estacionalidad.
:::

::: {custom-style="Lista numerada (TEST)"}
El alisado de series por medias móviles centradas es un procedimiento de estimación de ventas:
:::

> A. A largo plazo.
>
> \_ B. A medio plazo.
>
> C. A corto plazo.
>
> D. Para horizontes de tiempo superiores a cinco años.

::: {custom-style="Feedback"}
Permite conocer las ventas a medio plazo (hasta un año con cierta fiabilidad).
:::

::: {custom-style="Lista numerada (TEST)"}
¿Cuál de los siguientes métodos no puede considerarse un método ingenuo?
:::

> A. Última observación.
>
> B. Media histórica.
>
> C. Media móvil de orden 3.
>
> \_ D. Regresión lineal simple.

::: {custom-style="Feedback"}
Los métodos ingenuos solo tienen en cuenta una variable, mientras que la regresión incorpora una variable explicada y una explicativa.
:::

::: {custom-style="Lista numerada (TEST)"}
Para calcular el error de predicción de cualquier modelo de previsión de ventas, debemos calcular la diferencia entre:
:::

> \_ A. Las ventas reales y las estimadas.
>
> B. Las ventas estimadas y las reales.
>
> C. Las ventas reales y las ventas pasadas.
>
> D. Las ventas estimadas y las estimadas al cuadrado.

::: {custom-style="Feedback"}
La diferencia entre las ventas reales y las estimadas por el modelo es el error de predicción.
:::

::: {custom-style="Lista numerada (TEST)"}
Un modelo autorregresivo puede considerarse un tipo de modelo:
:::

> \_ A. Lineal.
>
> B. No lineal.
>
> C. Exponencial.
>
> D. Cuadrático.

::: {custom-style="Feedback"}
Se trata de un modelo lineal que predice en función de la observación del período anterior.
:::

::: {custom-style="Lista numerada (TEST)"}
El alisado de series por medias móviles centradas necesita en su proceso de cálculo la cuantificación de:
:::

> A. Los valores extremos de la serie.
>
> B. La media aritmética de todos los valores de la serie.
>
> C. El componente cíclico.
>
> \_ D. La estacionalidad.

::: {custom-style="Feedback"}
Necesita aislar la tendencia y la estacionalidad para poder realizar predicciones.
:::

::: {custom-style="Lista numerada (TEST)"}
La utilización de un método u otro de previsión de ventas depende de:
:::

> \_ A. El número de componentes que identifiquemos en la serie.
>
> B. El juicio del investigador.
>
> C. Se trata de una elección aleatoria.
>
> D. El número de patrones ortogonales que presente la serie.

::: {custom-style="Feedback"}
Teniendo en cuenta que algunos métodos solo son aplicables cuando, por ejemplo, la serie no presenta estacionalidad ni tendencia, es importante decantarse por un método u otro en función de los componentes que se identifiquen.
:::

::: {custom-style="Lista numerada (TEST)"}
Un método autorregresivo de orden 2 nos permitiría estimar las ventas utilizando:
:::

> A. Solo el dato de ventas inmediatamente anterior.
>
> B. La variable tiempo como factor explicativo.
>
> \_ C. Dos períodos de ventas anteriores.
>
> D. La inversión en *marketing* como variable explicativa.

::: {custom-style="Feedback"}
Consiste en tener en cuenta las ventas de los dos períodos anteriores.
:::

::: {custom-style="Lista numerada (TEST)"}
¿Qué utilidad tiene el cálculo de los errores medios para varios modelos de previsión de ventas?
:::

> A. Ilustrarnos sobre el grado de complejidad que presenta la ecuación de cada modelo.
>
> \_ B. Poder comparar la fiabilidad o bondad de ajuste de cada modelo.
>
> C. Complicar el resultado de los modelos con KPI adicionales.
>
> D. Poder comparar el grado de precisión de cada modelo.

::: {custom-style="Feedback"}
Los errores permiten comparar modelos para conocer cuál de ellos es capaz de explicar mejor el fenómeno.
:::
