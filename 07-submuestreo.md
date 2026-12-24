---
titulo: "Submuestreo en dos y más etapas"
curso: "Muestreo y control de calidad"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/mate-muestreo/07-submuestreo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Submuestreo en dos y más etapas

*Con 3 600 pesos para entrevistar a los hogares de Valle Claro, un entrevistador que visita 54 hogares sorteados en toda la ciudad (cada uno en una manzana distinta, con su viaje) estima el ingreso medio con un error estándar de 122,4 pesos. Si en cambio visita 10 manzanas enteras, el error sube a 148,3, porque los vecinos se parecen. Y si sortea 40 manzanas y entrevista a solo 5 hogares en cada una, el error baja a 89,3: la misma plata, casi la mitad de varianza. Este capítulo explica por qué la varianza de un diseño en etapas se parte en una pieza por etapa, cómo se reparte un presupuesto entre ellas, qué estimador usar cuando las manzanas tienen tamaños distintos y cuándo una muestra sale autoponderada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/07-submuestreo.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html) mostró el trato de los conglomerados: visitar manzanas enteras es barato y poco preciso, porque los hogares de una manzana se parecen y el último hogar de la manzana casi no agrega información. Medir las manzanas enteras es el diseño **monoetápico** (*single-stage*). Este capítulo propone la salida natural: **no medir toda la manzana**. Se sortean manzanas y, dentro de cada una, solo algunos hogares. Se llama **submuestreo** (*subsampling*) o muestreo **en etapas** (*multistage sampling*), y es el diseño de casi todas las encuestas de hogares del mundo.

**Observación 7.1** (La encuesta de Valle Claro). Todo es ficticio, como se dijo en el [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html). La oficina de estadística de Valle Claro quiere el ingreso medio mensual de sus $9\,838$ hogares en pesos ($\bar Y=1\,493{,}82$, que la oficina no conoce). El marco es el registro de hogares del último censo, que lista las **200 manzanas** y cuántos hogares tiene cada una (de 20 a 80, media $49{,}19$). Aquí se agrega un presupuesto: llegar a una manzana (el traslado, los permisos, buscar la dirección) cuesta $c_1=60$ pesos, y cada entrevista dentro de ella, $c_2=6$. El presupuesto del capítulo es $C=3\,600$ pesos.

*Diagrama: **Valle Claro en dos etapas.** A la izquierda, el mapa de 20 por 10 manzanas con sus cuatro barrios como franjas; las 40 manzanas sorteadas (primera etapa) están rellenas. A la derecha, tres de ellas ampliadas con todos sus hogares como puntos: en cada una se sortearon 5 (segunda etapa, puntos grandes) y los demás no se visitan.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-1))

## Descripción: comparación con el monoetápico

> **Imagínalo así.** Para saber a qué sabe una olla de sopa no hay que tomársela: se revuelve y se prueba una cucharada. Una encuesta por conglomerados es tomarse la olla del vecino entera, y una de dos etapas, probar unas cucharadas de varias ollas.

La población se organiza en niveles. Las **unidades primarias de muestreo** (UPM, *primary sampling units*) son los grupos que el marco lista, aquí las manzanas; las **unidades secundarias** (USM, *secondary sampling units*) son lo que hay dentro, aquí los hogares. En un diseño **bietápico** (*two-stage*) hay $K=200$ manzanas, la primera etapa elige $n$ de ellas, la manzana $i$ tiene $M_i$ hogares y la segunda etapa elige $m_i$ de esos hogares; $f_1=n/K$ y $f_{2}=m_i/M_i$ son las fracciones de muestreo de cada etapa, y $N=\sum_iM_i=9\,838$ es el total de hogares (la notación del [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html)). En cada etapa puede usarse un diseño distinto; aquí, salvo que se diga otra cosa, es un aleatorio simple sin reemplazo.

Frente al monoetápico, que mide los $M_i$ hogares de cada manzana elegida, el bietápico saca de la primera etapa la **dispersión geográfica** (se llega a pocas manzanas) y de la segunda **evita medir de más** donde los hogares se parecen. Comparar diseños pide poner el mismo costo. Con los 3 600 pesos de Valle Claro, y suponiendo que el aleatorio simple visita cada hogar por separado (cada uno cuesta $c_1+c_2=66$):

| Diseño | Hogares | Estimador | Error estándar del ingreso medio |
|---|---|---|---|
| Aleatorio simple | 54 | media simple | 122,4 |
| Monoetápico: 10 manzanas enteras | 492 | razón | 148,3 |
| Bietápico: 40 manzanas, 5 hogares en cada una | 200 | proporcional al tamaño, con reemplazo | 89,3 |

El monoetápico usa el **estimador de razón** (*ratio estimator*) del [cap. 4](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html) y el bietápico, el sorteo con probabilidad proporcional al tamaño (*probability proportional to size*, PPS) y reemplazo; ambos se explican en la sección 3 y bastan aquí como etiquetas.

El monoetápico mide 492 hogares y el bietápico 200, pero el bietápico gana: reparte la plata entre más manzanas, y eso baja la parte de la varianza que viene de que las manzanas son distintas entre sí. La correlación intraclase (*intraclass correlation*) del ingreso en las manzanas ($\rho=0{,}2418$, [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html)) es la razón: con $\bar m$ hogares por manzana, el efecto de diseño (*design effect*) $1+(\bar m-1)\rho$ crece con $\bar m$, y submuestrear mantiene $m$ chico. Con 40 manzanas y 5 hogares el efecto de diseño frente a un aleatorio simple de 200 hogares es $2{,}00$, casi $1+(5-1)\cdot0{,}24=1{,}96$.

*Diagrama: **El algoritmo del bietápico.** Del marco de manzanas se sortean $n$; para cada una se abre su lista de hogares y se sortean $m$; se mide; con cada manzana se arma su media $\bar y_i$ y de las medias de manzana sale la estimación y su varianza. El costo es $c_1n+c_2nm$: la primera etapa paga por manzana, la segunda por entrevista.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-2))

*Diagrama: **Tres maneras de gastar 3 600 pesos.** Sobre el mismo mapa, una muestra de cada diseño: 54 hogares sueltos (aleatorio simple), 10 manzanas enteras (monoetápico) y 40 manzanas con 5 hogares cada una (bietápico). Debajo de cada mapa, el error estándar del ingreso medio: 122,4; 148,3 y 89,3.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-3))

> **Laboratorio interactivo: Reparte un presupuesto fijo entre manzanas y hogares por manzana y mira dónde está la varianza mínima**
>
> Con el presupuesto $C$ y los costos $c_1$ y $c_2$ que elijas, cada $m$ (hogares por manzana) fija cuántas manzanas se pueden visitar: $n=\lfloor C/(c_1+c_2m)\rfloor$ (parte entera). La primera gráfica es el error estándar exacto del ingreso medio de Valle Claro contra $m$, con el mínimo marcado; mueves $m$ con el deslizador o con un clic en la curva. La segunda es el histograma de 300 estimaciones con semilla del diseño que escogiste, con el verdadero $1\,493{,}82$ en línea discontinua. ¿Qué pasa con el mínimo cuando el viaje a la manzana se vuelve más caro? (Cómo cambia con la correlación intraclase se ve en el laboratorio 07-2.)
>
> Diseño: n manzanas con probabilidad proporcional al número de hogares y m hogares sorteados en cada una, con n = ⌊C / (c₁ + c₂ m)⌋ (parte entera: el presupuesto no se pasa). La curva es la fórmula exacta de la varianza; las 300 muestras la comprueban. Haz clic en la curva para elegir m.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-lab-1

## Unidades primarias de igual tamaño: estimadores y su varianza en dos componentes

Para ver la estructura sin el estorbo de los tamaños distintos, supón que todas las manzanas tienen $M$ hogares y que en cada manzana elegida se sortean $m$ (el mismo para todas).

**Observación 7.2** (Manzanas de 20 hogares). Valle Claro no tiene manzanas iguales, así que para esta sección se recorta: de cada una de las 200 manzanas se toman los 20 primeros hogares del registro, lo que da un marco de $200\times20=4\,000$ hogares con $M=20$ (se dice «la ciudad recortada»). Su ingreso medio es $1\,503{,}36$. Las cifras de esta sección, las del párrafo «Ciudad recortada» de la asignación óptima y las de los ejercicios 1, 2 y 7 son de la recortada; todo lo demás, de la completa.

Sea $\bar Y_i$ la media de la manzana $i$, $\bar Y=\frac1K\sum\bar Y_i$ la media general, y $\bar y_i$ la media de los $m$ hogares sorteados en la manzana $i$. El estimador de la media es el promedio de las medias de las manzanas elegidas, y el del total lo multiplica por $K\cdot M$ (que es $N$, el total de hogares):

$$
\hat{\bar Y}=\bar y=\frac1n\sum_{i\in s_1}\bar y_i,\qquad \hat Y=K\,M\,\bar y .\tag{7.1}
$$

Dos dispersiones gobiernan su varianza: la de las medias de las manzanas entre sí, $S_1^2$, y la de los hogares dentro de una manzana, promediada sobre las manzanas, $S_2^2$:

$$
S_1^2=\frac1{K-1}\sum_{i=1}^K(\bar Y_i-\bar Y)^2,\qquad
S_2^2=\frac1K\sum_{i=1}^KS_{2i}^2,\qquad S_{2i}^2=\frac1{M-1}\sum_{j=1}^{M}(y_{ij}-\bar Y_i)^2 .\tag{7.2}
$$

**Teorema 7.3** (varianza del bietápico de igual tamaño). Con manzanas de $M$ hogares, un aleatorio simple de $n$ manzanas y un aleatorio simple de $m$ hogares en cada una, $\bar y$ es insesgado para $\bar Y$ y

$$
\operatorname{Var}(\bar y)=\frac{1-f_1}{n}\,S_1^2+\frac{1-f_2}{nm}\,S_2^2,\qquad f_1=\frac nK,\ f_2=\frac mM .\tag{7.3}
$$

**Demostración · [Teorema 7.3](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#mue07-var-dos-etapas).** Se condiciona en la muestra $s_1$ de manzanas. Dado $s_1$, la segunda etapa es un aleatorio simple independiente en cada manzana elegida, así que $E(\bar y_i\mid s_1)=\bar Y_i$ y $\operatorname{Var}(\bar y_i\mid s_1)=(1-f_2)S_{2i}^2/m$, con las $\bar y_i$ independientes entre manzanas. Entonces $E(\bar y\mid s_1)=\frac1n\sum_{i\in s_1}\bar Y_i$ y $\operatorname{Var}(\bar y\mid s_1)=\frac1{n^2}\sum_{i\in s_1}(1-f_2)S_{2i}^2/m$.

Se usa la ley de la varianza total, $\operatorname{Var}(\bar y)=\operatorname{Var}\big(E(\bar y\mid s_1)\big)+E\big(\operatorname{Var}(\bar y\mid s_1)\big)$. El primer término es la varianza de la media de un aleatorio simple de $n$ de los $K$ números $\bar Y_i$, que por el [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html) vale $(1-f_1)S_1^2/n$, y de paso $E(\bar y)=E\big(E(\bar y\mid s_1)\big)=\bar Y$. Para el segundo, cada manzana está en $s_1$ con probabilidad $n/K$, de modo que $E\big(\sum_{i\in s_1}S_{2i}^2\big)=\frac nK\sum_iS_{2i}^2=nS_2^2$ y $E\big(\operatorname{Var}(\bar y\mid s_1)\big)=\frac{1}{n^2}\cdot\frac{(1-f_2)\,nS_2^2}{m}$. Sumando los dos términos sale [(7.3)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var). $\blacksquare$

∎

La fórmula tiene **dos componentes**, uno por etapa, y dice cosas útiles. Si $m=M$ (se miden todos los hogares) el segundo término desaparece y queda la varianza del monoetápico; si $n=K$ (se visitan todas las manzanas) el primero desaparece y queda un estratificado donde cada manzana es un estrato. El segundo término baja con $nm$, el total de hogares medidos, pero el primero solo baja con $n$: **medir más hogares dentro de las mismas manzanas no compra precisión en la primera etapa**.

La varianza se estima con la muestra. Sean $s_b^2$ la varianza entre las $n$ medias $\bar y_i$ y $s_w^2$ el promedio de las varianzas muestrales de los $m$ hogares dentro de cada manzana.

**Proposición 7.4** (un estimador insesgado de la varianza). El estimador $v(\bar y)=\dfrac{1-f_1}{n}\,s_b^2+\dfrac{f_1(1-f_2)}{nm}\,s_w^2$ es insesgado para [(7.3)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var).

**Demostración · [Proposición 7.4](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#mue07-var-est).** Dado $s_1$, $s_i^2$ es insesgada para $S_{2i}^2$ (aleatorio simple dentro de la manzana), así que $E(s_w^2)=S_2^2$. Para $s_b^2$ se escribe $\bar y_i=\bar Y_i+e_i$ con $E(e_i\mid s_1)=0$, $\operatorname{Var}(e_i\mid s_1)=(1-f_2)S_{2i}^2/m$ e independientes. La varianza muestral de los $\bar Y_i$ elegidos tiene esperanza $S_1^2$ (cap. 2), y la de los errores aporta, en promedio, $(1-f_2)S_2^2/m$; los productos cruzados tienen esperanza cero. Luego $E(s_b^2)=S_1^2+(1-f_2)S_2^2/m$. Entonces $E\,v=\frac{1-f_1}nS_1^2+\frac{(1-f_1)(1-f_2)}{nm}S_2^2+\frac{f_1(1-f_2)}{nm}S_2^2=\frac{1-f_1}nS_1^2+\frac{1-f_2}{nm}S_2^2$. $\blacksquare$

∎

Cuando $f_1$ es chico (una fracción pequeña de las manzanas) el segundo sumando de $v$ casi no pesa, y basta $s_b^2/n$: la varianza entre las medias de manzana ya contiene, escondido, el error de la segunda etapa. Esa es la **aproximación del conglomerado último** (*ultimate cluster*) que usan los paquetes de encuestas, y la práctica de este capítulo la mira.

**Con la ciudad recortada**, $S_1^2=245\,963$, $S_2^2=636\,345$, y [(7.3)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var) da, con el presupuesto $C=3\,600$: con $n=20$ manzanas y $m=20$ (todos los hogares, monoetápico) $\operatorname{EE}=105{,}2$; con $n=40$ y $m=5$ (mismo costo, 200 hogares) $\operatorname{EE}=85{,}5$. En el segundo, el $67{,}3\,\%$ de la varianza viene de la primera etapa.

*Diagrama: **Las dos partes de la varianza.** Ciudad recortada con $n=40$ manzanas: para $m=1$, 2, 5, 10 y 20 hogares por manzana, la barra suma el término de la primera etapa (que no depende de $m$) y el de la segunda (que se encoge hasta cero con $m=M=20$). Con $m=5$ la segunda etapa aporta el 33 % y con $m=20$ nada; por eso agregar hogares a las mismas manzanas tiene rendimientos decrecientes.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-4))

*Diagrama: **La demostración de un vistazo.** Se condiciona en la muestra de manzanas $s_1$. Cada rama aporta un término: la variación de $E(\bar y\mid s_1)$, que depende de cómo salen las manzanas (primer piso), y el promedio de $\operatorname{Var}(\bar y\mid s_1)$, que depende de cómo salen los hogares dentro de ellas (segundo piso).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-5))

> **Laboratorio interactivo: La varianza en dos pisos: mira cuánto aporta cada etapa al cambiar la correlación intraclase**
>
> Con una población de juguete (no es Valle Claro): 200 manzanas de 20 hogares, con la varianza total fija y la fracción $\rho$ de ella que viene del nivel de la manzana. El deslizador mueve $\rho$ y la barra apilada muestra, para cada $m$, cuánto de la varianza del bietápico con $n=40$ viene de cada etapa. Un botón sortea 400 muestras con semilla y compara la varianza observada con la fórmula. Con $\rho$ cerca de cero, ¿dónde conviene gastar? ¿Y con $\rho$ cerca de uno?
>
> Población de juguete (no es Valle Claro): 200 manzanas de 20 hogares, desviación total de 900 pesos y una fracción ρ de la varianza que viene del nivel de la manzana. El diseño elige n = 40 manzanas y m hogares en cada una. Las barras usan la fórmula (1 − f₁) S₁² / n y (1 − f₂) S₂² / (n m) con los valores esperados de S₁² y S₂²; el sorteo genera una población nueva y usa los suyos.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-lab-2

## Unidades de tamaños diferentes: estimadores insesgados, de razón y con probabilidad proporcional al tamaño

En la ciudad completa las manzanas tienen de 20 a 80 hogares, y el tamaño $M_i$ importa: una manzana de 80 hogares aporta cuatro veces más al total que una de 20. Sea $Y_i=M_i\bar Y_i$ el total de la manzana $i$ y $\hat Y_i=M_i\bar y_i$ su estimación con $m_i$ hogares. Hay tres caminos clásicos (la media de la población es $\bar Y=Y/N$).

**1. El estimador insesgado.** Con un aleatorio simple de $n$ manzanas, $\hat Y=\frac Kn\sum_{i\in s_1}M_i\bar y_i$ es insesgado para el total. Su varianza es

$$
\operatorname{Var}(\hat Y)=K^2\,\frac{1-f_1}{n}\,S_b^2+\frac Kn\sum_{i=1}^KM_i^2\,\frac{1-f_{2i}}{m_i}\,S_{2i}^2,\qquad S_b^2=\frac1{K-1}\sum_{i=1}^K\Big(Y_i-\frac{Y}{K}\Big)^2 ,\tag{7.4}
$$

y se demuestra con el mismo condicionamiento del teorema anterior. El problema: $S_b^2$ mide cuánto varían los totales $Y_i$, y esos totales varían sobre todo porque los $M_i$ varían, no porque el ingreso cambie. En Valle Claro, con 20 manzanas y 20 hogares en cada una, el error estándar del ingreso medio es $153{,}9$.

**2. El estimador de razón.** La media de la población es el cociente de dos totales, $\bar Y=Y/N$, y se estima con el cociente de dos estimaciones:

$$
\bar y_r=\frac{\sum_{i\in s_1}M_i\bar y_i}{\sum_{i\in s_1}M_i}.\tag{7.5}
$$

Es el [estimador de razón del cap. 4](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html) aplicado a las manzanas, con el tamaño como variable auxiliar: sesgado (de orden $1/n$, despreciable) pero con varianza aproximada (por **linealización**, *linearization*)

$$
\operatorname{Var}(\bar y_r)\approx\frac{1-f_1}{n\bar M^2}\,S_d^2+\frac1{nK\bar M^2}\sum_{i=1}^KM_i^2\,\frac{1-f_{2i}}{m_i}\,S_{2i}^2,\qquad d_i=M_i(\bar Y_i-\bar Y),\tag{7.6}
$$

donde $S_d^2$ es la varianza de los $d_i$ (los $d_i$ suman cero) y $\bar M=N/K$. Los $d_i$ solo ven cuánto se aleja cada manzana de la media, ponderada por su tamaño: el tamaño ya no mete ruido. Con 20 manzanas y 20 hogares, el error estándar es $107{,}3$, y con 4 000 muestras simuladas con semilla 2026 sale $107{,}32$, con un sesgo de $1$ peso sobre $1\,493{,}82$, menor que el ruido de la simulación.

**3. Probabilidad proporcional al tamaño.** Se sortean las manzanas con probabilidad $p_i=M_i/N$ en cada sorteo (con reemplazo, como el estimador de Hansen-Hurwitz del [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html)), y en cada manzana sorteada se miden $m_i$ hogares. En el sorteo $k$ sale la manzana $i_k$ y $T_k=\hat Y_{i_k}/p_{i_k}$ es una estimación del total; el estimador es $\hat Y_{pps}=\frac1n\sum_{k=1}^nT_k$.

**Teorema 7.5** (el bietápico con probabilidad proporcional al tamaño). $\hat Y_{pps}$ es insesgado para $Y$ y

$$
\operatorname{Var}(\hat Y_{pps})=\frac1n\left[\sum_{i=1}^Kp_i\Big(\frac{Y_i}{p_i}-Y\Big)^2+\sum_{i=1}^K\frac{1}{p_i}\,M_i^2\,\frac{1-f_{2i}}{m_i}\,S_{2i}^2\right].\tag{7.7}
$$

Además $\widehat{\operatorname{Var}}=\dfrac1{n(n-1)}\sum_k(T_k-\bar T)^2$ es insesgado para ella y no necesita ninguna varianza de segunda etapa.

**Demostración · [Teorema 7.5](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#mue07-pps).** Los $T_k$ son independientes e idénticamente distribuidos, porque cada sorteo es independiente. Condicionando en la manzana $i$ de un sorteo, $E(T\mid i)=Y_i/p_i$ y $\operatorname{Var}(T\mid i)=\operatorname{Var}(\hat Y_i)/p_i^2$ con $\operatorname{Var}(\hat Y_i)=M_i^2(1-f_{2i})S_{2i}^2/m_i$. Entonces $E(T)=\sum_ip_iY_i/p_i=Y$, y por la ley de la varianza total $\operatorname{Var}(T)=\sum_ip_i\operatorname{Var}(\hat Y_i)/p_i^2+\sum_ip_i(Y_i/p_i-Y)^2$, que es $n$ veces [(7.7)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var-pps). La media de $n$ copias independientes tiene varianza $\operatorname{Var}(T)/n$. La varianza muestral de variables independientes e idénticas es insesgada para su varianza (cap. 2), y de ahí el estimador final. $\blacksquare$

∎

Ese último renglón es la explicación del conglomerado último: con probabilidades proporcionales y reemplazo, **la varianza se estima solo con los totales estimados de cada manzana**, y todo el error de la segunda etapa queda dentro. Con 20 manzanas y 20 hogares, el error estándar de la media es $106{,}4$ (simulado: $107{,}14$); con 40 y 5, $89{,}3$.

| Estimador de la media | $n=20,\ m=20$ | $n=40,\ m=5$ |
|---|---|---|
| Insesgado, aleatorio simple de manzanas | 153,9 | 114,7 |
| Razón | 107,3 | 88,1 |
| Probabilidad proporcional al tamaño | 106,4 | 89,3 |

La razón y el PPS neutralizan los tamaños de la misma manera, y por eso valen casi lo mismo. Por la misma razón que ganan, el total de una manzana es casi proporcional a su tamaño ($Y_i\approx\bar YM_i$): la figura lo muestra con las 200 manzanas.

*Diagrama: **Por qué la razón y el PPS ganan.** Cada punto es una manzana de Valle Claro: su número de hogares $M_i$ en el eje horizontal y su ingreso total $Y_i$ en el vertical. Los puntos siguen casi la recta por el origen $Y=\bar YM$; el estimador insesgado mide las distancias al promedio horizontal (grandes, porque los tamaños varían) y la razón mide las distancias a la recta (pequeñas). Los segmentos marcan unas cuantas.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-6))

> **Laboratorio interactivo: Una muestra autoponderada: elige manzanas con probabilidad proporcional al tamaño y un número fijo de hogares por manzana, y mira que todos los hogares terminan con el mismo peso**
>
> Elige el diseño (aleatorio simple de manzanas con $m$ fijo, probabilidad proporcional con $m$ fijo, o aleatorio simple con la misma fracción $f_2$ en cada manzana), apuesta primero cuántos pesos distintos habrá y revela. El mapa muestra las manzanas y los hogares sorteados; el histograma, los pesos $1/\pi$ de la muestra; la lectura da el peso mínimo, el máximo y el número de hogares en la muestra.
>
> Todos los diseños sortean 40 de las 200 manzanas. El peso de un hogar es 1/π, el inverso de su probabilidad de quedar en la muestra: en A, π = (40/200)(5/Mᵢ) = 1/Mᵢ; en B (sistemático con totales acumulados), π = 40 Mᵢ/9 838 · 5/Mᵢ; en C se toman round(Mᵢ/10) hogares, así que π es casi constante pero no exactamente.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-lab-3

## Muestras autoponderadas

Con $\pi_{ij}$ la probabilidad de que el hogar $j$ de la manzana $i$ quede en la muestra, el **peso** (*weight*) de ese hogar es $w_{ij}=1/\pi_{ij}$ y el estimador del total es $\sum w_{ij}y_{ij}$. Una muestra es **autoponderada** (*self-weighting*) si todos los pesos son iguales. Entonces el total es el peso por la suma, y la media es el promedio simple de la muestra, sin ponderar. Se programa con una línea, las tabulaciones son rápidas y no hace falta guardar el peso.

**Proposición 7.6** (PPS y $m$ fijo dan una muestra autoponderada). Si las $n$ manzanas se eligen con probabilidad de inclusión $\pi_i=nM_i/N$ y dentro de cada una se sortean $m\le\min_iM_i$ hogares por un aleatorio simple, la probabilidad de inclusión de cada hogar es $\pi_{ij}=nm/N$ y su peso, $N/(nm)$, es el mismo para todos. Lo mismo ocurre si se eligen $n$ manzanas por aleatorio simple y en cada una se sortea la fracción $f_2=\text{constante}$ de sus hogares (con $\pi_{ij}=f_1f_2$), a costa de que el tamaño de la muestra deje de ser fijo.

**Demostración · [Proposición 7.6](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#mue07-autoponderada).** Un hogar está en la muestra cuando se elige su manzana y, dentro de ella, él. Por probabilidad condicional, $\pi_{ij}=\pi_i\cdot P(j\mid i)=\dfrac{nM_i}{N}\cdot\dfrac m{M_i}=\dfrac{nm}{N}$, porque el $M_i$ se cancela. En el segundo diseño $\pi_{ij}=\dfrac nK\cdot f_2$. $\blacksquare$

∎

En Valle Claro con $n=40$ y $m=5$ cada hogar entrevistado pesa $9\,838/200=49{,}19$: representa a otros $48{,}19$ hogares sin entrevistar. Tres observaciones prácticas:

- El **peso** cae en los hogares y la **carga de trabajo** es igual en cada manzana: cada entrevistador hace cinco entrevistas por manzana. Con $f_2$ fija, una manzana de 80 hogares exige 4 veces más entrevistas que una de 20, y el tamaño total de la muestra varía de una muestra a otra.
- Pide conocer los $M_i$ **del marco**. Si el censo es viejo y la manzana hoy tiene más hogares, la muestra deja de ser autoponderada; entonces se calcula $w=1/\pi$ con las probabilidades verdaderas (se cuenta de nuevo la manzana al llegar) o se ajusta.
- Con el PPS **sin reemplazo** ($\pi_i=nM_i/N$, por el sistemático con totales acumulados del [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html)) hace falta que $nM_i\le N$ para toda manzana, es decir $n\le122$ aquí, porque la manzana más grande tiene 80 hogares.

*Diagrama: **La muestra autoponderada, sorteada.** Un ejemplo chico con las primeras 8 manzanas del registro y $n=3$. Las manzanas se ponen en fila, cada una con un largo proporcional a su número de hogares; un arranque aleatorio y saltos iguales de $N/n$ sobre esa regla eligen las manzanas (una manzana grande se elige con más facilidad); en cada elegida se sortean $m$ hogares. Cada hogar queda con el mismo peso $N/(nm)$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-7))

## Asignación óptima entre etapas con una función de costo

Si el presupuesto es $C$, el costo lineal más simple es

$$
C=c_1\,n+c_2\,n\,m ,\tag{7.8}
$$

y la pregunta es cuántos hogares $m$ por manzana minimizan la varianza. Con $m$ fijo, $n=C/(c_1+c_2m)$. Conviene escribir [(7.3)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var) con una combinación que aísle a $m$. Como $(1-f_1)S_1^2/n=S_1^2/n-S_1^2/K$ y $(1-f_2)S_2^2/(nm)=S_2^2/(nm)-S_2^2/(nM)$,

$$
\operatorname{Var}(\bar y)=\frac1n\Big(S_u^2+\frac{S_2^2}{m}\Big)-\frac{S_1^2}K,\qquad S_u^2=S_1^2-\frac{S_2^2}M .\tag{7.9}
$$

**Teorema 7.7** (el número óptimo de hogares por manzana). Con costo [(7.8)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-costo) y $C$ fijo, la varianza [(7.9)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var-u) es mínima cuando

$$
m_{\text{opt}}=\sqrt{\frac{c_1}{c_2}\cdot\frac{S_2^2}{S_u^2}},\tag{7.10}
$$

siempre que $S_u^2>0$ y que $1\le m_{\text{opt}}\le M$; si $m_{\text{opt}}>M$ se toma $m=M$ (el monoetápico) y si $m_{\text{opt}}<1$ se toma $m=1$.

**Demostración · [Teorema 7.7](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#mue07-m-optimo).** Con $n=C/(c_1+c_2m)$, [(7.9)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var-u) queda $\operatorname{Var}=\dfrac1C\Big(S_u^2+\dfrac{S_2^2}m\Big)(c_1+c_2m)-\dfrac{S_1^2}K=\dfrac1C\Big(c_1S_u^2+c_2S_2^2+c_2S_u^2\,m+\dfrac{c_1S_2^2}{m}\Big)-\dfrac{S_1^2}K$. El último término no depende de $m$. La función $g(m)=c_2S_u^2\,m+c_1S_2^2/m$ es convexa para $m>0$, y su derivada $c_2S_u^2-c_1S_2^2/m^2$ se anula en $m^2=c_1S_2^2/(c_2S_u^2)$, que es [(7.10)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-mopt). $\blacksquare$

∎

El óptimo tiene sentido: sube con el cociente de costos $c_1/c_2$ (si llegar cuesta mucho, conviene aprovechar cada visita) y con la variación dentro $S_2^2$ (hay más que aprender en cada manzana), y baja cuando las manzanas se diferencian entre sí. Con la correlación intraclase $\rho=S_u^2/(S_u^2+S_2^2)$ (la definición del [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html) con $M$ hogares) se escribe

$$
m_{\text{opt}}=\sqrt{\frac{c_1}{c_2}\cdot\frac{1-\rho}{\rho}} .\tag{7.11}
$$

Con $c_1/c_2=10$: $\rho=0{,}05$ pide $13{,}8$ hogares por manzana; $0{,}24$, $5{,}6$; $0{,}5$, $3{,}2$; $0{,}8$, $1{,}6$. Cuanto más se parecen los vecinos, menos hogares hay que entrevistar en cada manzana.

**Ciudad recortada.** $m_{\text{opt}}=\sqrt{10\cdot636\,345/214\,146}=5{,}45$, con $n=38{,}8$ manzanas; redondeando, $n=40$ y $m=5$ gastan los 3 600 pesos y dan $\operatorname{EE}=85{,}5$ contra $105{,}2$ del monoetápico.

**Ciudad completa.** Con probabilidad proporcional al tamaño y reemplazo, la varianza de la media, [(7.7)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var-pps) dividida entre $N^2$, se reduce a $(S_u^2+S_{2p}^2/m)/n$, con

$$
S_u^2=\sum_{i=1}^Kp_i(\bar Y_i-\bar Y)^2-\sum_{i=1}^Kp_i\frac{S_{2i}^2}{M_i}=195\,585,\qquad S_{2p}^2=\sum_{i=1}^Kp_iS_{2i}^2=617\,960 ,\tag{7.12}
$$

los análogos de $S_u^2$ y $S_2^2$ con cada manzana pesada por su tamaño $p_i$. El óptimo es el mismo, $m_{\text{opt}}=\sqrt{(c_1/c_2)\,S_{2p}^2/S_u^2}=5{,}62$. El error estándar de la media con $C=3\,600$ y $n=\lfloor3\,600/(60+6m)\rfloor$ es:

| $m$ | 1 | 2 | 4 | 5 | 6 | 8 | 10 | 20 |
|---|---|---|---|---|---|---|---|---|
| $n$ | 54 | 50 | 42 | 40 | 37 | 33 | 30 | 20 |
| EE | 122,7 | 100,5 | 91,3 | **89,3** | 89,8 | 90,9 | 92,6 | 106,4 |

La curva es **plana cerca del mínimo**: entre $m=4$ y $m=8$ se pierde menos del $2{,}5\,\%$ del óptimo. Eso es una buena noticia, porque $S_2^2$ y $S_u^2$ se conocen mal antes de la encuesta (se toman de una encuesta anterior o de un estudio piloto), y errar el óptimo por un factor 2 apenas se nota. Con $m=1$ el bietápico se vuelve casi un aleatorio simple de 54 hogares (EE 122,7 contra 122,4). Con el mismo presupuesto, el diseño óptimo divide por $1{,}88$ la varianza del aleatorio simple.

*Diagrama: **El error estándar contra $m$ con el presupuesto fijo.** Ciudad completa con probabilidad proporcional al tamaño y $C=3\,600$: la curva baja de 122,7 con $m=1$ hasta un mínimo de 89,3 en $m=5$ y sube hasta 106,4 con $m=20$. La línea horizontal es el aleatorio simple de 54 hogares (122,4) y la vertical marca $m_{\text{opt}}=5{,}62$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-8))

*Diagrama: **El óptimo contra la correlación intraclase.** Tres curvas de $m_{\text{opt}}=\sqrt{(c_1/c_2)(1-\rho)/\rho}$ para $c_1/c_2=5$, 10 y 20, con el punto de Valle Claro ($\rho=0{,}24$, $c_1/c_2=10$: $m_{\text{opt}}=5{,}6$). Si los vecinos se parecen poco ($\rho$ chico) conviene medir muchos por manzana; si se parecen mucho, pocos.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-9))

### Práctica (en la terminal): Saca una muestra bietápica de Valle Claro con sampling::mstage en R, estima el total con survey y separa la varianza por etapa

Vas a sortear 20 manzanas y 20 hogares en cada una (400 hogares), estimar el ingreso total con su error estándar, mirar de dónde viene la varianza y compararlo con la fórmula del capítulo. El guion principal es de R; abajo hay el mismo ejercicio en Python, con 2 000 repeticiones. Trabaja en la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html) (el archivo `valle_claro.csv` y `poblacion.py` están ahí); la parte de Python pide además el entorno activado:

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. Guarda este guion como `bietapico.R` en la carpeta.

```
# Muestra bietápica de Valle Claro: 20 manzanas y 20 hogares en cada una.
# Uso: Rscript bietapico.R   (R instalado; la primera vez, install.packages(c("sampling", "survey")))
# o pegado en webR (https://webr.r-wasm.org/latest/), con valle_claro.csv subido a la carpeta de trabajo.
library(sampling)
library(survey)

valle <- read.csv("valle_claro.csv")
valle <- valle[order(valle$manzana, valle$id), ]   # mstage pide los hogares ordenados por manzana
K <- length(unique(valle$manzana))                 # K = 200 unidades primarias (manzanas); N = 9 838 hogares
cat("población: ", nrow(valle), "hogares;  total de ingreso", sum(valle$ingreso), "\n")

set.seed(2026)
m <- mstage(valle, stage = list("cluster", ""), varnames = list("manzana", "id"),
            size = list(20, rep(20, 20)), method = list("srswor", "srswor"))
muestra <- getdata(valle, m)[[2]]                  # 400 hogares con su probabilidad de inclusión (Prob)

# Las fracciones de cada etapa, para declarar el diseño
tam <- table(valle$manzana)
muestra$f1 <- 20 / K
muestra$f2 <- 20 / as.numeric(tam[as.character(muestra$manzana)])
cat("¿Prob = f1 * f2?", isTRUE(all.equal(muestra$Prob, muestra$f1 * muestra$f2)), "\n")

# Diseño en dos etapas, y el mismo con solo la primera etapa (el conglomerado último)
dos  <- svydesign(ids = ~manzana + id, fpc = ~f1 + f2, data = muestra)
ult  <- svydesign(ids = ~manzana, fpc = ~f1, weights = ~I(1 / Prob), data = muestra)
print(svytotal(~ingreso, dos))
print(svytotal(~ingreso, ult))
print(svymean(~ingreso, dos, deff = TRUE))
cat("verdadero: total", sum(valle$ingreso), " media", mean(valle$ingreso), "\n")

# La varianza de la media, calculada a mano con la fórmula del capítulo: ratio de los totales de manzana
Mi <- as.numeric(tam[as.character(unique(muestra$manzana))])
ybi <- tapply(muestra$ingreso, muestra$manzana, mean)
Ysi <- Mi * ybi                                    # total estimado de cada manzana
n <- 20
sb2 <- var(Ysi)
t1 <- K^2 * (1 - n / K) * sb2 / n                  # primera etapa
s2i <- tapply(muestra$ingreso, muestra$manzana, var)
t2 <- (K / n) * sum(Mi^2 * (1 - 20 / Mi) * s2i / 20)  # segunda etapa
cat(sprintf("EE del total: primera etapa %.0f, segunda etapa %.0f, juntas %.0f\n", sqrt(t1), sqrt(t2), sqrt(t1 + t2)))
cat(sprintf("parte de la varianza que viene de la primera etapa: %.1f %%\n", 100 * t1 / (t1 + t2)))
```

2. Ejecútalo con R instalado (la primera vez, `install.packages(c("sampling", "survey"))`):

```
Rscript bietapico.R
```

Sin instalar nada, abre [webR](https://webr.r-wasm.org/latest/) (R en el navegador), sube `valle_claro.csv` al panel de archivos, instala los dos paquetes con `install.packages` y pega el guion.

**Qué observar:** en R, con `set.seed(2026)` el guion da una muestra con total estimado $15\,132\,970$ y error estándar $1\,525\,997$ declarando las dos etapas, **idéntico** a la fórmula del capítulo; declarando solo la primera, $1\,522\,303$, el término de la primera etapa. La primera etapa pone el $99{,}5\,\%$ de la varianza y el efecto de diseño de la media es $5{,}02$. Corrió en webR con `survey` y `sampling`. (R y NumPy no comparten generador: la muestra de Python, abajo, es otra, y sus cifras no tienen por qué coincidir.)

**La alternativa en Python.** Guarda este programa como `bietapico.py` en la misma carpeta, con el entorno activado y ejecútalo con `python bietapico.py`. Estima la media con la razón, separa la varianza por etapa, hace 2 000 repeticiones y escribe `bietapico.png`:

```
"""Muestra bietápica de Valle Claro: 20 manzanas por muestreo aleatorio simple y 20 hogares en cada una.
Uso: python bietapico.py   (en la carpeta muestreo, con el entorno activado; escribe bietapico.png)
Estima el ingreso medio con la razón, separa la varianza en sus dos etapas y compara con 2 000 repeticiones."""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

valle = pd.read_csv("valle_claro.csv")
K = valle["manzana"].nunique()                     # K = 200 unidades primarias (manzanas); N = 9 838 hogares
M = valle.groupby("manzana").size()                # hogares de cada manzana
filas = {k: g.index.to_numpy() for k, g in valle.groupby("manzana")}
y = valle["ingreso"].to_numpy(float)
media_verdadera = y.mean()
rng = np.random.default_rng(2026)

def bietapica(n, m, rng):
    """Devuelve, por manzana sorteada: su tamaño, la media muestral y la varianza muestral de sus m hogares."""
    mz = rng.choice(K, n, replace=False)
    ybar, s2 = [], []
    for k in mz:
        h = y[rng.choice(filas[k], m, replace=False)]
        ybar.append(h.mean())
        s2.append(h.var(ddof=1) if m > 1 else 0.0)
    return M.loc[mz].to_numpy(float), np.array(ybar), np.array(s2)

def estimar(n, m, Mi, ybar, s2):
    razon = np.sum(Mi * ybar) / np.sum(Mi)              # media: razón de totales de manzana
    total = K / n * np.sum(Mi * ybar)                   # total insesgado
    sb2 = np.var(Mi * ybar, ddof=1)
    t1 = K**2 * (1 - n / K) * sb2 / n                   # primera etapa
    t2 = K / n * np.sum(Mi**2 * (1 - m / Mi) * s2 / m)  # segunda etapa
    return razon, total, t1, t2

# 1. Una muestra: 20 manzanas y 20 hogares en cada una (400 hogares)
n, m = 20, 20
Mi, ybar, s2 = bietapica(n, m, rng)
razon, total, t1, t2 = estimar(n, m, Mi, ybar, s2)
print(f"ingreso medio verdadero {media_verdadera:.2f}; total verdadero {y.sum():.0f}")
print(f"muestra de {n} manzanas x {m} hogares: media (razón) {razon:.2f}, total {total:,.0f}")
print(f"EE del total: primera etapa {np.sqrt(t1):,.0f}, segunda etapa {np.sqrt(t2):,.0f}, juntas {np.sqrt(t1 + t2):,.0f}")
print(f"parte de la varianza que viene de la primera etapa: {100 * t1 / (t1 + t2):.1f} %")

# 2. Dos mil muestras: ¿el error estándar de la fórmula coincide con el real?
est, ee = [], []
for _ in range(2000):
    Mi, ybar, s2 = bietapica(n, m, rng)
    r, tot, a, b = estimar(n, m, Mi, ybar, s2)
    est.append(tot)
    ee.append(np.sqrt(a + b))
est = np.array(est)
print(f"2 000 muestras: media de los totales {est.mean():,.0f} (verdadero {y.sum():,.0f}); "
      f"desviación real {est.std(ddof=1):,.0f}; EE estimado medio {np.mean(ee):,.0f}")

# 3. El mismo presupuesto (c1 = 60 por manzana, c2 = 6 por entrevista, C = 3 600) repartido de otras maneras
print("   m    n   costo   EE de la media (razón, 600 muestras)")
res = []
for m in (1, 2, 5, 10, 20):
    n = int(3600 // (60 + 6 * m))
    r = [estimar(n, m, *bietapica(n, m, rng))[0] for _ in range(600)]
    res.append((m, np.std(r, ddof=1)))
    print(f"{m:4d} {n:4d} {60 * n + 6 * n * m:7d}   {np.std(r, ddof=1):8.1f}")

fig, ax = plt.subplots(1, 2, figsize=(11, 4))
ax[0].hist(est / K / M.mean(), bins=40, color="#4c78a8")
ax[0].axvline(media_verdadera, color="k", ls="--", label="verdadero")
ax[0].set_xlabel("ingreso medio estimado (total / 9 838)")
ax[0].legend()
ax[1].plot(*zip(*res), "o-")
ax[1].set_xlabel("hogares por manzana m (con el presupuesto fijo)")
ax[1].set_ylabel("error estándar de la media")
plt.tight_layout()
plt.savefig("bietapico.png", dpi=120)
plt.show()
```

```
python bietapico.py
```

**Qué observar en Python:** el total estimado de la primera muestra es $12\,133\,645$ contra $14\,696\,200$ (una muestra de mala suerte: $-2{,}3$ errores estándar). De su error estándar del total, $1\,108\,748$, la primera etapa pone $1\,106\,266$ y la segunda solo $74\,142$: el $99{,}6\,\%$ de la varianza viene de la variación entre manzanas. Con 2 000 muestras la desviación real del total es $1\,515\,857$ y el error estándar estimado medio, $1\,497\,251$, y el promedio de los totales, $14\,734\,847$: el estimador es insesgado y la fórmula acierta. Con el presupuesto fijo el error estándar de la media (con el estimador de razón, simulado) es $124{,}0$ con $m=1$, $99{,}9$ con 2, **$91{,}0$ con 5**, $96{,}0$ con 10 y $111{,}6$ con 20: el mínimo cerca de $m_{\text{opt}}$. La teoría de la razón da $125{,}0$; $100{,}5$; $88{,}1$; $91{,}8$ y $107{,}3$ (no son los del PPS de la tabla de la sección 3).

## Ventajas y desventajas de una, dos o tres etapas

Se puede seguir: agrupar las manzanas en **sectores** y sortear primero sectores, luego manzanas dentro de ellos y por último hogares. Un diseño de tres etapas es **trietápico** (*three-stage*): con igual tamaño y sorteos aleatorios simples, la varianza tiene **una pieza por etapa**.

**Proposición 7.8** (tres etapas). Con $n$ unidades primarias de $L$ secundarias cada una, $m$ secundarias elegidas por primaria, y en cada una $k$ de sus $T$ unidades terciarias,

$$
\operatorname{Var}(\bar y)=\frac{1-f_1}{n}S_1^2+\frac{1-f_2}{nm}S_2^2+\frac{1-f_3}{nmk}S_3^2,\tag{7.13}
$$

con $f_1=n/K$, $f_2=m/L$, $f_3=k/T$, $S_1^2$ la varianza entre medias de primarias, $S_2^2$ la de las medias de secundarias dentro de una primaria (promediada) y $S_3^2$ la de las terciarias dentro de una secundaria (promediada).

**Demostración · [Proposición 7.8](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#mue07-tres-etapas).** Se aplica el teorema [Teorema 7.3](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#mue07-var-dos-etapas) dos veces. Visto desde la primera etapa, cada primaria sorteada entrega la media de sus $m$ secundarias, $\bar y_i$, que es ella misma una estimación de la media verdadera $\bar Y_i$ con varianza condicional, por el teorema aplicado dentro de la primaria, $(1-f_2)S_{2i}^2/m+(1-f_3)S_{3i}^2/(mk)$. Entonces la ley de la varianza total en la primera etapa da $\operatorname{Var}(\bar y)=(1-f_1)S_1^2/n$ más el promedio de esas varianzas condicionales divididas entre $n$, que son los otros dos términos. $\blacksquare$

∎

El costo es $c_0n+c_1nm+c_2nmk$ (llegar a la primaria, a la secundaria, a la terciaria), y se optimiza igual: cada etapa de más agrega un término que se reparte con una raíz de cociente de costos. Para elegir cuántas etapas, esto resume lo que se gana y lo que se paga:

|  | Una etapa (conglomerados) | Dos etapas | Tres o más etapas |
|---|---|---|---|
| Marco que necesita | lista de manzanas y de hogares de cada una | lista de manzanas y, de las elegidas, de sus hogares | solo la lista de sectores y, de los elegidos, la de manzanas, y así |
| Recorrido medio (laboratorio 07-4) | el más corto: 36,2 lados de manzana | el más largo: 58,5 | intermedio: 49,0 |
| Precisión con unos 400 hogares | la peor: error estándar 167,0 | la mejor: 107,2 | intermedia: 138,7 |
| Fórmulas | simples | dos términos | un término por etapa |
| Uso típico | edificios, aulas | encuestas de ciudad | encuestas nacionales |

Las cifras son las del laboratorio 07-4 (8 manzanas enteras; 20 manzanas y 20 hogares; 4 sectores, 5 manzanas por sector y 20 hogares). Las tres etapas recorren menos que las dos porque los sectores concentran las visitas, pero pagan en precisión: con solo 4 sectores, la varianza entre sectores pesa. El monoetápico recorre menos que ambos porque visita pocas manzanas, a costa de medirlas enteras.

La regla es que **una etapa más se justifica cuando el marco de la etapa de abajo no existe o es muy caro**: una encuesta nacional no tiene el listado de todas las viviendas del país, pero sí el de municipios; se sortean municipios, luego áreas dentro de los elegidos, y recién ahí se hace el listado de viviendas, solo en las áreas elegidas. Las etapas de más también tienen su costo en varianza, y una primera etapa con pocas unidades primarias es el riesgo: con 4 sectores, la varianza entre sectores pesa y no tiene grados de libertad para estimarse.

*Diagrama: **Una, dos o tres etapas en la misma ciudad.** El árbol de cada diseño: monoetápico (8 manzanas enteras), bietápico (20 manzanas y 20 hogares) y trietápico (4 sectores, 5 manzanas por sector y 20 hogares por manzana). Los tres miden unos 400 hogares; cambia cuántos lugares hay que visitar y cuántas listas hay que armar.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-10))

> **Laboratorio interactivo: Una, dos o tres etapas sobre el mismo mapa: sortea con cada diseño y mira lado a lado el costo de recorrido y la varianza**
>
> Tres mapas de Valle Claro, uno por diseño, con unos 400 hogares cada uno: 8 manzanas enteras; 20 manzanas y 20 hogares; 4 sectores, 5 manzanas por sector y 20 hogares. Un botón sortea los tres y dibuja el recorrido (el más cercano primero, desde el centro del mapa); el deslizador fija el costo por unidad de distancia. Con 300 sorteos con semilla se compara la desviación observada del ingreso medio con la de referencia y se promedia el costo. ¿Qué diseño es más barato de recorrer y cuál sale con menos varianza?
>
> Los mapas se dividen en 8 sectores de 25 manzanas (líneas discontinuas del tercero). El recorrido sale del centro y va siempre a la manzana más cercana; el costo es k por lado de manzana recorrido más 6 por entrevista. El estimador es el mismo en los tres: Σ Mᵢ ȳᵢ / Σ Mᵢ.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-lab-4

> **En la práctica.** **Dónde viven las etapas.** Casi toda encuesta oficial de hogares tiene primera etapa de áreas geográficas, con probabilidad proporcional al tamaño sacada del censo, y segunda de viviendas (a veces una tercera, de personas dentro del hogar): las encuestas de los institutos de estadística, la *Current Population Survey* de EE. UU. y las *Demographic and Health Surveys* se describen así. Los marcos de áreas se arman hoy con sistemas de información geográfica (*geographic information systems*) y teselas (*tiles*) de imágenes. En el software, el paquete `survey` de R declara las etapas con `svydesign(ids = ~psu + hogar, fpc = ...)` y el de `sampling` las sortea con `mstage`; en Python, `samplics` las trae también. La mayoría de los paquetes calcula la varianza con el conglomerado último, que solo mira la primera etapa, justo por lo que demuestra el teorema de PPS.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Con la ciudad recortada ($K=200$, $M=20$, $S_1^2=245\,963$, $S_2^2=636\,345$) calcula el error estándar del ingreso medio con $n=40$ manzanas y $m=10$ hogares por manzana, y con $n=20$, $m=10$. ¿Cuál cuesta más con $c_1=60$ y $c_2=6$?

**Pista.** Usa [(7.3)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var): $(1-n/K)S_1^2/n+(1-m/M)S_2^2/(nm)$. El costo es $c_1n+c_2nm$.

**Solución.** Con $n=40$ y $m=10$: $0{,}8\cdot245\,963/40+0{,}5\cdot636\,345/400=4\,919+795=5\,714$, $\operatorname{EE}=75{,}6$ y costo $2\,400+2\,400=4\,800$. Con $n=20$ y $m=10$: $0{,}9\cdot245\,963/20+0{,}5\cdot636\,345/200=11\,068+1\,591=12\,659$, $\operatorname{EE}=112{,}5$ y costo $2\,400$. El primero cuesta el doble y su varianza es menos de la mitad.

**Ejercicio 7.2** ★☆☆. Si $c_1=90$ y $c_2=3$ con los mismos $S_2^2$ y $S_u^2$ de la ciudad recortada, calcula $m_{\text{opt}}$ y el número de manzanas con $C=3\,600$.

**Pista.** $m_{\text{opt}}=\sqrt{(c_1/c_2)\,S_2^2/S_u^2}$ con $S_u^2=214\,146$.

**Solución.** $m_{\text{opt}}=\sqrt{30\cdot636\,345/214\,146}=9{,}44$ (un viaje caro pide medir más por manzana) y $n=3\,600/(90+3\cdot9{,}44)=30{,}4$ manzanas.

**Ejercicio 7.3** ★★☆. Demuestra que, en [(7.3)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var), si $m=M$ la varianza coincide con la del monoetápico por conglomerados de igual tamaño, y que si $n=K$ coincide con la de un estratificado proporcional con $K$ estratos de $M$ hogares.

**Pista.** En el primer caso $f_2=1$; en el segundo $f_1=1$ y la suma de varianzas de $K$ estratos independientes.

**Solución.** Con $m=M$, $f_2=1$ y queda $(1-f_1)S_1^2/n$, la varianza de la media de $n$ conglomerados elegidos por un aleatorio simple ([cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html)). Con $n=K$, $f_1=1$ y queda $(1-f_2)S_2^2/(Km)$; un estratificado proporcional con $K$ estratos iguales tiene varianza $\sum_h W_h^2(1-f)S_h^2/n_h=\frac1{K^2}\sum_h(1-f_2)S_{2h}^2/m=(1-f_2)S_2^2/(Km)$.

**Ejercicio 7.4** ★★☆. Con probabilidad proporcional al tamaño y $m\le\min M_i$ hogares por manzana, demuestra que el estimador $\hat N=\sum w_{ij}$ de los hogares de la ciudad es exactamente $N$ en toda muestra. ¿Sigue valiendo si el número $m_i$ de hogares varía de una manzana a otra?

**Pista.** La suma corre sobre los $nm$ hogares de la muestra, todos con peso $N/(nm)$.

**Solución.** $\sum w_{ij}=nm\cdot N/(nm)=N$, sin varianza: la muestra autoponderada reproduce el tamaño de la población, y por eso el estimador del total y el de la media (el total entre $N$) tienen el mismo error relativo. Con $m_i$ variable, $\pi_{ij}=\frac{nM_i}{N}\cdot\frac{m_i}{M_i}=\frac{nm_i}{N}$ y $w_{ij}=N/(nm_i)$: cada manzana aporta $m_i\cdot N/(nm_i)=N/n$ y la suma sobre las $n$ manzanas sigue siendo $N$. Lo que se pierde es la igualdad de los pesos: la muestra ya no es autoponderada y la media pide ponderar.

**Ejercicio 7.5** ★★☆. Deduce, con el teorema de PPS, la varianza de la media autoponderada $\bar y=\frac1{nm}\sum y_{ij}$ cuando las manzanas se sortean con reemplazo y proporcionalmente al tamaño, y comprueba con los números de la ciudad completa que para $n=40$, $m=5$ da $\operatorname{EE}=89{,}3$.

**Pista.** $\bar y=\hat Y_{pps}/N$. Divide [(7.7)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var-pps) entre $N^2$ y usa $Y_i/p_i=N\bar Y_i$.

**Solución.** $\operatorname{Var}(\bar y)=\frac1n\big[\sum_ip_i(\bar Y_i-\bar Y)^2+\sum_ip_i(1-m/M_i)S_{2i}^2/m\big]$. Con los datos de Valle Claro la primera suma vale $\sum p_i(\bar Y_i-\bar Y)^2=208\,380$ y la segunda, con $m=5$, $\sum p_i(1-m/M_i)S_{2i}^2/m=110\,796$: la suma dividida entre 40 da $7\,979$ y su raíz, $89{,}3$.

**Ejercicio 7.6** ★★★. Demuestra que el término $-S_1^2/K$ de [(7.9)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var-u) no cambia el $m$ óptimo, y que si $S_u^2\le0$ la varianza con $C$ fijo es decreciente en $m$. ¿Qué diseño recomienda eso?

**Pista.** Una constante no cambia el minimizador. Si $S_u^2\le0$, la derivada $c_2S_u^2-c_1S_2^2/m^2$ es negativa para todo $m$.

**Solución.** La varianza con $C$ fijo es $g(m)/C-S_1^2/K$ más constantes, y sumar una constante no mueve el mínimo. Si $S_u^2\le0$ (las medias de las manzanas varían menos de lo que varían por azar de muestreo, es decir $\rho\le0$) $g'(m)<0$ siempre, y la varianza baja con $m$ hasta $m=M$: se recomienda el monoetápico, medir toda la manzana.

**Ejercicio 7.7** ★★★. Demuestra con Cauchy-Schwarz que el valor mínimo de [(7.9)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var-u) bajo [(7.8)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-costo) es $V_{\min}=\dfrac{(\sqrt{c_1S_u^2}+\sqrt{c_2S_2^2})^2}{C}-\dfrac{S_1^2}K$, y evalúalo en la ciudad recortada.

**Pista.** $(S_u^2+S_2^2/m)(c_1+c_2m)\ge(\sqrt{c_1S_u^2}+\sqrt{c_2S_2^2})^2$ por Cauchy-Schwarz con los vectores $(\sqrt{S_u^2},\sqrt{S_2^2/m})$ y $(\sqrt{c_1},\sqrt{c_2m})$.

**Solución.** Cauchy-Schwarz da $(a_1b_1+a_2b_2)^2\le(a_1^2+a_2^2)(b_1^2+b_2^2)$, con $a=(\sqrt{S_u^2},\sqrt{S_2^2/m})$ y $b=(\sqrt{c_1},\sqrt{c_2m})$: el producto interno es $\sqrt{c_1S_u^2}+\sqrt{c_2S_2^2}$, y la igualdad vale cuando los vectores son proporcionales, $m^2=c_1S_2^2/(c_2S_u^2)$. En la ciudad recortada: $(\sqrt{60\cdot214\,146}+\sqrt{6\cdot636\,345})^2/3\,600-245\,963/200=7\,291$ y $\operatorname{EE}=85{,}4$, ligeramente mejor que los $85{,}5$ del diseño entero $n=40$, $m=5$.

**Ejercicio 7.8** ★★★. Con la ciudad completa y la función `bietapica` del script de Python de la práctica como punto de partida (cámbiale el sorteo de manzanas por uno con probabilidad proporcional y reemplazo), simula 2 000 muestras con $n=37$, $m=6$ y semilla 2026 y compara la desviación observada con el $89{,}8$ de la fórmula. ¿Cuál es el costo del diseño?

**Pista.** Sortea manzanas con `rng.choice(K, n, replace=True, p=M/M.sum())` y 6 hogares sin reemplazo en cada una; promedia todos los ingresos (la muestra es autoponderada).

**Solución.** Con 2 000 muestras de semilla 2026 la desviación observada es $89{,}9$ (y la media de las estimaciones, $1\,495{,}2$): acierta la fórmula. El costo es $60\cdot37+6\cdot37\cdot6=3\,552$ pesos.

## Con la IA

### Prompt para la IA: Revisa el diseño bietápico de mi encuesta

```
Te paso mi plan de muestreo: el marco (qué son las unidades primarias y secundarias y de dónde salen sus tamaños), cuántas unidades elijo en cada etapa y con qué probabilidades, los costos de llegar a una unidad primaria y de medir una secundaria, y una estimación de la correlación intraclase. Revisa, en orden: si el diseño es autoponderado y, si no, cómo se calcularían los pesos; qué $m$ óptimo da la fórmula con mis costos y mi $\rho$, y qué tanto pierdo si uso el $m$ que ya planeé; qué parte de la varianza espero de la primera etapa; y si con tantas unidades primarias el conglomerado último sirve para estimar el error estándar.
```

## La idea clave

En un diseño en etapas la varianza se descompone por etapa, y **la primera suele dominar**: con un aleatorio simple en cada etapa y manzanas de igual tamaño, $\operatorname{Var}(\bar y)=\frac{1-f_1}nS_1^2+\frac{1-f_2}{nm}S_2^2$; con manzanas de tamaños distintos conviene la razón o la probabilidad proporcional al tamaño, que neutralizan los $M_i$ (con PPS y $m$ fijo, además, la muestra sale autoponderada). Con costo $c_1n+c_2nm$ el número óptimo de hogares por manzana es $m_{\text{opt}}=\sqrt{(c_1/c_2)(1-\rho)/\rho}$, con una curva plana cerca del mínimo. En Valle Claro, con 3 600 pesos, 40 manzanas y 5 hogares dan un error estándar de 89,3 contra 122,4 del aleatorio simple y 148,3 de las manzanas enteras.

## Pruébate

### Pruébate

- **¿De qué dos piezas se compone la varianza de un bietápico de igual tamaño?**
  Respuesta: De la variación entre las medias de manzana, $(1-f_1)S_1^2/n$, y de la variación dentro de las manzanas, $(1-f_2)S_2^2/(nm)$.
- **¿Por qué medir más hogares en las mismas manzanas tiene rendimientos decrecientes?**
  Respuesta: Porque solo baja el segundo término; el primero depende de $n$, el número de manzanas.
- **¿Qué hace de un estimador el mejor cuando las manzanas son de tamaños distintos?**
  Respuesta: Neutralizar el tamaño: la razón $\sum M_i\bar y_i/\sum M_i$ o el PPS, en vez del estimador insesgado con aleatorio simple.
- **¿Cuándo es autoponderada una muestra bietápica?**
  Respuesta: Cuando las manzanas se eligen con probabilidad proporcional a su tamaño y en cada una se sortea el mismo número $m$ de hogares: todos pesan $N/(nm)$.
- **¿Qué pasa con el $m$ óptimo si llegar a la manzana cuesta más?**
  Respuesta: Sube: $m_{\text{opt}}$ crece con la raíz de $c_1/c_2$.
- **¿Cuándo conviene una etapa más?**
  Respuesta: Cuando el marco de la etapa de abajo no existe o es muy caro de armar para toda la población.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se sortea con probabilidad proporcional al tamaño **sin** reemplazo cuando $n$ es chico y qué hacen los métodos de Brewer, Sampford y Rao-Hartley-Cochran?
   Pista: busca «unequal probability sampling without replacement Brewer Sampford».
2. ¿Por qué el conglomerado último sobrestima un poco la varianza cuando la fracción de la primera etapa no es chica?
   Pista: busca «ultimate cluster variance estimator finite population correction».
3. ¿Qué son los pesos de réplica (*jackknife* y *bootstrap* de Rao-Wu) y por qué las encuestas oficiales los publican?
   Pista: busca «replicate weights Rao Wu bootstrap survey».
4. ¿Qué es el error de medida del tamaño (*measure of size*) y cómo se corrige con pesos posteriores?
   Pista: busca «measure of size error PPS weights subsampling segments».
5. ¿Cómo se mide la precisión de un marco de áreas?
   Pista: busca «area frame sampling accuracy coverage error household survey».

## Para saber más

### Para saber más

- [Multistage sampling](https://en.wikipedia.org/wiki/Multistage_sampling) · definición y ejemplos de muestreo en varias etapas, en inglés
- [Cluster sampling](https://en.wikipedia.org/wiki/Cluster_sampling) · conglomerados de una y de dos etapas, en inglés
- [Probability-proportional-to-size sampling](https://en.wikipedia.org/wiki/Probability-proportional-to-size_sampling) · el PPS, sus variantes y el estimador de Hansen-Hurwitz, en inglés
- [Design effect](https://en.wikipedia.org/wiki/Design_effect) · el efecto de diseño y la fórmula con la correlación intraclase, en inglés
- [Paquete survey de R](https://r-survey.r-forge.r-project.org/survey/) · la página de Thomas Lumley con la documentación y los diseños complejos, en inglés
- [Paquete sampling de R](https://cran.r-project.org/package=sampling) · mstage y los demás selectores en el repositorio oficial de paquetes de R, en inglés
- [samplics](https://samplics-org.github.io/samplics/) · muestreo y estimación de encuestas complejas en Python, en inglés
