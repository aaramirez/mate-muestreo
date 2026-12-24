---
titulo: "Muestreo aleatorio simple"
curso: "Muestreo y control de calidad"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Muestreo aleatorio simple

*Con 400 hogares sorteados de los 9 838 de Valle Claro, el ingreso medio se estima con un error estándar de 44,17 pesos. Con 5 000 hogares baja a 8,95, y con los 9 838 es cero, porque ya no hay nada que estimar; la fórmula que ignora que la población es finita sigue diciendo 9,09. La diferencia es un factor, 1 menos la fracción de muestreo, que este capítulo demuestra por completo junto con lo demás del muestreo aleatorio simple: la probabilidad de inclusión de cada hogar y de cada pareja, la insesgadez del promedio y de la varianza estimada, los intervalos de confianza, el tamaño de muestra que garantiza un margen de error y la estimación dentro de un grupo cuyo tamaño nadie conoce de antemano.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html) dejó un resultado general: con probabilidades de inclusión conocidas, el estimador de Horvitz-Thompson es insesgado. Este capítulo es el diseño más sencillo de todos: **todas las muestras de tamaño $n$ tienen la misma probabilidad**. Es el que se imagina al decir «una muestra al azar», y es la base de los demás: cada diseño del curso es un muestreo aleatorio simple hecho por partes, con ajustes.

**Observación 2.1** (La encuesta de Valle Claro). Se sigue con la ciudad ficticia del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html): $N=9\,838$ hogares, ingreso medio $\bar Y=1\,493{,}82$ pesos y 58,28 % con internet.

## Definición y selección en la práctica

**Definición 2.2** (muestreo aleatorio simple). El **muestreo aleatorio simple sin reemplazo** (*simple random sampling without replacement*, MAS) de tamaño $n$ es el diseño de tamaño fijo con $p(s)=1/\binom Nn$ para cada subconjunto $s\subset U$ con $|s|=n$.

Hay $\binom Nn$ muestras posibles, y con $N=9\,838$ y $n=400$ son más de $10^{700}$: nunca se enumeran, se sortea una. Lo que sí se cuenta, con un argumento de conteo, son las probabilidades de inclusión del cap. 1.

**Proposición 2.3** (probabilidades de inclusión del MAS). En el MAS, $\pi_i=\dfrac nN=f$ para todo $i$, y $\pi_{ij}=\dfrac{n(n-1)}{N(N-1)}$ para $i\ne j$.

**Demostración · [Proposición 2.3](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#mue02-pi).** Las muestras que contienen al hogar $i$ se forman eligiendo los otros $n-1$ entre los $N-1$ restantes: son $\binom{N-1}{n-1}$. Entonces

$$
\pi_i=\frac{\binom{N-1}{n-1}}{\binom Nn}=\frac{(N-1)!}{(n-1)!\,(N-n)!}\cdot\frac{n!\,(N-n)!}{N!}=\frac nN .
$$

Las que contienen a $i$ y a $j$ son $\binom{N-2}{n-2}$, y de la misma forma $\pi_{ij}=\binom{N-2}{n-2}/\binom Nn=\dfrac{n(n-1)}{N(N-1)}$. $\blacksquare$

∎

*Diagrama: **Contar las muestras.** Con $N=6$ y $n=3$ hay 20 muestras, todas igual de probables. Diez contienen al hogar 1 (azul) y cuatro contienen a los hogares 1 y 2 (verde): $\pi_1=\binom52\big/\binom63=10/20=n/N$ y $\pi_{12}=\binom41\big/\binom63=4/20=\tfrac{3\cdot2}{6\cdot5}$. La probabilidad conjunta, 0,2, es menor que el producto $\pi_1\pi_2=0{,}25$: en el MAS dos hogares se «repelen», con $\Delta_{12}=-\tfrac{f(1-f)}{N-1}=-0{,}05$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#02-diagrama-4))

Dos consecuencias: cada hogar pesa $w_i=N/n$ (el hogar sorteado representa a $N/n$ hogares, 24,6 en Valle Claro con $n=400$), y $\pi_{ij}<\pi_i\pi_j$. En el MAS se comprueba con la fórmula $\Delta_{ij}=\pi_{ij}-\pi_i\pi_j=-f(1-f)/(N-1)<0$, que se calcula en la demostración de la varianza: si un hogar entra, queda menos lugar para los demás. No es una ley de todo diseño de tamaño fijo: de $\sum_j\Delta_{ij}=0$ ([cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html)) solo sale que la suma de las covarianzas de un hogar con los demás es negativa, $\sum_{j\ne i}\Delta_{ij}=-\pi_i(1-\pi_i)$, y el sistemático ([cap. 5](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html)) tiene parejas con $\pi_{ij}>\pi_i\pi_j$.

**Cómo se sortea.** A mano se numera el marco de 1 a $N$ y se leen números de una tabla o de un generador, descartando los que salgan repetidos o mayores que $N$. Con ordenador hay una forma equivalente que no descarta nada: se da a cada hogar una **clave aleatoria** (*random key*: un número al azar, uniforme en $(0,1)$, que se le pega como etiqueta), se ordenan y se toman los $n$ primeros. Como las claves son intercambiables, todos los conjuntos de $n$ hogares son igual de probables.

*Diagrama: **Sortear con números aleatorios.** Se numera el marco, se lee un número de cuatro dígitos y se descarta si no es un hogar (mayor que $N$ o cero) o si ya salió; si no, el hogar entra. Se repite hasta tener $n$ hogares distintos. A la derecha, una lectura de ejemplo. Con $N=9\,838$ se descartan 162 de cada 10 000 lecturas (el 1,6 %): las de 9 839 a 9 999 y la de 0000.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#02-diagrama-1))

*Diagrama: **Sortear con claves aleatorias.** Cada hogar recibe una clave uniforme, se ordenan de menor a mayor y los $n$ primeros forman la muestra. Cada conjunto tiene probabilidad $1/\binom Nn$. Ejemplo con ocho hogares y $n=3$: las claves más bajas son las de los hogares 8, 1 y 5.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#02-diagrama-2))

El mismo diseño con **reemplazo** (*with replacement*) saca un hogar, lo anota y lo devuelve a la urna, de modo que puede repetirse y el tamaño efectivo (hogares distintos) es aleatorio. Se usa en la teoría (hace independientes los sorteos) y en simulación; en una encuesta no tiene sentido entrevistar dos veces al mismo hogar, y por eso el diseño de este capítulo es sin reemplazo. En NumPy, `rng.choice(N, n, replace=False)` sortea un MAS; la práctica del final lo usa para sortear 400 hogares de la ciudad.

## Parámetros a investigar: total, promedio y proporción

Con los valores $y_1,\dots,y_N$ de la población, los tres parámetros de siempre son el **total** $Y=\sum_Uy_i$, el **promedio** $\bar Y=Y/N$ y la **proporción** $P$ de unidades con una característica. La proporción no es un parámetro nuevo: si $z_i=1$ cuando el hogar tiene la característica (por ejemplo internet) y $z_i=0$ si no, $P=\bar Z$, el promedio de la variable indicadora, y $NP$ es el total de $z$, el número de hogares con la característica. Todo lo que se demuestre para el promedio de una variable cualquiera vale para la proporción tomando $y_i=z_i$.

Un parámetro más acompaña a los otros, porque la fórmula de la varianza lo pide: la **varianza poblacional** (*population variance*, con divisor $N-1$, y no $N$, por una razón que aparece en la demostración de la varianza)

$$
S^2=\frac1{N-1}\sum_{i\in U}(y_i-\bar Y)^2,\tag{2.1}
$$

que no es la varianza aleatoria de una variable: es un número, una medida de qué tan dispersos están los $y_i$. En Valle Claro, $S^2=813\,627{,}7$ y $S=902{,}01$ pesos para el ingreso. Para una indicadora, $S^2=\frac N{N-1}P(1-P)$.

*Diagrama: **Los tres parámetros.** El total del ingreso de Valle Claro es 14 696 200 pesos; el promedio, ese total entre $N$, 1 493,82; la proporción con internet es el promedio de una indicadora que vale 1 o 0, 0,5828. Todo lo que se demuestre para el promedio vale para la proporción.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#02-diagrama-3))

## Estimadores puntuales y su varianza sin reemplazo, demostrada

Los estimadores naturales son los del cap. 1 con $\pi_i=n/N$: el promedio de la muestra $\bar y=\frac1n\sum_sy_i$, el total $\hat Y=N\bar y$ (Horvitz-Thompson con peso $N/n$) y la proporción $p=\frac1n\sum_sz_i$, que es el $\bar y$ de la indicadora.

**Teorema 2.4** (media y total insesgados). En el MAS, $E(\bar y)=\bar Y$ y $E(\hat Y)=Y$.

**Demostración · [Teorema 2.4](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#mue02-insesgado).** $\hat Y=N\bar y=\sum_s y_i/\pi_i$ con $\pi_i=n/N$ es el estimador de Horvitz-Thompson, insesgado por el [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html); y $\bar y=\hat Y/N$. Directamente: $\bar y=\frac1n\sum_{i\in U}I_iy_i$ y $E\bar y=\frac1n\sum_i\frac nNy_i=\bar Y$. $\blacksquare$

∎

La varianza es lo importante. Se calcula con las indicadoras $I_i$, de modo que solo hay que conocer $\operatorname{Var}(I_i)$ y $\operatorname{Cov}(I_i,I_j)$.

**Teorema 2.5** (varianza del promedio). En el MAS,

$$
\operatorname{Var}(\bar y)=\Big(1-\frac nN\Big)\frac{S^2}n,\qquad \operatorname{Var}(\hat Y)=N^2\Big(1-\frac nN\Big)\frac{S^2}n .\tag{2.2}
$$

**Demostración · [Teorema 2.5](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#mue02-var).** Cada $I_i$ es Bernoulli con $\pi_i=f=n/N$: $\operatorname{Var}(I_i)=f(1-f)$. Para $i\ne j$, por la proposición anterior,

$$
\operatorname{Cov}(I_i,I_j)=\pi_{ij}-\pi_i\pi_j=f\Big(\frac{n-1}{N-1}-\frac nN\Big)=-\frac{f(1-f)}{N-1}.
$$

Como $\sum_sy_i=\sum_UI_iy_i$,

$$
\operatorname{Var}\Big(\sum_UI_iy_i\Big)=f(1-f)\Big[\sum_Uy_i^2-\frac1{N-1}\sum_{i\ne j}y_iy_j\Big].
$$

Con $\sum_{i\ne j}y_iy_j=Y^2-\sum_Uy_i^2$ el corchete es $\frac N{N-1}\big[\sum_Uy_i^2-Y^2/N\big]=\frac N{N-1}\sum_U(y_i-\bar Y)^2=NS^2$. Así $\operatorname{Var}(\sum_sy_i)=f(1-f)NS^2$, y al dividir entre $n^2$: $\operatorname{Var}(\bar y)=\dfrac{f(1-f)NS^2}{n^2}=\dfrac{(1-f)S^2}n$, porque $fN=n$. La del total es $N^2$ veces esa. $\blacksquare$

∎

El divisor $N-1$ en $S^2$ se eligió para que la fórmula quede tan limpia como la de la varianza de un promedio de variables independientes: $S^2/n$, multiplicado por el **factor de corrección por población finita** (*finite population correction*, FPC), $1-f$. Esa varianza no se conoce, pero se estima con la de la muestra, $s^2=\frac1{n-1}\sum_s(y_i-\bar y)^2$.

**Teorema 2.6** (la varianza muestral es insesgada). En el MAS, $E(s^2)=S^2$. En consecuencia, $\widehat{\operatorname{Var}}(\bar y)=(1-f)\,s^2/n$ es un estimador insesgado de $\operatorname{Var}(\bar y)$.

**Demostración · [Teorema 2.6](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#mue02-s2).** Se escribe $(n-1)s^2=\sum_sy_i^2-n\bar y^2$. Por un lado $E\sum_sy_i^2=\sum_Uy_i^2\,\pi_i=f\sum_Uy_i^2=f\big[(N-1)S^2+N\bar Y^2\big]$. Por otro, $E\bar y^2=\operatorname{Var}(\bar y)+\bar Y^2=(1-f)S^2/n+\bar Y^2$. Entonces

$$
E\big[(n-1)s^2\big]=f(N-1)S^2+n\bar Y^2-(1-f)S^2-n\bar Y^2=S^2\big[n-f-1+f\big]=(n-1)S^2,
$$

usando $f(N-1)=n-f$. Dividir entre $n-1$ da $E(s^2)=S^2$, y multiplicar por $(1-f)/n$ da el segundo resultado. $\blacksquare$

∎

Para el total, $\widehat{\operatorname{Var}}(\hat Y)=N^2(1-f)s^2/n$. Para la proporción, con $y_i=z_i$ ocurre algo cómodo: la muestra tiene $s^2=\frac n{n-1}p(1-p)$ y $S^2=\frac N{N-1}P(1-P)$, así que

**Corolario 2.7** (la proporción)

$$
\operatorname{Var}(p)=(1-f)\frac N{N-1}\frac{P(1-P)}n,\qquad \widehat{\operatorname{Var}}(p)=(1-f)\frac{p(1-p)}{n-1},\tag{2.3}
$$

y el segundo es insesgado para el primero.

El factor $N/(N-1)$ es casi 1 y a menudo se ignora, pero la estimación usa $n-1$, no $n$, y eso sí hay que respetarlo (el estimador con $n$ subestima). Con la muestra de Valle Claro de la práctica (400 hogares, $p=0{,}595$): $\widehat{\operatorname{EE}}(p)=\sqrt{0{,}9593\cdot0{,}595\cdot0{,}405/399}=0{,}0241$ (el **error estándar** o EE, *standard error*, es la raíz de la varianza; con gorro, su estimación), que se parece al valor exacto, $\sqrt{(1-f)\frac N{N-1}P(1-P)/n}=0{,}0241$.

## El factor de corrección por población finita

El factor $1-f=1-n/N$ es la diferencia entre el muestreo con y sin reemplazo. Con reemplazo, los $n$ sorteos son independientes con varianza $\sigma^2=\frac{N-1}NS^2$, y $\operatorname{Var}(\bar y)=\sigma^2/n$. Sin reemplazo cada hogar nuevo trae información nueva sobre lo que falta, y la varianza se reduce por $1-f$: no se «repite» nada.

*Diagrama: **Con y sin reemplazo.** Población de 20 hogares (tomada de Valle Claro, no la ciudad entera), muestras de 5. Sin reemplazo, las 15 504 muestras posibles dan un promedio con desviación 423,1; con reemplazo, 200 000 muestras simuladas dan 476,1. El cociente es $\sqrt{(N-n)/(N-1)}=\sqrt{15/19}$. Los dos histogramas están centrados en la media verdadera.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#02-diagrama-9))

> **Laboratorio interactivo: Con reemplazo o sin él: saca muestras de una población de 20 hogares y mira lado a lado la distribución del promedio**
>
> Los 20 hogares están marcados arriba como puntos sobre la recta de los ingresos; el deslizador elige $n$ de 2 a 19, y el laboratorio sortea 20 000 promedios de cada tipo. Las líneas naranja marcan una desviación teórica a cada lado de la media. ¿Con qué $n$ se nota más la diferencia? ¿Qué pasaría con $n=20$? ¿Por qué el histograma sin reemplazo no es simétrico, pero se parece más a una campana cuando $n$ crece?
>
> Población de juguete: 20 hogares tomados de Valle Claro (no es la ciudad completa), con ingresos de 500 a 5 240 pesos. Sin reemplazo, cada hogar entra a lo más una vez; con reemplazo, se saca uno, se anota y se devuelve, así que puede repetirse. Los dos histogramas usan el mismo eje, y la altura es el porcentaje de las muestras que cae en cada barra.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#02-lab-3

Dos casos extremos aclaran la fórmula: con $n=1$ el factor es $1-1/N\approx1$, y la varianza es $\sigma^2\approx S^2$ en los dos casos; con $n=N$, $f=1$ y la varianza es cero: la muestra es el censo y el promedio no se equivoca. La fórmula con reemplazo daría $\sigma^2/N>0$, un error que no existe.

*Diagrama: **El error estándar contra $n$.** Para el ingreso de Valle Claro, con el factor (verde) y sin él (naranja, que nunca llega a cero). Con $n=100$ el error es 89,74; con 400, 44,17 (45,10 sin factor); con 1 000, 27,04 (28,52); con 5 000, 8,95 (12,76). Con $n=N=9\,838$ es cero, y sin el factor da 9,09.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#02-diagrama-5))

> **Laboratorio interactivo: Mueve $n$ desde 1 hasta $N$ y mira cómo la varianza del promedio cae hasta cero con el factor de corrección**
>
> El deslizador recorre $n$ de 1 a 9 838 en escala logarítmica; arriba se ve el error estándar exacto del promedio de ingreso con y sin el factor, y abajo el histograma de 300 promedios sorteados, con el eje ajustado a $n$. ¿Para qué $n$ el factor ya cambia el error en más del 10 %? ¿Cuánto baja el error al multiplicar $n$ por cuatro, cuando $n$ es chico? ¿Y cuando $n$ ya es la mitad de la población?
>
> El deslizador recorre n de 1 a 9 838 en escala logarítmica. Arriba, el error estándar del promedio de ingreso, la raíz de (1 − n/N)·S²/n, contra n; abajo, 300 promedios de muestras sorteadas del tamaño elegido (el eje se ajusta a n, para que el histograma se vea siempre). Al llegar a n = N la muestra es la población y el error es cero.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#02-lab-1

Una regla práctica: si $f<0{,}05$ (la muestra es menos del 5 % de la población), $1-f>0{,}95$ y el factor se puede ignorar sin que se note; la **precisión de una encuesta depende del tamaño absoluto $n$ y casi no del tamaño de la población**. Para estimar la proporción de hogares con internet, una muestra de 400 sirve igual en una ciudad de 10 000 que en un país de cinco millones; el tamaño de la población solo importa cuando $f$ es apreciable.

## Intervalos de confianza y precisión de los estimadores

El error estándar es $\operatorname{EE}=\sqrt{\operatorname{Var}(\bar y)}$, y su estimación $\widehat{\operatorname{EE}}=\sqrt{(1-f)s^2/n}$. Un **intervalo de confianza** del $(1-\alpha)\,100\,\%$ (*confidence interval*) es $\bar y\pm z_{1-\alpha/2}\,\widehat{\operatorname{EE}}$ (con $z_{0{,}975}=1{,}96$ para el 95 %), y la **semiamplitud** (*half-width*) $z\,\widehat{\operatorname{EE}}$ es el **margen de error** (*margin of error*). Lo que respalda este intervalo es que $(\bar y-\bar Y)/\operatorname{EE}$ es aproximadamente normal. En muestreo de poblaciones finitas no hay un «teorema del límite central» de la forma de siempre, porque la población no es una sucesión de variables independientes, sino un teorema sobre sucesiones de poblaciones.

**Teorema 2.8** (teorema de Hájek, sin demostrar). Sea una sucesión de poblaciones y muestras con $n\to\infty$ y $N-n\to\infty$. Si para todo $\varepsilon>0$ la fracción de $\sum_U(y_i-\bar Y)^2$ que aportan los hogares con $|y_i-\bar Y|>\varepsilon S\sqrt{n(1-f)}$ tiende a cero (una condición tipo Lindeberg: ningún hogar domina), entonces $(\bar y-\bar Y)/\sqrt{\operatorname{Var}(\bar y)}$ converge en distribución a una normal estándar.

La demostración (de Hájek, 1960) está fuera de este curso; se compara con el [teorema del límite central](https://aaramirez.github.io/mate-probabilidad/temario.html) de Probabilidad, que es el caso con reemplazo. Lo que importa en la práctica es la condición: con ingresos muy asimétricos (unos pocos hogares muy ricos) hace falta más $n$ para que la normal sirva, y con proporciones cerca de 0 o 1, también.

*Diagrama: **Cien intervalos del 95 %.** Cada línea es el intervalo de una muestra distinta de 400 hogares de Valle Claro (semilla 2026), y la horizontal es la media verdadera, 1 493,82. 95 de los 100 intervalos la contienen y 5 no. Lo aleatorio es el intervalo; la media está quieta.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#02-diagrama-6))

Una muestra concreta de 400 hogares ($\bar y=1\,466{,}0$, $s=829{,}94$) da $\widehat{\operatorname{EE}}=\sqrt{0{,}9593\cdot829{,}94^2/400}=40{,}64$ y el intervalo $[1\,386{,}3;\ 1\,545{,}7]$, que contiene a $\bar Y=1\,493{,}82$. Con la $t$ de Student (*Student's t*) con $n-1$ **grados de libertad** (*degrees of freedom*: los $n-1$ datos que quedan libres una vez calculada la media; $t_{399;\,0{,}975}=1{,}966$) sale $[1\,386{,}1;\ 1\,545{,}9]$, casi igual: la diferencia solo importa con $n$ chico. Para el total, $\hat Y=N\bar y=14\,422\,508$ con error estándar estimado $N\cdot\widehat{\operatorname{EE}}=399\,860$ (con el error estándar sin redondear, 40,644). Para la proporción, $p=0{,}595$ con $\widehat{\operatorname{EE}}=0{,}0241$ da $[0{,}548;\ 0{,}642]$, que contiene a $P=0{,}5828$. Cuando $p$ está cerca de 0 o de 1, o $n$ es pequeño, el intervalo normal falla (puede salirse de $[0,1]$), y se usan los de Wilson o de Clopper-Pearson (ver «Para investigar»).

Un intervalo del 95 % no dice que «la media está dentro con probabilidad 0,95»: la media no es aleatoria. Dice que el **procedimiento**, repetido con muchas muestras, acierta en el 95 % de ellas; esa fracción de aciertos se llama **cobertura** (*coverage*).

> **Laboratorio interactivo: Olvidar el factor de corrección: con $N=200$, mueve $n$ y mira cuándo el intervalo sin corrección se vuelve demasiado ancho y su cobertura pasa del 99 %**
>
> Una población de 200 hogares (tomada de Valle Claro), y para cada $n$ el laboratorio sortea muestras y arma dos intervalos del 95 %: con el factor $1-f$ y sin él. La curva de arriba da la cobertura de cada uno; debajo se ven los primeros 30 intervalos. ¿Qué cobertura tiene el intervalo sin factor cuando $n=100$? ¿Cuándo cruza el 99 %? ¿Es «seguro» o «caro» equivocarse en ese sentido?
>
> Población de juguete: 200 hogares tomados de Valle Claro (no es la ciudad completa). Para cada n se sortean muestras aleatorias simples y se arman los dos intervalos ȳ ± 1,96 √((1 − f) s²/n), con el factor, y ȳ ± 1,96 √(s²/n), sin él. Arriba, la fracción de intervalos que contienen la media verdadera; abajo, los primeros 30 de esas muestras.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#02-lab-4

El error de olvidar el factor es de **exceso**: el intervalo sin él es más ancho de lo necesario por $1/\sqrt{1-f}$ y cubre más del 95 %. Su cobertura teórica es $P(|Z|\le1{,}96/\sqrt{1-f})$, que pasa del 99 % cuando $1-f<(1{,}96/2{,}576)^2=0{,}579$, es decir cuando $f>0{,}421$ y $n>84{,}2$: con $n\ge85$ de $N=200$. Es un error caro, porque un intervalo demasiado ancho oculta una precisión que se pagó.

## Cálculo del tamaño de muestra

Se pide que el margen de error sea a lo más $e$ con confianza $1-\alpha$: $z\sqrt{(1-f)S^2/n}\le e$.

**Proposición 2.9** (tamaño de muestra). El menor $n$ con margen de error $e$ y confianza $1-\alpha$ cumple

$$
\frac1n=\frac1{n_0}+\frac1N,\qquad n_0=\frac{z^2S^2}{e^2},\qquad\text{es decir}\quad n=\frac{n_0}{1+n_0/N}.\tag{2.4}
$$

Para una proporción, $S^2\approx P(1-P)\le\tfrac14$, con máximo en $P=\tfrac12$.

**Demostración · [Proposición 2.9](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#mue02-n).** $z^2(1-n/N)S^2/n\le e^2$ se escribe $z^2S^2(\tfrac1n-\tfrac1N)\le e^2$, es decir $\tfrac1n\le\tfrac{e^2}{z^2S^2}+\tfrac1N=\tfrac1{n_0}+\tfrac1N$. Se invierte. Para la proporción, $P(1-P)=\tfrac14-(P-\tfrac12)^2\le\tfrac14$. $\blacksquare$

∎

$n_0$ es el tamaño con población infinita; el factor lo reduce: la muestra necesaria nunca pasa de $N$. En el caso de la proporción $n_0=z^2P(1-P)/e^2$ sin saber $P$, se usa el **peor caso** $P=\tfrac12$ ($n_0=z^2/(4e^2)$, el 384,2 de $e=0{,}05$ al 95 %), que es lo que hacen las encuestas de opinión: da una muestra suficiente para cualquier $P$. Si se tiene una idea de $P$ (por un estudio anterior), se usa, y se ahorra: con $P=0{,}5828$, $n_0=373{,}6$.

*Diagrama: **Del margen de error al número de hogares.** Se fija el margen, la confianza y $S^2$ (de una prueba piloto, de un estudio previo o el peor caso de una proporción); se calcula $z$ y $n_0=z^2S^2/e^2$; si $n_0/N$ pasa de 0,05 se corrige con $n=n_0/(1+n_0/N)$; por último se ajusta por la **no respuesta** (*nonresponse*: los hogares que no contestan) dividiendo entre la **tasa de respuesta** (*response rate*, la fracción que sí contesta) y se redondea hacia arriba. Ejemplo con Valle Claro: $e=0{,}05$ al 95 % da $n_0=384{,}2$, $n=370$, y con 70 % de respuesta hay que visitar 529 hogares.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#02-diagrama-7))

Para Valle Claro ($N=9\,838$, 95 %), la proporción de hogares con internet con $P=\frac12$:

| margen $e$ | $n_0$ | $n$ con factor |
|---|---|---|
| 0,05 | 384,2 | 370 |
| 0,04 | 600,2 | 566 |
| 0,03 | 1 067,1 | 963 |
| 0,02 | 2 401,0 | 1 930 |

Para el ingreso medio, con $S=902{,}01$ (en una encuesta real se estima con un piloto o un estudio previo): $e=50$ pesos da $n_0=1\,250{,}3$ y $n=1\,110$; $e=25$ da $n_0=5\,001$ y $n=3\,316$. Es habitual pedir un **error relativo** (*relative error*: el margen como fracción de la media) $e=r\bar Y$: con $r=3\,\%$, $e=44{,}81$, $n_0=1\,556$ y $n=1\,344$. El tamaño crece con el **inverso del cuadrado** del margen: reducir el margen a la mitad exige cuatro veces la muestra. Y con la confianza (con $e=0{,}05$): el 90 % ($z=1{,}645$) pide 264 hogares; el 95 %, 370; el 99 % ($z=2{,}576$), 622.

*Diagrama: **El tamaño contra el margen y contra $P$.** A la izquierda, $n$ contra $e$ para una proporción al 95 % ($P=\frac12$), con $N=9\,838$ (verde) y con población infinita (naranja punteado): para $e=0{,}05$, 370 contra 384; para 0,02, 1 930 contra 2 401. A la derecha, $n_0$ contra $P$ para $e=0{,}05$: la parábola $P(1-P)$ con su máximo, 384, en $P=\frac12$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#02-diagrama-8))

Hay dos advertencias. El $n$ calculado es el de **respuestas**: si se espera que solo contesten el 70 %, se visita $n/0{,}7$, y el sesgo por no contestar no se arregla con eso ([cap. 9](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html)). Y el cálculo es de **una** estimación: si la encuesta mide diez cosas, se calcula para la más exigente.

> **Laboratorio interactivo: La calculadora del tamaño de muestra: mueve el margen de error, la confianza y la proporción esperada**
>
> Se elige si se estima una proporción o una media, la confianza (90, 95 o 99 %) y la población (Valle Claro, una ciudad pequeña, un país o infinita). Se mueve el margen $e$ y la proporción $P$ (o la desviación $S$ de los ingresos), y el laboratorio escribe el cálculo paso a paso y dibuja $n$ contra $e$ y contra $P$. ¿Para qué población el factor de corrección no cambia nada? ¿Qué margen hace falta con $N=1\,000$ para que la muestra sea la mitad de la población?
>
> El tamaño es n0 = z²·S²/e², y con población finita n = n0/(1 + n0/N), redondeado hacia arriba. Para una proporción, S² = P(1 − P): el peor caso es P = 0,5. Para la media del ingreso, S es la desviación estándar de los ingresos (para Valle Claro, 902,01 pesos; en una encuesta real se estima con una prueba piloto o una encuesta anterior).
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#02-lab-2

## Subpoblaciones: estimar dentro de un grupo que no se conoce de antemano

Muchas veces se quiere estimar algo no para toda la población sino para un **dominio** (*domain*, subpoblación): el ingreso de los hogares con internet, de los que viven en La Loma o de los de seis o más personas. Si el marco lista el dominio (se sabe qué hogares son de La Loma antes de sortear), se estratifica ([cap. 3](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html)). Cuando **no** se sabe qué hogares pertenecen al grupo hasta entrevistarlos (el internet, por ejemplo), el grupo $D$ de tamaño $N_d$ cae en la muestra con un número de miembros $n_d$ que es **aleatorio**.

*Diagrama: **El tamaño del grupo es aleatorio.** La muestra de $n$ hogares se parte en los del grupo, $n_d$ (que nadie conoce de antemano), y los demás; dado $n_d$, los del grupo son un MAS del grupo. En el centro, $n_d$ para los hogares con internet con $n=400$: media 233,1 y desviación 9,7. A la derecha, para los hogares de seis o más personas con $n=100$: media 4,5, desviación 2,1, y probabilidad de 1,0 % de que no caiga ninguno.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#02-diagrama-10))

El estimador del promedio del grupo es el promedio de los miembros de la muestra, $\bar y_d=\frac1{n_d}\sum_{s\cap D}y_i$, que solo existe si $n_d\ge1$, y la clave de la teoría es **condicionar en $n_d$**.

**Proposición 2.10** (el promedio de un dominio). En el MAS, $n_d$ tiene distribución **hipergeométrica** (*hypergeometric*: cuántos del grupo salen al sacar $n$ hogares sin reemplazo), con $E(n_d)=nP_d$ ($P_d=N_d/N$). Dado $n_d=m\ge1$, los miembros del grupo en la muestra son un MAS de tamaño $m$ del grupo, de modo que $E(\bar y_d\mid n_d)=\bar Y_d$ y $\operatorname{Var}(\bar y_d\mid n_d)=\big(\frac1{n_d}-\frac1{N_d}\big)S_d^2$. En consecuencia $\bar y_d$ es insesgado (condicionado a $n_d\ge1$) y

$$
\operatorname{Var}(\bar y_d)=S_d^2\,E\Big[\frac1{n_d}-\frac1{N_d}\Big]\approx\frac{(1-f)S_d^2}{nP_d}.\tag{2.5}
$$

**Demostración · [Proposición 2.10](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#mue02-dominio).** Las muestras de tamaño $n$ cuyo conjunto de miembros del grupo es $s_d$ (con $|s_d|=m$) son $\binom{N-N_d}{n-m}$ para cada $s_d$, el mismo número, así que dado $n_d=m$ todas las $s_d$ de tamaño $m$ son igual de probables: un MAS del grupo. Aplicar a ese MAS el teorema de la varianza de este capítulo, con $N_d$ en lugar de $N$ y $m$ en lugar de $n$, da la varianza condicional, y la esperanza condicional $\bar Y_d$ no depende de $n_d$, así que la esperanza total es $\bar Y_d$. La varianza total es la esperanza de la condicional (más la varianza de la esperanza condicional, que es cero). La aproximación pone $n_d\approx nP_d$ en $1/n_d$, y $\frac1{nP_d}-\frac1{N_d}=\frac{1-f}{nP_d}$. $\blacksquare$

∎

Dos efectos separan este caso del promedio común. El primero es que el tamaño **esperado** del grupo $nP_d$ es el que gobierna el error, no $n$: un grupo pequeño, aunque la muestra sea grande, se estima mal. Con $n=400$: el promedio del ingreso de los hogares con internet ($P_d=0{,}5828$, $S_d=985{,}8$) tiene error estándar aproximado 63,2; el de los de La Loma ($P_d=0{,}1511$, $S_d=1\,122{,}6$) tiene 141,4; el de los de seis o más personas ($P_d=0{,}0448$, $S_d=1\,419{,}4$) tiene 328,3. El segundo es que $n_d$ varía, y eso agranda un poco la varianza respecto de la fórmula con $n_d=nP_d$ fijo, sobre todo si el grupo esperado es chico. En 20 000 simulaciones, con internet y $n=400$ la desviación observada es 63,0 (cociente 0,996); con seis o más personas y $n=100$, el grupo esperado es de 4,5 hogares y la desviación es 764,3 frente a 667,0 (un 15 % más); y en el 1 % de las muestras no cae ningún hogar del grupo y no hay estimación.

> **Laboratorio interactivo: Subpoblaciones: estima el ingreso de los hogares con internet sin saber cuántos hay y mira cómo el tamaño aleatorio del grupo agranda la varianza**
>
> Se elige uno de cuatro grupos de Valle Claro y $n$ de 50 a 2 500. Arriba se ve cuántos miembros del grupo cayeron en cada una de 2 000 muestras, con el valor esperado $nP_d$; abajo, el promedio del grupo en cada muestra donde hubo al menos un miembro. La lectura compara la desviación observada con la de la fórmula con tamaño fijo y da la probabilidad de que no caiga ninguno. ¿Con qué grupo y qué $n$ la razón de las desviaciones pasa de 1,05? ¿Qué $n$ hace falta para tener 100 hogares de seis o más personas en la muestra?
>
> En cada muestra de n hogares, el grupo aparece con un número de miembros que nadie conoce de antemano (arriba). El promedio del grupo se calcula con los que cayeron (abajo) y solo existe si cayó al menos uno. Su varianza es la que habría con el tamaño esperado n P_d si ese tamaño se supiera, un poco más grande porque el tamaño varía.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#02-lab-5

Si lo que se quiere es el **total** del dominio, el problema desaparece: $\hat Y_d=\frac Nn\sum_{s\cap D}y_i$ es el promedio de la variable $y_i\mathbf 1_D(i)$ (que vale $y_i$ en el grupo y 0 fuera) multiplicado por $N$, un MAS común e insesgado, sin condicionar. Su varianza es la de [(2.2)](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#eq:mue02-var) con la varianza poblacional de esa variable. Lo que no tiene fórmula tan simple es el promedio $\bar Y_d$ cuando $N_d$ es desconocido, porque es una razón $\hat Y_d/\hat N_d$ ([cap. 4](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html)).

### Práctica (en la terminal): Estima la media, el total y la proporción de Valle Claro con una muestra aleatoria simple, con el paquete `survey` de R y con Python a mano, y compara los errores estándar con y sin el factor de corrección

Vas a sortear 400 hogares de la ciudad que guardaste en el [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html) (`valle_claro.csv`), declarar el diseño con `svydesign(fpc = ...)`, estimar con `svymean` y `svytotal`, y comprobar que los errores estándar coinciden con las fórmulas del capítulo. Los programas de R se prueban en R instalado o en [webR](https://webr.r-wasm.org/latest/), R en el navegador, donde el paquete `survey` está disponible y se carga con `webr::install("survey")`; en webR hay que subir primero `valle_claro.csv` desde el panel de archivos. Con R instalado, `install.packages("survey")` basta una vez.

1. Entra a la carpeta `muestreo` del cap. 1 y activa el entorno:

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

2. Guarda este programa como `mas_valle_claro.R`. Declara el diseño dos veces, con y sin la población, y compara con la fórmula a mano:

```
# Muestreo aleatorio simple en Valle Claro, con el paquete survey
library(survey)
ciudad <- read.csv("valle_claro.csv")
N <- nrow(ciudad)
cat("N =", N, " media verdadera =", round(mean(ciudad$ingreso), 2), "\n")

set.seed(2026)
n <- 400
muestra <- ciudad[sample(N, n), ]
muestra$fpc <- N                      # tamano de la poblacion

dis  <- svydesign(ids = ~1, fpc = ~fpc, data = muestra)   # con factor de correccion
dis0 <- svydesign(ids = ~1, data = muestra)                # sin el factor

m <- svymean(~ingreso, dis)
cat("\nCon el factor:\n"); print(m); print(confint(m))
cat("\nSin el factor:\n"); print(svymean(~ingreso, dis0))
cat("\nA mano: EE =", round(sqrt((1 - n / N) * var(muestra$ingreso) / n), 2), "\n")

print(svytotal(~ingreso, dis))
print(svymean(~internet, dis))
print(svyby(~ingreso, ~internet, dis, svymean))
```

3. Ejecútalo con `Rscript`, o pega el código en webR:

```
Rscript mas_valle_claro.R
```

4. El equivalente en Python, sin paquetes especiales. Guárdalo como `mas_valle_claro.py`:

```
# Muestreo aleatorio simple en Valle Claro, sin paquetes especiales (equivalente al guion de R)
import numpy as np
import pandas as pd
from scipy import stats

ciudad = pd.read_csv("valle_claro.csv")
N = len(ciudad)
print("N =", N, " media verdadera =", round(ciudad["ingreso"].mean(), 2))

rng = np.random.default_rng(2026)
n = 400
m = ciudad.iloc[rng.choice(N, n, replace=False)]

f = n / N
ybar = m["ingreso"].mean()
s = m["ingreso"].std(ddof=1)
ee = np.sqrt((1 - f) * s**2 / n)
ee0 = s / np.sqrt(n)
t = stats.t.ppf(0.975, n - 1)
print(f"promedio {ybar:.1f}  EE con el factor {ee:.2f}  sin el factor {ee0:.2f}")
print(f"IC 95 %: [{ybar - t * ee:.1f}; {ybar + t * ee:.1f}]")
print(f"total estimado {N * ybar:,.0f}  EE del total {N * ee:,.0f}")

p = m["internet"].mean()
eep = np.sqrt((1 - f) * p * (1 - p) / (n - 1))
print(f"proporcion con internet {p:.4f}  EE {eep:.4f}")
print(m.groupby("internet")["ingreso"].agg(["count", "mean", "std"]).round(1))
```

```
python mas_valle_claro.py
```

**Qué observar:** R y Python sortean muestras distintas (generadores distintos), así que las cifras difieren de una a otra; cada una se compara con su propia fórmula. En R, el promedio de la muestra es 1 474,6 con error estándar 40,334 al declarar la población, y 41,179 sin declararla: `survey` aplica el factor $\sqrt{1-n/N}=0{,}979$, y la fórmula a mano, $\sqrt{(1-f)s^2/n}$, da 40,33, igual. El intervalo del 95 % es $[1\,395{,}5;\ 1\,553{,}6]$ y contiene la media verdadera, 1 493,82 (`confint` usa la normal). El total estimado es 14 506 623 con error estándar 396 802, y la proporción con internet es 0,585 con 0,0242. Por grupo, el ingreso medio es 1 244,9 (error 48,1) sin internet y 1 637,5 (57,7) con internet: `svyby` estima por dominio con la razón de este capítulo. En Python la muestra da 1 466,0, error 40,64 con el factor y 41,50 sin él, intervalo con $t$ de $[1\,386{,}1;\ 1\,545{,}9]$, total 14 422 508 con error 399 860 y proporción 0,5950 con 0,0241. Prueba otra semilla y otro $n$ (por ejemplo 2 000, donde el factor ya se nota) y mira cómo cambian los errores.

> **En la práctica.** **Dónde vive el muestreo aleatorio simple.** Las muestras de usuarios o de facturas para revisar (auditoría, control de calidad de una base de datos) suelen ser MAS, con `df.sample(n)` en pandas o `sample()` en R. Las encuestas de hogares casi nunca lo son (cuestan demasiado viajar por todo el país), pero su error se calcula **como si** lo fueran, corregido por un **efecto del diseño** (*design effect*, deff: cuántas veces mayor es la varianza que la de un MAS del mismo tamaño; [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html)). En los paquetes, `survey::svydesign(ids = ~1, fpc = ~N)` declara un MAS finito, y `samplics.sampling.SampleSelection` en Python sortea muestras aleatorias simples. En el control de calidad el tamaño de muestra por proporción de este capítulo es el de la **inspección por atributos** (*attributes inspection*: cada pieza se clasifica como buena o defectuosa): cuántas piezas inspeccionar de un lote para estimar la fracción defectuosa.

## Ejercicios

**Ejercicio 2.1** ★☆☆. La población $N=5$ de ingresos $2,4,6,8,10$ del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html) se muestrea con MAS de $n=2$. Enumera los 10 promedios $\bar y$, comprueba que su promedio es $\bar Y$ y que su varianza es $(1-f)S^2/n$.

**Pista.** $S^2=10$ y $f=2/5$. Los promedios son $(y_i+y_j)/2$.

**Solución.** Los promedios son $3,4,5,5,6,6,7,7,8,9$, con media $6=\bar Y$ y varianza $\frac1{10}(9+4+1+1+0+0+1+1+4+9)=3$. La fórmula da $(1-0{,}4)\cdot10/2=3$. Para el total, $5\bar y$ tiene varianza $25\cdot3=75$, el valor del ejercicio 1 del cap. 1.

**Ejercicio 2.2** ★☆☆. En Valle Claro, ¿cuánto baja el error estándar del ingreso medio al pasar de $n=100$ a $n=400$? ¿Por qué no baja exactamente a la mitad?

**Pista.** Calcula la razón de los errores estándar con la fórmula [(2.2)](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#eq:mue02-var) y $S=902{,}01$.

**Solución.** Pasa de 89,74 a 44,17, una razón de 0,492. Sin factor sería exactamente $\sqrt{100/400}=0{,}5$; con factor, la razón es $0{,}5\sqrt{(1-0{,}0407)/(1-0{,}0102)}=0{,}492$, porque 400 hogares son una parte mayor de la población y el factor hace bajar un poco más el error.

**Ejercicio 2.3** ★☆☆. Una muestra de 400 hogares de Valle Claro da $\bar y=1\,466{,}0$ y $s=829{,}94$. Calcula el error estándar estimado y el intervalo del 95 % ($z=1{,}96$). ¿Contiene la media verdadera, 1 493,82?

**Solución.** $\widehat{\operatorname{EE}}=\sqrt{(1-400/9\,838)\,829{,}94^2/400}=40{,}64$; el intervalo es $1\,466{,}0\pm1{,}96\cdot40{,}64=[1\,386{,}3;\ 1\,545{,}7]$. Sí contiene a 1 493,82.

**Ejercicio 2.4** ★★☆. ¿Cuántos hogares de Valle Claro hay que encuestar para estimar la proporción con internet con un margen de error de 0,04 y confianza del 95 %, sin conocer $P$? Si se espera que conteste el 70 %, ¿a cuántos hay que visitar?

**Pista.** Peor caso $P=\frac12$, $n_0=z^2/(4e^2)$, luego el factor de [(2.4)](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#eq:mue02-n).

**Solución.** $n_0=1{,}96^2\cdot0{,}25/0{,}04^2=600{,}25$; $n=600{,}25/(1+600{,}25/9\,838)=565{,}7$, que se redondea a **566**. Con 70 % de respuesta, $566/0{,}7=808{,}6$: **809** hogares.

**Ejercicio 2.5** ★★☆. Demuestra que en el MAS, $\operatorname{Cov}(I_i,I_j)=-\dfrac{f(1-f)}{N-1}$ para $i\ne j$, y que $\sum_{j}\operatorname{Cov}(I_i,I_j)=0$ (incluyendo $j=i$).

**Pista.** $\operatorname{Cov}=\pi_{ij}-\pi_i\pi_j$ con $\pi_{ij}$ de [Proposición 2.3](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#mue02-pi). La suma tiene un término $j=i$ y $N-1$ iguales.

**Solución.** $\pi_{ij}-\pi_i\pi_j=f\frac{n-1}{N-1}-f^2=f\frac{N(n-1)-n(N-1)}{N(N-1)}=-f\frac{N-n}{N(N-1)}=-\frac{f(1-f)}{N-1}$. La suma sobre $j$ es $f(1-f)+(N-1)\cdot\big(-\frac{f(1-f)}{N-1}\big)=0$, como pide el tamaño fijo.

**Ejercicio 2.6** ★★☆. Se quiere estimar el ingreso medio de Valle Claro con error relativo del 3 % y confianza del 95 %, sabiendo que $S=902{,}01$ y $\bar Y=1\,493{,}82$. Calcula $n$.

**Solución.** $e=0{,}03\cdot1\,493{,}82=44{,}81$. $n_0=1{,}96^2\cdot902{,}01^2/44{,}81^2=1\,556{,}3$, y $n=1\,556{,}3/(1+1\,556{,}3/9\,838)=1\,343{,}7$, es decir **1 344** hogares.

**Ejercicio 2.7** ★★★. Demuestra [(2.3)](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#eq:mue02-prop): que $\operatorname{Var}(p)=(1-f)\frac N{N-1}\frac{P(1-P)}n$ y que $(1-f)\,p(1-p)/(n-1)$ es un estimador insesgado.

**Pista.** Con $y_i=z_i\in\{0,1\}$ se tiene $\sum z_i^2=\sum z_i=NP$, y $s^2=\frac n{n-1}p(1-p)$ porque $\sum_sz_i^2=np$.

**Solución.** $S^2=\frac1{N-1}\big(\sum z_i^2-NP^2\big)=\frac{N}{N-1}P(1-P)$, y la varianza sale de [(2.2)](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#eq:mue02-var). Además $(n-1)s^2=\sum_sz_i^2-n\bar z^2=np-np^2=np(1-p)$, de modo que $(1-f)s^2/n=(1-f)p(1-p)/(n-1)$, que es insesgado para $\operatorname{Var}(p)$ por [Teorema 2.6](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#mue02-s2).

**Ejercicio 2.8** ★★★. Compara el promedio con y sin reemplazo: demuestra que sin reemplazo la varianza es menor o igual que con reemplazo, ¿en qué casos son iguales, y qué pasa con $n=N$?

**Pista.** Con reemplazo, $\operatorname{Var}(\bar y_{CR})=\frac{N-1}NS^2/n$. Calcula el cociente.

**Solución.** El cociente sin sobre con es $\dfrac{(1-n/N)S^2/n}{\frac{N-1}NS^2/n}=\dfrac{N-n}{N-1}\le1$. Son iguales solo con $n=1$. Con $n=N$, sin reemplazo la varianza es 0 (el censo) y con reemplazo $\frac{N-1}{N^2}S^2>0$. Con $N=20$ y $n=5$ el cociente es $15/19$ y el de las desviaciones $0{,}889$.

**Ejercicio 2.9** ★★★. Calcula el error estándar aproximado del ingreso medio de los hogares de La Loma ($N_d=1\,487$, $S_d=1\,122{,}6$) con una muestra de $n=400$ de toda la ciudad, y el tamaño $n$ de una muestra de toda la ciudad que daría el mismo error estándar que 400 hogares sorteados solo de La Loma.

**Pista.** Usa [(2.5)](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#eq:mue02-dominio). Una muestra de 400 de La Loma tiene $f_d=400/1\,487$.

**Solución.** $P_d=0{,}1511$, el grupo esperado es $nP_d=60{,}5$ hogares y $\operatorname{EE}\approx1\,122{,}6\sqrt{(1-0{,}0407)/(400\cdot0{,}1511)}=141{,}4$. Una muestra de 400 hogares sorteados solo de La Loma tiene $\operatorname{EE}=1\,122{,}6\sqrt{(1/400-1/1\,487)}=48{,}0$. Con la misma fórmula, igualar eso con una muestra de toda la ciudad exige $nP_d=400$ hogares del grupo esperados, es decir $n=400/0{,}1511\approx2\,647$: casi siete veces la muestra. Por eso conviene estratificar por barrio cuando el marco lo permite.

**Ejercicio 2.10** ★★★. Demuestra que el estimador del total de un dominio, $\hat Y_d=\frac Nn\sum_{s\cap D}y_i$, es insesgado y escribe su varianza. ¿Por qué no hace falta conocer $N_d$?

**Pista.** Define $u_i=y_i$ si $i\in D$ y $u_i=0$ si no; entonces $\hat Y_d=N\bar u$.

**Solución.** $\hat Y_d=N\bar u$ con $\bar u$ el promedio de la muestra de la variable $u$ definida en toda la población; por [Teorema 2.4](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#mue02-insesgado) es insesgado para $\sum_Uu_i=Y_d$, y por [(2.2)](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html#eq:mue02-var) su varianza es $N^2(1-f)S_u^2/n$, con $S_u^2$ la varianza poblacional de $u$. No usa $N_d$: se suma $y_i$ de los miembros de la muestra y se multiplica por $N/n$.

## Con la IA

### Prompt para la IA: Calcula el tamaño de mi muestra

```
Te doy el tamaño de mi población, lo que quiero estimar (una proporción o un promedio), el margen de error y la confianza que necesito, y una idea de la proporción esperada o de la desviación estándar. Calcula $n_0=z^2S^2/e^2$ y el $n$ con el factor de corrección $n_0/(1+n_0/N)$, muéstrame cada paso con los números, dime qué supuesto pesa más en el resultado (por ejemplo, el valor de $S$), y calcula cuántas unidades tendría que visitar si espero una tasa de respuesta del 70 %. Después dime si mi población es lo bastante grande para ignorar el factor.
```

## La idea clave

En el muestreo aleatorio simple todas las muestras de tamaño $n$ son igual de probables: $\pi_i=n/N$ y $\pi_{ij}=\frac{n(n-1)}{N(N-1)}$. El promedio y el total son insesgados, con $\operatorname{Var}(\bar y)=(1-f)S^2/n$, y $s^2$ estima $S^2$ sin sesgo; la proporción es el caso particular de una indicadora. El intervalo $\bar y\pm z\sqrt{(1-f)s^2/n}$ se sostiene en el teorema de Hájek, y el tamaño que garantiza un margen $e$ es $n=n_0/(1+n_0/N)$ con $n_0=z^2S^2/e^2$. La precisión depende de $n$, no de $N$, salvo cuando la muestra es una fracción grande. En un dominio, el tamaño esperado del grupo $nP_d$ es el que manda. **Sin reemplazo, la varianza se multiplica por $1-n/N$: muestrear casi toda la población casi no deja error.**

## Pruébate

### Pruébate

- **¿Qué probabilidad tiene cada muestra de tamaño $n$ en el MAS?**
  Respuesta: $1/\binom Nn$, la misma para todas.
- **¿Cuánto vale $\pi_i$ y por qué cada hogar pesa $N/n$?**
  Respuesta: $\pi_i=n/N$, porque los $n$ lugares se reparten entre $N$ hogares; el peso es $1/\pi_i$.
- **¿Qué cambia en la varianza del promedio al muestrear sin reemplazo?**
  Respuesta: Se multiplica por $1-n/N$, que se puede ignorar si la muestra es menos del 5 % de la población.
- **¿Por qué la proporción es un caso del promedio?**
  Respuesta: Porque es el promedio de una variable que vale 1 si el hogar tiene la característica y 0 si no.
- **¿Qué pasa con el tamaño de muestra al reducir el margen de error a la mitad?**
  Respuesta: Se necesita cuatro veces más, porque $n$ es proporcional a $1/e^2$.
- **¿Por qué el tamaño esperado del grupo y no $n$ gobierna el error de un dominio?**
  Respuesta: Porque dado $n_d$ el promedio del grupo es un MAS de ese tamaño; con pocos miembros del grupo, la varianza es grande aunque la muestra total sea grande.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué desigualdad se resuelve para obtener el intervalo de Wilson de una proporción y por qué su centro no es $p$?
   Pista: busca «Wilson score interval derivation».
2. ¿Cómo se obtienen los extremos del intervalo exacto de Clopper-Pearson con la distribución binomial o la beta?
   Pista: busca «Clopper-Pearson interval beta quantile».
3. ¿Por qué la $t$ de Student exacta no se justifica en un MAS de una población finita, aunque se use en la práctica?
   Pista: busca «t distribution without replacement finite population approximation».
4. ¿Cómo se sortea una muestra aleatoria simple de un flujo de datos de longitud desconocida?
   Pista: busca «reservoir sampling algorithm R».
5. ¿Cómo sortea NumPy una muestra sin reemplazo de forma eficiente?
   Pista: busca «numpy Generator choice replace False algorithm».

## Para saber más

### Para saber más

- [Simple random sample](https://en.wikipedia.org/wiki/Simple_random_sample) · definición y propiedades, en inglés
- [Finite population correction](https://en.wikipedia.org/wiki/Standard_error#Finite_population_correction_%28FPC%29) · el factor y cuándo se ignora, en inglés
- [Sample size determination](https://en.wikipedia.org/wiki/Sample_size_determination) · los cálculos de tamaño, en inglés
- [Binomial proportion confidence interval](https://en.wikipedia.org/wiki/Binomial_proportion_confidence_interval) · normal, Wilson y Clopper-Pearson, en inglés
- [Reservoir sampling](https://en.wikipedia.org/wiki/Reservoir_sampling) · MAS de un flujo de datos, en inglés
- [survey: analysis of complex survey samples](https://cran.r-project.org/package=survey) · el paquete de R de Thomas Lumley, con su manual
- [webR](https://docs.r-wasm.org/webr/latest/) · R en el navegador, con la lista de paquetes disponibles
