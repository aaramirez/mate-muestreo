---
titulo: "Muestreo sistemático"
curso: "Muestreo y control de calidad"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Muestreo sistemático

*Un sistemático de 410 hogares de Valle Claro, uno de cada 24 en el orden del registro, tiene un error estándar de $31{,}68$ pesos para el ingreso medio. Un aleatorio simple del mismo tamaño tiene $43{,}61$. Si el marco se ordena de menor a mayor ingreso, el sistemático baja a $6{,}67$: casi no se equivoca. En una calle de 240 casas con una esquina comercial cada diez, en cambio, el paso $k=10$ da un error de $461$ pesos contra $95$ del aleatorio simple, y el paso $k=7$ da $38$. Es el mismo procedimiento (un arranque al azar y luego uno de cada $k$) con resultados opuestos, y todo depende de cómo está ordenado el marco. Este capítulo muestra por qué: el sistemático es una muestra de un solo conglomerado (*cluster*), su varianza es la de elegir uno entre $k$ conjuntos posibles, y se calcula con la correlación entre las unidades de una misma muestra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html) exige una lista numerada y un generador de números aleatorios; el [cap. 3](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html) exige además armar los estratos. A veces nada de eso está a mano: el marco es un archivero, una fila de personas, la cinta de una línea de producción. Para esos casos hay un procedimiento más sencillo que cualquier sorteo: elegir un **arranque** al azar y, desde ahí, tomar una unidad de cada $k$. Es el **muestreo sistemático** (*systematic sampling*), y es probablemente el diseño más usado fuera de los libros, porque se puede hacer con una regla y la mano. Este capítulo muestra lo que se gana y lo que se arriesga, con las dos cosas demostradas.

**Observación 5.1** (La encuesta de Valle Claro). Seguimos con la encuesta de hogares de Valle Claro, una ciudad **ficticia** (como se dijo en el [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html)): $N=9\,838$ hogares en 200 manzanas y 4 barrios, ingreso medio $\bar Y=1\,493{,}82$ pesos y $S=902{,}01$. El marco es el registro de hogares del último censo, que viene **en su orden de captura**: primero los barrios (La Loma, Norte, Centro y Sur), dentro de cada uno las manzanas y dentro de cada manzana los hogares. Ese orden, que nadie diseñó para el muestreo, es el que el sistemático va a aprovechar. Para ver un caso extremo se usa también una calle de juguete de 240 casas, que se construye aparte y no es la ciudad.

*Diagrama: **Seleccionar un sistemático.** Cuatro pasos: tener el marco en un orden fijo, calcular el paso $k=\lfloor N/n\rfloor$ a partir del tamaño deseado, sortear el arranque $r$ entre 1 y $k$ y recorrer $r, r+k, r+2k,\dots$. Si $N$ no es múltiplo de $k$, el tamaño de la muestra es $\lfloor N/k\rfloor$ o ese número más uno, según el arranque. Abajo, Valle Claro: $k=24$, $r=21$ (semilla 2026) y 410 hogares.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-1))

## Descripción y selección

> **Imagínalo así.** Una inspectora revisa los reportes que llegan al buzón de una oficina. En lugar de sacar papeles al azar, cuenta hasta cinco y revisa uno, y sigue contando. Lo único que dejó al azar fue **con cuál empezó a contar**, y eso decide todo lo demás.

Sea un marco con $N$ unidades numeradas $1,\dots,N$ en un orden fijo. El **paso** (*sampling interval*) es un entero $k$, y el **arranque** (*random start*) $r$ se sortea con la misma probabilidad entre $1,\dots,k$. La muestra es

$$
s_r=\{r,\ r+k,\ r+2k,\ \dots\}\cap\{1,\dots,N\}.\tag{5.1}
$$

Para un tamaño deseado $n$ se toma $k=\lfloor N/n\rfloor$. En Valle Claro, con $n\approx400$, $k=\lfloor 9\,838/400\rfloor=24$, y con el arranque $r=21$ que sale de `default_rng(2026)` la muestra es la de los hogares 21, 45, 69, … hasta el 9 837.

Los $k$ arranques posibles definen $k$ muestras disjuntas que juntas cubren el marco: la clase de residuo $r$ módulo $k$. Esto es todo el diseño. Hay solo $k$ muestras posibles (24 en Valle Claro, contra los $\binom{9838}{410}$ del MAS, *simple random sampling*, o muestreo aleatorio simple), y la figura siguiente las muestra para un marco de juguete.

*Diagrama: **Las $k$ muestras posibles.** Un marco de 40 unidades con $k=5$: cada arranque $r=1,\dots,5$ da una muestra de 8 unidades repartidas por todo el marco, y las cinco muestras son disjuntas y cubren las 40 unidades. Elegir el arranque al azar es sortear una de esas cinco con probabilidad $1/5$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-2))

**Proposición 5.2** (probabilidades de inclusión del sistemático). Si $N=nk$, toda muestra tiene exactamente $n$ unidades, $\pi_i=1/k$ para todo $i$, y $\pi_{ij}=1/k$ si $i\equiv j \pmod k$ y $\pi_{ij}=0$ en otro caso.

**Demostración · [Proposición 5.2](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-inclusion).** La unidad $i$ está en la muestra si y solo si $r\equiv i\pmod k$, que ocurre con probabilidad $1/k$. Dos unidades están en la misma muestra si y solo si tienen el mismo residuo módulo $k$, y entonces están juntas con probabilidad $1/k$ (la de su arranque común); si tienen residuos distintos no pueden estar juntas jamás. Cada clase tiene $N/k=n$ unidades. $\blacksquare$

∎

El segundo resultado es el que más importa del capítulo: **$\pi_{ij}=0$ para casi todas las parejas**. El estimador de varianza de Horvitz-Thompson del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html) necesita $\pi_{ij}>0$ para todo par que pueda aparecer, y aquí no lo cumple: dos unidades de arranques distintos no pueden estar juntas. Esa es la raíz de que no se pueda estimar la varianza sin sesgo con una sola muestra, como se demuestra más abajo.

**Cuando $N$ no es múltiplo de $k$.** En Valle Claro, $9\,838=24\cdot409+22$: 22 arranques dan 410 hogares y 2 dan 409, así que el tamaño no es fijo. No es grave, pero cambia el estimador del total (se ve en la sección siguiente). Dos remedios clásicos: tomar un $k$ que divida a $N$, o el **sistemático circular** (*circular systematic sampling*), que sortea el arranque entre $1,\dots,N$ y da la vuelta al final del marco, lo que fija el tamaño en $n$.

**Dónde sirve.** Se aplica sin lista numerada completa (una fila, un archivero, un flujo de piezas) y con un solo número aleatorio. Reparte la muestra sobre todo el marco, de modo que si el orden tiene que ver con lo que se mide, funciona como un estratificado sin armar estratos:

*Diagrama: **Tres diseños sobre el mismo mapa.** Con unos 100 hogares: el aleatorio simple deja manzanas sin ningún hogar y zonas apretadas, el estratificado por barrio fija cuántos hogares hay en cada barrio, y el sistemático de paso 96 en el orden del registro recorre todo el mapa de forma pareja, porque el registro va barrio por barrio y manzana por manzana.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-3))

Las desventajas son dos. La primera es la **periodicidad**: si el marco tiene un ciclo cuyo período coincide con el paso, la muestra ve siempre la misma fase del ciclo (sección 4). La segunda es la **varianza**: como $\pi_{ij}=0$ para casi todos los pares, no hay un estimador insesgado de su varianza con una sola muestra (sección 3), y hay que aproximarla (sección 5).

> **Laboratorio interactivo: Todas las muestras sistemáticas: con N = 60 y k = 6, mira las seis muestras posibles, sus promedios y por qué la varianza es la de elegir un solo conglomerado**
>
> En una población de juguete de 60 unidades (no es la ciudad) muestras una a una las muestras sistemáticas posibles. Primero predices qué población (con tendencia, al azar o periódica) hará más variables los seis promedios y luego lo compruebas. Cuando están las $k$ muestras a la vista, la lectura da la varianza exacta, la del aleatorio simple y la comprobación con la fórmula de $\rho_w$ de [(5.5)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-varrho). ¿Con qué paso, entre los divisores de 60, el sistemático de la población con tendencia es mejor, y con cuál el de la periódica es peor?
>
> Una población de juguete de N = 60 unidades (no es Valle Claro), con k = 6: seis muestras posibles de n = 10, una por arranque. Muestra una por una y mira dónde caen sus promedios: elegir el arranque al azar es sortear **una** de esas seis muestras, como se sortea un conglomerado. La varianza del estimador es la de esos seis promedios alrededor de la media verdadera. Al terminar se ve que coincide con la fórmula con la correlación intramuestral ρ_w.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-lab-3

## Total, promedio y proporción: estimadores puntuales y por intervalos

Para un total $Y$, un promedio $\bar Y$ y una proporción $P$, los estimadores del sistemático son los de siempre con la información de la muestra $s_r$:

$$
\hat Y=k\sum_{i\in s_r}y_i,\qquad \hat{\bar Y}=\bar y=\frac1n\sum_{i\in s_r}y_i,\qquad \hat P=p=\frac1n\sum_{i\in s_r}y_i\ \ (y_i\in\{0,1\}).\tag{5.2}
$$

El primero es el de Horvitz-Thompson con $\pi_i=1/k$: pesa cada hogar por $k$, y por eso vale para cualquier $N$.

**Proposición 5.3** (insesgadez del sistemático). $\hat Y=k\sum_{s_r}y_i$ es insesgado para $Y$, aunque $N$ no sea múltiplo de $k$. Si $N=nk$, $\bar y$ es insesgado para $\bar Y$ y $p$ para $P$.

**Demostración · [Proposición 5.3](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-insesgado).** Las $k$ muestras son una partición del marco con $Y=\sum_{r=1}^k Y_r$, donde $Y_r=\sum_{i\in s_r}y_i$, y cada una sale con probabilidad $1/k$. Entonces $E(\hat Y)=\sum_r\frac1k\,kY_r=\sum_rY_r=Y$. Si $N=nk$ todas las muestras tienen $n$ unidades y $E(\bar y)=\sum_r\frac1k\frac{Y_r}{n}=\frac{Y}{nk}=\bar Y$. La proporción es el caso $y_i\in\{0,1\}$. $\blacksquare$

∎

Si $N$ no es múltiplo de $k$ el promedio muestral $\bar y=\hat Y/n_r$ tiene un sesgo de orden $1/N$ (es una razón con denominador aleatorio) y suele preferirse $\hat Y/N$ para la media; la diferencia es mínima con $n$ grande.

**Los intervalos.** El intervalo de confianza usual es $\bar y\pm z_{1-\alpha/2}\sqrt{\hat v}$, con $\hat v$ una estimación de la varianza. Dos precauciones. La primera: el error estándar hay que **estimarlo** (sección 5), y con una sola muestra cualquier estimador lo hace con sesgo. La segunda: $\bar y$ no tiene una distribución continua, sino que toma exactamente $k$ valores posibles, cada uno con probabilidad $1/k$; con $k=24$ la aproximación normal es una convención, no un teorema. Para verlo, los 24 promedios de Valle Claro:

*Diagrama: **Los 24 promedios posibles.** El ingreso medio de las 24 muestras sistemáticas de Valle Claro con $k=24$ en el orden del registro, junto a la media verdadera $1\,493{,}82$ y las bandas de $\pm1{,}96$ errores estándar: $62{,}1$ pesos para el sistemático (exacto) y $85{,}5$ para un aleatorio simple del mismo tamaño. El arranque sorteado, $r=21$, dio $1\,470{,}37$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-4))

**Ejemplo 5.4** (la muestra de 410 hogares). Con $r=21$: $n=410$, $\bar y=1\,470{,}37$ pesos, $s=917{,}07$, total estimado $k\sum y=14\,468\,400$ (el verdadero es $14\,696\,200$) y proporción con internet $p=0{,}5854$ (la verdadera es $0{,}5828$). Con la fórmula del aleatorio simple, el error estándar estimado es $44{,}34$ y el intervalo del 95 % es $[1\,383{,}5;\,1\,557{,}3]$. Con las diferencias sucesivas (*successive differences*, sección 5) es $38{,}32$ y el intervalo $[1\,395{,}3;\,1\,545{,}5]$. Los dos contienen a $1\,493{,}82$. El error estándar **exacto** del diseño, que solo se conoce porque la ciudad es conocida, es $31{,}68$: los dos estimadores lo sobrestiman, como se verá.

## La varianza como la de un muestreo de una sola muestra de conglomerados

Como el sistemático es **un** conglomerado elegido entre $k$, su varianza es la de un muestreo de una sola unidad primaria. En el [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html) se estudia el muestreo por conglomerados con más de una unidad; aquí se necesita solo el caso de uno. Con $N=nk$:

**Teorema 5.5** (varianza del sistemático). Sean $\bar y_r$ el promedio de la muestra con arranque $r$ y $\bar Y$ la media de la población. Entonces

$$
\operatorname{Var}(\bar y)=\frac1k\sum_{r=1}^k(\bar y_r-\bar Y)^2 .\tag{5.3}
$$

**Demostración · [Teorema 5.5](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-varianza).** $\bar y$ toma el valor $\bar y_r$ con probabilidad $1/k$ y su esperanza es $\bar Y$ (proposición [Proposición 5.3](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-insesgado)); la varianza de una variable discreta es el promedio de los desvíos al cuadrado respecto de su esperanza. $\blacksquare$

∎

Esa fórmula es exacta y sin aproximación, pero exige conocer las $k$ muestras: sirve para la ciudad de los laboratorios y no en la práctica. La forma útil la da la correlación dentro de la muestra.

Se define la **correlación intramuestral** (*intra-sample correlation*, o intraclase) como la correlación de los desvíos de dos unidades distintas de una misma muestra, promediada sobre las muestras y sobre los pares:

$$
\rho_w=\frac{\displaystyle\sum_{r=1}^k\ \sum_{i\ne j\in s_r}(y_i-\bar Y)(y_j-\bar Y)}{k\,n(n-1)\,\sigma^2},\qquad \sigma^2=\frac{N-1}{N}S^2 .\tag{5.4}
$$

Es un número entre $-1/(n-1)$ y 1. Es positivo si las unidades de una muestra tienden a parecerse (todas altas o todas bajas respecto de la media) y negativo si se compensan.

**Teorema 5.6** (la varianza con la correlación intramuestral). Si $N=nk$,

$$
\operatorname{Var}(\bar y)=\frac{S^2}{n}\,\frac{N-1}{N}\,\bigl[1+(n-1)\rho_w\bigr].\tag{5.5}
$$

**Demostración · [Teorema 5.6](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-varrho).** Escribe $d_i=y_i-\bar Y$. El desvío del promedio de la muestra $r$ es $\bar y_r-\bar Y=\frac1n\sum_{i\in s_r}d_i$, así que

$$
(\bar y_r-\bar Y)^2=\frac1{n^2}\Bigl[\sum_{i\in s_r}d_i^2+\sum_{i\ne j\in s_r}d_id_j\Bigr].
$$

Se promedia sobre los $k$ arranques. Como las $k$ muestras particionan el marco, $\sum_r\sum_{i\in s_r}d_i^2=\sum_{i=1}^Nd_i^2=N\sigma^2$. Y por la definición [(5.4)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-rho), $\sum_r\sum_{i\ne j}d_id_j=k\,n(n-1)\rho_w\sigma^2$. Entonces

$$
\operatorname{Var}(\bar y)=\frac1{kn^2}\bigl[N\sigma^2+kn(n-1)\rho_w\sigma^2\bigr]=\frac{\sigma^2}{n}\bigl[1+(n-1)\rho_w\bigr],
$$

porque $N=nk$. Al sustituir $\sigma^2=\frac{N-1}{N}S^2$ sale la fórmula. $\blacksquare$

∎

La estructura de la fórmula es la del muestreo por conglomerados: la varianza que tendría con unidades independientes, $\sigma^2/n$, multiplicada por un factor que crece con el parecido entre las unidades de la misma muestra. Con una diferencia: aquí el parecido que **ayuda** es el negativo. De la fórmula sale un criterio exacto para compararlo con el aleatorio simple:

**Corolario 5.7** (cuándo gana el sistemático). Con $N=nk$, la varianza del sistemático es menor que la del aleatorio simple del mismo tamaño si y solo si $\rho_w<-\dfrac1{N-1}$.

**Demostración · [Corolario 5.7](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-criterio).** La del aleatorio simple del mismo tamaño es $(1-\frac1k)\frac{S^2}{n}=\frac{k-1}{k}\frac{S^2}n$. Por [(5.5)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-varrho) la desigualdad es $\frac{nk-1}{nk}[1+(n-1)\rho_w]<\frac{k-1}{k}$, o sea $1+(n-1)\rho_w<\frac{n(k-1)}{nk-1}$. Restando 1, $(n-1)\rho_w<\frac{nk-n-nk+1}{nk-1}=-\frac{n-1}{nk-1}$, y al dividir entre $n-1>0$ sale $\rho_w<-\frac1{nk-1}=-\frac1{N-1}$. $\blacksquare$

∎

El umbral $-1/(N-1)$ es diminuto (en Valle Claro, $-0{,}0001$), pero la fórmula multiplica a $\rho_w$ por $n-1=409$: un par de milésimas en $\rho_w$ cambian la varianza a la mitad o al doble (una milésima la deja en $0{,}59$ o $1{,}41$ veces).

*Diagrama: **El factor $1+(n-1)\rho_w$.** Con $n=N/k=409{,}9$ (se redondea a 410), el factor sobre $\sigma^2/n$ es una recta de $\rho_w$. En Valle Claro con $k=24$: en el orden del registro $\rho_w=-0{,}0012$ y el factor es $0{,}51$; ordenado por ingreso, $\rho_w=-0{,}0024$, casi el mínimo posible ($-1/(n-1)$), y el factor es $0{,}02$; con un orden al azar, $\rho_w\approx0$ y el factor es $1{,}02$. (Los efectos de diseño, $0{,}53$ y $1{,}06$, difieren un poco porque $N/k=409{,}9$ no es entero.)* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-5))

**Por qué no hay estimador insesgado de la varianza.** El resultado negativo que anunciamos:

**Proposición 5.8** (no existe un estimador insesgado de la varianza). Si $N=nk$ y $k\ge2$, no existe una función $v(s_r)$ de la muestra observada que sea insesgada para $\operatorname{Var}(\bar y)$ en **todas** las poblaciones $(y_1,\dots,y_N)$.

**Demostración · [Proposición 5.8](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-sinestimador).** Si $v_r$ depende solo de los valores de la clase $r$, la insesgadez exige, para todo $y\in\mathbb R^N$, que $\frac1k\sum_rv_r(y_{(r)})=\operatorname{Var}(\bar y)=\frac1k\sum_r\bar y_r^2-\bar Y^2$ (se desarrolla el cuadrado en [(5.3)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-var)), con $y_{(r)}$ los valores de la clase $r$ y $\bar Y=\frac1k\sum_r\bar y_r$. El lado izquierdo es una suma de funciones de bloques disjuntos de variables, así que su segunda diferencia cruzada (la derivada cruzada, si las $v_r$ son derivables) respecto de una variable $y_a$ de la clase $r$ y una $y_b$ de otra clase $t\ne r$ vale cero. En el derecho, $\frac1k\sum_r\bar y_r^2$ tampoco depende de pares de clases distintas, pero $\bar Y^2=\frac1{k^2}\bigl(\sum_r\bar y_r\bigr)^2$ sí, con $\dfrac{\partial^2\bar Y^2}{\partial y_a\,\partial y_b}=\dfrac2{k^2n^2}\neq0$. Las dos no coinciden, y la igualdad no puede valer para todas las poblaciones. $\blacksquare$

∎

Con una sola muestra se ve una sola clase, y la varianza compara las clases entre sí. Las salidas son dos: **suponer algo del orden** del marco (un modelo de la población, que fundamenta a los estimadores de la sección 5) o **cambiar el diseño** para tener réplicas.

## Poblaciones ordenadas, al azar y periódicas

El valor de $\rho_w$ lo decide el orden del marco. Tres casos de referencia.

**Marco al azar.** Si el orden del marco es una permutación al azar de la población, el sistemático equivale a un aleatorio simple, y su varianza **esperada** sobre el orden es la del aleatorio simple.

**Proposición 5.9** (el orden al azar convierte al sistemático en aleatorio simple). Si el marco se ordena con una permutación uniforme y luego se toma un sistemático con $N=nk$, la muestra resultante es un aleatorio simple de tamaño $n$, y por tanto $E\bigl[\operatorname{Var}(\bar y)\bigr]=\bigl(1-\frac nN\bigr)\frac{S^2}n$, con la esperanza tomada sobre las permutaciones.

**Demostración · [Proposición 5.9](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-azar).** Fijado el arranque $r$, las posiciones $r,r+k,\dots$ son $n$ posiciones fijas, y bajo una permutación uniforme el conjunto de unidades que las ocupa es un subconjunto de tamaño $n$ elegido con la misma probabilidad entre todos. Eso no depende de $r$, así que la muestra es un aleatorio simple y $\bar y$ tiene su varianza, que es la varianza total (sobre arranque y permutación). Esa varianza total es $E_\pi[\operatorname{Var}_r(\bar y\mid\pi)]+\operatorname{Var}_\pi\bigl(E_r(\bar y\mid\pi)\bigr)$, y el segundo término es cero porque $E_r(\bar y\mid\pi)=\bar Y$ para toda permutación $\pi$. Queda $E_\pi[\operatorname{Var}_r(\bar y\mid\pi)]$, la varianza del aleatorio simple. $\blacksquare$

∎

Lo que se ve en un marco concreto es una realización de ese orden al azar, que puede salir mejor o peor que el promedio. Con un orden al azar de Valle Claro la varianza fue $1{,}065$ veces la del aleatorio simple, con $\rho_w\approx0$.

**Marco con tendencia.** Si el valor crece o decrece a lo largo del marco, las unidades de una muestra están repartidas por toda la tendencia y sus desvíos se compensan: $\rho_w<0$. El caso límite se resuelve a mano.

**Proposición 5.10** (tendencia lineal). Si $y_i=i$ para $i=1,\dots,N$ con $N=nk$, entonces $\operatorname{Var}(\bar y)=\dfrac{k^2-1}{12}$, la del aleatorio simple es $\dfrac{(k-1)(N+1)}{12}$, y el cociente es $\dfrac{k+1}{N+1}\approx\dfrac1n$.

**Demostración · [Proposición 5.10](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-tendencia).** La muestra $r$ tiene unidades $r+jk$, $j=0,\dots,n-1$, con promedio $\bar y_r=r+k\frac{n-1}2$. La media de la población es $\frac{N+1}2=\frac{nk+1}2$, y $\bar y_r-\bar Y=r-\frac{k+1}2$. Entonces $\operatorname{Var}=\frac1k\sum_{r=1}^k\bigl(r-\frac{k+1}2\bigr)^2=\frac{k^2-1}{12}$, la varianza de la uniforme discreta en $\{1,\dots,k\}$. El aleatorio simple tiene $S^2=\frac{N(N+1)}{12}$ y $(1-\frac nN)\frac{S^2}n=\frac{k-1}k\cdot\frac{N(N+1)}{12}\cdot\frac kN=\frac{(k-1)(N+1)}{12}$. El cociente es $\frac{k^2-1}{(k-1)(N+1)}=\frac{k+1}{N+1}$. $\blacksquare$

∎

Es el comportamiento de un estratificado con un solo elemento por estrato: la tendencia queda **repartida** en la muestra y casi no entra en la varianza. Con $N=12$, $k=4$ y $y_i=2i+1$ se ve en cuatro cuentas (ejercicio 2).

**Marco periódico.** Si el valor tiene un ciclo de período $p$ (los días de la semana, el turno, el molde de una máquina, la casa de esquina de cada cuadra), un paso múltiplo de $p$ hace que **todas las unidades de una muestra estén en la misma fase del ciclo**. Entonces $\rho_w$ es grande y positivo, los $k$ promedios son los valores de las fases, y la varianza no depende de $n$. En la calle de 240 casas con una esquina cada diez, el error estándar es $37{,}55$ con $k=7$, $155{,}36$ con $k=8$ y $461{,}01$ con $k=10$ (el aleatorio simple tiene entre $77$ y $95$). El paso 7 es primo con el período y mezcla las fases; el 8 comparte un factor 2 con él, y las muestras de arranque par ven el doble de esquinas de las que les tocarían y las de arranque impar ninguna; el 10 hace que una muestra vea las 24 esquinas y las otras nueve ninguna.

*Diagrama: **La calle periódica.** Las primeras 60 de 240 casas con una esquina comercial cada diez. Con $k=10$ la muestra de arranque 10 recoge todas las esquinas y la de arranque 3 no recoge ninguna. Con $k=7$ cada muestra ve la proporción justa. Abajo, el error estándar exacto de la media: $37{,}6$ ($k=7$), $77{,}3$ (aleatorio simple), $155{,}4$ ($k=8$) y $461{,}0$ ($k=10$).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-7))

No todo divisor del período perjudica. Con una señal de período 12, un paso 6 ve en cada muestra dos fases opuestas que se cancelan, y la varianza es muy pequeña; **múltiplos** del período (12 y 24) son los que dan el desastre. La regla práctica: evitar pasos que coincidan con un ciclo conocido (7 con datos diarios, 24 con horas, el número de cavidades de un molde) y, si el ciclo no se conoce, usar el diseño con réplicas de la sección 5. El mismo fenómeno, en señales, se llama **aliasing** (solapamiento): muestrear una señal a intervalos regulares la confunde con otra de menor frecuencia.

> **Laboratorio interactivo: Una calle con casas de esquina cada diez: elige k y mira cómo el muestreo sistemático acierta o se equivoca por la periodicidad**
>
> En una calle de juguete de 240 casas, con una esquina comercial cada diez que gasta 1 500 pesos más, primero predices qué pasa con $k=10$ y luego eliges $k$ y el arranque. Arriba se ven las casas de la calle y las de tu muestra; abajo, los promedios de las $k$ muestras posibles contra la media verdadera. La lectura da el error estándar exacto, el del aleatorio simple y el efecto de diseño (*design effect*: el cociente entre las dos varianzas). ¿Con qué pasos el sistemático es peor, y por qué los que comparten un factor con 10 también son malos?
>
> Una calle ficticia de Valle Claro, de juguete (no es la ciudad de los demás laboratorios): 240 casas en fila, con un gasto mensual de unos 900 pesos, salvo cada décima casa, que es una esquina con un local y gasta 1 500 pesos más. Con paso k hay k muestras posibles, una por arranque; arriba se ven las casas de la que elegiste y abajo el promedio de las k muestras. Mueve k: cuando k es múltiplo de 10, cada muestra ve todas las esquinas o ninguna.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-lab-1

**Marco ordenado por una variable relacionada.** El caso más provechoso. Si el marco se ordena por una variable auxiliar conocida que se parece a la de interés (el ingreso del censo anterior, el consumo del año pasado, el tamaño de la finca), cada bloque de $k$ unidades consecutivas aporta exactamente una unidad a la muestra, y eso es un **estratificado implícito** (*implicit stratification*) con $n$ estratos de tamaño $k$ y una unidad por estrato. Se gana el efecto del estratificado sin definir estratos. En Valle Claro, con el ingreso mismo como orden (que en la práctica no se conoce, pero muestra el límite), el error estándar baja de $43{,}61$ (aleatorio simple) a $6{,}67$ con $k=24$ y de $90{,}49$ a $19{,}29$ con $k=100$. Y el orden del registro, sin tocar nada, ya da $31{,}68$ porque el ingreso se parece dentro de los barrios y de las manzanas.

*Diagrama: **Tres órdenes del mismo marco.** Poblaciones de juguete de 60 unidades con $k=6$, con las seis muestras en colores y sus promedios marcados a la derecha. Con tendencia, los seis promedios casi coinciden y la varianza es $0{,}21$ veces la del aleatorio simple. Al azar, $0{,}78$ veces. Periódica con período 6, cada muestra ve una sola fase y la varianza es $10{,}5$ veces la del aleatorio simple.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-6))

*Diagrama: **El error estándar contra el paso.** Valle Claro: error estándar exacto de la media del ingreso contra $k$ (el tamaño es $N/k$), en escala logarítmica, con el orden del registro, el orden por ingreso, un orden al azar y el aleatorio simple. Ordenar por una variable relacionada es lo que más rinde, y la ganancia del registro no es uniforme: el efecto de diseño pasa de $0{,}35$ con $k=8$ a $0{,}73$ con $k=16$ y a $0{,}53$ con $k=24$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-9))

> **Laboratorio interactivo: Ordena el marco por ingreso y mira cómo el sistemático se vuelve un estratificado implícito**
>
> Con los 9 838 hogares de Valle Claro eliges el orden del marco (el del registro, por ingreso o al azar) y el paso $k$, y se sortea el arranque. El mapa muestra dónde caen los hogares de la muestra, la segunda gráfica el marco en su orden y la tercera el error estándar exacto contra $k$ para los tres órdenes. La lectura compara el sistemático con el aleatorio simple y con el estratificado de bloques de $k$ unidades. ¿Cuánto vale el error estándar con orden por ingreso y $k=24$, y cuánto el de un estratificado con un hogar por bloque?
>
> Valle Claro (9 838 hogares) con el sistemático de paso k sobre el orden elegido. Arriba, el mapa: en el orden del registro las muestras quedan repartidas por todas las manzanas y los cuatro barrios; en el orden por ingreso, cada bloque de k hogares seguidos aporta exactamente un hogar, como un estratificado con n estratos. En el medio, el marco en su orden. Abajo, el error estándar exacto (se promedian los k arranques posibles) contra k en escala logarítmica.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-lab-2

### Práctica (en la terminal): Simula en Python una población con tendencia y otra periódica, y compara la varianza real del sistemático con la del aleatorio simple

Vas a construir tres marcos de 1 200 unidades (con tendencia, al azar y periódico de período 12), calcular **exactamente** la varianza del sistemático para varios pasos (la de los $k$ promedios posibles) y compararla con la del aleatorio simple, y repetir con Valle Claro. Trabaja en la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html), con el entorno activado:

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. Guarda este programa como `sistematico.py` en la carpeta (usa `poblacion.py`, que ya está ahí).

```
"""Muestreo sistemático: tendencia, azar y periodicidad (cap. 5 de Muestreo y control de calidad).
Uso: python sistematico.py   (en la carpeta muestreo, con el entorno activado; escribe sistematico.png)"""
import matplotlib.pyplot as plt
import numpy as np

from poblacion import ciudad

rng = np.random.default_rng(2026)
N = 1200
i = np.arange(1, N + 1)
poblaciones = {
    "tendencia": 50 + 0.1 * i + 10 * rng.standard_normal(N),
    "azar": 100 + 25 * rng.standard_normal(N),
    "periódica (12)": 100 + 30 * np.sin(2 * np.pi * i / 12) + 10 * rng.standard_normal(N),
}

def var_sistematico(y, k):
    """Varianza exacta de la media: la de los k promedios posibles alrededor de la media verdadera."""
    medias = np.array([y[r::k].mean() for r in range(k)])
    return np.mean((medias - y.mean()) ** 2)

def var_mas(y, n):
    """Varianza del promedio de un aleatorio simple de n unidades."""
    return (1 - n / len(y)) * y.var(ddof=1) / n

pasos = [6, 8, 10, 12, 15, 20, 24, 30]
print("cociente Var(sistemático) / Var(aleatorio simple), con n = N / k")
print(f"{'k':>4} {'n':>5} " + " ".join(f"{nombre:>16}" for nombre in poblaciones))
cocientes = {nombre: [] for nombre in poblaciones}
for k in pasos:
    n = N // k
    fila = []
    for nombre, y in poblaciones.items():
        c = var_sistematico(y, k) / var_mas(y, n)
        cocientes[nombre].append(c)
        fila.append(f"{c:16.3f}")
    print(f"{k:>4} {n:>5} " + " ".join(fila))

# Valle Claro en el orden del registro, ordenada por ingreso y al azar
ingreso = np.array([h["ingreso"] for h in ciudad()], dtype=float)
ordenes = {"registro": ingreso, "por ingreso": np.sort(ingreso), "al azar": ingreso[rng.permutation(len(ingreso))]}
print("\nValle Claro (N = 9 838): error estándar de la media del ingreso")
print(f"{'k':>4} {'n':>7} {'MAS':>8} " + " ".join(f"{nombre:>12}" for nombre in ordenes))
for k in (8, 16, 24, 50):
    n = len(ingreso) / k
    print(f"{k:>4} {n:7.1f} {var_mas(ingreso, n) ** 0.5:8.2f} " + " ".join(f"{var_sistematico(y, k) ** 0.5:12.2f}" for y in ordenes.values()))

fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
ejes[0].plot(i[:120], poblaciones["periódica (12)"][:120], ".-", lw=0.8)
ejes[0].set_xlabel("posición en el marco (primeras 120)")
ejes[0].set_title("población periódica (período 12)")
for nombre, c in cocientes.items():
    ejes[1].semilogy(pasos, c, "o-", label=nombre)
ejes[1].axhline(1, color="k", ls="--", lw=1)
ejes[1].set_xlabel("paso k")
ejes[1].set_ylabel("Var sistemático / Var aleatorio simple")
ejes[1].legend()
plt.tight_layout()
plt.savefig("sistematico.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python sistematico.py
```

**Qué observar:** con tendencia el cociente es siempre pequeño (entre $0{,}06$ y $0{,}15$): el sistemático gana por un factor de 7 a 15. En la población periódica el paso 12 da un cociente de $89{,}2$ y el 24 de $42{,}7$ (los pasos que son múltiplos del período), mientras que el 6 da $0{,}043$ y los demás $0{,}11$ a $0{,}30$: coincidir con el período es el desastre, y un paso que lo parte en fases opuestas es una ganancia enorme. Al azar el cociente oscila entre $0{,}5$ y $1{,}6$ sin patrón: es una sola realización de un orden sin estructura. En Valle Claro con $k=24$ el error estándar es $31{,}68$ en el orden del registro, $6{,}67$ ordenado por ingreso y $36{,}86$ con un orden al azar (esta permutación), contra $43{,}61$ del aleatorio simple.

## Maneras de estimar la varianza y cuándo usar cada una

Como con una muestra no hay estimador insesgado, se usan estimadores que acotan el problema con un supuesto sobre el marco o con otro diseño.

**1. La fórmula del aleatorio simple.** $\hat v_1=(1-f)\,s^2/n$. Es insesgada si el marco está en orden al azar (proposición [Proposición 5.9](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-azar)). Si hay tendencia u orden útil, **sobrestima**, porque ignora la ganancia del orden: en Valle Claro, con el registro, promedia $1\,904$ contra una varianza verdadera de $1\,004$ (1,90 veces). Si hay periodicidad con paso coincidente, **subestima** enormemente. Es el más prudente cuando el marco es de orden desconocido y se espera que sea irrelevante.

**2. Diferencias sucesivas.** Se compara cada unidad con la anterior de la misma muestra:

$$
\hat v_2=\frac{1-f}{n}\cdot\frac1{2(n-1)}\sum_{j=2}^n(y_{(j)}-y_{(j-1)})^2 ,\tag{5.6}
$$

con $y_{(1)},\dots,y_{(n)}$ las unidades de la muestra en su orden del marco. La idea: $\frac12(y_{(j)}-y_{(j-1)})^2$ estima la variabilidad **local**; si el marco es al azar, $E\,\tfrac12(y_i-y_j)^2=\sigma^2$ y $\hat v_2$ es casi $\hat v_1$; si hay una tendencia suave o un orden útil, las diferencias entre vecinos **no incluyen la tendencia** y $\hat v_2$ es menor que $\hat v_1$, más cercana a la verdadera. Con orden por ingreso baja a $11{,}4$ (la verdadera es $44{,}4$): subestima, porque $\hat v_2$ trata las unidades como independientes y el orden deja casi sin variación entre muestras. Con el registro promedia $1\,465$ (1,46 veces la verdadera). Es una buena opción cuando el marco está **ordenado** y no hay ciclos.

**3. Muestras replicadas** (*replicated* o *interpenetrating* sampling). Se toman $m\ge2$ submuestras sistemáticas, cada una con paso $mk$ y **arranque independiente**, y se juntan: la muestra tiene el mismo tamaño que un sistemático de paso $k$. Si $\bar y_1,\dots,\bar y_m$ son los promedios de cada submuestra, el estimador es

$$
\bar y=\frac1m\sum_{j=1}^m\bar y_j,\qquad \hat v_3=\frac1{m(m-1)}\sum_{j=1}^m(\bar y_j-\bar y)^2 .\tag{5.7}
$$

Es **insesgado** para $\operatorname{Var}(\bar y)$: las $m$ submuestras son independientes e idénticamente distribuidas (arranques independientes con reemplazo), así que $\bar y_1,\dots,\bar y_m$ son una muestra aleatoria simple de su ley, con varianza $V_1$; entonces $\operatorname{Var}(\bar y)=V_1/m$ y la varianza muestral de los $\bar y_j$ dividida entre $m$ es insesgada para eso. Es el único de los tres que no depende del orden del marco ni de modelos. El precio: el diseño replicado **no** es el sistemático de paso $k$ y suele tener más varianza. En Valle Claro con $k=24$, $m=4$ (paso 96): $39{,}59$ de error estándar contra $31{,}68$ (la varianza sube 1,56 veces); con $m=2$ (paso 48), $37{,}01$; con $m=8$, $36{,}46$.

La tabla resume el comportamiento sobre los 24 arranques posibles de $k=24$ (varianzas, no errores estándar):

| marco | verdadera | aleatorio simple (promedio) | diferencias sucesivas (promedio) |
|---|---|---|---|
| orden del registro | 1 003,9 | 1 904,3 (1,90×) | 1 464,7 (1,46×) |
| ordenado por ingreso | 44,4 | 1 906,5 (42,9×) | 11,4 (0,26×) |
| orden al azar | 2 025,1 | 1 901,7 (0,94×) | 1 933,8 (0,95×) |

*Diagrama: **Qué estimador de la varianza.** Si el orden del marco no tiene que ver con $y$, la fórmula del aleatorio simple. Si lo tiene y basta una estimación prudente, las diferencias sucesivas. Si hace falta un estimador insesgado o el orden es dudoso, réplicas con arranques independientes. A la derecha, para Valle Claro con $k=24$: varianza verdadera $1\,004$, el aleatorio simple da en promedio $1\,904$, las diferencias sucesivas $1\,465$ y las replicadas con $m=4$ tienen varianza propia $1\,567$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-8))

La **regla práctica** es: marco sin orden → aleatorio simple; marco ordenado sin ciclos → diferencias sucesivas (o el truco de pares de unidades vecinas como estratos colapsados); duda, ciclos o necesidad de insesgadez → réplicas, con $m$ de 4 a 10. Con pocas réplicas el estimador es insesgado pero ruidoso: con $m=2$ tiene un solo grado de libertad.

> **Laboratorio interactivo: Tres maneras de estimar la varianza (la del aleatorio simple, la de diferencias sucesivas y la de muestras replicadas) comparadas en poblaciones ordenada, al azar y periódica**
>
> En una población de juguete de 1 200 unidades eliges el orden (con tendencia, al azar o periódico de período 12) y el paso $k$. Para cada uno de los $k$ arranques posibles se calculan los dos primeros estimadores, y para el replicado se simulan 4 000 muestras. La gráfica pone cada estimación dividida entre la varianza verdadera en escala logarítmica, con la marca del promedio: un estimador sin sesgo promedia 1. ¿Cuál se acerca más a 1 con tendencia, cuál con ciclo y qué le cuesta al replicado?
>
> Se compara, sobre las k muestras posibles del sistemático, el estimador del aleatorio simple, el de diferencias sucesivas y el de muestras replicadas (cuatro submuestras de paso 4k con arranques independientes, 4 000 repeticiones). Cada punto es una muestra posible: si el estimador no tuviera sesgo, el promedio de sus cocientes caería en 1. Los dos primeros se comparan con la varianza del sistemático de paso k; el replicado, con la de su propio diseño.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-lab-4

## Tamaño de muestra y subpoblaciones

**El tamaño.** Para un margen $e$ se parte del $n$ del aleatorio simple del [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html), $n_0=z^2S^2/e^2$ y $n=n_0/(1+n_0/N)$, y se ajusta por el efecto de diseño del sistemático:

$$
n_{sis}=\operatorname{deff}\times n_{MAS},\qquad \operatorname{deff}=\frac{\operatorname{Var}(\bar y_{sis})}{\operatorname{Var}(\bar y_{MAS})}=\frac{(N-1)\,[1+(n-1)\rho_w]}{N-n},\tag{5.8}
$$

que es el cociente de [(5.5)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-varrho) con la varianza del aleatorio simple; como $\rho_w$ no se conoce antes de muestrear, el $\operatorname{deff}$ se toma de una encuesta anterior o se usa **1**. El 1 es lo prudente por una razón de fondo: el $\operatorname{deff}$ del sistemático **no es una propiedad del marco, sino del par marco-paso**. En Valle Claro, con el registro, vale $0{,}35$ con $k=8$, $0{,}73$ con $k=16$, $0{,}36$ con $k=20$, $0{,}53$ con $k=24$, $0{,}26$ con $k=30$ y $0{,}78$ con $k=50$ (el paso 50 casi coincide con el tamaño de una manzana, 49,2 en promedio, y pierde el reparto interno): cambia de forma errática con $k$.

**Ejemplo 5.11** (el ingreso medio con margen de 50 pesos). Con $e=50$, $S=902{,}01$ y 95 %: $n_0=1\,250{,}3$ y $n=1\,110$. El paso es $k=\lfloor 9\,838/1\,110\rfloor=8$ y la muestra tiene unos 1 230 hogares, con error estándar exacto $14{,}27$ y margen $28{,}0$: sobra, porque el $\operatorname{deff}$ de ese paso es $0{,}35$. Quien hubiera usado el $\operatorname{deff}=0{,}53$ del paso 24 para reducir el tamaño a $n\approx586$ habría tomado $k=16$ ($n\approx615$) y el margen real habría sido $58{,}9$, no $50$: el $\operatorname{deff}$ de un paso no vale para otro. Para una proporción con $P=0{,}5$ y $e=0{,}03$, $n=963$ y $k=10$, con $n=983$ o $984$.

*Diagrama: **El tamaño y las subpoblaciones.** A la izquierda, el cálculo: $n_0=z^2S^2/e^2=1\,250$ para $e=50$, la corrección por población finita ($1\,110$), el efecto de diseño ($1$ si no se conoce) y el paso $k=\lfloor N/n\rfloor=8$. A la derecha, una subpoblación, los hogares del barrio Centro: caen $64$ de los $410$ de la muestra, y se estima con una razón.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-10))

**Subpoblaciones.** Un dominio como «los hogares del barrio Centro» ($N_3=1\,543$) no es un conjunto de unidades que el diseño sortee aparte: la muestra cae en él en una cantidad que depende del arranque, $n_3$. El estimador de la media del dominio es la razón

$$
\bar y_3=\frac{\sum_{i\in s\cap D}y_i}{n_3},\tag{5.9}
$$

y su error estándar sale de la fórmula de la razón del [cap. 4](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html) con $n_3$ como denominador, **no** de $n$. Con el orden al azar $n_3$ varía como en el aleatorio simple. Con el orden del registro, que agrupa por barrio, el sistemático es un estratificado implícito por barrio y $n_3$ es casi fijo: 64 o 65 hogares en los 24 arranques. En la muestra de $r=21$, $\bar y_3=1\,805{,}3$ con 64 hogares (la media del Centro es $1\,891{,}8$); los 24 arranques dan entre $1\,677$ y $2\,102$, con desviación $103$. Con pocos casos en el dominio el estimador es ruidoso: si el dominio es pequeño o se necesita precisión por dominio, hay que estratificar por él (cap. 3).

> **En la práctica.** **Dónde vive el sistemático.** En la inspección de una línea de producción, la pieza cada $k$-ésima (cuidando que $k$ no coincida con las cavidades de un molde). En las encuestas de salida de votación (*exit polls*), el votante cada $k$-ésimo. En la auditoría, el **muestreo por unidad monetaria** (*monetary unit sampling*) es un sistemático sobre los valores acumulados de las cuentas, con probabilidad proporcional al valor ([cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html)). En las encuestas de hogares, un registro ordenado por región y estrato da el estratificado implícito de este capítulo, y los paquetes `survey` (R) y `samplics` (Python) lo tratan como pares de unidades primarias vecinas. En una base de datos, `df.iloc[r::k]` es un sistemático (peligroso si la tabla trae un ciclo semanal). Y en series de tiempo, submuestrear cada $k$-ésimo dato es lo mismo: el *aliasing* es la periodicidad de este capítulo.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Valle Claro tiene $N=9\,838$ hogares y se quiere $n\approx400$. Calcula el paso $k$ y, con arranque $r=17$, cuántos hogares tiene la muestra y cuáles son los tres primeros.

**Pista.** $k=\lfloor N/n\rfloor$ y la cantidad de unidades es el número de términos de $17+24j\le9\,838$.

**Solución.** $k=\lfloor 9\,838/400\rfloor=24$. Los primeros tres hogares son el 17, el 41 y el 65. El mayor $j$ con $17+24j\le9\,838$ es $j=409$ (porque $24\cdot409=9\,816$ y $9\,833\le9\,838$), así que hay $410$ hogares.

**Ejercicio 5.2** ★★☆. Con $N=12$, $k=4$ y $y_i=2i+1$ ($i=1,\dots,12$), escribe los cuatro promedios de las muestras posibles, calcula $\operatorname{Var}(\bar y)$ de [(5.3)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-var) y la del aleatorio simple de $n=3$, y comprueba el cociente $(k+1)/(N+1)$ de [Proposición 5.10](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-tendencia).

**Pista.** La media de la población es 14 y $S^2=4\cdot13=52$ (la de $2i+1$ es 4 veces la de $i$, que vale $\frac{N(N+1)}{12}=13$).

**Solución.** Los promedios son $11,13,15,17$; con $\bar Y=14$ los desvíos son $-3,-1,1,3$ y $\operatorname{Var}=\frac{9+1+1+9}4=5$. El aleatorio simple tiene $(1-\frac3{12})\frac{52}3=13$. El cociente es $5/13=(k+1)/(N+1)$.

**Ejercicio 5.3** ★★☆. Demuestra que $\hat Y=k\sum_{s_r}y_i$ es insesgado para $Y$ **aunque $N$ no sea múltiplo de $k$**, y calcula su varianza en función de los totales $Y_r$ de las clases.

**Pista.** Es la proposición [Proposición 5.3](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-insesgado); para la varianza, $\hat Y$ vale $kY_r$ con probabilidad $1/k$ y $E\hat Y=Y$.

**Solución.** $E\hat Y=\sum_r\frac1k\,kY_r=\sum_rY_r=Y$. La varianza es $\frac1k\sum_r(kY_r-Y)^2=k\sum_r(Y_r-Y/k)^2$, que es $k^2$ veces la varianza de los totales $Y_r$ alrededor de su promedio.

**Ejercicio 5.4** ★☆☆. La muestra sistemática de 410 hogares de Valle Claro tiene $\bar y=1\,470{,}37$ y $s=917{,}07$. Calcula con la fórmula del aleatorio simple el error estándar y el intervalo del 95 % para el ingreso medio, y di si contiene a $1\,493{,}82$. ¿Y para el total estimado?

**Pista.** $\widehat{EE}=\sqrt{(1-n/N)\,s^2/n}$. El total es $N\bar y$ (o $k\sum y$).

**Solución.** $\widehat{EE}=\sqrt{(1-410/9838)\,917{,}07^2/410}=44{,}34$; el margen es $1{,}96\cdot44{,}34=86{,}9$ y el intervalo $[1\,383{,}5;\,1\,557{,}3]$, que contiene a $1\,493{,}82$. El total estimado $k\sum y=14\,468\,400$ tiene error estándar $N\cdot44{,}34\approx436\,200$ y margen $\approx855\,000$; contiene al verdadero $14\,696\,200$.

**Ejercicio 5.5** ★★★. Demuestra que si el marco se ordena con una permutación uniforme la varianza esperada del sistemático es la del aleatorio simple (proposición [Proposición 5.9](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-azar)) y deduce el valor esperado de $\rho_w$ en términos de $N$ para $N=nk$.

**Pista.** Iguala $E_\pi[\operatorname{Var}]$ con [(5.5)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-varrho) y despeja $E_\pi\rho_w$ (la fórmula es lineal en $\rho_w$).

**Solución.** Por [(5.5)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-varrho), $E_\pi\operatorname{Var}=\frac{N-1}N\frac{S^2}n[1+(n-1)E_\pi\rho_w]=\frac{k-1}k\frac{S^2}n$. Despejando, $1+(n-1)E\rho_w=\frac{(k-1)N}{k(N-1)}=\frac{n(k-1)}{nk-1}$ y $E_\pi\rho_w=-\frac1{N-1}$: justo el umbral del corolario [Corolario 5.7](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-criterio). Un marco al azar empata en promedio con el aleatorio simple.

**Ejercicio 5.6** ★★☆. Una población tiene $y_i=0$ si $i$ es impar y $y_i=10$ si $i$ es par, $N=2n$ con $n$ grande. Calcula la varianza del sistemático con $k=2$ y con $k=3$ (en este caso suponiendo $N$ múltiplo de 6), y compáralas con la del aleatorio simple.

**Pista.** Con $k=2$ hay dos promedios, $0$ y $10$. Con $k=3$ cada clase mezcla pares e impares.

**Solución.** Con $k=2$, $\bar Y=5$, los promedios son $0$ y $10$ y $\operatorname{Var}=25$, mientras que el aleatorio simple de $n=N/2$ tiene $\frac12\cdot\frac{25N}{(N-1)}\cdot\frac2N\approx\frac{25}{N}$: el sistemático es unas $N$ veces peor. Con $k=3$, cada clase tiene $n/2$ pares y $n/2$ impares (la clase $r$ contiene alternadamente los dos tipos), todos los promedios valen $5$ y la varianza es **cero**: el paso que no coincide con el ciclo lo cancela.

**Ejercicio 5.7** ★★☆. Se toman $m=2$ submuestras replicadas de un sistemático, con promedios $\bar y_1=1\,480$ y $\bar y_2=1\,520$. Calcula $\bar y$, $\hat v_3$ de [(5.7)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-repl) y el error estándar estimado. ¿Cuántos grados de libertad tiene?

**Pista.** $\hat v_3=\frac1{m(m-1)}\sum(\bar y_j-\bar y)^2$.

**Solución.** $\bar y=1\,500$, $\hat v_3=\frac12\bigl(20^2+20^2\bigr)=400$ y el error estándar estimado es $20$. Tiene $m-1=1$ grado de libertad, así que el intervalo del 95 % usa $t_{0{,}975,1}=12{,}7$, no $1{,}96$: $\pm254$.

**Ejercicio 5.8** ★☆☆. De una muestra sistemática salieron, en orden, los ingresos $10,12,11,15,14$ (cientos de pesos) con $f\approx0$. Calcula $\hat v_1$ y $\hat v_2$ de [(5.6)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-difs) y explica por qué difieren.

**Pista.** $s^2$ con $n-1=4$ y $\sum(y_{(j)}-y_{(j-1)})^2$ con las cuatro diferencias.

**Solución.** $\bar y=12{,}4$ y $s^2=\frac{5{,}76+0{,}16+1{,}96+6{,}76+2{,}56}{4}=4{,}3$, así que $\hat v_1=4{,}3/5=0{,}86$. Las diferencias son $2,-1,4,-1$, con $\sum d^2=22$ y $\hat v_2=\frac{22}{5\cdot2\cdot4}=0{,}55$. $\hat v_2$ es menor porque los datos crecen: la diferencia entre vecinos no incluye la tendencia y $s^2$ sí.

**Ejercicio 5.9** ★★★. Con $\rho_w$ definida en [(5.4)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-rho), demuestra que $\rho_w\ge-\frac1{n-1}$ y que el valor mínimo se alcanza solo si todos los promedios $\bar y_r$ son iguales a $\bar Y$. Aplícalo para decir cuánto vale $\operatorname{Var}(\bar y)$ si $\rho_w=-\frac1{n-1}$.

**Pista.** Usa [(5.5)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-varrho) y que una varianza no es negativa.

**Solución.** La varianza $\frac{\sigma^2}n[1+(n-1)\rho_w]\ge0$ obliga a $\rho_w\ge-\frac1{n-1}$. Si vale exactamente $-\frac1{n-1}$ el factor es $0$ y la varianza es cero, es decir $\frac1k\sum_r(\bar y_r-\bar Y)^2=0$: todos los promedios coinciden con $\bar Y$ y el sistemático acierta siempre. Es el caso, aproximado, de un marco ordenado por la propia variable (ordenado por ingreso en Valle Claro, $\rho_w=-0{,}0024$ frente al mínimo $-0{,}00244$).

## Con la IA

### Prompt para la IA: Revisa mi muestra sistemática de un archivo

```
Te paso cómo estoy sacando una muestra cada $k$ registros de un archivo (cómo está ordenado, cuántos registros hay, cómo calculo $k$ y el arranque, de dónde sale el semillero del azar). Revisa, en orden: si $N$ es múltiplo de $k$ y, si no, si estimo el total con $k\sum y$; si el orden del archivo trae un ciclo (días, turnos, lotes, cavidades) que pueda coincidir con $k$; si el archivo está ordenado por algo relacionado con lo que mido; cómo estimo el error estándar y si lo sobrestima o subestima por el orden; y si puedo tomar réplicas con arranques independientes para tener un estimador insesgado. Señala el riesgo mayor y propón el cambio más barato.
```

## La idea clave

El muestreo sistemático es tan bueno como el orden del marco: con tendencia gana, con periodicidad pierde. Es una muestra de un solo conglomerado entre $k$, con varianza $\frac{S^2}{n}\frac{N-1}{N}[1+(n-1)\rho_w]$, que gana al aleatorio simple si y solo si $\rho_w<-1/(N-1)$; con orden al azar empata, con orden relacionado con la variable es un estratificado implícito y con un ciclo cuyo período divide al paso es un desastre. No hay estimador insesgado de su varianza con una sola muestra: se aproxima con la fórmula del aleatorio simple (si el orden es irrelevante), con diferencias sucesivas (si hay orden) o se cambia a réplicas.

## Pruébate

### Pruébate

- **¿Cuántas muestras posibles tiene un sistemático de paso $k$?**
  Respuesta: Exactamente $k$, una por arranque, disjuntas y cubriendo el marco.
- **¿Cuánto vale $\pi_{ij}$ para dos unidades con distinto residuo módulo $k$?**
  Respuesta: Cero: nunca están juntas, y por eso Horvitz-Thompson no sirve para estimar la varianza.
- **¿Cuándo gana el sistemático al aleatorio simple?**
  Respuesta: Cuando $\rho_w<-1/(N-1)$, es decir, cuando las unidades de una muestra se compensan.
- **¿Qué pasa si $k$ es múltiplo del período de un ciclo del marco?**
  Respuesta: Cada muestra ve una sola fase: $\rho_w$ es grande y positiva y la varianza no baja con $n$.
- **¿Qué hace el orden por una variable relacionada?**
  Respuesta: Convierte al sistemático en un estratificado implícito, con un elemento por estrato de tamaño $k$.
- **¿Por qué el estimador de réplicas es insesgado y los otros no?**
  Respuesta: Porque sus $m$ promedios son independientes e idénticamente distribuidos, y su varianza muestral estima la de la ley común.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué se hace en un sistemático con probabilidad proporcional al tamaño cuando una unidad es mayor que el paso?
   Pista: busca «certainty stratum monetary unit sampling».
2. ¿Qué es el sistemático «serpenteante» o de doble sentido y cuándo ayuda frente a una tendencia?
   Pista: busca «balanced systematic sampling» o «end corrections Yates».
3. ¿Cómo se estima la varianza del sistemático con un modelo de superpoblación, por ejemplo uno autorregresivo?
   Pista: busca «Cochran systematic sampling variance model autocorrelation».
4. ¿Cómo se detecta un ciclo desconocido en un marco antes de fijar el paso?
   Pista: busca «periodogram detect periodicity».
5. ¿Cómo declaran las encuestas oficiales de hogares un sistemático dentro de un diseño complejo para calcular errores estándar?
   Pista: busca «survey package systematic sampling paired primary sampling units».

## Para saber más

### Para saber más

- [Systematic sampling](https://en.wikipedia.org/wiki/Systematic_sampling) · definición, ventajas y el riesgo de la periodicidad, en inglés
- [Probability-proportional-to-size sampling](https://en.wikipedia.org/wiki/Probability-proportional-to-size_sampling) · el sistemático con probabilidades proporcionales, en inglés
- [Aliasing](https://en.wikipedia.org/wiki/Aliasing) · el efecto de muestrear una señal a un paso regular, en inglés
- [survey (R)](https://cran.r-project.org/package=survey) · diseños complejos y errores estándar, de Thomas Lumley
- [samplics](https://samplics-org.github.io/samplics/) · muestreo y estimación de encuestas en Python, en inglés
