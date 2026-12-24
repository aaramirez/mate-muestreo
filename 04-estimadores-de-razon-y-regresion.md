---
titulo: "Estimadores indirectos: razón y regresión"
curso: "Muestreo y control de calidad"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Estimadores indirectos: razón y regresión

*Con 400 hogares sorteados al azar entre los 9 838 de Valle Claro, el gasto medio se estima con un error estándar (*standard error*, la desviación típica de la estimación) de 27,88 pesos. Si además se sabe cuántas personas hay en cada hogar (el censo lo dice), y se usa esa información para corregir la estimación, el error baja a 19,54 con el estimador de razón (*ratio estimator*, corrige con el cociente entre el gasto y las personas) y a 14,72 con el de regresión (*regression estimator*, corrige con una recta ajustada): los mismos 400 hogares, la misma encuesta, casi la mitad de varianza. Pero la misma idea aplicada al ingreso, con las personas como dato de apoyo, empeora la estimación de la razón. Este capítulo demuestra por qué, con una linealización (*linearization*, reemplazar una fórmula por su recta tangente) de primer orden, cuánto sesgo (*bias*, el error medio que no se compensa al promediar) tiene la razón, en qué condición le gana a la media simple, qué hace la regresión y qué pasa cuando se combinan con los estratos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta aquí la media del gasto se estimó con lo que dijo la muestra y nada más: el promedio de los $n$ hogares sorteados. Pero el marco de Valle Claro sabe más que eso. El censo anotó el número de personas de **cada uno** de los $9\,838$ hogares, así que el total de personas, $X=20\,893$, no es una estimación: es un dato. Si la muestra trae más personas de las que le tocaban, es muy probable que también haya traído más gasto, y una buena estimación debería restar esa parte. Este capítulo convierte la intuición en dos estimadores, el de **razón** y el de **regresión**, demuestra cuánto valen y cuándo conviene usarlos. Del [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html) se usa la varianza de la media y el estimador del total; del [cap. 3](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html), los estratos y la asignación proporcional.

**Observación 4.1** (La encuesta de Valle Claro). Como en el [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html), la oficina de estadística de Valle Claro, una ciudad ficticia, mide el ingreso, el gasto y el acceso a internet de los $N=9\,838$ hogares de su marco. Para este capítulo importan dos variables: el **gasto mensual** del hogar $y$, que se mide en la encuesta (media $\bar Y=1\,049{,}30$ pesos, desviación $S_y=569{,}29$), y el **número de personas** $x$, que ya está en el registro del censo (total $X=20\,893$ personas, media $\bar X=2{,}124$, desviación $S_x=1{,}509$). El ingreso es la tercera variable: se mide en la encuesta, y cuando haga de auxiliar se supone conocido para todo el marco por un registro (una declaración de impuestos anterior, por ejemplo), como se hizo en el [cap. 3](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html) con Dalenius y Hodges. Todo es ficticio, y las cifras salen de la misma población que usan los laboratorios.

*Diagrama: **Directo e indirecto.** A la izquierda, el estimador directo (*direct estimator*, solo usa lo medido en la muestra) del total del gasto: una muestra de 400 hogares y $\hat Y=N\bar y$ ($9\,985\,570$ con la muestra de semilla 2026). A la derecha, el indirecto (*indirect estimator*, usa además un dato conocido de toda la población): se mide también el número de personas, se calcula la razón gasto por persona de la muestra y se multiplica por el total conocido $X$ ($10\,331\,983$); el verdadero es $10\,323\,050$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-1))

## Estimadores directos e indirectos

> **Imagínalo así.** Un panadero quiere saber cuántos panes vendió en total la cadena en el mes, y solo tiene los registros de $30$ de las $300$ tiendas. Lo directo es promediar las $30$ y multiplicar por $300$. Pero él sabe, de la nómina, cuántos empleados trabajan en cada tienda, y también el total de empleados de toda la cadena. Si las $30$ tiendas del registro tenían muchos más empleados que el promedio, es probable que vendieran de más, y conviene **corregir hacia abajo**. Lo que corrige es ese dato de apoyo: algo que se conoce de toda la cadena y que se parece a lo que se quiere medir.

Un estimador es **directo** si solo usa la variable de interés medida en la muestra, como $\bar y$ o $N\bar y$. Es **indirecto** si además usa una **variable auxiliar** (*auxiliary variable*) $x$ de la que se conoce el total $X$ (o la media $\bar X=X/N$) en toda la población. Hay que distinguir la variable auxiliar de la variable de interés: la primera se mide en cada unidad de la muestra, **y también** se conoce en toda la población por otra fuente (el censo, un registro administrativo, una encuesta anterior); la segunda es lo que se quiere estimar. Los parámetros son los de siempre, la media $\bar Y$ y el total $Y$, y la información extra los hace más precisos. Los dos estimadores de este capítulo comparten la idea de la figura: se parte de la media de la muestra $\bar y$ y se **corrige por lo que $\bar x$ se desvió de $\bar X$**. Cuánto se corrige es lo que los distingue.

Se usa la notación de siempre, con las medias, las varianzas y la covarianza de la población: $\bar Y$ y $\bar X$; $S_y^2$ y $S_x^2$; $S_{xy}=\frac1{N-1}\sum_{i=1}^N(x_i-\bar X)(y_i-\bar Y)$; la correlación $\rho=S_{xy}/(S_xS_y)$ y los coeficientes de variación (*coefficient of variation*, la desviación entre la media) $C_y=S_y/\bar Y$ y $C_x=S_x/\bar X$. En la muestra, $\bar y$, $\bar x$, $s_y^2$, $s_x^2$, $s_{xy}$. Todo estimador de este capítulo se evalúa bajo muestreo aleatorio simple, salvo en la última sección.

## El estimador de razón en el muestreo aleatorio simple: sesgo y varianza aproximada

La razón de la población es $R=Y/X=\bar Y/\bar X$: en Valle Claro, $R=1\,049{,}30/2{,}124=494{,}09$ pesos por persona. Se estima con la razón de la muestra, $\hat R=\bar y/\bar x$, y se aprovecha que $X$ se conoce:

$$
\hat Y_R=\hat R\,X=\frac{\bar y}{\bar x}\,X,\qquad \bar y_R=\hat R\,\bar X=\bar y\,\frac{\bar X}{\bar x}.\tag{4.1}
$$

La segunda forma es la que enseña la corrección: la media de la muestra se multiplica por $\bar X/\bar x$, que es menor que $1$ si la muestra trajo más personas de las que le correspondían.

*Diagrama: **El estimador de razón, paso a paso.** Se sortean $n$ hogares, se mide el gasto $y_i$ y las personas $x_i$ de cada uno, se promedian ambos, se calcula la razón $\hat R=\bar y/\bar x$ y se multiplica por el total conocido $X$. A la derecha, la muestra de 400 hogares de semilla 2026 y el error estándar de los tres estimadores con muestras de ese tamaño.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-2))

El estimador de razón supone una proporcionalidad: que el gasto $y$ es, grosso modo, $R\,x$, una recta **por el origen**. Mientras esa suposición valga, el estimador es mejor que la media simple. Dos preguntas se contestan con una demostración: ¿cuánto sesgo tiene?, ¿cuánta varianza?

*Diagrama: **Gasto contra personas.** Una muestra de 300 hogares de Valle Claro. La nube sube con las personas ($\rho=0{,}8493$). La recta de la razón pasa por el origen con pendiente $R=494{,}09$; la de regresión tiene pendiente $B=320{,}3$ y ordenada $369$. Las dos pasan por el punto de las medias $(\bar X,\bar Y)=(2{,}12;\ 1\,049)$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-3))

La razón $\hat R$ es un cociente de dos variables aleatorias, así que no es lineal en la muestra y su esperanza **no** es $R$. Para estudiarla se **linealiza**: se escribe como una suma de una parte lineal y un resto de orden menor. Se define el residuo de cada hogar respecto a la recta por el origen, $d_i=y_i-Rx_i$. En toda la población $\sum_{i=1}^Nd_i=Y-RX=0$, y la media de los $d$ en la muestra es $\bar d=\bar y-R\bar x$. Entonces

$$
\hat R-R=\frac{\bar y-R\bar x}{\bar x}=\frac{\bar d}{\bar x}.\tag{4.2}
$$

**Teorema 4.2** (sesgo y varianza aproximada de la razón). Con muestreo aleatorio simple de tamaño $n$, la linealización de primer orden $\hat R-R\approx\bar d/\bar X$ da

$$
\operatorname{Var}(\hat R)\approx\frac{1-f}{n\,\bar X^2}\,S_d^2,\qquad S_d^2=\frac1{N-1}\sum_{i=1}^N(y_i-Rx_i)^2=S_y^2+R^2S_x^2-2R\,S_{xy}.\tag{4.3}
$$

La varianza del estimador de la media $\bar y_R=\hat R\bar X$ es $(1-f)S_d^2/n$, y la del total, $N^2(1-f)S_d^2/n$. El sesgo es de orden $1/n$:

$$
E(\hat R)-R\approx\frac{1-f}{n\,\bar X^2}\bigl(R\,S_x^2-S_{xy}\bigr).\tag{4.4}
$$

Un estimador de la varianza cambia $S_d^2$ por $s_d^2=\frac1{n-1}\sum_i(y_i-\hat Rx_i-\bar d)^2=s_y^2+\hat R^2s_x^2-2\hat Rs_{xy}$.

**Demostración · [Teorema 4.2](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#mue04-razon-aprox).** Se escribe $\bar x=\bar X(1+\delta)$ con $\delta=(\bar x-\bar X)/\bar X$, que es pequeño cuando $n$ es grande: $E(\delta)=0$ y $\operatorname{Var}(\delta)=(1-f)C_x^2/n$. Por [(4.2)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-lineal), $\hat R-R=\bar d\,(1-\delta+\delta^2-\cdots)/\bar X$. Como $\bar d$ y $\delta$ son ambos de orden $1/\sqrt n$, el primer término $\bar d/\bar X$ es de orden $1/\sqrt n$ y el resto, de orden $1/n$ o menos. **Varianza.** Al quedarse con el primer término, $\operatorname{Var}(\hat R)\approx\operatorname{Var}(\bar d)/\bar X^2$. Los $d_i$ son una variable más de la población, con media cero, así que $\bar d$ es la media de una muestra aleatoria simple de $d_i$ y, por el [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html), $\operatorname{Var}(\bar d)=(1-f)S_d^2/n$. Al desarrollar el cuadrado, $S_d^2=S_y^2+R^2S_x^2-2RS_{xy}$, que da [(4.3)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-var). **Sesgo.** Se toma esperanza: $E(\bar d)=0$, y el siguiente término es $-E(\bar d\,\delta)/\bar X=-\operatorname{Cov}(\bar d,\bar x)/\bar X^2$, con $E(\delta^2\bar d)$ de orden $n^{-3/2}$ y despreciable. La covarianza de dos medias muestrales es $\operatorname{Cov}(\bar d,\bar x)=(1-f)S_{dx}/n$ con $S_{dx}=S_{xy}-RS_x^2$. Al juntar, $E(\hat R-R)\approx-(1-f)(S_{xy}-RS_x^2)/(n\bar X^2)$, que es [(4.4)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-sesgo). Para la media $\bar y_R=\hat R\bar X$ basta multiplicar por $\bar X$, y para el total por $X$. $\blacksquare$

∎

Hay una forma exacta de ver cuánto pesa el sesgo. Como $\hat R\,\bar x=\bar y$, tomando esperanza, $E(\hat R\bar x)=\bar Y=R\bar X$, y por la definición de covarianza $\operatorname{Cov}(\hat R,\bar x)=R\bar X-E(\hat R)\bar X$. De ahí:

$$
E(\hat R)-R=-\frac{\operatorname{Cov}(\hat R,\bar x)}{\bar X},\qquad \frac{|E(\hat R)-R|}{\sqrt{\operatorname{Var}(\hat R)}}\le\frac{\sqrt{\operatorname{Var}(\bar x)}}{\bar X}=C_x\sqrt{\frac{1-f}{n}},\tag{4.5}
$$

donde la desigualdad es la de Cauchy-Schwarz para la covarianza. **El cociente entre el sesgo y el error estándar de la razón no pasa de $C_x\sqrt{(1-f)/n}$**, una cantidad que baja como $1/\sqrt n$. En Valle Claro, con $C_x=0{,}7107$ y $n=400$, la cota es $0{,}035$: el sesgo es a lo sumo $3{,}5\,\%$ del error estándar. Una regla práctica: si $C_x\sqrt{(1-f)/n}$ es menor que $0{,}1$ (aquí, con $n$ mayor que $50$), el sesgo no cuenta frente al error.

*Diagrama: **La linealización.** A la izquierda, 30 hogares con la recta $y=Rx$: los segmentos verticales son los residuos $d_i=y_i-Rx_i$. A la derecha, de dónde sale $S_d^2=159\,141$: $S_y^2=324\,088$ más $R^2S_x^2=556\,163$ menos $2RS_{xy}=721\,110$. La varianza de la razón es $0{,}491$ veces la de la media simple, porque los residuos varían menos que el gasto.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-4))

**Con Valle Claro.** Con $n=400$ hogares, [(4.3)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-var) da un error estándar de **19,54** pesos para el gasto medio con la razón ($192\,201$ para el total), contra **27,88** ($274\,280$) del aleatorio simple: $S_d^2=159\,141$ contra $S_y^2=324\,088$, o sea una varianza de $0{,}491$ veces la de la media simple. El sesgo de [(4.4)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-sesgo) vale $0{,}45$ pesos en la media ($4\,399$ en el total), el $2{,}3\,\%$ del error estándar: nada. Con muestras pequeñas el sesgo sí se nota. Con $n=10$ el sesgo de $\hat R$ es de $8{,}77$ pesos por persona, el $15\,\%$ de su error estándar ($59{,}37$); a $n=320$ baja a $0{,}27$, el $2{,}6\,\%$. Se ve en el laboratorio.

## Cuándo la razón le gana a la media simple

La razón no siempre gana. Compara [(4.3)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-var) con la varianza de la media simple, $(1-f)S_y^2/n$: la diferencia es el término $R^2S_x^2-2RS_{xy}$. Cuándo es negativo es una condición sobre la correlación.

**Teorema 4.3** (cuándo la razón le gana a la media simple). En muestreo aleatorio simple, la varianza aproximada de [(4.3)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-var) es menor que la de la media simple $(1-f)S_y^2/n$ si y solo si

$$
\rho>\frac{C_x}{2\,C_y}.\tag{4.6}
$$

La varianza relativa de la razón respecto a la de la media simple es $1+k^2-2k\rho$, con $k=C_x/C_y$.

**Demostración · [Teorema 4.3](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#mue04-umbral).** Dividiendo $S_d^2=S_y^2+R^2S_x^2-2RS_{xy}$ por $S_y^2$ y usando $S_{xy}=\rho S_xS_y$: $S_d^2/S_y^2=1+R^2S_x^2/S_y^2-2R\rho S_x/S_y$. Como $R=\bar Y/\bar X$, $RS_x/S_y=(\bar YS_x)/(\bar XS_y)=C_x/C_y=k$, así que $S_d^2/S_y^2=1+k^2-2k\rho$. Es menor que $1$ si y solo si $k^2<2k\rho$, es decir $\rho>k/2=C_x/(2C_y)$ (con $k>0$). $\blacksquare$

∎

Dos consecuencias. **La correlación tiene que ser positiva y no tan pequeña**: no basta que $x$ y $y$ se parezcan un poco. Y el umbral $C_x/(2C_y)$ es chico cuando $x$ varía menos que $y$ en términos relativos ($C_x<C_y$), y puede pasar de $1$ si $x$ varía mucho más que $y$, caso en que la razón nunca gana. Se dice a veces que la razón gana cuando $\rho>1/2$, y eso es verdad solo si $C_x=C_y$.

*Diagrama: **El umbral.** La varianza relativa de la razón, $1+k^2-2k\rho$, contra $\rho$ en tres casos de Valle Claro, con la de la regresión, $1-\rho^2$, en punteado. La razón cruza la línea del $1$ en $\rho=C_x/(2C_y)$: gasto con personas ($\rho=0{,}849$, umbral $0{,}655$, gana); gasto con ingreso ($0{,}643$ contra $0{,}557$, gana poco); ingreso con personas ($0{,}223$ contra $0{,}589$, pierde).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-5))

> **Laboratorio interactivo: Mueve la correlación entre gasto e ingreso (o personas) y mira cuándo el estimador de razón supera a la media simple**
>
> El gasto sintético de este laboratorio tiene la media y la desviación del gasto real de Valle Claro y la correlación que elijas con la variable auxiliar. Arriba se dibujan las varianzas relativas de la razón y de la regresión contra $\rho$, con el umbral $C_x/(2C_y)$ marcado; en el medio, una muestra con las dos rectas; abajo, 2 000 estimaciones de cada estimador. El botón «correlación real» pone el valor de Valle Claro. ¿A partir de qué $\rho$ la razón le gana a la media simple si la auxiliar es el ingreso? ¿Y si es el número de personas? ¿Qué pasa con la regresión cuando $\rho$ es pequeña?
>
> El gasto sintético de este laboratorio conserva la media y la desviación del gasto real de Valle Claro y toma la correlación que elijas con la variable auxiliar (se mezcla la parte del gasto que explica la variable con el resto). Arriba, las varianzas exactas relativas a la de la media simple: la razón gana mientras su curva esté bajo 1, es decir, para ρ mayor que C_x/(2C_y). En el medio, una muestra. Abajo, 2 000 muestras de cada estimador.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-lab-1

**Con Valle Claro.** El gasto con el número de personas tiene $\rho=0{,}8493$ y umbral $0{,}6550$: la razón gana, con $0{,}491$ de varianza. El gasto con el **ingreso** tiene $\rho=0{,}6431$ y umbral $0{,}5565$: gana, pero poco ($0{,}807$; error estándar del total $246\,410$ contra $274\,280$). Y el **ingreso con las personas**, que correlacionan poco ($\rho=0{,}2225$) y tienen umbral $0{,}5885$, **pierde**: la razón tiene $1{,}862$ veces la varianza de la media simple (error estándar del total $592\,964$ contra $434\,587$). Que dos variables se muevan juntas no basta: hace falta pasar el umbral. La regresión, que se ve en la figura siguiente, no tiene ese problema.

## El estimador de regresión lineal en el muestreo aleatorio simple

La razón fuerza a la recta a pasar por el origen y a tener pendiente $R=\bar y/\bar x$ **de la muestra**. Pero hay poblaciones donde la relación es lineal sin pasar por el origen (en Valle Claro, la recta del gasto contra personas corta el eje en $369$ pesos). El estimador de **regresión** deja que la pendiente sea otra: se corrige $\bar y$ por lo que $\bar x$ se desvió de $\bar X$, con un coeficiente $b$:

$$
\bar y_{lr}=\bar y+b\,(\bar X-\bar x).\tag{4.7}
$$

Con $b$ fijado de antemano, $\bar y_{lr}$ es insesgado para $\bar Y$: $E(\bar y_{lr})=\bar Y+b(\bar X-\bar X)=\bar Y$. La pregunta es qué $b$ da la menor varianza.

**Teorema 4.4** (el estimador de regresión y su varianza). Con $b=b_0$ fijo, $\operatorname{Var}(\bar y_{lr})=\frac{1-f}n\bigl(S_y^2+b_0^2S_x^2-2b_0S_{xy}\bigr)$, que es mínima en el **coeficiente de regresión de la población** $B=S_{xy}/S_x^2$, y vale entonces

$$
\operatorname{Var}(\bar y_{lr})=\frac{1-f}{n}\,S_y^2\,(1-\rho^2).\tag{4.8}
$$

Si $b$ se estima con la muestra, $\hat b=s_{xy}/s_x^2$ (el de mínimos cuadrados), el estimador $\bar y_{lr}=\bar y+\hat b(\bar X-\bar x)$ tiene, para $n$ grande, la misma varianza aproximada [(4.8)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-varreg) y un sesgo de orden $1/n$. Un estimador de ella es $\frac{1-f}{n(n-2)}\sum_i\bigl(y_i-\bar y-\hat b(x_i-\bar x)\bigr)^2$.

**Demostración · [Teorema 4.4](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#mue04-reg).** Con $b_0$ fijo, $\bar y-b_0\bar x$ es la media de la variable $y_i-b_0x_i$, así que $\operatorname{Var}(\bar y-b_0\bar x)=\frac{1-f}nS_{y-b_0x}^2=\frac{1-f}n(S_y^2+b_0^2S_x^2-2b_0S_{xy})$, y $\bar y_{lr}=(\bar y-b_0\bar x)+b_0\bar X$ difiere de eso en una constante. El factor entre paréntesis es un polinomio de segundo grado en $b_0$, con mínimo donde la derivada $2b_0S_x^2-2S_{xy}$ se anula: $b_0=S_{xy}/S_x^2=B$; en el mínimo vale $S_y^2-S_{xy}^2/S_x^2=S_y^2(1-\rho^2)$. Para $\hat b$ aleatoria, $\bar y+\hat b(\bar X-\bar x)-[\bar y+B(\bar X-\bar x)]=(\hat b-B)(\bar X-\bar x)$, el producto de dos cantidades de orden $1/\sqrt n$, es decir de orden $1/n$: es despreciable frente al término de orden $1/\sqrt n$, y por eso la varianza aproximada es la misma. Su esperanza no es cero (por eso el sesgo, de orden $1/n$), pero no crece con el error estándar. $\blacksquare$

∎

Esta fórmula resume el capítulo. La **razón** es la regresión con $b_0=R$, o sea una recta por el origen; como $B$ minimiza la varianza, **la regresión nunca es peor que la razón ni que la media simple** (que es la regresión con $b_0=0$). Y la ganancia es de tamaño $\rho^2$: con $\rho=0{,}85$, la varianza baja a $1-\rho^2=0{,}28$ de la de la media simple, sin condición de umbral. La razón solo iguala a la regresión cuando la recta de la población pasa por el origen (si $y_i=Rx_i$, la varianza de ambas es cero).

> **Laboratorio interactivo: Razón contra regresión: aleja la recta del origen y mira cuál estimador sigue siendo bueno**
>
> La población es sintética: el gasto es $a+bx$ más un ruido con desviación 250, con la $x$ verdadera de cada hogar de Valle Claro, que eliges: el número de personas ($b=320$ pesos por persona) o el ingreso ($b=0{,}40$ pesos de gasto por peso de ingreso). El control «ordenada $a$» sube o baja la recta sin cambiar su pendiente. Al lado se dibuja la nube de 300 hogares con la recta de la razón (por el origen) y la de regresión (con ordenada), y los histogramas de 2 000 estimaciones de la media con los tres estimadores. ¿Qué pasa con $a=0$? ¿Y con $a=1\,500$? ¿Cuál estimador se arruina y cuál no?
>
> La población es sintética: y = a + b · x + ruido (desviación 250), con la x real de Valle Claro: las personas del hogar (b = 320 pesos por persona) o su ingreso (b = 0,40 pesos de gasto por peso de ingreso). La razón supone que la recta pasa por el origen (y ∝ x); la regresión estima su propia ordenada. Al alejar la recta del origen, la razón se vuelve peor que la media simple mientras la regresión sigue estimando la recta verdadera.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-lab-3

*Diagrama: **El estimador de regresión.** Se ajusta con la muestra la pendiente $\hat b=s_{xy}/s_x^2$ y se corrige la media $\bar y$ por lo que $\bar x$ se desvió de $\bar X$. A la derecha, la corrección de la muestra de semilla 2026: $(\bar x,\bar y)=(2{,}05;\ 1\,015)$, con $\bar X=2{,}124$ conocido, da $\bar y_{lr}=1\,036{,}5$ contra $1\,049{,}3$ verdadero (el aleatorio simple daba $1\,015{,}0$).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-6))

**Con Valle Claro.** Con $n=400$, el error estándar de la regresión para el gasto medio es **14,72** pesos ($144\,815$ el del total), contra $19{,}54$ de la razón y $27{,}88$ del aleatorio simple: $0{,}279$ de la varianza, que es $1-\rho^2$ con $\rho=0{,}8493$. Con el ingreso como auxiliar, la regresión da $210\,029$ (contra $246\,410$ de la razón), y con las personas como auxiliar del ingreso, **$423\,695$**, un poco mejor que el $434\,587$ del simple, cuando la razón empeoraba a $592\,964$: la regresión usa la información auxiliar solo si sirve, y si no sirve, $\hat b$ se acerca a $0$ y se parece a la media simple. En la muestra de semilla 2026, $\hat b=301{,}5$, $\bar x=2{,}05$ (menos que $\bar X=2{,}124$) y la media corregida sube de $1\,015{,}0$ a $1\,036{,}5$, más cerca del valor verdadero $1\,049{,}3$.

*Diagrama: **Tres variables auxiliares, tres estimadores.** Error estándar del total con $n=400$ y muestreo aleatorio simple: gasto con personas ($274\,280$; $192\,201$; $144\,815$), gasto con ingreso ($274\,280$; $246\,410$; $210\,029$) e ingreso con personas ($434\,587$; $592\,964$; $423\,695$). La razón es peor que la media simple en el último caso; la regresión nunca lo es.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-7))

Entonces, ¿para qué usar la razón? Porque necesita menos: no estima ninguna pendiente, es un número con un significado inmediato (pesos por persona, rendimiento por hectárea) y funciona bien en muestras pequeñas con una relación casi proporcional, que es lo habitual cuando $x$ y $y$ miden «tamaño». Y es un caso particular de una idea más general, la de las **variables de control** (*control variates*) de las simulaciones: restar a una estimación una cantidad cuya esperanza se conoce (aquí, $b(\bar x-\bar X)$), con el coeficiente que minimiza la varianza (véase [Reducción de varianza](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html) en el curso de simulación).

## Razón y regresión en el muestreo estratificado: separados y combinados

Con el diseño estratificado del [cap. 3](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html), hay dos maneras de aplicar la razón. En la **separada** (*separate ratio estimator*, RS) se estima una razón en cada estrato, $\hat R_h=\bar y_h/\bar x_h$, y se combinan los resultados con las medias conocidas de cada estrato; en la **combinada** (*combined ratio estimator*, RC) se estima una sola razón con las medias estratificadas:

$$
\bar y_{RS}=\sum_{h=1}^LW_h\,\frac{\bar y_h}{\bar x_h}\,\bar X_h,\qquad
\bar y_{RC}=\frac{\bar y_{st}}{\bar x_{st}}\,\bar X,\quad \bar y_{st}=\sum_hW_h\bar y_h,\ \ \bar x_{st}=\sum_hW_h\bar x_h .\tag{4.9}
$$

(Son estimadores de la media; los del total son $N\bar y_{RS}$ y $N\bar y_{RC}$.) Con la separada hace falta conocer $\bar X_h$ en cada estrato; con la combinada solo hace falta $\bar X$ de toda la población. Las varianzas aproximadas, por la misma linealización, son

$$
\operatorname{Var}(\bar y_{RS})\approx\sum_hW_h^2\frac{1-f_h}{n_h}\,q_h(R_h),\qquad
\operatorname{Var}(\bar y_{RC})\approx\sum_hW_h^2\frac{1-f_h}{n_h}\,q_h(R),\tag{4.10}
$$

con $q_h(r)=S_{yh}^2+r^2S_{xh}^2-2rS_{xyh}$, $R_h=\bar Y_h/\bar X_h$ en cada estrato y $R=\bar Y/\bar X$ la razón de toda la población.

**Proposición 4.5** (separada contra combinada). La diferencia de las varianzas aproximadas de [(4.10)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-vsepcomb) es

$$
\operatorname{Var}(\bar y_{RC})-\operatorname{Var}(\bar y_{RS})\approx\sum_hW_h^2\frac{1-f_h}{n_h}\,S_{xh}^2\Bigl[(R-B_h)^2-(R_h-B_h)^2\Bigr],\qquad B_h=\frac{S_{xyh}}{S_{xh}^2}.\tag{4.11}
$$

Si las rectas por el origen de los estratos tienen pendientes $R_h$ muy distintas, la separada gana en varianza. Pero su sesgo es la suma de los $L$ sesgos de cada razón, de orden $\sum_hW_h/n_h$: no baja si se agregan estratos con pocos hogares cada uno, mientras que el de la combinada es de orden $1/n$.

**Demostración · [Proposición 4.5](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#mue04-sepcomb).** Cada $q_h$ es un polinomio de segundo grado en $r$ con mínimo en $B_h$ (el mismo argumento que en [Teorema 4.4](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#mue04-reg)), así que $q_h(r)=q_h(B_h)+S_{xh}^2(r-B_h)^2$. Al restar $q_h(R_h)$ de $q_h(R)$ queda $S_{xh}^2[(R-B_h)^2-(R_h-B_h)^2]$, y se suma con los pesos de [(4.10)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-vsepcomb). Para el sesgo, la razón separada es una razón dentro de cada estrato, con sesgo $\approx(1-f_h)(R_hS_{xh}^2-S_{xyh})/(n_h\bar X_h^2)$ por [Teorema 4.2](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#mue04-razon-aprox), y el estimador pondera esos sesgos con $W_h\bar X_h$; si cada estrato tiene pocos hogares, cada razón tiene un sesgo grande y los sesgos tienden a **sumarse con el mismo signo** (el de $R_hS_{xh}^2-S_{xyh}$) y no se compensan. La combinada, en cambio, es una sola razón de medias estratificadas, con sesgo del orden de la varianza de $\bar x_{st}$, que sí baja con $n$. $\blacksquare$

∎

*Diagrama: **Separada y combinada.** A la izquierda, una razón por estrato y se suman; a la derecha, una sola razón con las medias estratificadas. Abajo, Valle Claro con 20 estratos (las columnas de manzanas) y asignación proporcional: con 2 hogares por estrato la separada tiene un sesgo de $90{,}1$ pesos en el gasto medio, **mayor que su error estándar** ($70{,}1$), y la combinada, $4{,}1$. Con 20 hogares por estrato, $9{,}0$ y $0{,}3$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-8))

> **Laboratorio interactivo: Separado contra combinado: cambia el tamaño de muestra por estrato y mira cuál acumula más sesgo**
>
> Elige los estratos (las 20 columnas de manzanas o los 4 barrios), la variable auxiliar y el tamaño total $n$ (con al menos 2 hogares por estrato). El laboratorio sortea 4 000 muestras estratificadas con asignación proporcional y calcula en cada una la razón separada y la combinada del gasto medio, con histogramas, sesgo (con su error de simulación), desviación y raíz del error cuadrático medio (*mean squared error*, el sesgo al cuadrado más la varianza) de cada una. ¿Con cuántos hogares por estrato el sesgo de la separada pasa a ser más grande que su error estándar? ¿Y qué pasa con los barrios, que son pocos estratos grandes?
>
> Cada muestra reparte los n hogares en proporción al tamaño de cada estrato (al menos 2 por estrato) y estima el gasto medio con dos estimadores. El **separado** hace una razón en cada estrato, ȳ_h/x̄_h, y las combina: Σ W_h (ȳ_h/x̄_h) X̄_h. El **combinado** hace una sola razón con las medias estratificadas: (Σ W_hȳ_h)/(Σ W_hx̄_h) · X̄. Con pocos hogares por estrato, el separado acumula el sesgo de cada razón.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-lab-2

**Con Valle Claro.** Con los 4 barrios y $n=400$, las dos razones casi no se distinguen: error estándar del total $185\,473$ la separada y $182\,581$ la combinada (contra $192\,201$ de la razón sin estratos): los barrios apenas ayudan al gasto. Con 20 columnas como estratos, el número de hogares por estrato manda: con $n=400$ ($20$ por estrato) los errores estándar son $185\,013$ y $182\,285$; con $n=100$ ($5$ por estrato), $375\,861$ y $370\,320$, y con $n\approx40$ (2 por estrato) la separada tiene un sesgo de $90{,}1$ pesos contra $4{,}1$ de la combinada y una raíz del error cuadrático medio de $114{,}2$ contra $60{,}5$. Conviene la **separada** solo si cada estrato tiene muchos hogares (al menos unos $20$) y las razones $R_h$ son realmente distintas; en cualquier otro caso, la **combinada**. Con la regresión pasa lo mismo: la regresión separada ajusta una pendiente en cada estrato (y necesita muchos hogares en cada uno), la combinada ajusta una sola con los datos de todos.

## Ventajas y desventajas de cada estimador indirecto

*Diagrama: **El sesgo baja más rápido que el error.** Sesgo y error estándar de la razón estimada del gasto por persona, en porcentaje de la razón verdadera ($494{,}09$), con muestras de 5 a 320 hogares. El sesgo cae como $1/n$ (de $3{,}6\,\%$ a $0{,}05\,\%$) y el error estándar como $1/\sqrt n$ (de $19\,\%$ a $2{,}1\,\%$); el cociente sesgo sobre error baja de $0{,}21$ a $0{,}026$. Los puntos son 20 000 muestras simuladas por tamaño.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-9))

> **Laboratorio interactivo: El sesgo de la razón: simula con semilla fija muestras pequeñas y mira cómo el sesgo baja como $1/n$ y el error estándar como $1/\sqrt n$**
>
> Para cada tamaño $n=5,10,20,\dots,320$ se sortean 20 000 muestras aleatorias simples y se calcula la razón gasto por persona (o gasto por peso de ingreso). El laboratorio dibuja, en escalas logarítmicas, el sesgo de la fórmula [(4.4)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-sesgo) contra el observado, y el error estándar de [(4.3)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-var) contra la desviación observada; abajo, el cociente sesgo sobre error. ¿Qué pendiente tiene cada recta? ¿Con qué $n$ el sesgo es menos del $5\,\%$ del error estándar?
>
> Para cada n de 5 a 320 se sortean 20 000 muestras aleatorias simples de hogares y se calcula la razón R̂ = ȳ/x̄ del gasto por unidad de la variable auxiliar. Las dos gráficas están en porcentaje de la razón verdadera R: el sesgo baja como 1/n y el error estándar como 1/√n, de modo que el sesgo es cada vez menos importante frente al error.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-lab-4

**La razón.** Es sencilla, tiene un significado concreto, y con una relación casi proporcional gana a la media simple. Pero tiene un sesgo de orden $1/n$ (despreciable con $n$ grande, delicado con $n$ chico y más cuando hay estratos), exige $\rho>C_x/(2C_y)$ y supone que $y\approx Rx$: si la recta de la población no pasa cerca del origen, pierde. **La regresión.** Nunca es peor en varianza (aproximada), no exige condición, y admite varias variables auxiliares (regresión múltiple). Pero hay que estimar $\hat b$, lo que añade un sesgo de orden $1/n$, y es más delicada con muestras pequeñas (con $n=10$ puede salir $\hat b$ ajustada a un par de puntos, y si todos los hogares tienen las mismas personas, no existe). **Las dos** necesitan el total o la media de la auxiliar para toda la población, medidos sin error (un total desactualizado inyecta un sesgo que no baja con $n$), y son sensibles a unidades con valores extremos de $x$, que dominan $\bar X/\bar x$ y $\hat b$. **Ninguna** repara la no respuesta ni un marco malo (cap. 9). Y el error estándar de las fórmulas es aproximado, de primer orden: con $n$ pequeño hay que simular (como en el laboratorio) o remuestrear.

*Diagrama: **Resumen de los tres estimadores de la media.** Qué necesita cada uno, su sesgo, su varianza aproximada y cuándo conviene: la media simple no necesita nada; la razón y la regresión necesitan $\bar X$ de toda la población; la razón conviene si la relación es casi proporcional y $\rho>C_x/(2C_y)$; la regresión, siempre que haya relación lineal.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-10))

Los estimadores indirectos son la herramienta central del **muestreo doble** ([cap. 8](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html)), donde $\bar X$ no se conoce de un censo sino que se estima con una muestra grande y barata de la variable auxiliar, y de la **calibración** de pesos ([cap. 9](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html)), que generaliza la regresión a muchos totales conocidos a la vez.

### Práctica (en la terminal): Simula en NumPy gasto con personas en Valle Claro y compara media simple, razón y regresión en 5 000 muestras, con tamaños pequeños y grandes y con poblaciones sintéticas de correlación baja, media y alta

Vas a sacar 5 000 muestras con cada tamaño y comparar el sesgo y la raíz del error cuadrático medio de los tres estimadores. Trabaja en la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html), con el entorno activado (allí están `poblacion.py` y el entorno con NumPy, pandas y Matplotlib):

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. Guarda este programa como `razon_regresion.py` en la carpeta.

```
"""Estimadores de razón y de regresión en Valle Claro: sesgo, error y cuándo ganan a la media simple.
Uso: python razon_regresion.py   (en la carpeta muestreo, con el entorno activado; escribe razon_regresion.png)"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from poblacion import ciudad

df = pd.DataFrame(ciudad())
N = len(df)
rng = np.random.default_rng(2026)

def tres(y, x, idx, Xbar):
    """Media simple, razón y regresión de la media de y con la muestra idx y la media X conocida."""
    ym, xm = y[idx].mean(), x[idx].mean()
    vx = x[idx].var(ddof=1)
    b = np.cov(x[idx], y[idx])[0, 1] / vx if vx > 0 else 0.0   # si todos los hogares tienen las mismas personas no hay recta que ajustar
    return ym, ym / xm * Xbar, ym + b * (Xbar - xm)

def simula(y, x, n, repeticiones=5000):
    Xbar = x.mean()
    est = np.array([tres(y, x, rng.choice(N, n, replace=False), Xbar) for _ in range(repeticiones)])
    sesgo = est.mean(axis=0) - y.mean()
    ee = est.std(axis=0, ddof=1)
    return sesgo, ee, np.sqrt(sesgo**2 + ee**2)

def umbral(y, x):
    rho = np.corrcoef(x, y)[0, 1]
    return rho, (x.std(ddof=1) / x.mean()) / (2 * y.std(ddof=1) / y.mean())

y, x = df["gasto"].to_numpy(float), df["personas"].to_numpy(float)
rho, u = umbral(y, x)
print(f"Gasto con personas: rho = {rho:.4f}, umbral C_x/(2 C_y) = {u:.4f}, R = {y.mean() / x.mean():.2f}")

print("\nCiudad real, gasto con personas (5 000 muestras, media del gasto)")
print(f"{'n':>5} {'estimador':<14} {'sesgo':>8} {'EE':>8} {'raiz ECM':>9}")
for n in (10, 40, 400):
    s, e, r = simula(y, x, n)
    for nom, a, b, c in zip(("media simple", "razon", "regresion"), s, e, r):
        print(f"{n:>5} {nom:<14} {a:>8.2f} {b:>8.2f} {c:>9.2f}")

print("\nPoblaciones sinteticas con la misma media y desviacion del gasto, n = 100")
print(f"{'rho':>5} {'umbral':>7} {'EE media':>9} {'EE razon':>9} {'EE regr.':>9}")
zx = (x - x.mean()) / x.std(ddof=1)
ze = rng.standard_normal(N)
ze = (ze - ze.mean()) / ze.std(ddof=1)
ze -= (ze @ zx / (N - 1)) * zx            # sin correlacion con zx
ze /= ze.std(ddof=1)
res = {}
for r0 in (0.3, 0.6, 0.9):
    ys = y.mean() + y.std(ddof=1) * (r0 * zx + np.sqrt(1 - r0**2) * ze)
    s, e, _ = simula(ys, x, 100, 3000)
    res[r0] = e
    print(f"{r0:>5.1f} {umbral(ys, x)[1]:>7.3f} {e[0]:>9.2f} {e[1]:>9.2f} {e[2]:>9.2f}")

fig, ax = plt.subplots(figsize=(7, 4))
rs = list(res)
for j, (nom, c) in enumerate((("media simple", "gray"), ("razón", "tab:blue"), ("regresión", "tab:purple"))):
    ax.bar(np.arange(3) + 0.27 * (j - 1), [res[r][j] for r in rs], width=0.27, label=nom, color=c)
ax.set_xticks(range(3), [f"ρ = {r}" for r in rs])
ax.set_ylabel("error estándar de la media del gasto (n = 100)")
ax.legend()
fig.tight_layout()
fig.savefig("razon_regresion.png", dpi=130)
print("\nFigura guardada en razon_regresion.png")
```

2. Ejecútalo (tarda unos 15 segundos):

```
python razon_regresion.py
```

**Qué observar:** que con $n=400$ las desviaciones observadas, $27{,}97$; $19{,}76$ y $14{,}88$ (media simple, razón y regresión), se acercan a los errores estándar de la teoría, $27{,}88$; $19{,}54$ y $14{,}72$, y que el sesgo de la razón es pequeño ($0{,}51$ pesos, el $2{,}6\,\%$ de su error). Con $n=10$ el sesgo de la razón es de $19{,}03$ pesos, el $14\,\%$ de su error estándar de $131{,}94$, y por eso la **raíz del error cuadrático medio** ($133{,}31$) casi no se distingue de la desviación: el sesgo apenas suma al error aun siendo grande en términos relativos; la regresión queda en $104{,}58$ con un sesgo de $0{,}30$. En las poblaciones sintéticas con $n=100$, la razón pierde contra la media simple si $\rho=0{,}3$ ($79{,}07$ contra $57{,}04$) y pierde poco en $\rho=0{,}6$ ($61{,}95$ contra $56{,}06$), porque está justo bajo el umbral, $0{,}655$; con $\rho=0{,}9$ gana de lejos ($34{,}01$). La regresión nunca pierde: $54{,}91;\ 45{,}76$ y $24{,}84$. La figura de barras queda en `razon_regresion.png`.

> **En la práctica.** **Dónde se usan.** La razón es el estimador natural de los **rendimientos** (toneladas por hectárea, ventas por empleado, gasto por persona) y de las **razones de dos totales** (tasa de desempleo, precio medio): casi todas las encuestas oficiales las estiman con linealización o con réplicas, y los paquetes la traen lista: `survey::svyratio` en R, y el paquete `samplics` en Python. Las encuestas agrícolas estiman el rendimiento con el área sembrada conocida como auxiliar; las encuestas económicas, las ventas con el número de empleados del directorio; las de hogares, los totales con las proyecciones de población por edad y sexo, que son una regresión o una calibración con totales conocidos (el [cap. 9](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html) las retoma). La auditoría estima el error total en el valor de libros con una razón sobre el valor registrado, y la regresión se usa cuando el error no es proporcional al monto.

## Ejercicios

**Ejercicio 4.1** ★☆☆. De Valle Claro ($X=20\,893$ personas, $N=9\,838$ hogares) se sortearon $5$ hogares con gastos $800;\ 1\,200;\ 600;\ 1\,500;\ 900$ y personas $2;\ 3;\ 1;\ 4;\ 2$. Calcula el estimador directo y el de razón del total del gasto. ¿Cuál es mayor y por qué?

**Pista.** $\hat R=\bar y/\bar x$ y $\hat Y_R=\hat RX$; compara $\bar x$ con $\bar X=2{,}124$.

**Solución.** $\bar y=1\,000$ y $\bar x=2{,}4$. Directo: $N\bar y=9\,838\,000$. Razón: $\hat R=1\,000/2{,}4=416{,}67$ y $\hat Y_R=416{,}67\cdot20\,893=8\,705\,417$. La razón da menos porque la muestra trajo más personas por hogar ($2{,}4$) que la ciudad ($2{,}124$): el gasto de la muestra está inflado, y la razón lo corrige.

**Ejercicio 4.2** ★☆☆. Una población tiene $C_x=0{,}5$ y $C_y=0{,}4$, con $\rho=0{,}5$. ¿Le gana la razón a la media simple? ¿Cuántas veces la varianza?

**Pista.** Compara $\rho$ con $C_x/(2C_y)$ y calcula $1+k^2-2k\rho$ con $k=C_x/C_y$.

**Solución.** El umbral es $0{,}5/(2\cdot0{,}4)=0{,}625>0{,}5$: la razón **pierde**. Con $k=1{,}25$, $1+1{,}5625-1{,}25=1{,}3125$: tiene $31\,\%$ más varianza que la media simple. La regresión, en cambio, tendría $1-\rho^2=0{,}75$.

**Ejercicio 4.3** ★☆☆. Con la muestra del ejercicio 1, el coeficiente de regresión estimado es $\hat b=300$. Calcula $\bar y_{lr}$ para el gasto medio.

**Pista.** $\bar y_{lr}=\bar y+\hat b(\bar X-\bar x)$ con $\bar X=20\,893/9\,838$.

**Solución.** $\bar y_{lr}=1\,000+300\,(2{,}1237-2{,}4)=1\,000-82{,}9=917{,}1$ pesos: la regresión también corrige hacia abajo, y con la corrección de la razón ($\hat R\bar X=884{,}9$) queda en el mismo orden.

**Ejercicio 4.4** ★★☆. Con los datos de Valle Claro ($S_y^2=324\,088$, $S_d^2=159\,141$, $\rho=0{,}8493$, $\bar y$ con $f=100/9\,838$), calcula el error estándar del gasto medio con $n=100$ para la media simple, la razón y la regresión.

**Pista.** $\operatorname{Var}=(1-f)S^2/n$ con $S^2=S_y^2,\ S_d^2,\ S_y^2(1-\rho^2)$.

**Solución.** $1-f=0{,}98983$. Media simple: $0{,}98983\cdot324\,088/100=3\,207{,}9$, error estándar $56{,}64$. Razón: $0{,}98983\cdot159\,141/100=1\,575{,}2$, error $39{,}69$. Regresión: $3\,207{,}9\cdot0{,}2788=894{,}2$, error $29{,}90$. Cada error es unas $2$ veces el de $n=400$ ($27{,}88$; $19{,}54$; $14{,}72$), como corresponde a $1/\sqrt n$ con un cuarto de la muestra.

**Ejercicio 4.5** ★★☆. ¿Qué tamaño de muestra hace falta para estimar el gasto medio de Valle Claro con un error estándar de $10$ pesos, con la media simple, con la razón y con la regresión? Usa $n=n_0/(1+n_0/N)$ con $n_0=S^2/V$.

**Pista.** $V=100$; $S^2$ vale $324\,088$, $159\,141$ y $324\,088\cdot0{,}2788$.

**Solución.** Media simple: $n_0=3\,240{,}9$ y $n=3\,240{,}9/1{,}3294=2\,438$. Razón: $n_0=1\,591{,}4$ y $n=1\,370$. Regresión: $n_0=903{,}4$ y $n=827$. Con el mismo error, la razón ahorra unas $1\,070$ entrevistas y la regresión unas $1\,610$: poner a trabajar el censo cuesta menos que salir a campo.

**Ejercicio 4.6** ★★☆. Demuestra que, para cualquier muestra, $\operatorname{Cov}(\hat R,\bar x)=\bar X\,(R-E(\hat R))$ y concluye la cota [(4.5)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-cota). Aplícala con $C_x=0{,}71$, $n=20$ y $N=9\,838$.

**Pista.** $\hat R\bar x=\bar y$ y $E(\bar y)=R\bar X$.

**Solución.** $\operatorname{Cov}(\hat R,\bar x)=E(\hat R\bar x)-E(\hat R)E(\bar x)=E(\bar y)-E(\hat R)\bar X=R\bar X-E(\hat R)\bar X$. Luego $|\text{sesgo}|=|\operatorname{Cov}(\hat R,\bar x)|/\bar X\le\sigma_{\hat R}\sigma_{\bar x}/\bar X=\sigma_{\hat R}C_x\sqrt{(1-f)/n}$ por Cauchy-Schwarz. Con $n=20$: $0{,}71\sqrt{0{,}998/20}=0{,}16$: el sesgo puede ser hasta el $16\,\%$ del error estándar. (La simulación de Valle Claro, con $n=20$, da $0{,}10$.)

**Ejercicio 4.7** ★★★. Si la población cumple exactamente $y_i=a+bx_i$ con $a\ne0$, demuestra que la varianza aproximada de la razón vale $\frac{1-f}na^2C_x^2$ y que la de la regresión es cero. ¿Para qué $a$ pierde la razón contra la media simple, si $S_y=bS_x$?

**Pista.** Con $y=a+bx$, $R=a/\bar X+b$ y $d_i=a+(b-R)x_i=-\frac{a}{\bar X}(x_i-\bar X)$.

**Solución.** $R=\bar Y/\bar X=(a+b\bar X)/\bar X$, de modo que $b-R=-a/\bar X$ y $d_i=a-(a/\bar X)x_i=-(a/\bar X)(x_i-\bar X)$. Entonces $S_d^2=a^2S_x^2/\bar X^2=a^2C_x^2$ y la varianza es $\frac{1-f}na^2C_x^2$. En la regresión, $\rho=1$ y $1-\rho^2=0$. La media simple tiene varianza $\frac{1-f}nb^2S_x^2$; la razón pierde si $a^2C_x^2>b^2S_x^2$, es decir $a^2>b^2\bar X^2$ o $|a|>b\bar X$: cuando la ordenada pesa más que la parte proporcional de la media. (Es lo que se ve en el laboratorio de la recta alejada del origen.)

**Ejercicio 4.8** ★★★. Demuestra [(4.11)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-difsc) y usa el resultado para decidir cuándo la razón combinada gana a la separada en varianza aproximada. ¿Cómo cambia la conclusión si en todos los estratos la relación pasa por el origen ($B_h=R_h$)?

**Pista.** Completa el cuadrado en $q_h(r)$.

**Solución.** Con $q_h(r)=S_{yh}^2+r^2S_{xh}^2-2rS_{xyh}=S_{xh}^2(r-B_h)^2+S_{yh}^2(1-\rho_h^2)$ se obtiene la diferencia por estrato $S_{xh}^2[(R-B_h)^2-(R_h-B_h)^2]$, sumada con los pesos $W_h^2(1-f_h)/n_h$. La combinada gana si $|R-B_h|<|R_h-B_h|$ en los estratos que más pesan: si la razón común está más cerca de la recta del estrato que la propia razón del estrato (lo que ocurre cuando las rectas de los estratos tienen ordenada grande y las $R_h$ difieren poco entre sí). Si $B_h=R_h$ (rectas por el origen), $q_h(R_h)=q_h(B_h)$ es el mínimo, y la **separada gana siempre** en varianza, tanto más cuanto más difieran las $R_h$ entre sí; lo que cuesta es el sesgo.

## Con la IA

### Prompt para la IA: Revisa mi estimador con variable auxiliar

```
Te paso el marco con las variables que conozco de toda la población (con sus totales) y la variable que voy a medir en la muestra. Calcula para mi problema la correlación $\rho$, los coeficientes de variación $C_x$ y $C_y$ y el umbral $C_x/(2C_y)$, y dime, en este orden: si la razón le gana a la media simple, si la relación pasa cerca del origen, cuánto mejora la regresión, qué tan grande es el sesgo de la razón con mi $n$ (con la cota $C_x\sqrt{(1-f)/n}$), y si conviene el estimador separado o el combinado con mis estratos. Si algo no se puede calcular con lo que te di, dime qué dato falta y de dónde sacarlo.
```

## La idea clave

Si el total de una variable auxiliar $x$ se conoce en toda la población, la media de la muestra se corrige por lo que $\bar x$ se desvió de $\bar X$. La **razón** lo hace con $\hat R=\bar y/\bar x$ y tiene varianza aproximada $(1-f)S_d^2/n$, con $S_d^2=S_y^2+R^2S_x^2-2RS_{xy}$, y un sesgo de orden $1/n$ que no pasa de $C_x\sqrt{(1-f)/n}$ veces su error estándar; le gana a la media simple si y solo si $\rho>C_x/(2C_y)$. La **regresión** corrige con $\hat b$ y tiene varianza aproximada $(1-f)S_y^2(1-\rho^2)/n$: nunca es peor que la razón ni que la media simple. Con estratos, la razón separada tiene un sesgo que no baja con $n$ si los estratos son muchos y pequeños; la combinada, uno de orden $1/n$. En Valle Claro, con $n=400$, el error estándar del gasto medio baja de $27{,}88$ a $19{,}54$ (razón) y $14{,}72$ (regresión), con las personas como auxiliar; con las personas como auxiliar del ingreso, la razón empeora.

*Si se conoce una variable auxiliar en toda la población, se corrige la estimación por lo que la muestra se desvió en ella.*

## Pruébate

### Pruébate

- **¿Qué distingue una variable auxiliar de la variable de interés?**
  Respuesta: La auxiliar se mide en la muestra **y** se conoce su total en toda la población por otra fuente; la de interés solo se conoce en la muestra.
- **¿Por qué el estimador de razón tiene sesgo y el de la media simple no?**
  Respuesta: Porque $\hat R=\bar y/\bar x$ es un cociente de variables aleatorias y $E(\bar y/\bar x)\ne E(\bar y)/E(\bar x)$; el sesgo es de orden $1/n$.
- **¿Cuándo la razón le gana a la media simple?**
  Respuesta: Si y solo si $\rho>C_x/(2C_y)$.
- **¿Qué recta usa la razón y cuál la regresión?**
  Respuesta: La razón, una recta por el origen con pendiente $\bar y/\bar x$; la regresión, una recta con ordenada propia y pendiente $\hat b=s_{xy}/s_x^2$.
- **¿Por qué la regresión nunca es peor que la razón?**
  Respuesta: Porque la razón es la regresión con el coeficiente fijado en $R$, y el coeficiente $B$ de la regresión es el que minimiza la varianza.
- **¿Cuándo es preferible la razón combinada a la separada?**
  Respuesta: Cuando hay muchos estratos con pocos hogares (el sesgo de la separada se suma) o las razones de los estratos son parecidas.
- **¿Qué pasa con el sesgo y con el error estándar de la razón cuando $n$ se multiplica por $64$?**
  Respuesta: El sesgo baja unas $64$ veces y el error estándar, $8$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el estimador de razón de Hartley-Ross y cuándo es exactamente insesgado?
   Pista: busca «Hartley Ross unbiased ratio estimator».
2. ¿Cómo se corrige el sesgo de la razón con jackknife o con el estimador de Quenouille?
   Pista: busca «jackknife ratio estimator bias Quenouille».
3. ¿Cómo se estima una razón dentro de un grupo (la de los hogares de La Loma, por ejemplo) cuando el tamaño del grupo en la muestra es aleatorio?
   Pista: busca «ratio estimation domain subpopulation survey».
4. ¿Qué es el estimador asistido por un modelo (*model-assisted*) y qué pasa con la insesgadez si el modelo está mal?
   Pista: busca «model-assisted survey estimation».
5. ¿Cómo se estima la varianza de la razón con réplicas en lugar de la fórmula de linealización?
   Pista: busca «balanced repeated replication ratio estimator variance».

## Para saber más

### Para saber más

- [Ratio estimator](https://en.wikipedia.org/wiki/Ratio_estimator) · definición, sesgo y varianza aproximada, en inglés
- [Taylor expansions for the moments of functions of random variables](https://en.wikipedia.org/wiki/Taylor_expansions_for_the_moments_of_functions_of_random_variables) · el desarrollo de primer y segundo orden de la linealización, en inglés
- [Delta method](https://en.wikipedia.org/wiki/Delta_method) · la técnica general detrás de la varianza aproximada de la razón, en inglés
- [Control variates](https://en.wikipedia.org/wiki/Control_variates) · la misma idea en simulación, en inglés
- [survey: Analysis of Complex Survey Samples](https://cran.r-project.org/package=survey) · el paquete de R de Lumley con svyratio y la regresión con diseños complejos
- [samplics](https://samplics-org.github.io/samplics/) · el paquete de Python con estimadores de razón y de regresión para muestras complejas
