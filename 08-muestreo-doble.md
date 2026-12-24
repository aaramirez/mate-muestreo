---
titulo: "Muestreo doble"
curso: "Muestreo y control de calidad"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Muestreo doble

*Medir el gasto de un hogar de Valle Claro es una entrevista larga que cuesta 20 pesos; contar cuántas personas viven en él es una pregunta de dos minutos que cuesta 2. El gasto y el número de personas tienen correlación de 0,85, pero el registro del censo está viejo y no se confía en su total de personas. Con 6 000 pesos, un aleatorio simple entrevista a 300 hogares y estima el gasto medio con un error estándar de 32,4. El muestreo doble pregunta las personas a 1 000 hogares y hace la entrevista larga a 200 de ellos: el error estándar baja a 25,5, una varianza 1,6 veces menor con el mismo dinero. Este capítulo explica cómo se arman las dos fases, por qué la varianza tiene dos términos, cómo se reparte el presupuesto entre ellas y cuándo el truco deja de servir.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html.

El material de Matemática está en proceso de curado: puede tener errores.

Los capítulos anteriores usaron información de **toda** la población: el [cap. 3](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html) pedía conocer el tamaño de cada estrato y el [cap. 4](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html), el total $X$ de la variable auxiliar. A veces esa información no existe: el censo está desactualizado, o la variable no se registra. El **muestreo doble** (*double sampling*, o *two-phase sampling*, muestreo en dos fases) la fabrica: se mide la variable auxiliar, barata, en una muestra grande, y la variable de interés, cara, en una submuestra de ella.

**Observación 8.1** (La encuesta de Valle Claro). Todo es ficticio, como se dijo en el [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html). La oficina de estadística de Valle Claro quiere el **gasto** mensual medio de sus $N=9\,838$ hogares ($\bar Y=1\,049{,}30$ pesos, que no conoce; $S=569{,}29$). Medirlo es una entrevista larga con el cuaderno de gastos, que cuesta $c_2=20$ pesos por hogar. En una visita corta se puede preguntar cuántas **personas** viven en el hogar y qué tipo de **vivienda** es, a $c_1=2$ pesos. En este capítulo, a diferencia del cap. 4, el registro del censo tiene diez años y no se confía en su total de personas: el número de personas se averigua en la visita corta. El presupuesto es $C=6\,000$ pesos.

## Descripción: cuando no se dispone de información previa

> **Imagínalo así.** Para saber cuánto pesan los pescados de un lago, se puede pesar cada uno con una balanza de precisión (lento y caro) o medirlos con una regla (rápido y barato). Se miden con regla muchos y se pesan con la balanza unos pocos; la relación entre largo y peso, aprendida en los pocos, corrige el promedio de largo de los muchos.

El muestreo doble tiene dos **fases** (*phases*):

1. **Primera fase.** De los $N$ hogares se sortea una muestra $s'$ de tamaño $n'$ por un aleatorio simple y a todos se les mide la variable auxiliar $x$ (barata). Se escribe $\bar x'$ para su media.
2. **Segunda fase.** De $s'$ se sortea, por un aleatorio simple, una submuestra $s$ de tamaño $n$, y a esos se les mide la variable de interés $y$ (cara), además de $x$. Se escriben $\bar y$ y $\bar x$ para las medias en $s$.

El costo es $c_1n'+c_2n$. Frente al submuestreo del [cap. 7](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html) hay una diferencia de fondo: en las **etapas** las unidades de la segunda están *dentro* de las de la primera (hogares dentro de manzanas) y son de otra clase; en las **fases** las unidades son *las mismas* (hogares), la segunda muestra es un subconjunto de la primera y lo que se mide en ella es otra cosa. Tampoco hay que confundirlo con los *planes dobles* de aceptación del [cap. 13](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html), que se llaman así por pedir una segunda muestra solo si la primera no decide.

Sirve en tres situaciones. Cuando la **variable auxiliar es barata pero su total no se conoce** (el número de personas, aquí): se estima su media con $n'$ y se usa en un **estimador de razón** (*ratio estimator*) o de **regresión** (*regression estimator*). Cuando los **tamaños de los estratos no se conocen** (la clasificación se hace en la primera fase): se estratifica con los datos que da la primera fase. Y cuando **no hay marco de la variable de interés**, pero sí de una cosa barata que se parece.

*Diagrama: **Las dos fases.** De la población de 9 838 hogares se sortea la muestra de primera fase ($n'=1\,000$, a 2 pesos cada uno: se pregunta cuántas personas viven); de ella se sortea la de segunda fase ($n=200$, a 20 pesos: la entrevista de gasto); con las dos se arma el estimador de regresión $\bar y+b(\bar x'-\bar x)$ y su varianza. Costo: $2\cdot1\,000+20\cdot200=6\,000$ pesos.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#08-diagrama-1))

*Diagrama: **Etapas y fases.** A la izquierda, dos etapas (cap. 7): la segunda muestra está dentro de cada unidad primaria y cada manzana aporta sus hogares. A la derecha, dos fases: una muestra grande de hogares y, dentro de ella, una submuestra de los mismos hogares. En las fases se mide lo barato en el círculo grande y lo caro en el chico.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#08-diagrama-2))

> **Laboratorio interactivo: Reparte el presupuesto entre la primera y la segunda fase y mira la varianza del estimador de razón**
>
> Con $C=6\,000$ pesos y los costos que elijas, el deslizador manda una fracción del presupuesto a la primera fase (el resto a la segunda): $n'=fC/c_1$ y $n=(1-f)C/c_2$. La primera gráfica es el error estándar exacto del estimador (de razón o de regresión, a elegir) contra $f$, con el mínimo marcado; la segunda, el histograma de 300 estimaciones del gasto medio de Valle Claro con semilla, con el verdadero $1\,049{,}30$ en línea discontinua. ¿Qué pasa cuando casi todo el dinero va a la primera fase, o casi todo a la segunda?
>
> Presupuesto fijo C = 6 000: n′ = (parte · C) / c₁ hogares de primera fase y n = ((1 − parte) · C) / c₂ de segunda. La variable auxiliar es el número de personas. Haz clic en la curva para fijar la parte.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#08-lab-1

## Muestreo doble para estratificar

Si los estratos se definen con algo que se mide barato (el tamaño del hogar, el tipo de vivienda) pero sus tamaños $W_h=N_h/N$ no se conocen, la primera fase los estima. Es la idea original de Jerzy Neyman (1938). Con $L$ estratos $h=1,\dots,L$:

1. En la primera fase se clasifica cada uno de los $n'$ hogares en su estrato; $n'_h$ caen en el estrato $h$ y $w'_h=n'_h/n'$ estima a $W_h$.
2. De los $n'_h$ del estrato $h$ se sortea una submuestra de tamaño $n_h=\nu_hn'_h$, con la **tasa de submuestreo** $\nu_h$ (*subsampling rate*) fija por estrato, y se les mide $y$.
3. El estimador de la media es $\bar y_{st}'=\sum_h w'_h\,\bar y_h$.

**Teorema 8.2** (varianza del muestreo doble para estratificar). Si $n_h=\nu_hn'_h$ exactamente (se ignora el redondeo), $\bar y_{st}'$ es insesgado para $\bar Y$ y

$$
\operatorname{Var}(\bar y_{st}')=\frac{1-f'}{n'}\,S^2+\frac1{n'}\sum_{h=1}^LW_hS_h^2\Big(\frac1{\nu_h}-1\Big),\qquad f'=\frac{n'}N .\tag{8.1}
$$

**Demostración · [Teorema 8.2](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#mue08-estrat).** Se condiciona en la muestra de primera fase $s'$. Dado $s'$, la segunda fase es un estratificado con asignación fija en una población de tamaño $n'$ (la muestra $s'$): $\bar y_h$ es la media de un aleatorio simple de $n_h$ hogares de los $n'_h$ del estrato en $s'$. Entonces $E(\bar y_{st}'\mid s')=\sum_hw'_h\bar y'_h=\bar y'$, la media de $y$ sobre toda $s'$ (que no se observa), y $\operatorname{Var}(\bar y_{st}'\mid s')=\sum_hw_h'^2\Big(\frac1{n_h}-\frac1{n'_h}\Big)s_h'^2$, donde $s_h'^2$ es la varianza de $y$ entre los $n'_h$ hogares de $s'$ en el estrato $h$. Como $\bar y'$ es la media de un aleatorio simple de $n'$ hogares, $E(\bar y')=\bar Y$ (y con él $E(\bar y_{st}')=\bar Y$) y $\operatorname{Var}(\bar y')=(1-f')S^2/n'$.

Falta la esperanza de la varianza condicional. Con $n_h=\nu_hn'_h$, el término del estrato es $w_h'^2\,\frac{1-\nu_h}{\nu_hn'_h}\,s_h'^2=\frac1{n'^2}\,n'_h\Big(\frac1{\nu_h}-1\Big)s_h'^2$. Dado $n'_h$, los hogares de $s'$ en el estrato son un aleatorio simple del estrato, así que $E(s_h'^2\mid n'_h)=S_h^2$, y $E(n'_h)=n'W_h$. La esperanza del término es $\frac1{n'}W_hS_h^2\big(\frac1{\nu_h}-1\big)$. Sumando sobre $h$ y agregando $\operatorname{Var}(\bar y')$ sale [(8.1)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-estrat). $\blacksquare$

∎

Hay dos piezas: la varianza de la media de la primera fase, como si $y$ se hubiera medido en los $n'$, y un recargo porque en cada estrato solo se mide una fracción $\nu_h$. Con $\nu_h=1$ el recargo desaparece. Con $Q=S^2-\sum_hW_hS_h^2$, la varianza *entre* estratos, [(8.1)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-estrat) es $\frac1{n'}\big(Q+\sum_hW_hS_h^2/\nu_h\big)-\frac{S^2}N$.

**Proposición 8.3** (la tasa de submuestreo óptima). Con costo $c_1n'+c_2n'\sum_hW_h\nu_h$ (el costo esperado de la segunda fase) y presupuesto $C$ fijo, la varianza [(8.1)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-estrat) es mínima con

$$
\nu_h=S_h\sqrt{\frac{c_1}{c_2\,Q}}\qquad(\text{o }\nu_h=1\text{ si eso pasa de }1),\tag{8.2}
$$

y vale $V_{\min}=\dfrac{\big(\sqrt{c_1Q}+\sqrt{c_2}\sum_hW_hS_h\big)^2}{C}-\dfrac{S^2}N$.

**Demostración · [Proposición 8.3](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#mue08-nu-optimo).** Con $n'=C/(c_1+c_2\sum W_h\nu_h)$ la varianza es $V=\frac1C\big(Q+\sum_h\frac{W_hS_h^2}{\nu_h}\big)\big(c_1+c_2\sum_hW_h\nu_h\big)-\frac{S^2}N$. El producto de las dos sumas, por Cauchy-Schwarz con los vectores $\big(\sqrt Q,\sqrt{W_hS_h^2/\nu_h}\big)$ y $\big(\sqrt{c_1},\sqrt{c_2W_h\nu_h}\big)$, es al menos $\big(\sqrt{c_1Q}+\sqrt{c_2}\sum_hW_hS_h\big)^2$, porque $\sqrt{W_hS_h^2/\nu_h}\cdot\sqrt{c_2W_h\nu_h}=\sqrt{c_2}\,W_hS_h$. La igualdad se da cuando los dos vectores son proporcionales: $\sqrt Q/\sqrt{c_1}=S_h/(\nu_h\sqrt{c_2})$, que es [(8.2)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-nu). $\blacksquare$

∎

**En Valle Claro**, estratificando por el tamaño del hogar en tres grupos ($1$ o $2$, $3$ o $4$, y $5$ o más personas), los pesos son $W=(0{,}716;\,0{,}200;\,0{,}084)$, las desviaciones del gasto $S_h=(301{,}7;\ 369{,}2;\ 601{,}3)$ y las medias $(796{,}9;\ 1\,441{,}4;\ 2\,269{,}3)$: el $62{,}1\,\%$ de la varianza del gasto es *entre* grupos ($Q=201\,285$). Las tasas óptimas son $\nu=(0{,}213;\,0{,}260;\,0{,}424)$, con $C=6\,000$ caben $n'=883$ y $n=212$, y el error estándar del gasto medio es $27{,}2$ (una simulación de 3 000 muestras da $27{,}5$), contra $32{,}4$ del aleatorio simple de $300$ hogares.

**Cuándo no ayuda.** El tipo de vivienda (casa o apartamento, $W=0{,}606$ y $0{,}394$) se clasifica de un vistazo desde la calle, pero el gasto medio es $1\,047$ en las casas y $1\,052$ en los apartamentos: la varianza entre estratos es el $0{,}002\,\%$ de la total. Clasificar por vivienda no estratifica nada, y el muestreo doble por ese camino solo gasta plata en la primera fase. El criterio es el de siempre ([cap. 3](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html)): el estratificador debe separar medias.

*Diagrama: **Muestreo doble para estratificar.** Primera fase: 883 hogares clasificados por el tamaño del hogar en tres grupos, con $w'_h$ cercanos a los $W_h$ (0,72; 0,20; 0,08). Segunda fase: de cada grupo se entrevista una fracción distinta, $\nu_h=0{,}21$, $0{,}26$ y $0{,}42$ (los grupos de mayor variación se entrevistan más), para un total de 212. Debajo, el gasto medio de cada grupo (797, 1 441 y 2 269): lo que separa los estratos.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#08-diagrama-3))

> **Laboratorio interactivo: Muestreo doble para estratificar: clasifica los hogares por tipo de vivienda en la primera fase y mira, paso a paso, cómo esa clasificación estratifica la segunda**
>
> Cuatro pasos con semilla sobre el mapa de Valle Claro: (1) sortear 800 hogares de primera fase; (2) clasificarlos con el estratificador que elijas (tipo de vivienda o tamaño del hogar); (3) sortear la submuestra de segunda fase con la asignación que elijas; (4) medir el gasto y estimar con $\bar y_{st}'$. La lectura da la varianza del diseño, la del aleatorio simple con el mismo número de entrevistas y la estimación contra el verdadero. ¿Cuál de los dos estratificadores gana, y por qué?
>
> Cuatro pasos con n′ = 800 hogares de primera fase y unas 200 entrevistas de segunda: (1) sortear los 800 y preguntarles el estratificador; (2) clasificarlos en estratos; (3) sortear, dentro de cada estrato, la fracción ν de la asignación elegida; (4) medir el gasto y estimar ȳ′ = Σ w′ₕ ȳₕ. Con «Repetir 300 veces» se compara con un aleatorio simple de 200.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#08-lab-3

## Muestreo doble para estimadores de razón y de regresión

Si la variable auxiliar $x$ se mide en la primera fase, su media $\bar x'$ hace el papel del $\bar X$ conocido del cap. 4. Con $\bar y$, $\bar x$ de la segunda fase se tienen los estimadores de razón y de regresión:

$$
\bar y_{Rd}=\frac{\bar y}{\bar x}\,\bar x',\qquad
\bar y_{lrd}=\bar y+b\,(\bar x'-\bar x),\quad b=\frac{s_{xy}}{s_x^2}.\tag{8.3}
$$

La razón es lo mismo con la recta por el origen; la regresión corrige $\bar y$ por cuánto se desvió $\bar x$ de la media más precisa $\bar x'$, con la pendiente que dicen los datos.

**Teorema 8.4** (varianza del muestreo doble para razón y regresión). Sea $\bar y_d(B)=\bar y+B(\bar x'-\bar x)$ con $B$ una constante, y $d_i=y_i-Bx_i$, con $S_d^2$ su varianza en la población. Entonces $E\,\bar y_d(B)=\bar Y$ y

$$
\operatorname{Var}\big(\bar y_d(B)\big)=S_d^2\Big(\frac1n-\frac1{n'}\Big)+S_y^2\Big(\frac1{n'}-\frac1N\Big).\tag{8.4}
$$

Con $B$ la pendiente poblacional de mínimos cuadrados, $S_d^2=S_y^2(1-\rho^2)$ es la menor posible; con $B=R=\bar Y/\bar X$ queda el estimador de razón, con $S_d^2=S_y^2-2RS_{xy}+R^2S_x^2$. Reemplazar $B$ por $b$ y $R$ por $\hat R$ conserva esta varianza hasta términos de orden $1/n^2$ (linealización, como en el cap. 4).

**Demostración · [Teorema 8.4](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#mue08-var-dd).** Se escribe $\bar y_d(B)=\bar d+B\bar x'$, con $\bar d$ la media de $d_i=y_i-Bx_i$ sobre $s$. Condicionando en $s'$, $s$ es un aleatorio simple de $s'$, así que $E(\bar d\mid s')=\bar d'$ (la media de $d$ sobre $s'$) y $\operatorname{Var}(\bar d\mid s')=\big(\frac1n-\frac1{n'}\big)s_d'^2$, con $s_d'^2$ la varianza de $d$ sobre $s'$. Entonces $E\big(\bar y_d(B)\mid s'\big)=\bar d'+B\bar x'=\bar y'$, la media de $y$ sobre $s'$. Como $s'$ es un aleatorio simple de la población, $E(\bar y')=\bar Y$ y $\operatorname{Var}(\bar y')=(\frac1{n'}-\frac1N)S_y^2$; además $E(s_d'^2)=S_d^2$. La ley de la varianza total da $\operatorname{Var}=\operatorname{Var}(\bar y')+E\big[\operatorname{Var}(\bar d\mid s')\big]=\big(\frac1{n'}-\frac1N\big)S_y^2+\big(\frac1n-\frac1{n'}\big)S_d^2$. Para la pendiente óptima, $S_d^2=S_y^2-2BS_{xy}+B^2S_x^2$ se minimiza en $B=S_{xy}/S_x^2$ y vale $S_y^2-S_{xy}^2/S_x^2=S_y^2(1-\rho^2)$. $\blacksquare$

∎

Los dos términos tienen un significado. El primero, $S_d^2(1/n-1/n')$, es el error de la segunda fase: la variación de $y$ que $x$ **no explica**, medida en $n$ hogares. El segundo, $S_y^2(1/n'-1/N)$, es la varianza de la media de la primera fase, la que habría si $y$ se hubiera medido en los $n'$. Si $n'\to N$ (la media de $x$ se conoce en toda la población) quedan el primer término y $-S_d^2/N$: la regresión del cap. 4. Si $n'=n$ (no hay primera fase aparte) queda el aleatorio simple, $S_y^2(1/n-1/N)$.

Con los datos de Valle Claro ($y$ el gasto, $x$ el número de personas, $\rho=0{,}8493$, $S_y^2=324\,088$), la pendiente poblacional es $B=320{,}3$ pesos por persona, la de razón, $R=494{,}1$, y $S_d^2=90\,344$ para la regresión y $159\,141$ para la razón. La razón pierde porque exige que la recta pase por el origen y la recta de los datos no lo hace; en general $S_d^2(\text{razón})=S_d^2(\text{regresión})+(R-B)^2S_x^2$, así que **la regresión nunca pierde**. Con $n'=1\,000$ y $n=200$:

| Estimador (6 000 pesos) | Error estándar |
|---|---|
| Media simple de los 200 de la segunda fase | 39,8 |
| Aleatorio simple de 300 hogares | 32,4 |
| Doble con razón ($n'=1\,000$, $n=200$) | 30,5 |
| Doble estratificado por tamaño del hogar ($n'=883$, $n=212$) | 27,2 |
| Doble con regresión ($n'=1\,000$, $n=200$) | **25,5** |

De los $652{,}5$ de varianza de la regresión, $361{,}4$ vienen del primer término (la segunda fase) y $291{,}2$ del segundo (la primera). Con 5 000 muestras de semilla 2026 los errores estándar observados son $39{,}0$, $30{,}4$ y $25{,}6$ para la media simple, la razón y la regresión (y $32{,}4$ para el aleatorio simple de 300), y los tres promedian $1\,049$.

*Diagrama: **El estimador de regresión en dos fases.** Los 200 hogares de la segunda fase de una muestra con semilla 2026: gasto contra número de personas, con la recta ajustada (pendiente $b=312{,}9$). La media de personas de la segunda fase, $\bar x=2{,}105$, y la de la primera, $\bar x'=2{,}076$, se marcan en el eje; el estimador corre la media de gasto $\bar y=1\,028{,}6$ por el trecho $b(\bar x'-\bar x)=-9{,}1$ hasta $1\,019{,}5$ (el verdadero es 1 049,3).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#08-diagrama-4))

*Diagrama: **Los dos términos de la varianza.** Se condiciona en la muestra de primera fase $s'$. Cada rama da un término: la media de $y$ en $s'$, que varía con $s'$ (varianza $S_y^2(1/n'-1/N)$), y el error de la segunda fase dentro de $s'$, que depende de lo que $x$ no explica ($S_d^2(1/n-1/n')$).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#08-diagrama-5))

## Total, promedio y proporción: estimadores puntuales y por intervalos

**Media y total.** El estimador de la media es $\bar y_{lrd}$ de [(8.3)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-estim) (o $\bar y_{Rd}$) y el del total $\hat Y=N\bar y_{lrd}$. La varianza se estima con los residuos de la segunda fase, $e_i=y_i-\bar y-b(x_i-\bar x)$:

$$
v(\bar y_{lrd})=s_d^2\Big(\frac1n-\frac1{n'}\Big)+s_y^2\Big(\frac1{n'}-\frac1N\Big),\qquad s_d^2=\frac1{n-2}\sum_{i\in s}e_i^2 ,\tag{8.5}
$$

y la del total es $N^2v$. El intervalo del $100(1-\alpha)\,\%$ es $\bar y_{lrd}\pm t_{n-2,\,1-\alpha/2}\sqrt{v}$ (con $n$ grande, $z$ da lo mismo).

Con la muestra de semilla 2026 ($n'=1\,000$, $n=200$): $\bar y=1\,028{,}55$, $\bar x'=2{,}076$, $\bar x=2{,}105$, $b=312{,}86$, así que $\bar y_{lrd}=1\,019{,}48$. La varianza estimada es $622{,}6$ y el error estándar $24{,}95$ (la fórmula teórica da $25{,}54$); el intervalo del 95 % es $970{,}3$ a $1\,068{,}7$ ($t_{198}=1{,}972$) y **contiene** el verdadero, $1\,049{,}30$. El total estimado es $10\,029\,614$ (verdadero: $10\,323\,050$), con error estándar $245\,473$. La media simple de la segunda fase sola, $1\,028{,}55$, tiene error estándar $40{,}8$: el doble muestreo reduce el intervalo casi a $0{,}6$ de su ancho. El estimador de razón da $1\,014{,}38$ con error estándar $30{,}8$.

**Proporción.** Si $y$ es una indicadora (el hogar tiene internet), el estimador de regresión sirve igual, o con estratos $\hat P=\sum_hw'_hp_h$ y $S_h^2=P_h(1-P_h)$ en [(8.1)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-estrat). Pero la ganancia depende de la correlación: la del internet con el número de personas es $0{,}0756$, y el factor $1-\rho^2=0{,}994$ ahorra el $0{,}6\,\%$. En la muestra de semilla 2026 el $64{,}0\,\%$ de los 200 tiene internet; el estimador de regresión da $63{,}9\,\%$, con error estándar $0{,}0335$, casi igual al $0{,}0336$ de la segunda fase sola (el verdadero es $58{,}3\,\%$, a 1,7 errores estándar). **La primera fase solo ayuda con las variables que su auxiliar explica.**

*Diagrama: **Con el mismo costo.** Error estándar del gasto medio de Valle Claro con 6 000 pesos: media simple de la segunda fase sola, 39,8; aleatorio simple de 300 hogares, 32,4; doble con razón, 30,5; doble estratificado por tamaño del hogar, 27,2; doble con regresión, 25,5. Cuanto más abajo, mejor.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#08-diagrama-6))

## Tamaño de las dos fases con costos

La varianza [(8.4)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-var) es $S_d^2/n+(S_y^2-S_d^2)/n'-S_y^2/N$: una pieza decrece con $n$ y otra con $n'$, y el costo $C=c_1n'+c_2n$ las obliga a competir.

**Teorema 8.5** (el reparto óptimo de las dos fases). Sea $D=S_y^2-S_d^2$ (la parte de la varianza de $y$ que $x$ explica) y supón $c_1/c_2<D/S_d^2$. Con costo $c_1n'+c_2n=C$ la varianza [(8.4)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-var) es mínima con

$$
n=\frac{C\sqrt{S_d^2/c_2}}{\sqrt{c_2S_d^2}+\sqrt{c_1D}},\qquad
n'=\frac{C\sqrt{D/c_1}}{\sqrt{c_2S_d^2}+\sqrt{c_1D}},\qquad
\frac{n'}{n}=\sqrt{\frac{c_2D}{c_1S_d^2}},\tag{8.6}
$$

y vale $V_{\min}=\dfrac{\big(\sqrt{c_2S_d^2}+\sqrt{c_1D}\big)^2}{C}-\dfrac{S_y^2}N$. Si $c_1/c_2\ge D/S_d^2$, lo mejor es $n'=n$: no conviene una primera fase aparte.

**Demostración · [Teorema 8.5](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#mue08-optimo-doble).** $V+S_y^2/N=\dfrac{S_d^2}n+\dfrac D{n'}$ y $C=c_2n+c_1n'$. Por Cauchy-Schwarz con $a=\big(\sqrt{S_d^2/n},\sqrt{D/n'}\big)$ y $b=\big(\sqrt{c_2n},\sqrt{c_1n'}\big)$, $\Big(\dfrac{S_d^2}n+\dfrac D{n'}\Big)(c_2n+c_1n')\ge\big(\sqrt{c_2S_d^2}+\sqrt{c_1D}\big)^2$, es decir, $V+S_y^2/N\ge\big(\sqrt{c_2S_d^2}+\sqrt{c_1D}\big)^2/C$. La igualdad se da cuando $a$ y $b$ son proporcionales: $\sqrt{S_d^2/c_2}/n=\sqrt{D/c_1}/n'$, que da el cociente $n'/n$; con la restricción del costo salen $n$ y $n'$. La condición $n'\ge n$ equivale a $c_2D\ge c_1S_d^2$. $\blacksquare$

∎

**En Valle Claro** con $c_1=2$, $c_2=20$, $C=6\,000$ y la regresión: $D=233\,744$, $n=198{,}9$, $n'=1\,011{,}5$ (redondeados, $n=200$ y $n'=1\,000$, justo $2\cdot1\,000+20\cdot200=6\,000$) y error estándar $25{,}5$. La razón $n'/n\approx5$: **se visita a cinco hogares con la pregunta corta por cada uno que recibe la entrevista larga**.

¿Cuándo vale la pena? Se compara con el aleatorio simple con el mismo costo, $n=C/c_2$ y $V_{MAS}+S_y^2/N=c_2S_y^2/C$: el doble gana si y solo si $\sqrt{c_2S_d^2}+\sqrt{c_1D}<\sqrt{c_2S_y^2}$, es decir, con $S_d^2=S_y^2(1-\rho^2)$,

$$
\sqrt{1-\rho^2}+\rho\sqrt{\frac{c_1}{c_2}}<1\quad\Longleftrightarrow\quad\frac{c_1}{c_2}<\left(\frac{1-\sqrt{1-\rho^2}}{\rho}\right)^2 .\tag{8.7}
$$

Con $\rho=0{,}8493$ el **umbral** (*threshold*) es $c_1/c_2<0{,}309$: la primera fase puede costar hasta casi un tercio de la segunda; aquí cuesta $0{,}1$. Con el ingreso como auxiliar ($\rho=0{,}6431$) el umbral baja a $0{,}133$ y la ganancia es mínima ($31{,}3$ contra $32{,}4$). Con una auxiliar con $\rho=0{,}2225$ (la del ingreso con las personas), el umbral es $0{,}013$: casi nunca se paga.

*Diagrama: **Cuánto ahorra, según el costo relativo y la correlación.** La varianza óptima del muestreo doble sobre la del aleatorio simple con el mismo costo, contra $c_1/c_2$, para $\rho=0{,}2225$ (ingreso y personas), $0{,}64$ (gasto e ingreso), $0{,}85$ (gasto y personas) y $0{,}95$. Debajo de 1 gana el doble. El punto marcado es Valle Claro con $c_1/c_2=0{,}1$ y $\rho=0{,}85$: cociente $0{,}62$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#08-diagrama-7))

> **Laboratorio interactivo: Mueve el costo relativo de las dos mediciones y mira cuándo el muestreo doble deja de convenir**
>
> Elige la variable auxiliar (el número de personas, el ingreso o el tipo de vivienda, con su correlación con el gasto en Valle Claro) y el cociente de costos $c_1/c_2$. La primera gráfica es el cociente de la varianza óptima del doble sobre la del aleatorio simple con el mismo costo, contra $c_1/c_2$; la segunda compara, con 400 sorteos con semilla de cada uno, los dos estimadores en los tamaños óptimos. La lectura dice si conviene y por cuánto. ¿Con qué auxiliar nunca conviene?
>
> Presupuesto C = 6 000, c₂ = 20 por entrevista y c₁ = (c₁/c₂) · 20 por visita corta. Si c₁/c₂ pasa el umbral ((1 − √(1−ρ²))/ρ)² no conviene una primera fase aparte y el diseño óptimo es el aleatorio simple (n′ = n).
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#08-lab-2

### Práctica (en la terminal): Simula un muestreo doble para regresión sobre Valle Claro y compáralo con un aleatorio simple con el mismo costo

Vas a sortear 5 000 muestras dobles ($n'=1\,000$, $n=200$, $c_1=2$, $c_2=20$) y 5 000 aleatorias simples de $300$ hogares (el mismo costo de $6\,000$), y a mirar el error estándar de cada estimador, el sesgo de la regresión y la cobertura de su intervalo. Trabaja en la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html), con el entorno activado (`valle_claro.csv` está ahí):

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. Guarda este programa como `doble_fase.py` en la carpeta.

```
"""Muestreo doble sobre Valle Claro: gasto medio con el número de personas como variable de la primera fase.
Uso: python doble_fase.py   (en la carpeta muestreo, con el entorno activado; escribe doble_fase.png)
Compara, con el mismo costo de 6 000 pesos (c1 = 2 por visita corta, c2 = 20 por entrevista larga), el estimador de
regresión en dos fases (n' = 1 000, n = 200), el de razón y el aleatorio simple de 300 hogares."""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from scipy import stats

valle = pd.read_csv("valle_claro.csv")
y = valle["gasto"].to_numpy(float)
x = valle["personas"].to_numpy(float)
N = len(y)
C1, C2, PRESUPUESTO = 2.0, 20.0, 6000.0
N1, N2 = 1000, 200
rng = np.random.default_rng(2026)

# 1. Cantidades de la población que dan la varianza teórica
sy2 = y.var(ddof=1)
rho = np.corrcoef(y, x)[0, 1]
sd2 = sy2 * (1 - rho**2)
v_teo = sd2 * (1 / N2 - 1 / N1) + sy2 * (1 / N1 - 1 / N)
n_mas = int(PRESUPUESTO // C2)
print(f"gasto medio verdadero {y.mean():.2f}; correlación con las personas {rho:.4f}")
print(f"costo doble {C1 * N1 + C2 * N2:.0f}; EE teórico doble (regresión) {np.sqrt(v_teo):.2f}; "
      f"EE teórico aleatorio simple de {n_mas}: {np.sqrt((1 - n_mas / N) * sy2 / n_mas):.2f}")

# 2. Una muestra doble
s1 = rng.choice(N, N1, replace=False)
s2 = rng.choice(s1, N2, replace=False)
xp, ys, xs = x[s1].mean(), y[s2], x[s2]
b = np.cov(ys, xs)[0, 1] / xs.var(ddof=1)
reg = ys.mean() + b * (xp - xs.mean())
e = ys - ys.mean() - b * (xs - xs.mean())
v = np.sum(e**2) / (N2 - 2) * (1 / N2 - 1 / N1) + ys.var(ddof=1) * (1 / N1 - 1 / N)
t = stats.t.ppf(0.975, N2 - 2)
print(f"una muestra: media simple de la segunda fase {ys.mean():.2f}, regresión {reg:.2f} +- {t * np.sqrt(v):.2f} (EE {np.sqrt(v):.2f})")

# 3. Cinco mil muestras de cada diseño
def doble():
    a = rng.choice(N, N1, replace=False)
    b_ = rng.choice(a, N2, replace=False)
    ys_, xs_ = y[b_], x[b_]
    bb = np.cov(ys_, xs_)[0, 1] / xs_.var(ddof=1)
    est_reg = ys_.mean() + bb * (x[a].mean() - xs_.mean())
    est_raz = ys_.mean() / xs_.mean() * x[a].mean()
    res = ys_ - ys_.mean() - bb * (xs_ - xs_.mean())
    vv = np.sum(res**2) / (N2 - 2) * (1 / N2 - 1 / N1) + ys_.var(ddof=1) * (1 / N1 - 1 / N)
    return est_reg, est_raz, ys_.mean(), np.sqrt(vv)

R = np.array([doble() for _ in range(5000)])
mas = np.array([y[rng.choice(N, n_mas, replace=False)].mean() for _ in range(5000)])
cob = np.mean(np.abs(R[:, 0] - y.mean()) <= t * R[:, 3])
print(f"5 000 muestras: regresión media {R[:, 0].mean():.2f} EE {R[:, 0].std(ddof=1):.2f}; "
      f"razón EE {R[:, 1].std(ddof=1):.2f}; media simple de la 2ª fase EE {R[:, 2].std(ddof=1):.2f}; "
      f"aleatorio simple de {n_mas}: EE {mas.std(ddof=1):.2f}")
print(f"cobertura del intervalo de la regresión: {100 * cob:.1f} %; varianza del aleatorio simple / varianza de la regresión = "
      f"{mas.var(ddof=1) / R[:, 0].var(ddof=1):.2f}")

fig, ax = plt.subplots(1, 2, figsize=(11, 4))
ax[0].hist(mas, bins=50, alpha=0.6, label=f"aleatorio simple de {n_mas}")
ax[0].hist(R[:, 0], bins=50, alpha=0.6, label="doble, regresión")
ax[0].axvline(y.mean(), color="k", ls="--")
ax[0].set_xlabel("gasto medio estimado")
ax[0].legend()
ax[1].scatter(xs, ys, s=8)
xx = np.array([xs.min(), xs.max()])
ax[1].plot(xx, ys.mean() + b * (xx - xs.mean()), color="r")
ax[1].set_xlabel("personas")
ax[1].set_ylabel("gasto (los 200 de la segunda fase)")
plt.tight_layout()
plt.savefig("doble_fase.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python doble_fase.py
```

**Qué observar:** con el mismo costo de $6\,000$ pesos, el error estándar del gasto medio es $25{,}6$ con el estimador de regresión en dos fases, $30{,}4$ con el de razón, $39{,}0$ con la media simple de la segunda fase y $32{,}4$ con el aleatorio simple de 300 hogares: la regresión baja la varianza a $0{,}62$ veces la del aleatorio simple (el aleatorio simple tiene $1{,}6$ veces más), y gana **porque** la correlación es alta ($0{,}85$) y la primera fase es diez veces más barata que la segunda. El promedio de las 5 000 regresiones es $1\,048{,}7$ (el verdadero es $1\,049{,}3$): casi insesgado, y el intervalo del $95\,\%$ cubre al verdadero en el $94{,}5\,\%$ de las 5 000 repeticiones. Con la muestra de semilla 2026 la regresión da $1\,019{,}5\pm49{,}2$, y el intervalo contiene el verdadero.

## Subpoblaciones

Interesa a veces un subgrupo o **subpoblación** (*domain*): los hogares en apartamento, los de cinco personas o más. Si el grupo $D$ **se identifica en la primera fase** (el tipo de vivienda y el número de personas se miden ahí), el muestreo doble sigue valiendo dentro de $D$: de los $n'$ hogares de la primera fase, $n'_D$ caen en el grupo y de los $n$ de la segunda, $n_D$, y esos son los tamaños de muestra del grupo. Son **aleatorios**, como el tamaño de un grupo en el [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html): se condiciona en $(n'_D,n_D)$. Dados esos tamaños, la segunda muestra dentro del grupo es un aleatorio simple de la primera, y

$$
\bar y_{D,lrd}=\bar y_D+b_D\,(\bar x'_D-\bar x_D),\qquad
v=s_{d,D}^2\Big(\frac1{n_D}-\frac1{n'_D}\Big)+s_{y,D}^2\Big(\frac1{n'_D}-\frac1{N_D}\Big),\tag{8.8}
$$

con todo calculado solo con los hogares del grupo ($N_D$, si no se conoce, se estima con $Nn'_D/n'$ y el término $1/N_D$ casi no pesa). Si el grupo se define con algo que solo se mide en la segunda fase, no hay $\bar x'_D$ y solo queda $\bar y_D$ con su varianza usual.

Con la muestra de semilla 2026, los apartamentos son $n'_D=408$ de la primera fase y $n_D=80$ de la segunda (se esperaban $394$ y $79$): $N_D$ se estima en $4\,014$ (verdadero: $3\,873$). El gasto medio en apartamento, $1\,052{,}46$, se estima con la media simple del grupo en $937{,}25$ y con la regresión del grupo en $985{,}97$ (error estándar $32{,}97$, con $b_D=275{,}3$ pesos por persona): la primera fase **corrigió** casi $50$ pesos, aunque con $80$ hogares el intervalo sigue siendo ancho. Cuanto más chico el grupo, menos hogares tiene la segunda fase: para los hogares de cinco personas o más ($8{,}4\,\%$) caben unos $17$.

*Diagrama: **Un grupo dentro del muestreo doble.** De los 1 000 hogares de primera fase, 408 son apartamentos (los puntos azules); de los 200 de segunda fase, 80. El grupo tiene su propia regresión con esos 80 y su propio $\bar x'_D$ con los 408. Los tamaños $n'_D$ y $n_D$ son aleatorios y por eso se condiciona en ellos.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#08-diagrama-8))

*Diagrama: **¿Conviene el muestreo doble?** Se pregunta, en orden: si el total de la variable auxiliar ya se conoce en toda la población (entonces razón o regresión simples, cap. 4); si $c_1/c_2$ está bajo el umbral de [(8.7)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-gana), que ya lleva dentro a $\rho$; una revisión rápida de que $\rho$ no esté cerca de cero (con $\rho$ cerca de cero el umbral casi se anula y la respuesta anterior ya habría sido no); y recién entonces se calcula $n'$ y $n$ con [(8.6)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-nop).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#08-diagrama-9))

*Diagrama: **Dónde está el óptimo.** El error estándar de la regresión en dos fases contra la fracción del presupuesto que se gasta en la primera fase, con $C=6\,000$, $c_1=2$ y $c_2=20$: sube hasta unos $34$ si casi todo va a la segunda fase (queda casi sin primera fase aparte, como un aleatorio simple de unos $273$ hogares) y se dispara si casi todo va a la primera (muy pocas entrevistas; la figura se corta en $50$). El mínimo, $25{,}5$, está cerca de una tercera parte del presupuesto.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#08-diagrama-10))

> **Laboratorio interactivo: Con el mismo costo: simula con semilla fija y compara la varianza del estimador de regresión en muestreo doble con la de un aleatorio simple**
>
> Con $C=6\,000$ y los costos del capítulo, el deslizador fija cuántos hogares entran a la primera fase ($n'$) y el resto del presupuesto da el $n$ de la segunda. Un botón sortea 400 muestras de cada diseño con semilla (el doble y el aleatorio simple de $C/20=300$) y dibuja los dos histogramas del gasto medio con el verdadero en línea discontinua. La lectura compara las desviaciones observadas con las teóricas y da el cociente de varianzas. ¿Para qué $n'$ deja de ganar el doble? (El deslizador empieza en 300: con $n'\approx273$ la primera fase se acaba, $n'=n$, y el doble es un aleatorio simple.)
>
> Presupuesto C = 6 000, c₁ = 2 y c₂ = 20. El deslizador fija n′ y la 2ª fase usa el resto: n = (6 000 − 2 n′) / 20. El aleatorio simple entrevista 300 hogares con el mismo dinero. Con n′ ≈ 273 la primera fase se acaba (n′ = n) y el doble es un aleatorio simple de unos 273 hogares; el deslizador empieza en 300. Haz clic en la curva para elegir n′.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#08-lab-4

> **En la práctica.** **Dónde vive el muestreo doble.** Muchas encuestas lo usan sin llamarlo así: una primera fase corta y barata (listar y clasificar viviendas, un conteo en una cuadrícula de imágenes de satélite, una encuesta telefónica breve) y una segunda con el cuestionario completo en una submuestra elegida con lo que dijo la primera. Las auditorías sobre inventarios también (se cuentan muchos artículos y se verifican a fondo unos pocos), y la estimación de cobertura forestal, donde las fotos aéreas son la fase 1 y el trabajo de campo la fase 2. En software, `survey::twophase` de R declara un diseño de dos fases con sus ponderadores, y la **calibración** (*calibration*) que se verá en el [cap. 9](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html) es la misma regresión de este capítulo generalizada.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Con $S_y^2=324\,088$ y $S_d^2=90\,344$ (regresión), calcula el error estándar con $n'=2\,000$ y $n=100$. ¿Cuánto cuesta con $c_1=2$ y $c_2=20$, y cómo se compara con el de $n'=1\,000$ y $n=200$ ($25{,}5$)?

**Pista.** Usa [(8.4)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-var): $S_d^2(1/n-1/n')+S_y^2(1/n'-1/N)$ con $N=9\,838$.

**Solución.** $90\,344\,(0{,}01-0{,}0005)+324\,088\,(0{,}0005-0{,}0001016)=858{,}3+129{,}1=987{,}4$, error estándar $31{,}4$. El costo es $2\cdot2\,000+20\cdot100=6\,000$, el mismo. Es peor que $25{,}5$: con $n=100$ la segunda fase tiene muy pocas entrevistas.

**Ejercicio 8.2** ★☆☆. Con el ingreso como auxiliar del gasto ($\rho=0{,}6431$), $c_1=2$, $c_2=20$ y $C=6\,000$, calcula el umbral de [(8.7)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-gana) y si conviene. ¿Y con el número de personas?

**Pista.** El umbral es $\big((1-\sqrt{1-\rho^2})/\rho\big)^2$; compáralo con $c_1/c_2=0{,}1$.

**Solución.** Con $\rho=0{,}6431$, $\sqrt{1-\rho^2}=0{,}7657$ y el umbral es $\big(0{,}2343/0{,}6431\big)^2=0{,}133>0{,}1$: conviene, apenas ($n'=630$, $n=237$, error estándar $31{,}3$ contra $32{,}4$). Con las personas, el umbral $0{,}309$ da un margen amplio.

**Ejercicio 8.3** ★★☆. Demuestra con [(8.4)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-var) que si $n'=n$ el estimador es la media simple con varianza $S_y^2(1/n-1/N)$, y que si $n'=N$ coincide con la varianza del estimador de regresión del cap. 4.

**Pista.** Sustituye $n'$ y simplifica; con $n'=N$ el estimador usa la media poblacional $\bar X$.

**Solución.** Con $n'=n$ el primer término se anula y queda $S_y^2(1/n-1/N)$, la del aleatorio simple. Con $n'=N$ el segundo se anula y queda $S_d^2(1/n-1/N)=(1-f)S_y^2(1-\rho^2)/n$, la varianza aproximada del estimador de regresión del cap. 4 con $\bar X$ conocido.

**Ejercicio 8.4** ★★☆. Demuestra que $S_d^2(\text{razón})=S_d^2(\text{regresión})+(R-B)^2S_x^2$, y concluye que la regresión nunca pierde frente a la razón. Evalúa con los datos de Valle Claro.

**Pista.** Desarrolla $S_y^2-2RS_{xy}+R^2S_x^2$ y usa $S_{xy}=BS_x^2$.

**Solución.** $S_y^2-2RBS_x^2+R^2S_x^2=(S_y^2-B^2S_x^2)+(R^2-2RB+B^2)S_x^2$, es decir $S_d^2(\text{reg})+(R-B)^2S_x^2\ge S_d^2(\text{reg})$. Con $S_x^2=2{,}278$, $R=494{,}09$ y $B=320{,}31$: $(173{,}78)^2\cdot2{,}278=68\,798$ y $90\,344+68\,798=159\,142$, que son los $159\,141$ de la razón.

**Ejercicio 8.5** ★★☆. La correlación del internet con el número de personas es $0{,}0756$. ¿Por qué factor ahorra varianza el estimador de regresión en dos fases en el primer término de [(8.4)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-var)? ¿Convendría una primera fase para estimar la proporción con internet?

**Pista.** Con $B$ óptimo, $S_d^2=S_y^2(1-\rho^2)$.

**Solución.** El factor es $1-\rho^2=1-0{,}00572=0{,}9943$: el primer término baja $0{,}6\,\%$. Con el segundo término, que no cambia, el ahorro total es todavía menor, y la primera fase cuesta. No conviene: el $0{,}0335$ contra el $0{,}0336$ de la segunda fase sola lo confirma.

**Ejercicio 8.6** ★★★. Evalúa en Valle Claro la tasa óptima [(8.2)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-nu) de la estratificación por tamaño del hogar ($Q=201\,285$) y comprueba el valor mínimo de la varianza con la fórmula de la proposición.

**Pista.** $\nu_h=S_h\sqrt{c_1/(c_2Q)}$ y $\sum_hW_hS_h=340{,}4$. $V_{\min}=(\sqrt{c_1Q}+\sqrt{c_2}\sum W_hS_h)^2/C-S^2/N$.

**Solución.** $\sqrt{c_1/(c_2Q)}=\sqrt{0{,}1/201\,285}=7{,}05\times10^{-4}$, así que $\nu=(0{,}213;\,0{,}260;\,0{,}424)$. $\sqrt{2\cdot201\,285}=634{,}5$ y $\sqrt{20}\cdot340{,}4=1\,522{,}3$: $V_{\min}=2\,156{,}8^2/6\,000-324\,088/9\,838=775{,}3-32{,}9=742{,}4$, error estándar $27{,}2$.

**Ejercicio 8.7** ★★★. Demuestra la condición de [(8.7)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-gana) a partir de [(8.6)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-nop), y prueba que la ganancia máxima posible, con $c_1\to0$, es el factor $1-\rho^2$ sobre la varianza del aleatorio simple.

**Pista.** Compara $(\sqrt{c_2S_d^2}+\sqrt{c_1D})^2$ con $c_2S_y^2$ y usa $S_d^2=S_y^2(1-\rho^2)$, $D=\rho^2S_y^2$.

**Solución.** $\sqrt{c_2S_y^2(1-\rho^2)}+\sqrt{c_1\rho^2S_y^2}<\sqrt{c_2S_y^2}\iff\sqrt{1-\rho^2}+\rho\sqrt{c_1/c_2}<1$, que es [(8.7)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-gana). Con $c_1\to0$ la varianza óptima es $c_2S_d^2/C=(1-\rho^2)\,c_2S_y^2/C$: el factor $1-\rho^2$ de la varianza del aleatorio simple, el mismo que el del estimador de regresión con $\bar X$ conocido.

**Ejercicio 8.8** ★★★. Con NumPy y `default_rng(2026)`, simula 5 000 muestras dobles con $n'=1\,000$, $n=200$ y calcula la cobertura del intervalo de la regresión con [(8.5)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-vest). ¿Es del 95 %? Compara con el script de la práctica.

**Pista.** En cada muestra calcula $b$, los residuos, $v$ y mira si $|\bar y_{lrd}-\bar Y|\le t_{198}\sqrt v$.

**Solución.** La cobertura sale en $94{,}5\,\%$, cercana al 95 %: es lo que imprime el script de la práctica. El error estándar estimado medio ($25{,}4$) casi coincide con la desviación observada ($25{,}6$), que es la señal de que [(8.5)](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html#eq:mue08-vest) es una buena estimación de la varianza.

## Con la IA

### Prompt para la IA: Revisa mi plan de muestreo en dos fases

```
Te paso mi plan: la variable de interés y lo que cuesta medirla, la variable auxiliar de la primera fase y lo que cuesta, los tamaños $n'$ y $n$ que pensé, y una estimación de la correlación entre las dos. Revisa, en orden: si el muestreo doble conviene frente a un aleatorio simple con el mismo presupuesto (el umbral de $c_1/c_2$); los $n'$ y $n$ óptimos con la fórmula de Cauchy-Schwarz y qué tanto pierdo con los míos; si la fase 1 es una muestra aleatoria simple (si no, los ponderadores cambian) y cómo se escoge la fase 2; y cómo declararía el diseño en `survey::twophase`.
```

## La idea clave

Si medir la variable auxiliar es barato, conviene medirla en muchos y la cara en pocos. El estimador de regresión en dos fases $\bar y+b(\bar x'-\bar x)$ tiene varianza de **dos términos**, $S_d^2(1/n-1/n')+S_y^2(1/n'-1/N)$, con $S_d^2=S_y^2(1-\rho^2)$; el reparto óptimo del presupuesto sale de Cauchy-Schwarz y el doble le gana al aleatorio simple del mismo costo solo si $c_1/c_2<\big((1-\sqrt{1-\rho^2})/\rho\big)^2$. En Valle Claro, con 6 000 pesos, $n'=1\,000$ visitas cortas y $n=200$ entrevistas de gasto dan un error estándar de 25,5 contra 32,4 del aleatorio simple de 300; con una auxiliar que no explica nada (el tipo de vivienda, o el internet con las personas) no se gana nada.

## Pruébate

### Pruébate

- **¿En qué se diferencian las fases de las etapas?**
  Respuesta: En las fases las unidades son las mismas y la segunda muestra es un subconjunto de la primera; en las etapas, la segunda muestra elige unidades de otra clase dentro de las de la primera.
- **¿Cuáles son los dos términos de la varianza del estimador de regresión en dos fases?**
  Respuesta: $S_d^2(1/n-1/n')$, lo que $x$ no explica medido en la segunda fase, y $S_y^2(1/n'-1/N)$, la varianza de la media de la primera fase.
- **¿Por qué la regresión nunca pierde frente a la razón?**
  Respuesta: Porque $S_d^2$ de la razón es $S_d^2$ de la regresión más $(R-B)^2S_x^2\ge0$.
- **¿Cuándo no conviene una primera fase aparte?**
  Respuesta: Cuando $c_1/c_2\ge\big((1-\sqrt{1-\rho^2})/\rho\big)^2$: si la auxiliar no es mucho más barata o no está muy correlacionada.
- **¿Para qué sirve la primera fase al estratificar?**
  Respuesta: Para estimar los pesos $W_h$ que no se conocen y para decidir a quién entrevistar: se entrevista más a los estratos más variables.
- **¿Por qué los tamaños de un grupo son aleatorios?**
  Respuesta: Porque el grupo se identifica en la muestra y no se sabe de antemano cuántos de sus hogares caerán en ella; se condiciona en $n'_D$ y $n_D$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se estima la varianza cuando la primera fase no es un aleatorio simple sino un diseño con probabilidades desiguales, y qué hace `survey::twophase`?
   Pista: busca «two-phase design variance Särndal Swensson».
2. ¿Qué pasa con el sesgo del estimador de regresión cuando $b$ se estima, y cuánto pesa con $n$ chico?
   Pista: busca «regression estimator bias second order double sampling».
3. ¿Cómo se usa el muestreo doble para la no respuesta, con una submuestra de los que no contestaron?
   Pista: busca «Hansen Hurwitz double sampling nonresponse subsampling».
4. ¿Cómo se estiman los pesos óptimos con varias variables auxiliares (regresión múltiple en dos fases)?
   Pista: busca «two-phase regression estimator multiple auxiliary variables weights».
5. ¿Cómo se eligen $n'$ y $n$ cuando hay varias variables de interés a la vez y cada una pide un reparto distinto?
   Pista: busca «multivariate allocation survey multiple variables of interest».

## Para saber más

### Para saber más

- [twophase en el paquete survey](https://r-survey.r-forge.r-project.org/survey/html/twophase.html) · cómo declarar un diseño de dos fases en R, en inglés
- [Paquete survey de R](https://r-survey.r-forge.r-project.org/survey/) · la documentación de Thomas Lumley con los diseños complejos, en inglés
- [Stratified sampling](https://en.wikipedia.org/wiki/Stratified_sampling) · estratificación y asignaciones, en inglés
- [Neyman allocation](https://en.wikipedia.org/wiki/Neyman_allocation) · la asignación que usa las desviaciones de los estratos, en inglés
- [Desigualdad de Cauchy-Schwarz](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Schwarz_inequality) · la desigualdad que da el reparto óptimo, en inglés
- [Jerzy Neyman](https://en.wikipedia.org/wiki/Jerzy_Neyman) · el estadístico que propuso el muestreo doble en 1938, en inglés
- [Survey sampling](https://en.wikipedia.org/wiki/Survey_sampling) · panorama de los diseños de encuestas, en inglés
