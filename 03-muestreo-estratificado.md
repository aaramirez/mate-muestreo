---
titulo: "Muestreo estratificado y técnicas de estratificación"
curso: "Muestreo y control de calidad"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Muestreo estratificado y técnicas de estratificación

*Con 400 hogares sorteados al azar entre los 9 838 de Valle Claro, el ingreso medio se estima con un error estándar (*standard error*, la desviación típica de la estimación) de 44,17 pesos. Con los mismos 400 hogares, pero repartidos de antemano entre los cuatro barrios en proporción a su tamaño, el error baja a 39,71; si además se mandan más entrevistas a los barrios más variables, a 38,38. Y si los estratos se trazan con el propio ingreso, con la regla de Dalenius y Hodges, el error cae a 13,60: la muestra sigue siendo de 400 hogares y el cuestionario no cambió. Este capítulo demuestra por qué dividir la población en grupos homogéneos quita del error la variación entre grupos, cómo se reparte la muestra entre ellos (proporcional, de Neyman y óptima con costos, esta última con Cauchy-Schwarz), cuándo estratificar no sirve de nada y cómo se trazan los estratos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html) toda muestra de $n$ hogares era igual de probable, y eso tiene un defecto que se nota en cuanto la ciudad no es homogénea: por mala suerte, la muestra puede traer demasiados hogares del Sur y muy pocos de La Loma, y el ingreso medio saldrá bajo. El remedio es dejar de sortear a ciegas. Si el registro del censo ya dice el barrio de cada hogar, se puede fijar de antemano cuántos hogares se entrevistan en cada barrio y dejar que el azar elija solo **quiénes**. De la variación del ingreso, la parte que separa unos barrios de otros desaparece del error, porque la muestra la reproduce por construcción. Del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html) se usa el vocabulario de diseño y del [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html), el muestreo aleatorio simple (MAS, *simple random sampling*) dentro de cada grupo con su varianza y su tamaño de muestra.

**Observación 3.1** (La encuesta de Valle Claro). La oficina de estadística de Valle Claro, una ciudad ficticia, mide el ingreso mensual, el gasto y el acceso a internet de los hogares. El marco es el registro de hogares del último censo, que da para los $N=9\,838$ hogares su barrio, su manzana y el número de personas. Hay cuatro barrios, con estos tamaños y estas medias de ingreso (en pesos): La Loma 1 487 hogares (media 2 142,89), Norte 2 867 (1 508,75), Centro 1 543 (1 891,80) y Sur 3 941 (1 082,24). Los barrios son los **estratos** de este capítulo. Todo es ficticio, como se dijo en el cap. 1; las cifras salen de la misma población que usan los laboratorios.

*Diagrama: **Los cuatro barrios como estratos.** El mapa de 20 columnas por 10 filas de manzanas de Valle Claro, con los barrios como franjas verticales (La Loma, columnas 0 a 2; Norte, 3 a 8; Centro, 9 a 11; Sur, 12 a 19), y la tabla de cada estrato con su número de hogares $N_h$, su ingreso medio y su desviación $S_h$ (de 572,59 en el Sur a 1 122,59 en La Loma).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-1))

## Descripción y parámetros a investigar

> **Imagínalo así.** Para saber qué piensa un colegio con tres grados, no se sortean estudiantes de todo el colegio y se espera que salgan de los tres: se sortean veinte de cada grado. Cada grado queda representado por construcción, y lo que el azar decide es quién, dentro del grado.

Se parte la población $U$ en $L$ subpoblaciones que no se solapan y cubren todo, los **estratos** (*strata*), $U_1,\dots,U_L$ con $N_1+\dots+N_L=N$. Se conocen los $N_h$ y se sabe a qué estrato pertenece cada hogar **antes** de muestrear: eso es lo que distingue un estrato de un grupo que solo se descubre al entrevistar (las subpoblaciones del [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html)). Dentro de cada estrato se saca una muestra aleatoria simple independiente de $n_h$ unidades, con $n=n_1+\dots+n_L$. Esto es el **muestreo estratificado** (*stratified sampling*). Se usa esta notación:

- $W_h=N_h/N$, el peso del estrato; $f_h=n_h/N_h$, su fracción de muestreo (*sampling fraction*, la parte del estrato que entra a la muestra).
- $\bar Y_h$ y $S_h^2=\frac1{N_h-1}\sum_{i\in U_h}(y_i-\bar Y_h)^2$, la media y la varianza del estrato; $\bar y_h$ y $s_h^2$ en la muestra.
- $c_h$, el costo de entrevistar un hogar del estrato $h$.

Los parámetros son los de siempre. El total es $Y=\sum_hN_h\bar Y_h$, la media es $\bar Y=\sum_hW_h\bar Y_h$ y la proporción es $P=\sum_hW_hP_h$: cada uno es una combinación de los parámetros de los estratos con los pesos conocidos $W_h$. Eso sugiere el estimador: estimar cada estrato y volver a combinar.

*Diagrama: **El muestreo estratificado en cinco pasos.** Del marco con el barrio de cada hogar se pasa a los estratos, a una regla que fija cuántos hogares van a cada uno, a un sorteo aleatorio simple dentro de cada estrato y a la media ponderada. A la derecha, el ejemplo con $n=400$ y asignación proporcional: 60, 117, 63 y 160 hogares, con las medias de cada barrio y la suma $\sum W_h\bar Y_h=1\,493{,}8$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-2))

## Estimadores y su varianza

> **Imagínalo así.** Cuatro cocineros preparan, cada uno, una olla de sopa para su mesa. Para saber la salinidad media de las cuatro mesas juntas se prueba una cucharada de cada olla y se promedia **con el número de comensales como peso**, no al tope: la olla de la mesa de cuarenta pesa diez veces más que la de la mesa de cuatro.

Con las muestras de cada estrato, el estimador de la media es el promedio de las medias de los estratos, ponderado por $W_h$:

$$
\bar y_{st}=\sum_{h=1}^LW_h\,\bar y_h,\qquad \hat Y_{st}=N\bar y_{st}=\sum_{h=1}^LN_h\bar y_h .\tag{3.1}
$$

Hay que distinguirlo de la media de toda la muestra, $\bar y=\frac1n\sum_hn_h\bar y_h$, que pesa cada estrato por $n_h/n$ y no por $W_h$: las dos coinciden cuando la asignación es proporcional ($n_h/n=W_h$) y solo entonces.

**Teorema 3.2** (el estimador estratificado y su varianza). El estimador $\bar y_{st}$ de [(3.1)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-est) es insesgado para $\bar Y$, y su varianza es

$$
\operatorname{Var}(\bar y_{st})=\sum_{h=1}^LW_h^2\,\frac{(1-f_h)\,S_h^2}{n_h}=\sum_{h=1}^L W_h^2\frac{S_h^2}{n_h}-\frac1N\sum_{h=1}^LW_hS_h^2 .\tag{3.2}
$$

Un estimador insesgado de ella se obtiene cambiando cada $S_h^2$ por $s_h^2$, si todos los $n_h\ge2$.

**Demostración · [Teorema 3.2](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#mue03-var-est).** Dentro del estrato $h$ la muestra es aleatoria simple de tamaño $n_h$, así que por el [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html) $E(\bar y_h)=\bar Y_h$ y $\operatorname{Var}(\bar y_h)=(1-f_h)S_h^2/n_h$, y $s_h^2$ es insesgado para $S_h^2$. Por linealidad, $E(\bar y_{st})=\sum_hW_h\bar Y_h=\bar Y$. Los sorteos de estratos distintos son independientes, y la varianza de una suma de variables independientes es la suma de las varianzas: $\operatorname{Var}(\bar y_{st})=\sum_hW_h^2\operatorname{Var}(\bar y_h)$, que es el primer miembro de [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var). Para la segunda igualdad, $W_h^2(1-f_h)S_h^2/n_h=W_h^2S_h^2/n_h-W_h^2S_h^2/N_h$ y $W_h^2/N_h=W_h/N$. La insesgadez del estimador de varianza viene de $E(s_h^2)=S_h^2$. $\blacksquare$

∎

Para el total, $\operatorname{Var}(\hat Y_{st})=N^2\operatorname{Var}(\bar y_{st})$; para una proporción, $\hat P_{st}=\sum_hW_hp_h$ con $S_h^2=\frac{N_h}{N_h-1}P_h(1-P_h)$. El intervalo de confianza se arma como en el [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html), $\bar y_{st}\pm z\sqrt{\widehat{\operatorname{Var}}}$, con la normal si hay muchos hogares por estrato y una $t$ con los grados de libertad de Satterthwaite si no (el tema está en [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html)).

**Con Valle Claro.** Con $n=400$ hogares y asignación proporcional ($n_h=60{,}5;\ 116{,}6;\ 62{,}7;\ 160{,}2$), [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) da una varianza de $1\,576{,}7$ y un error estándar de **39,71** pesos para el ingreso medio, contra **44,17** del aleatorio simple del mismo tamaño: un efecto de diseño (*design effect*, deff: la varianza del diseño entre la del aleatorio simple) de $0{,}808$, o sea que la estratificación equivale a haber entrevistado $400/0{,}808\approx495$ hogares al azar. La proporción de hogares con internet casi no se beneficia: el error estándar pasa de $0{,}0241$ a $0{,}0239$. Los barrios separan el ingreso, pero casi no el acceso a internet: qué variable se estima decide cuánto ayudan los mismos estratos.

> **Laboratorio interactivo: Divide la ciudad en estratos arrastrando fronteras y mira cómo cambia la varianza del ingreso medio**
>
> El mapa de Valle Claro con sus 9 838 hogares se parte en franjas verticales de columnas de manzanas. Arrastras las fronteras (o tocas el mapa, o usas el deslizador de $K$) y, con el mismo $n$, se sortean 2 000 muestras aleatorias simples y 2 000 estratificadas con tu partición. La lectura da el error estándar exacto de [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var), el observado en las 2 000 muestras y la referencia de los cuatro barrios. ¿Se puede ganarle a los barrios con cuatro franjas? ¿Cuánto mejora pasar de uno a dos estratos (con $K=1$ queda el aleatorio simple de la lectura), y de cuatro a seis?
>
> Arrastra los triángulos de arriba (o toca el mapa) para mover las fronteras: los estratos son franjas de columnas de manzanas. Cada vez se sortean 2 000 muestras de cada diseño con el mismo n. Con «Sortear una muestra» se marcan en el mapa los hogares de una muestra estratificada y se compara su estimación con la media verdadera.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-lab-1

*Diagrama: **Cuánto ganan más estratos.** El error estándar del ingreso medio ($n=400$, Neyman) con las mejores fronteras posibles de $K$ franjas de columnas: 44,17; 39,79; 38,90; 38,38 (los barrios); 38,33 y 38,27. El primer corte, que separa el Sur, quita casi todo; los siguientes ganan cada vez menos.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-3))

## Asignación proporcional, de Neyman y óptima con costos, demostrada con Cauchy-Schwarz

> **Imagínalo así.** Con un presupuesto fijo para repartir entre las pruebas de calidad de cuatro fábricas, no se prueba lo mismo en todas. Se prueba más donde la fábrica produce más, más donde sus piezas varían más y menos donde cada prueba es muy cara. Cada una de esas razones es una regla de reparto.

La varianza [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) depende de cómo se reparte $n$ entre los estratos. Tres reglas:

- **Proporcional** (*proportional allocation*): $n_h=nW_h$. Cada estrato recibe muestra en proporción a su tamaño y la muestra reproduce la composición de la población. Es autoponderada: todo hogar tiene la misma probabilidad de inclusión $n/N$, y $\bar y_{st}=\bar y$.
- **De Neyman** (*Neyman allocation*, u óptima): $n_h\propto N_hS_h$. Más hogares donde el estrato es grande y donde varía más.
- **Óptima con costos**: $n_h\propto N_hS_h/\sqrt{c_h}$. Menos hogares donde cada entrevista es cara.

La proporcional es la que se usa sin saber nada de las $S_h$. Las otras dos piden conocer o estimar las $S_h$ (de una encuesta anterior, de un piloto o de un registro administrativo) y las $c_h$. Con la proporcional, [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) queda $\operatorname{Var}_{prop}=\frac{1-f}{n}\sum_hW_hS_h^2$, porque $f_h=f$ en todos los estratos.

La asignación óptima se demuestra con una desigualdad que ya apareció en [Simulación](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html): Cauchy-Schwarz $\big(\sum a_hb_h\big)^2\le\big(\sum a_h^2\big)\big(\sum b_h^2\big)$, con igualdad si y solo si los dos vectores son proporcionales. Se minimiza la varianza con un costo lineal $C=c_0+\sum_hc_hn_h$ fijo; con $c_h=1$ y $c_0=0$ es el caso de $n$ fijo, y con $c_h$ distintos, el de un presupuesto.

**Teorema 3.3** (asignación óptima con costo lineal y de Neyman). Entre todas las asignaciones reales $n_h>0$ con costo $\sum_hc_hn_h=C'$ fijo (con $C'=C-c_0$), la varianza [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) se minimiza con

$$
n_h=C'\,\frac{N_hS_h/\sqrt{c_h}}{\sum_kN_kS_k\sqrt{c_k}},\qquad\text{y vale}\qquad \operatorname{Var}_{\min}=\frac{\big(\sum_hW_hS_h\sqrt{c_h}\big)^2}{C'}-\frac1N\sum_hW_hS_h^2 .\tag{3.3}
$$

Con $c_h=1$ para todo $h$ (el costo es $n$) queda la **asignación de Neyman**, $n_h=n\,N_hS_h/\sum_kN_kS_k$, con $\operatorname{Var}_{Ney}=\dfrac{(\sum_hW_hS_h)^2}{n}-\dfrac1N\sum_hW_hS_h^2$.

**Demostración · [Teorema 3.3](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#mue03-neyman).** El segundo sumando de [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var), $\frac1N\sum_hW_hS_h^2$, no depende de las $n_h$; hay que minimizar $V_0=\sum_hW_h^2S_h^2/n_h$ con $\sum_hc_hn_h=C'$. Con los vectores $a_h=W_hS_h/\sqrt{n_h}$ y $b_h=\sqrt{c_hn_h}$, Cauchy-Schwarz da

$$
\Big(\sum_hW_hS_h\sqrt{c_h}\Big)^2=\Big(\sum_ha_hb_h\Big)^2\le\Big(\sum_h\frac{W_h^2S_h^2}{n_h}\Big)\Big(\sum_hc_hn_h\Big)=V_0\,C' .
$$

Entonces $V_0\ge(\sum_hW_hS_h\sqrt{c_h})^2/C'$ para **toda** asignación con ese costo, y la igualdad ocurre si y solo si $a$ y $b$ son proporcionales: $W_hS_h/\sqrt{n_h}=\kappa\sqrt{c_hn_h}$, es decir $n_h=W_hS_h/(\kappa\sqrt{c_h})$. La constante $\kappa$ sale de la restricción: $\sum c_hn_h=\kappa^{-1}\sum W_hS_h\sqrt{c_h}=C'$, y sustituyendo queda [(3.3)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-opt). Con $c_h=1$ y $C'=n$ se obtiene el caso de Neyman. $\blacksquare$

∎

La demostración trata a las $n_h$ como reales; en la práctica se redondean, y si una $n_h$ resulta mayor que $N_h$ se censa ese estrato y se reparte el resto entre los demás. El mínimo es plano: equivocarse unos hogares en el reparto cuesta poco (se ve en el laboratorio y en la figura).

*Diagrama: **Tres repartos de los 400 hogares.** Proporcional: 60,5; 116,6; 62,7 y 160,2, con error estándar 39,71. De Neyman: 86,5; 118,2; 78,4 y 116,9, con 38,38, porque La Loma es el barrio más variable ($S=1\,122{,}59$) y el Sur el menos ($S=572{,}59$). Óptima con costos de 16, 9, 9 y 4 pesos por entrevista: 59,4; 108,2; 71,8 y 160,6, con 39,65 y un costo de 3 213.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-4))

*Diagrama: **El reparto óptimo es el fondo de una curva plana.** Con solo La Loma y el Sur: a la izquierda, con 100 hogares en total, la varianza según cuántos van a La Loma (la proporcional manda 27,4 y Neyman 42,5, en el mínimo); a la derecha, con un presupuesto fijo de 1 000 pesos y costos de 16 y 4, el mínimo está en 37,3 hogares de La Loma y Neyman, que ignora los costos, queda a 1,12 veces de la varianza mínima.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-6))

**Con Valle Claro.** Con los cuatro barrios y $n=400$, la proporcional da error estándar $39{,}71$ y Neyman $38{,}38$, un efecto de diseño de $0{,}808$ y $0{,}755$ frente al aleatorio simple. Con costos por entrevista de $16$, $9$, $9$ y $4$ pesos (La Loma es el barrio caro de llegar, el Sur el barato), la asignación óptima de [(3.3)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-opt) con $n=400$ reparte $59{,}4;\ 108{,}2;\ 71{,}8$ y $160{,}6$ hogares, con error estándar $39{,}65$ y un costo de $3\,213$ pesos. Con ese **mismo** dinero, la proporcional entrevista a 399 hogares y da $39{,}77$, y la de Neyman, que ignora los costos, entrevista a solo 355 y da $40{,}85$: peor que la proporcional.

> **Laboratorio interactivo: Proporcional contra Neyman: mueve la variabilidad de cada estrato y mira cuántos hogares asigna cada regla**
>
> El laboratorio estira o encoge, dentro de cada barrio, la dispersión del ingreso (sin tocar la media del barrio), con lo que mueves cada $S_h$. Muestra, en barras, cuántos hogares asigna la proporcional y cuántos Neyman, los dos errores estándar exactos de [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) y los histogramas de 1 000 muestras de cada regla con la media verdadera marcada. ¿Qué pasa cuando las cuatro desviaciones son iguales? ¿Cuánto gana Neyman cuando La Loma es tres veces más variable?
>
> El multiplicador estira o encoge, dentro de cada barrio, la distancia de cada hogar a la media de su barrio: la media del barrio no cambia y su desviación S_h queda multiplicada. La proporcional reparte según N_h; la de Neyman, según N_hS_h. Abajo, 1 000 muestras de cada regla sobre la población así modificada.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-lab-2

> **Laboratorio interactivo: Asignación óptima con costos: mueve el costo por entrevista en cada estrato y mira cómo se reparte la muestra según $N_hS_h/\sqrt{c_h}$**
>
> Con un presupuesto $C$ fijo, las tres reglas entrevistan a tantos hogares como el dinero alcance con su reparto. Mueves el costo de cada barrio y el presupuesto, y ves las barras de $n_h$ de cada regla, los errores estándar exactos y las participaciones $N_hS_h/\sqrt{c_h}$ de [(3.3)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-opt). ¿Cuánto debe costar la entrevista en La Loma para que la óptima le asigne menos hogares que la proporcional? ¿Con qué costos iguales coincide con Neyman?
>
> Las tres reglas gastan exactamente el presupuesto C: cada una entrevista tantos hogares como el dinero alcance con su reparto. La óptima pone n_h proporcional a N_hS_h/√c_h: más hogares donde el barrio es grande y variable, menos donde la entrevista es cara.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-lab-3

## Cálculo del tamaño de muestra

> **Imagínalo así.** Para pagar un presupuesto de entrevistas hay que saber cuántas entrevistas se necesitan para una precisión dada. En el aleatorio simple hacía falta una sola desviación; aquí hay una por estrato, y la cuenta usa el promedio ponderado de todas.

Se quiere que el margen de error del intervalo del $95\,\%$ no pase de $e$, es decir $\operatorname{Var}(\bar y_{st})\le V=(e/z)^2$. Si la muestra se reparte con proporciones fijas $n_h=na_h$ ($a_h\ge0$, $\sum a_h=1$), [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) es $\frac1n\sum_hW_h^2S_h^2/a_h-\frac1N\sum_hW_hS_h^2$, y despejando $n$:

$$
n=\frac{\sum_hW_h^2S_h^2/a_h}{V+\frac1N\sum_hW_hS_h^2},\qquad
n_{prop}=\frac{\sum_hW_hS_h^2}{V+\frac1N\sum_hW_hS_h^2},\qquad
n_{Ney}=\frac{\big(\sum_hW_hS_h\big)^2}{V+\frac1N\sum_hW_hS_h^2}.\tag{3.4}
$$

La segunda sale con $a_h=W_h$ y la tercera con $a_h=W_hS_h/\sum_kW_kS_k$.

**Con Valle Claro.** Para un margen de $e=50$ pesos en el ingreso medio al $95\,\%$: el aleatorio simple pide $n_0=1\,250{,}3$ y, con la corrección por población finita, **1 110** hogares; la estratificación por barrio con asignación proporcional pide $916{,}1$ y se redondea a **917**; con la de Neyman, $858{,}5$, es decir **859**. Con la misma precisión, estratificar ahorra unas 190 entrevistas, y la asignación de Neyman, otras 58. Como las $S_h$ no se conocen, se toman de una encuesta anterior y el tamaño se revisa al ver las primeras.

## Cuándo estratificar no ayuda

> **Imagínalo así.** Separar las naranjas en cajas por el color del camión que las trajo no dice nada sobre su dulzura: las cajas salen igual de variadas por dentro que el montón entero. Los grupos solo ayudan si los miembros de un grupo se parecen entre sí más que a los de otros.

Hay que decir con precisión cuánto gana la proporcional. El resultado de fondo es una descomposición de la varianza en lo de **dentro** y lo **entre** estratos.

**Proposición 3.4** (la proporcional contra el aleatorio simple). Con $n_h=nW_h$ ($f_h=f$ en todos los estratos),

$$
\operatorname{Var}_{MAS}-\operatorname{Var}_{prop}=\frac{1-f}{n}\cdot\frac1{N-1}\Big[N\sum_hW_h(\bar Y_h-\bar Y)^2-\sum_h(1-W_h)S_h^2\Big].\tag{3.5}
$$

Es decir, la estratificación proporcional quita del aleatorio simple la variación **entre** las medias de los estratos, y solo puede perder por un término de orden $1/N$ que desaparece cuando no hay diferencia entre medias.

**Demostración · [Proposición 3.4](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#mue03-prop-simple).** Por la proporcional, $\operatorname{Var}_{prop}=\frac{1-f}n\sum_hW_hS_h^2$ y $\operatorname{Var}_{MAS}=\frac{1-f}nS^2$, así que la diferencia es $\frac{1-f}n\big(S^2-\sum_hW_hS_h^2\big)$. Falta calcular $S^2-\sum W_hS_h^2$. La suma de cuadrados total se parte, por la identidad de la suma de cuadrados dentro y entre grupos ($y_i-\bar Y=(y_i-\bar Y_h)+(\bar Y_h-\bar Y)$ y el término cruzado suma cero dentro de cada estrato), en

$$
(N-1)S^2=\sum_h(N_h-1)S_h^2+\sum_hN_h(\bar Y_h-\bar Y)^2 .
$$

Como $\sum_h(N_h-1)S_h^2=N\sum_hW_hS_h^2-\sum_hS_h^2$ y $N_h=NW_h$, resulta

$$
(N-1)\Big(S^2-\sum_hW_hS_h^2\Big)=\sum_hW_hS_h^2-\sum_hS_h^2+N\sum_hW_h(\bar Y_h-\bar Y)^2,
$$

y como $\sum_hW_hS_h^2-\sum_hS_h^2=-\sum_h(1-W_h)S_h^2$, se obtiene [(3.5)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-dif). $\blacksquare$

∎

El corchete tiene un término positivo que crece con $N$, $N\sum W_h(\bar Y_h-\bar Y)^2$, y otro que no depende de $N$ y es chico. Con Valle Claro, el primero vale $N\cdot156\,444=1{,}539\times10^9$ y el segundo, $2{,}5\times10^6$: seiscientas veces menos. Con los pesos $W_h$, la varianza por hogar se parte en $657\,424$ pesos² de dentro de los barrios y $156\,444$ entre sus medias, que suman $813\,869$ (los sumandos están redondeados); la $S^2$ exacta, con $N-1$, es $813\,628$, y los $241$ de diferencia son justo el término de orden $1/N$ de [(3.5)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-dif). La estratificación proporcional quita la parte de entre.

Y hay tres casos en que no ayuda, con el mismo origen:

1. **Los estratos no separan el valor que se mide.** Si las medias $\bar Y_h$ son todas iguales, el corchete de [(3.5)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-dif) es negativo: $\operatorname{Var}_{prop}\ge\operatorname{Var}_{MAS}$, por un término de orden $1/N$ (el ejercicio 5 lo demuestra). En la ciudad, estratificar por el número de hogar módulo 4 (el resto de dividirlo entre 4) da un efecto de diseño de $1{,}0002$. La proporción con internet, estratificada por barrio, baja el error de $0{,}0241$ a $0{,}0239$ solamente.
2. **Los estratos son demasiados para la muestra.** Con cada estrato hace falta $n_h\ge2$ para estimar $S_h^2$, y los estratos con $n_h$ pequeño dan estimadores de varianza inestables. Los rendimientos decrecen deprisa, como muestra la figura de $K$ estratos.
3. **Las $S_h$ de la asignación están mal.** Una asignación de Neyman con desviaciones equivocadas puede ser peor que la proporcional; por eso la proporcional es el valor por omisión.

*Diagrama: **La varianza por hogar, partida en lo de dentro y lo de entre.** A la izquierda, el aleatorio simple paga toda la varianza ($813\,869$ con los pesos $W_h$; la $S^2$ con $N-1$ vale $813\,628$, 241 menos, de orden $1/N$) y la estratificación proporcional solo la de dentro ($657\,424$); la parte entre estratos ($156\,444$) es lo que se quita. A la derecha, los tres errores estándar del ingreso medio con $n=400$: $44{,}17$, $39{,}71$ y $38{,}38$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-5))

*Diagrama: **El efecto de diseño según cuánto se separan las medias.** La razón $\operatorname{Var}_{prop}/\operatorname{Var}_{MAS}$ del ingreso en Valle Claro cuando la separación de las medias de los barrios se multiplica por un factor: con 0 (todas las medias iguales) vale $1{,}0004$, apenas más de 1; con 1 (la ciudad real) vale $0{,}808$; con 1,5, baja a $0{,}65$. Aparte, estratificar al azar da $1{,}0002$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-9))

> **Laboratorio interactivo: Cuándo estratificar no ayuda: haz que todos los estratos tengan la misma media y mira la varianza igualarse a la del aleatorio simple**
>
> El laboratorio resta a cada hogar lo que su barrio se aparta de la media de la ciudad, en la proporción que elijas: con 1 son los barrios reales, con 0 todos tienen la misma media y con 1,5 se separan más. También puedes estratificar por el número de hogar módulo 4 (el resto de dividirlo entre 4), que es al azar. Dibuja la varianza por hogar partida en «dentro» y «entre», el efecto de diseño exacto y los histogramas de 2 000 muestras de cada diseño. ¿Con qué separación ya no se distinguen los dos histogramas?
>
> Con «separación» = 1 los barrios tienen sus medias reales; con 0 todos tienen la misma media (se resta a cada hogar lo que su barrio se aparta de la media de la ciudad, sin tocar la variación de dentro). La estratificación proporcional solo quita la parte «entre»: si no hay, queda igual al aleatorio simple.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-lab-5

## Técnicas de estratificación: la regla de la raíz acumulada de Dalenius-Hodges

> **Imagínalo así.** Para repartir una carretera en cuatro tramos de inspección equivalentes no se corta en cuatro partes de igual longitud: se corta donde cada tramo tenga la misma «cantidad de trabajo», y los tramos con muchos cruces y desvíos se acortan. La regla de Dalenius y Hodges hace eso con el eje de la variable.

Si el valor que se mide se conoce, aunque sea aproximado, para todo el marco (el ingreso de un registro anterior, las ventas de un año atrás, el tamaño de la empresa), se pueden trazar los estratos con esa **variable de estratificación** $x$ y no con una división administrativa. El problema es dónde cortar. La **regla de Dalenius y Hodges** (*cumulative square-root-of-frequency rule*, de 1959) da una respuesta práctica en cuatro pasos:

1. Se agrupa $x$ en clases de igual ancho y se cuenta la frecuencia $\varphi_j$ de cada clase $j$.
2. Se toma $\sqrt{\varphi_j}$ en cada una.
3. Se acumulan, $\sum_{k\le j}\sqrt{\varphi_k}$.
4. Se corta el total acumulado en $L$ partes iguales y se bajan los cortes a la variable.

*Diagrama: **Los cuatro pasos de Dalenius-Hodges.** Del histograma de frecuencias (muy alto a la izquierda) a la raíz de cada barra (más plano), a la suma acumulada y a su corte en $L$ partes iguales, cuyos cortes se bajan al eje del ingreso: 1 100, 1 800 y 2 900 pesos para $L=4$ con clases de 100 pesos.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-7))

Hay un argumento de por qué la raíz: es una aproximación válida con estratos estrechos, que no se demuestra aquí con todo rigor.

**Proposición 3.5** (la raíz de la densidad (heurística de estratos estrechos)). Sea $x$ con densidad $g$ en $[a,b]$. Si se usan muchos estratos y cada uno es tan estrecho que la densidad es casi constante en él, la suma $\sum_hW_hS_h$ de la asignación de Neyman se minimiza cuando los cortes dejan **la misma cantidad** $\int\sqrt{g(x)}\,dx$ en cada estrato, y entonces

$$
\operatorname{Var}_{Ney}(\bar y_{st})\approx\frac1{12\,n\,L^2}\Big(\int_a^b\sqrt{g(x)}\,dx\Big)^4 ,
$$

si la variable de interés es $x$ misma y se ignora la corrección por población finita.

**Demostración · [Proposición 3.5](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#mue03-dh).** Sea $w(x)$ el ancho local del estrato en $x$. Dentro de un estrato estrecho, $x$ es casi uniforme, así que $S_h\approx w_h/\sqrt{12}$ y el peso es $W_h\approx g_hw_h$ (con $g_h$ la densidad allí), de modo que $W_hS_h\approx g_hw_h^2/\sqrt{12}$. El número de estratos por unidad de $x$ es $1/w(x)$, así que la suma sobre estratos es la integral

$$
\sum_hW_hS_h\approx\frac1{\sqrt{12}}\int g(x)\,w(x)\,dx,\qquad\text{con la restricción}\qquad\int\frac{dx}{w(x)}=L .
$$

Se minimiza con un multiplicador de Lagrange (*Lagrange multiplier*, un número auxiliar $\lambda$ que mete la restricción en lo que se minimiza): el lagrangiano es $g\,w+\lambda/w$ y su derivada respecto de $w$, $g-\lambda/w^2$, se anula si $g=\lambda/w^2$, es decir $w(x)=\sqrt{\lambda/g(x)}\propto1/\sqrt{g(x)}$. Eso dice que la densidad de cortes, $1/w$, es proporcional a $\sqrt g$: cada estrato contiene el mismo $\int\sqrt g\,dx=\frac1L\int_a^b\sqrt g$. Al sustituir, $\int g\,w\,dx=\sqrt\lambda\int\sqrt g\,dx$ y, de la restricción, $\int dx/w=\int\sqrt{g/\lambda}\,dx=L$, o sea $\sqrt\lambda=\int\sqrt g/L$; luego $\sum_hW_hS_h\approx\frac1{\sqrt{12}\,L}\big(\int\sqrt g\big)^2$, y $\operatorname{Var}_{Ney}\approx(\sum W_hS_h)^2/n$ da la fórmula. $\blacksquare$

∎

Dos consecuencias prácticas. La regla trabaja con las frecuencias de clases, no con la densidad, y por eso no hace falta ajustar ninguna distribución: basta el histograma. Y la varianza baja como $1/L^2$ (el error estándar, como $1/L$) mientras los estratos sigan siendo estrechos; después se llega a un piso, que es la parte que ninguna variable auxiliar explica.

**Con Valle Claro.** Si se supone que el ingreso de cada hogar está en un registro anterior, la regla con clases de 100 pesos (102 clases hasta 10 190) y $L=4$ da los cortes **1 100, 1 800 y 2 900** pesos y estratos de 3 830, 3 305, 2 016 y 687 hogares, con desviaciones de 204, 200, 298 y **1 054**: el último estrato, el de la cola, agrupa a pocos hogares con una dispersión enorme. Con $n=400$ y asignación de Neyman, los hogares se reparten $113;\ 95;\ 87;\ 105$, y el error estándar del ingreso medio es **13,60**, contra $38{,}38$ de los barrios y $44{,}17$ del aleatorio simple. Con $L=3$ el error es $17{,}74$; con $L=5$, $11{,}04$: baja casi como $1/L$. Es una ventaja de laboratorio, porque supone conocer el ingreso de todos; con una variable parecida la ganancia es menor, pero sigue siendo grande: el gasto del hogar, estratificado por el número de personas (1, 2 a 3, 4 a 5 y 6 o más), baja de un error estándar de $27{,}88$ en el aleatorio simple a $15{,}36$ con Neyman.

*Diagrama: **Dalenius-Hodges sobre el ingreso de Valle Claro.** Arriba, el histograma del ingreso (clases de 100 pesos) coloreado por estrato, con los cortes en 1 100, 1 800 y 2 900. Abajo, la suma acumulada de las raíces de las frecuencias (total $625{,}4$) partida en cuatro tramos de $156{,}4$. A la derecha, la tabla de estratos y los errores estándar: $44{,}17$ (simple), $38{,}38$ (barrios con Neyman), $17{,}34$ y $13{,}60$ (Dalenius-Hodges con proporcional y con Neyman).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-8))

> **Laboratorio interactivo: Dalenius-Hodges paso a paso: acumula la raíz de las frecuencias del ingreso y mira dónde caen los cortes de los estratos**
>
> El laboratorio recorre los cuatro pasos de la regla con el ingreso (o el gasto): primero las frecuencias por clase, después su raíz, la suma acumulada y los cortes. Cambias el ancho de la clase y el número de estratos $L$. Al final da, para cada estrato, $N_h$, $S_h$ y los hogares de cada asignación, el error estándar exacto frente a los barrios y el observado en 2 000 muestras. ¿Cambian mucho los cortes si el ancho de clase pasa de 100 a 300 pesos? ¿Qué le pasa al último estrato?
>
> La regla de Dalenius y Hodges: (1) cuenta cuántos hogares caen en cada clase; (2) toma la raíz cuadrada de cada frecuencia; (3) acumúlalas; (4) corta el eje acumulado en L partes iguales y baja los cortes a la variable. Al final se compara la precisión con los barrios, con 2 000 muestras estratificadas con asignación de Neyman.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-lab-4

## Posestratificación

> **Imagínalo así.** Se pregunta a la salida de una estación de metro, sin saber a quién se verá, y se descubre al terminar que hubo muchos más jóvenes de lo que la ciudad tiene. No se puede repetir la encuesta, pero se sabe cuántos jóvenes hay en la ciudad: se vuelve a pesar a cada grupo por su peso verdadero. Eso es posestratificar.

A veces los estratos se conocen en la población (el censo dice cuántos hogares hay en cada barrio) pero **no se conocen para cada unidad del marco** antes de sortear, y el diseño fue un aleatorio simple. Después de la entrevista se ve a qué barrio pertenece cada hogar de la muestra. La **posestratificación** (*poststratification*) forma los estratos con la muestra y reajusta con los pesos conocidos:

$$
\bar y_{post}=\sum_{h=1}^LW_h\,\bar y_h ,\tag{3.6}
$$

con $\bar y_h$ el promedio de los $n_h$ hogares de la muestra que resultaron del estrato $h$ y $W_h=N_h/N$ el peso verdadero. Tiene la misma forma que [(3.1)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-est), pero ahora los $n_h$ son **aleatorios**.

**Proposición 3.6** (la varianza de la posestratificación). Si todos los $n_h\ge1$, $\bar y_{post}$ es condicionalmente insesgado dado el vector $(n_1,\dots,n_L)$, con varianza condicional $\sum_hW_h^2(1-n_h/N_h)S_h^2/n_h$. Sin condicionar, para $n$ grande,

$$
\operatorname{Var}(\bar y_{post})\approx\frac{1-f}{n}\sum_hW_hS_h^2+\frac1{n^2}\sum_h(1-W_h)S_h^2 ,\tag{3.7}
$$

es decir, la de la estratificación proporcional más un término de orden $1/n^2$ que es el precio de no haber fijado los $n_h$.

La idea de la demostración. Dado el vector de tamaños, la muestra de cada estrato es aleatoria simple de tamaño $n_h$ (por simetría, los hogares que cayeron ahí son una muestra al azar del estrato), y vale [Teorema 3.2](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#mue03-var-est) con esos $n_h$. Falta promediar sobre los $n_h$ aleatorios, que se reparten como una binomial (hipergeométrica) de media $nW_h$ y varianza aproximada $nW_h(1-W_h)$. Con el método delta (*delta method*, aproximar una función de una variable aleatoria por su recta tangente en la media), $E(1/n_h)\approx\frac1{nW_h}+\frac{1-W_h}{n^2W_h^2}$, y al sustituir en la varianza condicional el primer sumando da la proporcional y el segundo, el término de $1/n^2$. Los detalles (hay que cuidar el evento $n_h=0$) están en los libros de la lista final.

**Con Valle Claro.** Una muestra aleatoria simple de 400 hogares con la semilla 2026 trajo 57, 120, 73 y 150 hogares de los cuatro barrios, cuando lo esperado era $60{,}5;\ 116{,}6;\ 62{,}7$ y $160{,}2$: tiene menos hogares del Sur y de La Loma que su peso, y su ingreso medio, $1\,466{,}0$, queda bajo; además, las medias de los barrios en la muestra salieron bajas (2 015,8 en La Loma contra 2 142,89 verdadera). Al reponderar con los $W_h$ conocidos, el estimador de [(3.6)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-post) da $1\,450{,}2$: en esta muestra la posestratificación no acierta (la verdad es $1\,493{,}82$) pero una muestra no prueba un método. En promedio sí gana: por [(3.7)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-varpost) el error estándar es $39{,}91$, casi el $39{,}71$ de la proporcional con $n_h$ fijos, contra $44{,}17$ del simple. La práctica del capítulo lo mide.

*Diagrama: **La posestratificación.** De la muestra simple de 400 hogares se cuentan los que salieron de cada barrio y se reponderan con el peso conocido $W_h$: el estimador es $\sum W_h\bar y_h$. A la derecha, los números de la muestra de semilla 2026 y la fórmula de la varianza aproximada, con su término extra.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-10))

La posestratificación es la puerta de entrada a la **calibración** (*raking*): cuando hay varias variables conocidas (barrio, edad, sexo) y no se puede cruzar todas, se ajustan los pesos para reproducir cada marginal. Se trata en el [cap. 9](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html), junto con la no respuesta.

### Práctica (en la terminal): Con `pandas.groupby().sample`, saca muestras estratificadas de Valle Claro con asignación proporcional y de Neyman, por barrio y con los estratos de Dalenius-Hodges, y compara el error estándar con la fórmula

Vas a sacar 2 000 muestras de 400 hogares con cada diseño y comparar la desviación de las estimaciones con el error estándar exacto de [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var). Trabaja en la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html), con el entorno activado (allí están `poblacion.py` y el entorno con NumPy, pandas y Matplotlib):

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. Guarda este programa como `estratificado.py` en la carpeta.

```
"""Muestreo estratificado en Valle Claro: asignación proporcional y de Neyman, por barrio y por estratos de Dalenius-Hodges.
Uso: python estratificado.py   (en la carpeta muestreo, con el entorno activado; escribe estratificado.png)"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from poblacion import ciudad

df = pd.DataFrame(ciudad())
N = len(df)
n = 400
media_verdadera = df["ingreso"].mean()
rng = np.random.default_rng(2026)
print(f"N = {N}, ingreso medio verdadero = {media_verdadera:.2f}")

def repartir(pesos, n):
    """Reparte n hogares en proporción a los pesos y redondea sin perder ni sobrar ninguno."""
    x = n * np.asarray(pesos, float) / np.sum(pesos)
    nh = np.floor(x).astype(int)
    nh[np.argsort(x - nh)[::-1][: n - nh.sum()]] += 1
    return nh

def tabla(estrato):
    g = df.groupby(estrato)["ingreso"]
    return pd.DataFrame({"N_h": g.size(), "media": g.mean(), "S_h": g.std(ddof=1)})

def ee_exacto(t, nh):
    """Error estándar exacto del estimador estratificado de la media, con n_h elegidos por MAS en cada estrato."""
    v = ((t["N_h"] ** 2 * t["S_h"] ** 2 / nh) * (1 - nh / t["N_h"])).sum() / N**2
    return np.sqrt(v)

def estima(grupos, t, nh, rng):
    """Una muestra estratificada: n_h hogares al azar de cada estrato y la media ponderada por W_h = N_h / N."""
    total = 0.0
    for k, g in enumerate(grupos):
        total += t["N_h"].iloc[k] / N * g["ingreso"].sample(n=int(nh[k]), random_state=rng).mean()
    return total

def simula(estrato, regla, repeticiones=2000):
    t = tabla(estrato)
    nh = repartir(t["N_h"] if regla == "proporcional" else t["N_h"] * t["S_h"], n)
    grupos = [g for _, g in df.groupby(estrato)]
    est = np.array([estima(grupos, t, nh, rng) for _ in range(repeticiones)])
    return nh, est, ee_exacto(t, nh)

# 1. Aleatorio simple, para comparar
mas = np.array([df["ingreso"].sample(n=n, random_state=rng).mean() for _ in range(2000)])
ee_mas = np.sqrt((1 - n / N) * df["ingreso"].var(ddof=1) / n)
print(f"\naleatorio simple      exacto {ee_mas:7.2f}   observado {mas.std(ddof=1):7.2f}   promedio {mas.mean():8.2f}")

# 2. Por barrio, proporcional y de Neyman
print("\nestratos = barrio")
print(tabla("barrio").round(2))
resultados = {"simple": mas}
for regla in ("proporcional", "neyman"):
    nh, est, ee = simula("barrio", regla)
    resultados["barrio, " + regla] = est
    print(f"{regla:<13} n_h = {nh}   exacto {ee:7.2f}   observado {est.std(ddof=1):7.2f}   promedio {est.mean():8.2f}")

# 3. Estratos de Dalenius-Hodges sobre el ingreso: clases de 100 pesos, raíz de las frecuencias, acumulada cortada en L partes iguales
L = 4
bordes = np.arange(0, df["ingreso"].max() + 100, 100)
frecuencias, _ = np.histogram(df["ingreso"], bins=bordes)
acumulada = np.cumsum(np.sqrt(frecuencias))
cortes = [bordes[np.searchsorted(acumulada, acumulada[-1] * k / L) + 1] for k in range(1, L)]
print(f"\nDalenius-Hodges con {len(frecuencias)} clases de 100 pesos y L = {L}: cortes en {[int(c) for c in cortes]}")
df["dh"] = np.searchsorted(cortes, df["ingreso"], side="right")
print(tabla("dh").round(2))
for regla in ("proporcional", "neyman"):
    nh, est, ee = simula("dh", regla)
    resultados["Dalenius-Hodges, " + regla] = est
    print(f"{regla:<13} n_h = {nh}   exacto {ee:7.2f}   observado {est.std(ddof=1):7.2f}   promedio {est.mean():8.2f}")

# 4. Posestratificación: muestras simples de 400 hogares, reponderadas por barrio con los N_h conocidos
W = df.groupby("barrio").size() / N
post = []
for _ in range(2000):
    m = df.sample(n=n, random_state=rng)
    post.append((W * m.groupby("barrio")["ingreso"].mean()).sum())
post = np.array(post)
tb = tabla("barrio")
aprox = np.sqrt((1 - n / N) / n * (W * tb["S_h"] ** 2).sum() + ((1 - W) * tb["S_h"] ** 2).sum() / n**2)
print(f"\nposestratificado      aproximado {aprox:7.2f}   observado {post.std(ddof=1):7.2f}   promedio {post.mean():8.2f}")
resultados["posestratificado"] = post

# 5. Figura
fig, ejes = plt.subplots(1, 2, figsize=(11, 4), sharey=True)
for ax, claves in zip(ejes, (["simple", "barrio, proporcional", "barrio, neyman"], ["simple", "Dalenius-Hodges, proporcional", "Dalenius-Hodges, neyman"])):
    for c in claves:
        ax.hist(resultados[c], bins=np.linspace(1250, 1750, 80), alpha=0.55, label=c)
    ax.axvline(media_verdadera, color="k", ls="--", lw=1)
    ax.set_xlabel("ingreso medio estimado")
    ax.legend(fontsize=8)
plt.tight_layout()
plt.savefig("estratificado.png", dpi=120)
plt.show()
```

2. Ejecútalo (tarda unos 25 segundos):

```
python estratificado.py
```

**Qué observar:** que las desviaciones observadas de las 2 000 muestras se acercan al error estándar exacto, y que el promedio de las estimaciones queda en $1\,494$, casi la media verdadera ($1\,493{,}82$): ningún diseño tiene sesgo. El aleatorio simple da $43{,}83$ contra $44{,}17$ exacto. Por barrio, la proporcional da $39{,}04$ (exacto $39{,}72$) y Neyman $39{,}71$ (exacto $38{,}38$): con 2 000 muestras la desviación observada tiene un error relativo de $1/\sqrt{2\cdot1\,999}\approx1{,}6\,\%$, y por eso la ventaja de Neyman por barrio ($3{,}4\,\%$) queda dentro del ruido y hasta puede salir al revés; hay que subir las repeticiones para verla. Con los estratos de Dalenius-Hodges no hay duda: $17{,}19$ con la proporcional y $13{,}56$ con Neyman (exactos $17{,}33$ y $13{,}60$), contra $\approx39$ de los barrios. La posestratificación da $40{,}75$ observado contra $39{,}91$ aproximado (también dentro del ruido) y un promedio de $1\,492{,}95$. Si `plt.show()` no abre ventana, mira `estratificado.png`.

> **En la práctica.** **Dónde vive la estratificación.** Casi toda encuesta oficial de hogares estratifica: por región y por zona urbana o rural en las encuestas de hogares de los institutos de estadística, por tamaño de empresa y sector en las encuestas económicas (con Neyman, porque unas pocas empresas grandes concentran casi todo el valor), y por departamento en las encuestas de salud. Las encuestas de las Demographic and Health Surveys y la Current Population Survey de Estados Unidos son ejemplos públicos de diseños estratificados en varias etapas. La auditoría por muestreo estratifica las facturas por monto, para revisar a todas las grandes y solo una parte de las pequeñas. En los paquetes, el diseño estratificado se declara con `strata =` en `survey::svydesign` de R y se sortea con `sampling::strata`; en Python, `pandas.DataFrame.groupby().sample` hace el sorteo por estrato y el paquete `samplics` calcula las estimaciones.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Una población de $N=1\,000$ hogares tiene dos estratos, $N_1=600$ y $N_2=400$. De una muestra estratificada salieron $n_1=30$ hogares con $\bar y_1=50$ y $s_1^2=100$, y $n_2=20$ con $\bar y_2=80$ y $s_2^2=225$. Calcula $\bar y_{st}$ y su error estándar estimado. ¿Es proporcional la asignación?

**Pista.** Usa $W_h=N_h/N$, $f_h=n_h/N_h$ y [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) con $s_h^2$ en lugar de $S_h^2$.

**Solución.** $W=(0{,}6;\ 0{,}4)$, $\bar y_{st}=0{,}6\cdot50+0{,}4\cdot80=62$. Las fracciones son $f_1=f_2=0{,}05$ (la asignación **es** proporcional: $30/600=20/400$). La varianza estimada es $0{,}36\cdot0{,}95\cdot100/30+0{,}16\cdot0{,}95\cdot225/20=1{,}14+1{,}71=2{,}85$, y el error estándar, $1{,}69$.

**Ejercicio 3.2** ★☆☆. Reparte $n=400$ hogares entre los barrios de Valle Claro con asignación proporcional ($N_h=1\,487;\ 2\,867;\ 1\,543;\ 3\,941$). ¿Cuántos hogares quedan en cada barrio al redondear y cómo se corrige para que sumen 400?

**Pista.** $n_h=400N_h/9\,838$. Redondea al entero más cercano y, si la suma no es 400, ajusta el barrio con la mayor parte decimal pendiente (método del mayor resto).

**Solución.** Exactos: $60{,}46;\ 116{,}57;\ 62{,}74;\ 160{,}24$. Al redondear: $60;\ 117;\ 63;\ 160$, que suman 400. (Los enteros por abajo, $60;\ 116;\ 62;\ 160$, suman 398, y los dos hogares que faltan van a los barrios con mayor parte decimal: Norte y Centro.)

**Ejercicio 3.3** ★★☆. Demuestra que con la asignación de Neyman la varianza [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) es $\dfrac{(\sum_hW_hS_h)^2}n-\dfrac1N\sum_hW_hS_h^2$. Compruébalo con Valle Claro, donde $\sum_hW_hS_h=784{,}89$ y $\sum_hW_hS_h^2=657\,424$: ¿cuánto da el error estándar con $n=400$?

**Pista.** Con $n_h=nW_hS_h/\sum_kW_kS_k$, calcula $W_h^2S_h^2/n_h$ y suma.

**Solución.** $\dfrac{W_h^2S_h^2}{n_h}=\dfrac{W_hS_h\sum_kW_kS_k}{n}$, y sumando sobre $h$ queda $(\sum_kW_kS_k)^2/n$; al restar $\frac1N\sum W_hS_h^2$ se obtiene la fórmula. Con la ciudad: $\sum W_hS_h=784{,}89$, su cuadrado es $616\,057$ y entre $400$, $1\,540{,}1$; $\frac1N\sum W_hS_h^2=\frac{657\,424}{9\,838}=66{,}83$. La varianza es $1\,540{,}1-66{,}8=1\,473{,}3$ y el error estándar, $38{,}38$.

**Ejercicio 3.4** ★★☆. Dos estratos con $N_1=N_2=1\,000$, $S_1=10$, $S_2=20$, $c_1=1$ y $c_2=4$ por entrevista y un presupuesto de $C'=1\,000$. Halla $n_1$ y $n_2$ de la asignación óptima y el error estándar de la media estratificada.

**Pista.** $n_h\propto N_hS_h/\sqrt{c_h}$; usa la restricción $n_1+4n_2=1\,000$.

**Solución.** $N_1S_1/\sqrt{c_1}=10\,000$ y $N_2S_2/\sqrt{c_2}=10\,000$: iguales, así que $n_1=n_2$ y $n_1+4n_1=1\,000$ da $n_1=n_2=200$. Con $f_1=f_2=0{,}2$: $\operatorname{Var}=\frac14(0{,}8)\frac{100}{200}+\frac14(0{,}8)\frac{400}{200}=0{,}1+0{,}4=0{,}5$, y el error estándar es $0{,}71$.

**Ejercicio 3.5** ★★☆. Demuestra que si todas las medias de los estratos son iguales, $\bar Y_h=\bar Y$, entonces $\operatorname{Var}_{prop}\ge\operatorname{Var}_{MAS}$, y que la diferencia relativa es de orden $1/N$.

**Pista.** Usa [(3.5)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-dif) con la suma entre estratos igual a cero.

**Solución.** Con $\bar Y_h=\bar Y$, $\operatorname{Var}_{MAS}-\operatorname{Var}_{prop}=-\frac{1-f}{n(N-1)}\sum_h(1-W_h)S_h^2\le0$ porque $W_h<1$: la proporcional es **peor**, pero la diferencia es $\frac{1-f}{n(N-1)}\sum_h(1-W_h)S_h^2$, que es $O(1/N)$ frente a $\operatorname{Var}_{MAS}=\frac{1-f}nS^2$ (su razón es $\sum(1-W_h)S_h^2/((N-1)S^2)\approx(L-1)/N$ si los $S_h$ son parecidos). Con cuatro estratos y $N=9\,838$ el aumento sería del orden de $(L-1)/N$, unos $0{,}03$ a $0{,}04\,\%$, y en la ciudad con estratos al azar se midió $1{,}0002$.

**Ejercicio 3.6** ★★☆. Aplica la regla de Dalenius-Hodges a una variable con seis clases de frecuencias $400;\ 100;\ 36;\ 16;\ 4;\ 4$. Halla dónde cortar con $L=2$ y con $L=3$.

**Pista.** Calcula $\sqrt{\varphi_j}$ y la suma acumulada; el corte $k$ está en la primera clase donde la acumulada llega a $k/L$ del total.

**Solución.** Las raíces son $20;\ 10;\ 6;\ 4;\ 2;\ 2$ y las acumuladas, $20;\ 30;\ 36;\ 40;\ 42;\ 44$. Con $L=2$ el objetivo es $22$: lo alcanza la clase 2 (acumulada $30$), así que se corta **después de la clase 2**. Con $L=3$ los objetivos son $14{,}67$ y $29{,}33$: los alcanzan las clases 1 ($20$) y 2 ($30$): los cortes quedan después de la clase 1 y después de la 2, y el último estrato junta las clases 3 a 6. Observa que la clase 1, con 400 unidades, queda sola.

**Ejercicio 3.7** ★★★. Demuestra que, condicionando en los tamaños $(n_1,\dots,n_L)$ (todos $\ge1$), el estimador posestratificado $\bar y_{post}$ de [(3.6)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-post) es insesgado para $\bar Y$ y tiene varianza $\sum_hW_h^2(1-n_h/N_h)S_h^2/n_h$. ¿Por qué eso implica que el estimador es insesgado sin condicionar?

**Pista.** Dado el vector de tamaños, la muestra de cada estrato es una muestra aleatoria simple de tamaño $n_h$ del estrato; usa [Teorema 3.2](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#mue03-var-est).

**Solución.** Un aleatorio simple de $n$ hogares, visto estrato por estrato, es una muestra de $n_h$ hogares de cada estrato; condicionando en los $n_h$, el conjunto de hogares que cayeron en $U_h$ es equiprobable entre las $\binom{N_h}{n_h}$ muestras posibles, o sea aleatorio simple, y los estratos son independientes entre sí. Por eso valen las partes del teorema [Teorema 3.2](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#mue03-var-est): $E(\bar y_{post}\mid n_1,\dots,n_L)=\bar Y$ y la varianza condicional es la dicha. Como la esperanza condicional es constante igual a $\bar Y$, la ley de la esperanza total da $E(\bar y_{post})=\bar Y$ (en el evento de probabilidad casi uno en que ningún $n_h$ es cero).

**Ejercicio 3.8** ★★★. Con Valle Claro, usa [(3.3)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-opt) con $n$ fijo y costos iguales para calcular cuántos hogares más hay que entrevistar con asignación proporcional que con la de Neyman para tener el mismo error estándar que Neyman con $n=400$. (Pista numérica: $\sum W_hS_h^2/N$ vale $66{,}83$.)

**Pista.** Iguala $\frac1n\sum W_hS_h^2-\frac1N\sum W_hS_h^2$ con la varianza de Neyman, $1\,473{,}3$, y despeja $n$.

**Solución.** La proporcional tiene varianza $\frac{657\,424}{n}-66{,}83$. Igualada a $1\,473{,}3$: $\frac{657\,424}{n}=1\,540{,}1$, de donde $n=426{,}8$: unos $27$ hogares más (el $6{,}7\,\%$) para igualar a Neyman. La ganancia de Neyman por barrio es moderada porque las desviaciones de los barrios ($573$ a $1\,123$) no difieren tanto como las de los estratos de Dalenius-Hodges ($200$ a $1\,054$).

## Con la IA

### Prompt para la IA: Revisa mi diseño estratificado

```
Te paso el marco con las variables que conozco de cada unidad, la variable principal que voy a estimar, el tamaño de muestra y el presupuesto. Propón una estratificación y comprueba, en este orden: si los estratos separan la variable principal (si las medias de los estratos son distintas y las desviaciones de dentro son menores que la total), qué asignación conviene (proporcional si no conozco las desviaciones, Neyman o con costos si las conozco), si algún estrato queda con $n_h<2$ y qué pasa con el estimador de varianza, y cuánto cambia el efecto de diseño frente a un aleatorio simple del mismo tamaño. Si te falta la desviación de algún estrato, dime de dónde puedo sacarla.
```

## La idea clave

Estratificar es sortear por separado dentro de grupos conocidos de antemano: el estimador es $\bar y_{st}=\sum W_h\bar y_h$, insesgado, con varianza $\sum W_h^2(1-f_h)S_h^2/n_h$. Cómo se reparte $n$ decide la precisión: la proporcional ($n_h\propto N_h$) nunca es peor que el aleatorio simple salvo por un término de orden $1/N$ y quita la variación **entre** estratos; la de Neyman ($n_h\propto N_hS_h$) y la óptima con costos ($n_h\propto N_hS_h/\sqrt{c_h}$) son el mínimo, por Cauchy-Schwarz. En Valle Claro, con $n=400$, el error estándar del ingreso baja de $44{,}17$ a $39{,}71$ (proporcional) y $38{,}38$ (Neyman), y a $13{,}60$ con estratos de Dalenius-Hodges trazados con el propio ingreso. Si las medias de los estratos no se separan, no hay nada que quitar. Cuando los estratos solo se conocen después de sortear, la posestratificación recupera casi todo.

*Estratificar quita del error la variación entre estratos: cuanto más homogéneo cada estrato, más precisión.*

## Pruébate

### Pruébate

- **¿En qué se distingue un estrato de una subpoblación del cap. 2?**
  Respuesta: El estrato se conoce **antes** de muestrear (viene en el marco) y se fija $n_h$; una subpoblación solo se descubre al entrevistar y su tamaño en la muestra es aleatorio.
- **¿Cuándo coinciden $\bar y_{st}$ y la media de toda la muestra?**
  Respuesta: Con asignación proporcional, porque entonces $n_h/n=W_h$.
- **¿Qué parte de la varianza quita la estratificación proporcional?**
  Respuesta: La variación **entre** las medias de los estratos; la de dentro se queda.
- **¿Por qué Neyman puede perder frente a la proporcional?**
  Respuesta: Si los costos difieren mucho o si las $S_h$ con que se asigna están mal, manda hogares adonde no conviene.
- **¿Qué dice Cauchy-Schwarz sobre la asignación óptima?**
  Respuesta: Que la varianza mínima con costo fijo se alcanza cuando $W_hS_h/\sqrt{n_h}$ es proporcional a $\sqrt{c_hn_h}$, es decir $n_h\propto N_hS_h/\sqrt{c_h}$.
- **¿Qué hace la regla de Dalenius-Hodges?**
  Respuesta: Corta el eje de la variable donde la suma acumulada de $\sqrt{\varphi}$ llega a $1/L$, $2/L$, … del total.
- **¿En qué se diferencia posestratificar de estratificar?**
  Respuesta: Los $n_h$ son aleatorios (no se fijaron), y por eso se paga un término extra de orden $1/n^2$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se reparte la muestra cuando hay varias variables de interés a la vez y la asignación óptima de cada una es distinta?
   Pista: busca «multivariate optimal allocation stratified sampling Bethel».
2. ¿Cómo se trazan los estratos cuando hay varias variables auxiliares?
   Pista: busca «optimal stratification multivariate SamplingStrata Kozak».
3. ¿Qué es la asignación de potencia (*power allocation*) y por qué se usa cuando también se quieren estimaciones por región?
   Pista: busca «power allocation Bankier small area estimation».
4. ¿Qué se hace cuando un estrato queda con una sola unidad y no se puede estimar su varianza?
   Pista: busca «collapsed strata variance estimation».
5. ¿Qué es el muestreo estratificado con asignación mínima por dominios y qué cuesta en varianza?
   Pista: busca «design effect unequal weighting Kish».

## Para saber más

### Para saber más

- [Stratified sampling](https://en.wikipedia.org/wiki/Stratified_sampling) · definición, asignaciones y ejemplos, en inglés
- [Cauchy–Schwarz inequality](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Schwarz_inequality) · la desigualdad de la demostración de la asignación óptima, en inglés
- [Neyman allocation](https://en.wikipedia.org/wiki/Neyman_allocation) · la asignación óptima de este capítulo, en inglés
- [Iterative proportional fitting](https://en.wikipedia.org/wiki/Iterative_proportional_fitting) · el raking, que generaliza la posestratificación a varios totales conocidos, en inglés
- [sampling: Survey Sampling](https://cran.r-project.org/package=sampling) · el paquete de R con strata y la selección de muestras
- [survey: Analysis of Complex Survey Samples](https://cran.r-project.org/package=survey) · el paquete de R de Lumley para estimar con diseños estratificados
- [pandas: groupby](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html) · la agrupación de la práctica, de la que sale .sample por estrato
