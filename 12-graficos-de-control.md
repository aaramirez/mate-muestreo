---
titulo: "Teoría del gráfico de control"
curso: "Muestreo y control de calidad"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Teoría del gráfico de control

*La llenadora de una embotelladora está centrada en 500 ml y, a mitad de la mañana, una boquilla recién cambiada la corre 1,5 ml. El operador toma cinco botellas cada media hora y mira una media: 501,2; 500,4; 502,6. ¿Cuándo hay que parar la línea? Si se detiene por cada media un poco alta, se pierde producción; si no se detiene nunca, se llenan miles de botellas fuera de medida. Este capítulo muestra que un gráfico de control (*control chart*) es una prueba de hipótesis que se repite, con los límites a tres sigmas que fijan una falsa alarma cada 370 subgrupos (*rational subgroups*, cada uno de cinco botellas); deriva los límites del gráfico de medias y rangos con las constantes $A_2$, $D_3$ y $D_4$, los de los gráficos por atributos $p$, $np$, $c$ y $u$, calcula la longitud media de corrida por la geometría de la distribución del primer aviso, y llega a los gráficos CUSUM (*cumulative sum*, suma acumulada) y EWMA (*exponentially weighted moving average*, media móvil con pesos exponenciales), que detectan en 8 subgrupos un corrimiento de media sigma que el de Shewhart tarda 33 en notar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 11](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html) separó la variación común de la asignable; aquí se construye la herramienta que las distingue en el tiempo. Se usan la normal, la binomial y la Poisson de [Probabilidad](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html), la prueba de hipótesis de [Inferencia](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html) (tamaño y potencia de una prueba) y la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html) para la práctica. El [cap. 13](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html) y el [cap. 14](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html) usan estos mismos modelos para decidir sobre lotes.

**Observación 12.1** (La embotelladora). La misma embotelladora ficticia del [cap. 11](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html): botellas de 500 ml con tolerancia $500\pm5$ y una llenadora cuya dispersión propia es $\sigma=1{,}5$ ml. Cada 30 minutos se toma un subgrupo de $n=5$ botellas consecutivas y se anota su media $\bar X$ y su rango $R$ (el mayor menos el menor). Con la llenadora bien centrada ($\mu_0=500$), la media de un subgrupo tiene desviación $\sigma/\sqrt n=1{,}5/\sqrt5=0{,}671$. Para la fase I se usan 25 subgrupos simulados con `default_rng(2026).normal(500, 1.5, (25, 5))`, a los que se suman 3 ml en los subgrupos 10 y 18 (el cambio de boquilla). Los números son inventados.

## La idea de Shewhart: contraste de hipótesis repetido

> **Imagínalo así.** Un detector de humo que suena cada vez que alguien tuesta pan se apaga a los dos días; uno que no suena con una cocina en llamas no sirve. El gráfico de control es un detector con la sensibilidad fijada de antemano: se decide cuántas falsas alarmas se aguantan, y se acepta lo que eso cuesta en rapidez.

La idea de Walter Shewhart (Bell Telephone, 1924) es sencilla: si el proceso solo tiene causas comunes, cada media de subgrupo es un dato de una distribución conocida, y un valor muy improbable bajo esa distribución es una **señal** de que algo cambió. Cada punto del gráfico es una **prueba de hipótesis** (*hypothesis test*): $H_0$, el proceso sigue centrado en $\mu_0$ con dispersión $\sigma$, contra $H_1$, la media se movió. Los **límites de control** (*control limits*) son la frontera de la región de rechazo: el **límite de control inferior** (*lower control limit*, LCI) y el **superior** (*upper control limit*, LCS); la **línea central** (*center line*, LC) es $\mu_0$, y la prueba se **repite** en cada subgrupo. Un punto fuera de los límites es un rechazo de $H_0$.

Eso trae las dos probabilidades de toda prueba, ahora repetidas: el **error de tipo I**, $\alpha$, es la probabilidad de una **falsa alarma** (*false alarm*: señal sin cambio), y la **potencia**, $1-\beta$, la probabilidad de detectar un cambio de un tamaño dado en un subgrupo. Los límites fijan $\alpha$ de antemano; la potencia depende del tamaño del cambio y del tamaño $n$ del subgrupo.

*Diagrama: **El ciclo del gráfico de control.** Se toma un subgrupo ($n=5$, cada 30 minutos), se calculan $\bar X$ y $R$, se grafican contra los límites y se pregunta si hay señal (un punto fuera o un patrón). Si no, el proceso se deja como está y se sigue muestreando; si sí, se busca la causa asignable, se corrige y se registra lo hallado. Es el ciclo de Deming (planificar, hacer, verificar y actuar), y su regla clave: con el proceso bajo control, ajustarlo por un punto cualquiera lo empeora.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#12-diagrama-1))

*Diagrama: **El contraste de hipótesis detrás de un punto.** Dos campanas de $\bar X$ (media de cinco): la del proceso en control, centrada en 500 con límites 497,99 y 502,01, y la de un proceso corrido una sigma de botella (1,5 ml). Las colas de la primera fuera de los límites son la falsa alarma ($\alpha=0{,}0027$, 0,00135 por cola); la parte de la segunda que cae fuera es la potencia, 0,2225 por subgrupo.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#12-diagrama-2))

> **Laboratorio interactivo: La línea de llenado en vivo: introduce un desajuste y cuenta cuántos subgrupos tarda el gráfico de medias en avisar**
>
> El laboratorio corre la llenadora de la embotelladora subgrupo a subgrupo (semilla 2026, $n=5$, límites a tres sigmas: 497,99 y 502,01). Con «Arrancar» empieza a graficar; con «Introducir el desajuste ahora» la media se corre en la cantidad del deslizador (de 0 a 3 ml) y el gráfico se detiene cuando avisa. Antes de correr, predice: con un desajuste de 1,5 ml (una sigma), ¿cuántos subgrupos hasta el aviso? «Repetir 500 veces» hace el experimento 500 veces y dibuja el histograma de la longitud de corrida sobre la distribución geométrica teórica. ¿Por qué la corrida más probable es la de un solo subgrupo, aunque el promedio sea 4,5? El laboratorio usa su propio generador (`mulberry32`) y da otras cifras que el texto con NumPy: lo que se repite es el patrón.
>
> La llenadora está centrada en 500 ml con σ = 1,5 y se toma un subgrupo de cinco botellas cada 30 minutos: los límites son 500 ± 3 · 1,5/√5 = 497,99 y 502,01. «Arrancar» corre el proceso subgrupo a subgrupo; «Introducir el desajuste ahora» mueve la media desde el siguiente subgrupo en la cantidad del deslizador, y el gráfico se detiene cuando avisa. Predice antes: ¿cuántos subgrupos tardará con 1,5 ml (una sigma)? «Repetir 500 veces» hace el experimento completo con la semilla y compara con la geométrica de parámetro p, la probabilidad de que un solo subgrupo caiga fuera.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#12-lab-1

**El patrón de este capítulo:** un gráfico de control es una prueba de hipótesis que se repite: los límites fijan la tasa de falsas alarmas. Todo lo demás (el ancho de los límites, el tamaño del subgrupo, las reglas extra, CUSUM y EWMA) es una forma de mover la potencia sin dejar de controlar esa tasa.

## Determinación de los límites: tres sigmas

Cuando se conocen la media $\mu_0$ y la desviación $\sigma$ del proceso, la media de un subgrupo de $n$ botellas es normal con media $\mu_0$ y desviación $\sigma/\sqrt n$. Los límites de Shewhart se ponen a $k=3$ errores estándar de la línea central:

$$
\mathrm{LCI}=\mu_0-3\frac{\sigma}{\sqrt n},\qquad \mathrm{LC}=\mu_0,\qquad \mathrm{LCS}=\mu_0+3\frac{\sigma}{\sqrt n}.\tag{12.1}
$$

**Teorema 12.2** (tres sigmas como contraste de hipótesis). Sea $\bar X\sim N(\mu_0,\sigma^2/n)$ cuando el proceso está en control, y sea $\mu_1=\mu_0+\delta\sigma$ la media después de un corrimiento de $\delta$ sigmas de una unidad (no del subgrupo). El punto sale de los límites [(12.1)](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#eq:mue12-limites) con probabilidad

$$
p(\delta)=\Phi(-3+\delta\sqrt n)+\Phi(-3-\delta\sqrt n),\tag{12.2}
$$

donde $\Phi$ es la función de distribución normal estándar. En particular, $p(0)=2\Phi(-3)=0{,}0027$ es la falsa alarma.

**Demostración · [Teorema 12.2](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#mue12-tres-sigmas).** $\bar X$ sale de los límites si $Z=(\bar X-\mu_0)\sqrt n/\sigma$ cae fuera de $[-3,3]$. Si la media es $\mu_1=\mu_0+\delta\sigma$, entonces $Z$ es normal con media $\delta\sqrt n$ y varianza 1, es decir, $Z=\delta\sqrt n+W$ con $W\sim N(0,1)$. Por lo tanto $P(Z>3)=P(W>3-\delta\sqrt n)=\Phi(-3+\delta\sqrt n)$ y $P(Z<-3)=P(W<-3-\delta\sqrt n)=\Phi(-3-\delta\sqrt n)$. Con $\delta=0$, cada cola vale $\Phi(-3)=0{,}00135$. $\blacksquare$

∎

Con $n=5$ y $\delta=1$ (el corrimiento de una sigma, 1,5 ml), $\delta\sqrt n=2{,}236$ y $p=\Phi(-0{,}764)+\Phi(-5{,}236)=0{,}2224+0{,}0000=0{,}2225$: casi uno de cada cuatro subgrupos lo detecta. Con $\delta=0{,}5$, $p=\Phi(-1{,}882)=0{,}030$: un solo subgrupo casi nunca avisa de un corrimiento de media sigma.

¿Por qué tres? Es una convención de Shewhart, no un teorema: los límites a tres sigmas dan una falsa alarma ($0{,}27\,\%$) lo bastante rara para investigar cada alarma y lo bastante probable para detectar corrimientos de una sigma o más en pocos subgrupos. La normalidad solo es exacta si las botellas lo son; para medias de subgrupos de 4 o 5 el teorema central del límite (que está en [Probabilidad, cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html)) hace que la aproximación sea buena incluso con datos algo asimétricos.

Con parámetros conocidos de la llenadora ($\mu_0=500$, $\sigma=1{,}5$, $n=5$), los límites son $500\pm3\cdot0{,}671=500\pm2{,}012$: **497,988 y 502,012**.

## Gráficos X̄ y R, X̄ y S

En la práctica $\mu_0$ y $\sigma$ no se conocen y hay que estimarlos con los datos de $m$ subgrupos de tamaño $n$. La media de las medias, $\bar{\bar X}$, estima $\mu_0$. Para $\sigma$ se usan los rangos: el **rango** de un subgrupo, $R=X_{(n)}-X_{(1)}$, es fácil de calcular a mano. Sea $W=R/\sigma$ el rango de $n$ normales estándar; es una variable cuya distribución solo depende de $n$, y sus dos primeros momentos se tabulan:

$$
d_2(n)=E(W),\qquad d_3(n)=\sqrt{\operatorname{Var}(W)}.\tag{12.3}
$$

Para $n=5$: $d_2=2{,}326$ y $d_3=0{,}864$ (se enuncian, su cálculo con la distribución del rango se hace por integración numérica). Como $R=\sigma W$, resulta $E(R)=d_2\sigma$ y $\operatorname{SD}(R)=d_3\sigma$, de donde $\hat\sigma=\bar R/d_2$ es un estimador **insesgado** de $\sigma$: la media de los rangos de los $m$ subgrupos estima $d_2\sigma$.

**Teorema 12.3** (los límites del gráfico de medias y rangos). Con $\bar R$ la media de los $m$ rangos y $\hat\sigma=\bar R/d_2$, los límites a tres sigmas del gráfico $\bar X$ y del gráfico $R$ son

$$
\bar{\bar X}\pm A_2\bar R,\quad A_2=\frac{3}{d_2\sqrt n};\qquad
\mathrm{LCS}_R=D_4\bar R,\ \ \mathrm{LCI}_R=D_3\bar R,\quad D_4=1+\frac{3d_3}{d_2},\ \ D_3=\max\Big(0,\,1-\frac{3d_3}{d_2}\Big).\tag{12.4}
$$

**Demostración · [Teorema 12.3](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#mue12-constantes).** Para $\bar X$: el límite es $\bar{\bar X}\pm3\hat\sigma/\sqrt n=\bar{\bar X}\pm3\bar R/(d_2\sqrt n)$, que define $A_2$. Para $R$: bajo control, $E(R)=d_2\sigma$ y $\operatorname{SD}(R)=d_3\sigma$, así que los límites a tres sigmas son $d_2\sigma\pm3d_3\sigma$. Se sustituye $\sigma$ por $\bar R/d_2$: $d_2\sigma$ pasa a ser $\bar R$ y $3d_3\sigma$ pasa a ser $3d_3\bar R/d_2$, de modo que $\mathrm{LCS}_R=\bar R(1+3d_3/d_2)=D_4\bar R$ y $\mathrm{LCI}_R=\bar R(1-3d_3/d_2)$. Un rango no puede ser negativo, así que si esa cota inferior sale negativa se toma 0 ($D_3=0$). $\blacksquare$

∎

Para $n=5$: $A_2=3/(2{,}326\cdot\sqrt5)=0{,}577$; $3d_3/d_2=3\cdot0{,}864/2{,}326=1{,}114$, de donde $D_4=2{,}114$ y $D_3=\max(0,-0{,}114)=0$. Las demás constantes más usadas:

| $n$ | $A_2$ | $D_3$ | $D_4$ | $d_2$ |
|---|---|---|---|---|
| 2 | 1,880 | 0 | 3,267 | 1,128 |
| 3 | 1,023 | 0 | 2,575 | 1,693 |
| 4 | 0,729 | 0 | 2,282 | 2,059 |
| 5 | 0,577 | 0 | 2,114 | 2,326 |
| 6 | 0,483 | 0 | 2,004 | 2,534 |
| 8 | 0,373 | 0,136 | 1,864 | 2,847 |
| 10 | 0,308 | 0,223 | 1,777 | 3,078 |

El gráfico $R$ se lee **primero**: si la dispersión no es estable, el gráfico de medias no tiene sentido, porque sus límites dependen de $\bar R$. Para subgrupos de más de 10 conviene el **gráfico $\bar X$-$S$**, con la desviación muestral $S$ de cada subgrupo: como $E(S)=c_4\sigma$, con $c_4(5)=0{,}940$, los límites son $\bar{\bar X}\pm A_3\bar S$ con $A_3=3/(c_4\sqrt n)$, y $B_3\bar S$ y $B_4\bar S$ para $S$ con $B_{3,4}=1\mp3\sqrt{1-c_4^2}/c_4$ (con 0 si da negativo). Para $n=5$: $A_3=1{,}427$, $B_3=0$ y $B_4=2{,}089$.

*Diagrama: **Gráficos $\bar X$ y $R$ de la fase I.** Los 25 subgrupos de la embotelladora con los límites de prueba (498,415 y 502,249 para las medias, y 7,024 para los rangos). Tres medias salen: la 10 (505,34), la 13 (498,41) y la 18 (502,32). El gráfico $R$ no tiene ningún punto fuera (el mayor es 5,99): la dispersión es estable y lo que cambió fue la media. Las etiquetas dicen qué se encontró al investigar.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#12-diagrama-3))

## Gráficos por atributos: p, np, c, u

Cuando lo que se registra es el **recuento** de algo (botellas rechazadas, burbujas en una etiqueta) y no una medida, se usan gráficos **por atributos** (*attributes control charts*). Hay cuatro, según qué se cuente y si el tamaño de la muestra es constante.

- **Unidades defectuosas.** Cada botella cumple o no, con probabilidad $p$ de no cumplir: el número de rechazadas en una muestra de $n$ es binomial. El **gráfico $np$** grafica el recuento con $n$ constante; el **gráfico $p$** grafica la fracción $\hat p=X/n$, y sirve aunque $n$ cambie de un día a otro.
- **Defectos por unidad.** Una botella puede tener varios defectos (burbujas, arrugas de la etiqueta): el número por lote o por unidad de área es Poisson. El **gráfico $c$** grafica el recuento con un área fija; el **gráfico $u$**, defectos por unidad, con áreas distintas.

**Teorema 12.4** (los límites de los gráficos p y c). Si $X\sim\mathrm{Bin}(n,p)$ y $\hat p=X/n$, entonces $E(\hat p)=p$ y $\operatorname{Var}(\hat p)=p(1-p)/n$, y los límites a tres sigmas del gráfico $p$ son

$$
\bar p\pm3\sqrt{\frac{\bar p(1-\bar p)}{n_i}},\tag{12.5}
$$

con $\bar p$ la fracción defectuosa media de los datos (para $np$: $n\bar p\pm3\sqrt{n\bar p(1-\bar p)}$). Si $C\sim\mathrm{Poisson}(c)$, entonces $E(C)=\operatorname{Var}(C)=c$ y los límites del gráfico $c$ son

$$
\bar c\pm3\sqrt{\bar c},\tag{12.6}
$$

y los del gráfico $u$, $\bar u\pm3\sqrt{\bar u/n_i}$. Un límite inferior negativo se reemplaza por 0.

**Demostración · [Teorema 12.4](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#mue12-atributos).** $X$ es suma de $n$ ensayos de Bernoulli independientes, cada uno con varianza $p(1-p)$, así que $\operatorname{Var}(X)=np(1-p)$ y $\operatorname{Var}(X/n)=p(1-p)/n$. Para una Poisson, $\sum_k k\,e^{-c}c^k/k!=c$ y $\sum_kk(k-1)e^{-c}c^k/k!=c^2$, de donde $\operatorname{Var}(C)=c^2+c-c^2=c$. Como los límites de Shewhart son «centro $\pm3$ desviaciones», se reemplazan la media y la desviación por esas expresiones, con el parámetro desconocido estimado por $\bar p$ o $\bar c$. Para $u=C/n_i$ (con $C\sim\mathrm{Poisson}(n_iu)$) se tiene $\operatorname{Var}(u)=u/n_i$. $\blacksquare$

∎

**Cuándo es buena la aproximación a tres sigmas.** Los límites suponen que la distribución es casi normal. Con $\bar p=0{,}03$ y $n=400$, el límite superior es $0{,}03+3\sqrt{0{,}03\cdot0{,}97/400}=0{,}03+0{,}0256=0{,}0556$; la cola superior exacta con la binomial es $0{,}00261$, casi el doble de los $0{,}00135$ de la normal, y la inferior es $0{,}00007$: la binomial es asimétrica y la normal subestima la cola derecha. Con $c=6$, el límite inferior $6-3\sqrt6=-1{,}35$ es negativo y se deja en 0, y el superior es $13{,}35$: $P(C>13)=0{,}00363$. Cuando la media de recuentos es menor que 5, la aproximación se vuelve mala y se usan límites de probabilidad exactos.

**Tamaño variable.** Si cada día se inspecciona un número distinto de botellas, la fracción defectuosa de un día de 150 botellas es mucho más ruidosa que la de uno de 450, y por eso sus límites son más anchos: con $\bar p=0{,}03$ son $\pm0{,}0256$ con 400 botellas, $\pm0{,}0362$ con 200 y $\pm0{,}0418$ con 150. Se pueden usar límites variables (uno por punto) o los del tamaño medio $\bar n$ (si los tamaños no se apartan más de 25 % de la media), que son constantes pero dejan fuera de lugar los días muy chicos o muy grandes.

*Diagrama: **Cuál gráfico por atributos.** Primero, qué se cuenta: unidades defectuosas (la botella cumple o no, binomial) o defectos por unidad (varios por botella, Poisson). Después, si el tamaño es constante: $np$ (límites $n\bar p\pm3\sqrt{n\bar p(1-\bar p)}$) o $p$ ($\bar p\pm3\sqrt{\bar p(1-\bar p)/n_i}$); $c$ ($\bar c\pm3\sqrt{\bar c}$) o $u$ ($\bar u\pm3\sqrt{\bar u/n_i}$). Un límite inferior negativo se deja en 0.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#12-diagrama-7))

*Diagrama: **Un gráfico $p$ de tamaño variable.** Fracción de botellas rechazadas en 25 días de la embotelladora, con $\bar p=0{,}03$ y entre 150 y 450 botellas inspeccionadas por día (semilla 2026 de NumPy). Los límites cambian de un día a otro con $n_i$; abajo, las botellas inspeccionadas de cada día.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#12-diagrama-8))

> **Laboratorio interactivo: Gráfico p con tamaño de muestra variable: límites propios de cada día o los del tamaño medio**
>
> El laboratorio simula 25 días de inspección de la embotelladora, con entre 150 y $n$ máximo botellas por día, fracción defectuosa $p_0$ hasta el día 18 y $p_1$ desde el 19 (todo con la semilla 2026). Dibuja el gráfico $p$ con límites propios de cada día o con el tamaño medio, y las botellas de cada día. «Repetir 200 veces sin cambio» deja $p_1=p_0$ y cuenta las falsas alarmas por punto con cada tipo de límite, y en los días con menos y con más botellas que el promedio. ¿En cuál de los dos grupos de días se concentran las falsas alarmas de los límites constantes? ¿Qué pasa con la tasa de 0,27 % si $p_0$ es 0,01?
>
> Cada día se inspeccionan entre 150 y n máx botellas y se anota qué fracción se rechaza; el proceso tiene fracción p₀ hasta el día 18 y p₁ desde el 19. Los límites exactos del gráfico p son p₀ ± 3√(p₀(1−p₀)/nᵢ): un día con pocas botellas tiene límites anchos y uno con muchas, angostos. Si se usan límites constantes con el n medio, los días chicos tienen límites demasiado angostos (falsas alarmas) y los grandes demasiado anchos (avisos que no llegan). «Repetir 200 veces» deja p₁ = p₀ y cuenta las falsas alarmas por punto de cada tipo de límite.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#12-lab-5

## Fase I y fase II

Los límites de un gráfico no caen del cielo: se calculan con datos. Montgomery distingue dos fases, con objetivos opuestos:

- **Fase I** (*phase I*, análisis retrospectivo): se juntan $m$ subgrupos (de 20 a 25, y mejor 100 observaciones o más) del proceso tal como está y se calculan **límites de prueba**. Se grafican *los mismos datos* contra esos límites; los puntos fuera se investigan: si tienen causa asignable, se corrige y se **excluyen** y se recalcula; si no tienen causa, se **quedan**. Se repite hasta que no salgan puntos o los que salgan no tengan causa. El objetivo es entender y estabilizar el proceso y obtener límites representativos.
- **Fase II** (*phase II*, monitoreo): con los límites ya fijados, cada subgrupo nuevo se compara con ellos. El objetivo es detectar rápido un cambio, y aquí vale la longitud media de corrida de la sección siguiente.

En la embotelladora, la fase I con los 25 subgrupos da $\bar{\bar X}=500{,}332$ y $\bar R=3{,}322$; los límites de prueba son $500{,}332\pm0{,}577\cdot3{,}322=498{,}415$ a $502{,}249$ y $\mathrm{LCS}_R=2{,}114\cdot3{,}322=7{,}024$. Salen tres puntos: el 10 (505,34), el 13 (498,41) y el 18 (502,32). Se investiga cada uno: el 10 y el 18 coinciden con un **cambio de boquilla**, una causa asignable que se corrigió; el 13 no tiene ninguna causa que se encuentre. Se excluyen el 10 y el 18, y el 13 **se queda**: con 25 puntos y una falsa alarma de 0,27 % por punto, uno de cada 15 estudios de fase I tiene un punto fuera sin causa. Con 23 subgrupos, $\bar{\bar X}=500{,}028$, $\bar R=3{,}228$, los límites son **498,165 a 501,891**, $\mathrm{LCS}_R=6{,}824$ y $\hat\sigma=3{,}228/2{,}326=1{,}388$ (la verdadera es 1,5: con tan pocos datos, $\hat\sigma$ varía). Ningún punto sale. Esos son los límites de la fase II.

La regla de oro: **no se borra un punto sin causa**. Si se quitara también el 13 (por «prolijidad»), los límites quedarían en 498,175 y 502,028 con $\bar R=3{,}339$ (22 subgrupos) y el proceso se vería «más estable» solo porque se le escondió una variación que sí es suya. Además, los límites estimados tienen su propio error, y por eso se recomienda revisarlos cuando se acumulan más datos estables.

*Diagrama: **La fase I con números.** Se juntan 25 subgrupos y se calculan límites de prueba ($500{,}332\pm0{,}577\cdot3{,}322$, o sea 498,415 a 502,249; $\mathrm{LCS}_R=7{,}024$). Salen el 10, el 13 y el 18: se investigan. El 10 y el 18 tienen causa (cambio de boquilla) y se quitan; el 13 no tiene y se queda. Se recalcula con 23 subgrupos: 500,028, $\bar R=3{,}228$, límites 498,165 a 501,891 para la fase II, con $\hat\sigma=1{,}388$. Ningún punto fuera.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#12-diagrama-4))

> **Laboratorio interactivo: Fase I paso a paso: quita puntos, recalcula los límites y decide cuáles tienen causa**
>
> El laboratorio trae los 25 subgrupos de la fase I. Pulsa un número para excluir ese subgrupo del cálculo de los límites (queda hueco en el gráfico) y mira cómo cambian $\bar{\bar X}$, $\bar R$, los límites y $\hat\sigma$. «Investigar las causas» revela qué se encontró en cada punto fuera. Hay tres botones de atajo: quitar solo los que tienen causa (10 y 18), quitar los que salen y repetir hasta que ninguno salga, y volver a los 25. ¿Qué pasa con los límites si iteras? ¿Cuántos subgrupos quedan? ¿Qué hubieras decidido sin la investigación?
>
> Los 25 subgrupos de cinco botellas de la fase I (semilla 2026, media 500, σ = 1,5, con +3 ml en los subgrupos 10 y 18 por un cambio de boquilla). Los límites son X̄̄ ± A₂R̄ con A₂ = 0,577 y, para R, LCS = D₄R̄ con D₄ = 2,114. Pulsa un subgrupo para quitarlo del cálculo (queda hueco, pero se sigue dibujando) y mira cómo cambian los límites. «Investigar las causas» dice qué se encontró en cada punto fuera: el 13 no tiene ninguna causa. ¿Qué pasa si lo quitas igual?
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#12-lab-4

## Longitud media de corrida y reglas de sensibilización

La **longitud de corrida** (*run length*) $N$ es el número de subgrupos hasta el primer punto fuera. Si en cada subgrupo la probabilidad de salir es $p$ y los subgrupos son independientes, la corrida es geométrica, y su media es la **longitud media de corrida** (*average run length*, ARL): el número de subgrupos que se esperan hasta una señal.

**Teorema 12.5** (la longitud media de corrida es 1/p). Si en cada subgrupo la probabilidad de señal es $p\in(0,1]$, independientemente de los demás, la longitud de corrida $N$ tiene $P(N=k)=(1-p)^{k-1}p$ para $k=1,2,\dots$, y

$$
\mathrm{ARL}=E(N)=\frac1p,\qquad \operatorname{Var}(N)=\frac{1-p}{p^2}.\tag{12.7}
$$

**Demostración · [Teorema 12.5](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#mue12-arl).** $N=k$ exige $k-1$ subgrupos sin señal (cada uno con probabilidad $1-p$) y señal en el $k$-ésimo, lo que da $P(N=k)=(1-p)^{k-1}p$. Como $N$ toma valores enteros positivos, $E(N)=\sum_{k\ge1}P(N\ge k)$ y $P(N\ge k)=(1-p)^{k-1}$, de modo que $E(N)=\sum_{k\ge1}(1-p)^{k-1}=\dfrac1{1-(1-p)}=\dfrac1p$ por la serie geométrica. Para la varianza, $E[N(N-1)]=\sum_{k\ge2}k(k-1)(1-p)^{k-1}p=p(1-p)\cdot\dfrac{2}{p^3}=\dfrac{2(1-p)}{p^2}$, con $\sum_{k\ge2}k(k-1)q^{k-2}=2/(1-q)^3$ para $q=1-p$. Entonces $\operatorname{Var}(N)=E[N(N-1)]+E(N)-E(N)^2=\dfrac{2(1-p)}{p^2}+\dfrac1p-\dfrac1{p^2}=\dfrac{1-p}{p^2}$. $\blacksquare$

∎

Con el proceso en control, $p=\alpha=0{,}0027$ y $\mathrm{ARL}_0=1/0{,}0027=370{,}4$: una falsa alarma cada 370 subgrupos, es decir, cada $370{,}4/2=185$ horas o **cada 7,7 días** con subgrupos cada media hora. La desviación de esa corrida es $\sqrt{1-p}/p=369{,}9$ (casi igual a la media: la corrida es muy dispersa) y su **mediana** es $\lceil\ln(0{,}5)/\ln(1-p)\rceil=257$: la mitad de las veces la falsa alarma llega antes del subgrupo 257, y una de cada diez antes del 39. Con el proceso corrido, $p$ es la potencia [(12.2)](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#eq:mue12-potencia) y $\mathrm{ARL}_1=1/p(\delta)$:

| corrimiento | $p$ por subgrupo | $\mathrm{ARL}_1$ (subgrupos) | horas |
|---|---|---|---|
| $0$ (en control) | 0,0027 | 370,4 | 185 |
| $0{,}5\sigma$ | 0,030 | 33,4 | 16,7 |
| $1\sigma$ | 0,2225 | 4,50 | 2,2 |
| $1{,}5\sigma$ | 0,638 | 1,57 | 0,8 |
| $2\sigma$ | 0,930 | 1,08 | 0,5 |

El gráfico de Shewhart con $n=5$ detecta rápido corrimientos de una sigma o más, y casi no ve los de media sigma: tarda en promedio 33 subgrupos, 17 horas. Ensanchar los límites no mejora las dos cosas a la vez: con $k=2$ sigmas el $\mathrm{ARL}_0$ baja a 22,0; con $k=2{,}5$, a 80,5; con $k=3{,}5$ sube a 2 149. **El ancho de los límites cambia el $\mathrm{ARL}_0$ y el $\mathrm{ARL}_1$ en la misma dirección**: lo que se gana en falsas alarmas se paga en rapidez.

> **Laboratorio interactivo: El ancho de los límites y la longitud media de corrida**
>
> El laboratorio muestra las campanas de $\bar X$ del proceso en control y del proceso corrido, con los límites a $k$ sigmas y las dos colas sombreadas (falsa alarma en naranja, aviso en verde), y la curva del ARL (en escala logarítmica) contra el corrimiento, para el $k$ elegido y para $k=3$ como referencia. Con $k$ entre 1,5 y 4 y el corrimiento entre 0 y 2,5 sigmas, lees $\alpha$, el $\mathrm{ARL}_0$ y el $\mathrm{ARL}_1$ exactos. «Simular 500 corridas» (semilla 2026) mide los dos. ¿Qué $k$ da un $\mathrm{ARL}_0$ de unos 100 subgrupos? ¿Y cuánto cuesta en el $\mathrm{ARL}_1$ de un corrimiento de una sigma? ¿Existe algún $k$ que mejore las dos cosas a la vez?
>
> El gráfico X̄ de subgrupos de cinco: con límites a k sigmas del error estándar, cada punto en control tiene probabilidad α = 2Φ(−k) de falsa alarma y la longitud media de corrida es 1/α. Si la media se corre δ sigmas de una botella, el error estándar la ve corrida δ√5 y el aviso por subgrupo tiene probabilidad p = Φ(−k + δ√5) + Φ(−k − δ√5). Ensanchar los límites reduce las falsas alarmas y retrasa el aviso: no hay límites que mejoren las dos cosas. «Simular» corre 500 series para medir las dos longitudes de corrida con la semilla.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#12-lab-2

**Reglas de sensibilización.** Un punto fuera de los límites no es la única señal posible: una sucesión de puntos del mismo lado de la línea central, aunque todos estén dentro de los límites, también es improbable. Las **reglas de Western Electric** (*Western Electric rules*, 1956, difundidas después por Nelson) dividen el gráfico en zonas de una sigma (A, B y C, a cada lado) y señalan:

1. un punto fuera de $\pm3\sigma$;
2. 2 de 3 puntos seguidos en la zona A o más allá, del mismo lado;
3. 4 de 5 puntos seguidos en la zona B o más allá, del mismo lado;
4. 8 puntos seguidos del mismo lado de la línea central.

Cada regla agrega potencia y falsas alarmas. Con las cuatro, el $\mathrm{ARL}_0$ baja de 370,4 a unos **92** (91,7 simulado): se avisa antes, y una falsa alarma llega cada 1,9 días en lugar de cada 7,7.

*Diagrama: **Cuatro reglas de zonas.** El gráfico dividido en zonas A, B y C a cada lado de la línea central. Regla 1: un punto fuera de $\pm3\sigma$. Regla 2: 2 de 3 en la zona A del mismo lado. Regla 3: 4 de 5 sobre $1\sigma$ del mismo lado. Regla 4: 8 seguidos del mismo lado. Las cuatro juntas bajan el $\mathrm{ARL}_0$ de 370,4 a unos 92: avisan antes y se equivocan más.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#12-diagrama-6))

## CUSUM y EWMA

Los gráficos de Shewhart olvidan: cada punto se juzga solo. Dos alternativas **acumulan** información de los subgrupos anteriores y detectan mucho mejor los corrimientos chicos y sostenidos. Se escribe $z_t=(\bar X_t-\mu_0)/(\sigma/\sqrt n)$ para la media estandarizada del subgrupo $t$.

**CUSUM.** El gráfico CUSUM de Page (1954) acumula las desviaciones por encima y por debajo de un objetivo, con una holgura $k$:

$$
S_t^+=\max\big(0,\ S_{t-1}^++z_t-k\big),\qquad S_t^-=\max\big(0,\ S_{t-1}^--z_t-k\big),\qquad S_0^\pm=0,\tag{12.8}
$$

y señala cuando $S_t^+>h$ o $S_t^->h$. El $k$ es la holgura (en errores estándar) que se perdona en cada paso, y $h$ el **intervalo de decisión** (*decision interval*). El máximo con 0 hace que, mientras el proceso esté en control, la suma se quede cerca de 0, y que cuando se corre, la suma crezca como una rampa. El valor $k$ se elige como la mitad del corrimiento que se quiere detectar: $k=\delta\sqrt n/2$, y con $k=0{,}5$ es para un corrimiento de una sigma de la media del subgrupo.

La razón es estadística: acumular $z_t-k$ es acumular el logaritmo de la razón de verosimilitudes. Para distinguir $N(0,1)$ de $N(\Delta,1)$, el logaritmo de $f_\Delta(z)/f_0(z)$ es $\Delta z-\Delta^2/2=\Delta(z-\Delta/2)$, positivo cuando $z>\Delta/2$. El CUSUM es una **prueba secuencial de la razón de probabilidades** (*sequential probability ratio test*, SPRT) que se reinicia en 0 cuando la evidencia es contraria al cambio, y su holgura natural es $k=\Delta/2$. Su $\mathrm{ARL}$ se calcula de manera casi exacta con una **cadena de Markov** cuyos estados son los valores discretizados de $S_t$ (el método de Brook y Evans; la teoría de las cadenas está en [Procesos estocásticos, cap. 6](https://aaramirez.github.io/mate-procesos-estocasticos/06-cadenas-de-markov.html)). Se resuelve una cadena para cada lado (dos gráficos unilaterales) y se combinan con $1/\mathrm{ARL}=1/\mathrm{ARL}^{+}+1/\mathrm{ARL}^{-}$ (aproximación de Van Dobben de Bruyn): por eso es «casi exacto». Con $k=0{,}5$, $h=4{,}783$ da $\mathrm{ARL}_0\approx370{,}4$ para el bilateral (varía unas unidades con el número de estados).

**EWMA.** El gráfico EWMA de Roberts (1959) reemplaza cada punto por un promedio que da más peso a lo reciente:

$$
Z_t=\lambda\,\bar X_t+(1-\lambda)Z_{t-1},\qquad Z_0=\mu_0,\qquad 0<\lambda\le1.\tag{12.9}
$$

Desarrollando la recursión, $Z_t=\lambda\sum_{j=0}^{t-1}(1-\lambda)^j\bar X_{t-j}+(1-\lambda)^t\mu_0$: el subgrupo de hace $j$ pasos pesa $\lambda(1-\lambda)^j$, y esos pesos suman $1-(1-\lambda)^t$, tendiendo a 1. Con $\lambda=1$ es el gráfico de Shewhart; con $\lambda$ chico, el promedio recuerda muchos subgrupos (una **memoria efectiva** de unos $(2-\lambda)/\lambda$ subgrupos: 9 con $\lambda=0{,}2$ y 39 con $\lambda=0{,}05$).

**Teorema 12.6** (la varianza del EWMA). Si $\bar X_1,\bar X_2,\dots$ son independientes con varianza $\sigma_{\bar x}^2=\sigma^2/n$, la varianza de $Z_t$ es

$$
\sigma_{Z_t}^2=\sigma_{\bar x}^2\,\frac{\lambda}{2-\lambda}\Big[1-(1-\lambda)^{2t}\Big]\ \xrightarrow[t\to\infty]{}\ \sigma_{\bar x}^2\,\frac{\lambda}{2-\lambda}.\tag{12.10}
$$

Los límites de control son $\mu_0\pm L\,\sigma_{Z}$, con $L$ elegido para el $\mathrm{ARL}_0$ deseado.

**Demostración · [Teorema 12.6](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#mue12-ewma-varianza).** Como $\mu_0$ es constante, $\operatorname{Var}(Z_t)=\lambda^2\sum_{j=0}^{t-1}(1-\lambda)^{2j}\sigma_{\bar x}^2$, porque las $\bar X$ son independientes y los pesos se elevan al cuadrado. La suma geométrica de razón $(1-\lambda)^2$ vale $\dfrac{1-(1-\lambda)^{2t}}{1-(1-\lambda)^2}$ y $1-(1-\lambda)^2=\lambda(2-\lambda)$. Por tanto $\operatorname{Var}(Z_t)=\sigma_{\bar x}^2\lambda^2\dfrac{1-(1-\lambda)^{2t}}{\lambda(2-\lambda)}=\sigma_{\bar x}^2\dfrac{\lambda}{2-\lambda}\big[1-(1-\lambda)^{2t}\big]$. Como $|1-\lambda|<1$ cuando $0<\lambda\le1$, $(1-\lambda)^{2t}\to0$ y se obtiene el límite. $\blacksquare$

∎

Para $\lambda=0{,}2$, $\sigma_Z/\sigma_{\bar x}=\sqrt{0{,}2/1{,}8}=0{,}3333$; con $\lambda=0{,}05$, $0{,}160$; con $\lambda=1$, 1. Los límites de la forma $\mu_0\pm L\sigma_{\bar x}\sqrt{\lambda/(2-\lambda)}$ usan la varianza asintótica; los exactos son un poco más angostos al principio por el factor $[1-(1-\lambda)^{2t}]$ y se igualan pronto.

*Diagrama: **Los pesos del EWMA.** Arriba, el peso $\lambda(1-\lambda)^j$ de la observación de hace $j$ subgrupos, para $\lambda=0{,}2$ y $\lambda=0{,}05$: el mismo promedio, con memorias de 9 y 39 subgrupos. Abajo, el cociente $\sigma_Z/\sigma_{\bar x}=\sqrt{\lambda/(2-\lambda)}$ contra $\lambda$; con $\lambda=1$ vale 1, el gráfico de Shewhart.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#12-diagrama-9))

**Cómo se calibran.** Para que los tres gráficos tengan la misma falsa alarma que el de Shewhart ($\mathrm{ARL}_0=370{,}4$), se resuelve para el parámetro de ancho. Con las tablas siguientes (calculadas con la cadena de Markov para CUSUM y con una ecuación integral para EWMA):

| $k$ del CUSUM | 0,25 | 0,5 | 0,75 | 1,0 |
|---|---|---|---|---|
| $h$ para $\mathrm{ARL}_0=370{,}4$ | 8,024 | 4,783 | 3,345 | 2,521 |

| $\lambda$ del EWMA | 0,05 | 0,1 | 0,2 | 0,3 | 0,5 |
|---|---|---|---|---|---|
| $L$ para $\mathrm{ARL}_0=370{,}4$ | 2,490 | 2,701 | 2,859 | 2,925 | 2,978 |

La longitud media de corrida de cada gráfico cuando la media se corre $\delta$ sigmas de una botella (subgrupos de 5), calculada de manera exacta (Shewhart y EWMA) o casi exacta (CUSUM, por sus dos cadenas unilaterales) y simulada con 20 000 corridas (semilla 2026):

| gráfico | $\delta=0$ | 0,5 | 1 | 1,5 | 2 |
|---|---|---|---|---|---|
| Shewhart, exacto | 370,4 | 33,4 | 4,50 | 1,57 | 1,08 |
| Shewhart, simulado | 371,8 | 32,9 | 4,49 | 1,56 | 1,08 |
| CUSUM ($k=0{,}5$, $h=4{,}783$), casi exacto | 370,4 | 8,35 | 3,39 | 2,24 | 1,80 |
| CUSUM, simulado | 376,1 | 8,34 | 3,39 | 2,24 | 1,80 |
| EWMA ($\lambda=0{,}2$, $L=2{,}859$), exacto | 370,4 | 8,14 | 3,15 | 2,09 | 1,62 |
| EWMA, simulado | 366,2 | 8,14 | 3,16 | 2,09 | 1,62 |

Con un corrimiento de media sigma, los dos gráficos con memoria avisan en unos 8 subgrupos (4 horas) y el de Shewhart en 33 (17 horas); con corrimientos de dos sigmas, en cambio, el de Shewhart gana (1,08 contra 1,6 a 1,8): **ningún gráfico gana en todas partes**, y por eso se usan juntos: Shewhart para los saltos grandes, CUSUM o EWMA para las derivas chicas.

*Diagrama: **Curvas de ARL.** A la izquierda, el ARL del gráfico $\bar X$ contra el corrimiento, para límites a $k=2$, $2{,}5$, $3$ y $3{,}5$ sigmas ($\mathrm{ARL}_0$ de 22,0; 80,5; 370 y 2 149). A la derecha, Shewhart, CUSUM y EWMA con el mismo $\mathrm{ARL}_0=370{,}4$: los dos últimos ganan para corrimientos chicos y el primero para los grandes.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#12-diagrama-5))

*Diagrama: **Los tres gráficos sobre la misma serie.** Cuarenta subgrupos de la embotelladora (semilla 2026) con un corrimiento de media sigma (0,75 ml) desde el subgrupo 21. El gráfico de Shewhart da una falsa alarma en el 10 y avisa del corrimiento en el 33; el EWMA ($\lambda=0{,}2$) y el CUSUM ($k=0{,}5$, $h=4{,}783$) avisan en el 26, siete subgrupos antes.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#12-diagrama-10))

> **Laboratorio interactivo: Shewhart, CUSUM y EWMA lado a lado con un corrimiento de media sigma**
>
> El laboratorio genera una serie de 60 subgrupos con la semilla 2026 y un corrimiento desde el subgrupo 26 (por defecto, media sigma) y la grafica de tres maneras: Shewhart, EWMA y CUSUM, todas con $\mathrm{ARL}_0=370{,}4$ (el parámetro de ancho sale de las tablas del texto). Cambias el corrimiento, el peso $\lambda$ del EWMA y la holgura $k$ del CUSUM, y lees el primer aviso de cada gráfico y el ARL teórico calculado en el navegador (exacto para Shewhart y EWMA, casi exacto para el CUSUM). «Repetir 300 corridas» lo mide por simulación. ¿Con qué corrimiento el de Shewhart empieza a ganarle a los otros? ¿Qué pasa con el EWMA al bajar $\lambda$ a 0,05 si el corrimiento es de 2 sigmas?
>
> Los tres gráficos miran la misma serie de medias de subgrupo (estandarizadas con σ = 1,5/√5), con el corrimiento desde el subgrupo 26, y están calibrados con la misma falsa alarma: ARL₀ = 370,4. El EWMA con peso λ usa límites ±L·√(λ/(2−λ)) y el CUSUM con holgura k un intervalo de decisión h; L y h salen de la tabla que mantiene ARL₀ = 370,4. «Repetir 300 corridas» mide la longitud media de corrida desde el inicio del corrimiento y la compara con la teoría (calculada en el navegador: ecuación integral para el EWMA y, para el CUSUM bilateral, dos cadenas de Markov unilaterales, casi exacta).
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#12-lab-3

### Práctica (en la terminal): Gráficos X̄-R, EWMA y CUSUM de la llenadora con un corrimiento de media sigma, con `qcc` de R y con NumPy

Vas a simular 40 subgrupos de la llenadora con un corrimiento de 0,5 sigma (0,75 ml) desde el subgrupo 21, y mirar cuántos subgrupos tarda en avisar cada gráfico: el de medias de Shewhart con límites a tres sigmas, el EWMA con $\lambda=0{,}2$ y el CUSUM con $k=0{,}5$, calibrados al mismo $\mathrm{ARL}_0=370{,}4$. Además calculas el gráfico $R$ con los primeros 20 subgrupos. Trabaja en la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html), con el entorno activado:

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. Guarda este programa como `control_ewma.py` en la carpeta. Guarda la serie en `serie.csv` para que el guion de R use los mismos datos.

```
"""Gráficos de control de la llenadora: X barra, EWMA y CUSUM sobre 40 subgrupos con un corrimiento de 0,5 sigma desde el 21.
Uso: python control_ewma.py   (en la carpeta muestreo, con el entorno activado)"""
import matplotlib.pyplot as plt
import numpy as np

rng = np.random.default_rng(2026)
MU0, SIGMA, N = 500.0, 1.5, 5
datos = rng.normal(MU0, SIGMA, (40, N))
datos[20:] += 0.5 * SIGMA                       # corrimiento de media de 0,5 sigma (0,75 ml) desde el subgrupo 21
np.savetxt("serie.csv", datos, delimiter=",", fmt="%.3f")   # para el guion de R

xb = datos.mean(axis=1)
se = SIGMA / np.sqrt(N)                          # error estándar de la media de 5 (parámetros conocidos)
t = np.arange(1, 41)

# Shewhart X barra: límites a tres sigmas
lci, lcs = MU0 - 3 * se, MU0 + 3 * se
fuera_x = t[(xb < lci) | (xb > lcs)]

# EWMA con lambda = 0,2 y L = 2,859 (ARL0 = 370,4); límites asintóticos
lam, L = 0.2, 2.859
z = np.empty(40)
prev = MU0
for i in range(40):
    prev = lam * xb[i] + (1 - lam) * prev
    z[i] = prev
lim = L * se * np.sqrt(lam / (2 - lam))
fuera_e = t[np.abs(z - MU0) > lim]

# CUSUM con k = 0,5 y h = 4,783 en unidades de error estándar
k, h = 0.5, 4.783
cp, cm = np.zeros(40), np.zeros(40)
a = b = 0.0
for i in range(40):
    u = (xb[i] - MU0) / se
    a = max(0.0, a + u - k)
    b = max(0.0, b - u - k)
    cp[i], cm[i] = a, b
fuera_c = t[(cp > h) | (cm > h)]

print(f"Límites de X barra: {lci:.3f} a {lcs:.3f}; límites del EWMA: {MU0 - lim:.3f} a {MU0 + lim:.3f}")
primero = lambda v: int(v[v > 20][0]) if np.any(v > 20) else None
print("Shewhart X barra: subgrupos fuera de control", list(map(int, fuera_x)), "-> primer aviso tras el corrimiento:", primero(fuera_x))
print("EWMA:             subgrupos fuera de control", list(map(int, fuera_e)), "-> primer aviso tras el corrimiento:", primero(fuera_e))
print("CUSUM:            subgrupos fuera de control", list(map(int, fuera_c)), "-> primer aviso tras el corrimiento:", primero(fuera_c))
# Gráfico R con los primeros 20 subgrupos (fase I): LCS = D4 * R barra, con D4 = 2,1145 para n = 5
rangos = np.ptp(datos, axis=1)
rb = rangos[:20].mean()
print(f"Gráfico R (subgrupos 1 a 20): R barra {rb:.3f}, LCS {2.1145 * rb:.3f}; subgrupos con R sobre el LCS: {list(map(int, t[:20][rangos[:20] > 2.1145 * rb]))}")
print(f"Media de los subgrupos 1 a 20: {xb[:20].mean():.3f}; de los subgrupos 21 a 40: {xb[20:].mean():.3f}")

fig, ejes = plt.subplots(3, 1, figsize=(8, 8), sharex=True)
ejes[0].plot(t, xb, "o-", color="k")
for v in (lci, lcs):
    ejes[0].axhline(v, color="red", ls="--")
ejes[0].axhline(MU0, color="green")
ejes[0].set_ylabel("X barra (ml)")
ejes[1].plot(t, z, "o-", color="tab:blue")
for s in (-1, 1):
    ejes[1].axhline(MU0 + s * lim, color="red", ls="--")
ejes[1].axhline(MU0, color="green")
ejes[1].set_ylabel("EWMA (ml)")
ejes[2].plot(t, cp, "o-", label="C+")
ejes[2].plot(t, -cm, "o-", label="−C−")
ejes[2].axhline(h, color="red", ls="--")
ejes[2].axhline(-h, color="red", ls="--")
ejes[2].set_ylabel("CUSUM (en errores estándar)")
ejes[2].set_xlabel("subgrupo")
for e in ejes:
    e.axvline(20.5, color="gray", ls=":")
plt.tight_layout()
plt.savefig("control_ewma.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python control_ewma.py
```

3. El mismo análisis con `qcc`. El paquete corre en R (si no lo tienes, pruébalo en el navegador, sin instalar nada, en [webR](https://webr.r-wasm.org/latest/); `qcc` 2.7 carga allí y se probó con este guion). Guarda este guion como `control_ewma.R`, que lee la `serie.csv` del paso anterior:

```
# Gráficos X barra, EWMA y CUSUM con qcc sobre la misma serie que guardó control_ewma.py
library(qcc)
serie <- as.matrix(read.csv("serie.csv", header = FALSE))
x <- qcc(serie, type = "xbar", center = 500, std.dev = 1.5, plot = FALSE)
cat("X barra: límites", round(x$limits, 3), " fuera de control en los subgrupos", x$violations$beyond.limits, "\n")
r <- qcc(serie[1:20, ], type = "R", plot = FALSE)
cat("Gráfico R (subgrupos 1 a 20): R barra", round(r$center, 3), " LCS", round(r$limits[2], 3), " fuera:", r$violations$beyond.limits, "\n")
e <- ewma(serie, lambda = 0.2, nsigmas = 2.859, center = 500, std.dev = 1.5, plot = FALSE)
cat("EWMA: fuera de control en los subgrupos", e$violations, "\n")
cs <- cusum(serie, decision.interval = 4.783, se.shift = 1, center = 500, std.dev = 1.5, plot = FALSE)
cat("CUSUM: por arriba", cs$violations$upper, " por abajo", cs$violations$lower, "\n")
# para ver los tres gráficos: quita plot = FALSE, o llama plot(x), plot(e) y plot(cs)
```

4. Y ejecútalo con R:

```
Rscript control_ewma.R
```

**Qué observar:** los límites del gráfico de medias son $497{,}988$ y $502{,}012$ y los del EWMA, $499{,}361$ a $500{,}639$. El gráfico de Shewhart da una **falsa alarma** en el subgrupo 10 (la de 0,0027 por punto: con 40 puntos aparece al menos una en el 10 % de las series) y solo avisa del corrimiento en el **33**, 13 subgrupos después de que empezó. **El EWMA y el CUSUM avisan en el 26**, a los 6 subgrupos, antes de que el de Shewhart haya dado ninguna señal real: el EWMA sale en 26, 30, 31 y de 33 en adelante, y el CUSUM de 26 y de 28 en adelante (sigue señalando mientras la suma no vuelva a cero). Las medias de los dos tramos son $500{,}067$ (subgrupos 1 a 20) y $500{,}903$ (21 a 40): a simple vista casi no se nota el cambio. El gráfico $R$ de los 20 primeros subgrupos da $\bar R=3{,}290$ y $\mathrm{LCS}_R=6{,}957$ con $D_4=2{,}1145$ (qcc usa esa constante sin redondear a 2,114), sin puntos fuera. **El guion de R** (corrido en webR con `qcc` 2.7) da lo mismo: $\bar X$ fuera en 10 y 33, EWMA en 26, 30, 31 y de 33 a 40, CUSUM desde el 26 y del 28 al 40, $\bar R=3{,}290$ y $\mathrm{LCS}_R=6{,}957$. `qcc::ewma` usa límites exactos, que crecen con $t$, y Python los asintóticos: aquí las listas coinciden, pero con otra serie podrían diferir en los primeros subgrupos. Si `plt.show()` abre una ventana, ciérrala: `control_ewma.png` ya quedó guardado.

> **En la práctica.** **Dónde viven los gráficos de control.** En una línea moderna los gráficos corren dentro del sistema de control de planta. Los de medias y rangos son estándar en la manufactura; CUSUM y EWMA, en la química, la farmacéutica, los semiconductores y la vigilancia epidemiológica. En R, `qcc` y `qicharts2`; en Python no hay un paquete único, y el cálculo de este capítulo con NumPy cabe en 30 líneas.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Si la embotelladora cambiara a subgrupos de $n=4$ botellas (con $\mu_0=500$, $\sigma=1{,}5$), calcula los límites del gráfico $\bar X$ a tres sigmas y compáralos con los de $n=5$ (497,988 y 502,012).

**Pista.** El error estándar es $1{,}5/\sqrt4$.

**Solución.** $\sigma/\sqrt n=0{,}75$, y los límites son $500\pm2{,}25$: 497,75 y 502,25. Son más anchos que con $n=5$ ($\pm2{,}012$) porque la media de menos botellas es más ruidosa. Por eso, para detectar un mismo corrimiento, subir $n$ es otra manera de ganar potencia.

**Ejercicio 12.2** ★☆☆. ¿Cuál es el $\mathrm{ARL}_0$ con límites a $k=2$ sigmas? ¿Cuántas falsas alarmas se esperan en un día de 24 horas con subgrupos cada media hora? ¿Es práctico?

**Pista.** $\alpha=2\Phi(-2)=0{,}0455$; en un día hay 48 subgrupos.

**Solución.** $\mathrm{ARL}_0=1/0{,}0455=21{,}98$ subgrupos. En 48 subgrupos se esperan $48\cdot0{,}0455=2{,}2$ falsas alarmas al día: una cada 11 horas. Cada una detiene la línea para buscar una causa que no existe: no es práctico.

**Ejercicio 12.3** ★★☆. Con $d_2(2)=1{,}128$ y $d_3(2)=0{,}853$ calcula $A_2$, $D_3$ y $D_4$ para $n=2$ y compáralos con la tabla del capítulo.

**Pista.** $A_2=3/(d_2\sqrt n)$, $D_4=1+3d_3/d_2$, $D_3=\max(0,1-3d_3/d_2)$.

**Solución.** $A_2=3/(1{,}128\cdot1{,}414)=1{,}881\approx1{,}880$. $3d_3/d_2=3\cdot0{,}853/1{,}128=2{,}269$, de donde $D_4=3{,}269\approx3{,}267$ y $D_3=\max(0,-1{,}269)=0$. Las diferencias de la tercera cifra vienen de redondear $d_2$ y $d_3$. Con $n$ chico la dispersión del rango es grande frente a su media y el límite inferior se vuelve negativo: por eso $D_3=0$ hasta $n=6$.

**Ejercicio 12.4** ★★☆. Un gráfico $p$ de la embotelladora tiene $\bar p=0{,}04$ y se inspeccionan 250 botellas. Calcula los límites. Si un día salen 21 rechazadas, ¿hay señal?

**Pista.** $21/250=0{,}084$. El error estándar es $\sqrt{0{,}04\cdot0{,}96/250}$.

**Solución.** $\sqrt{0{,}0384/250}=0{,}01239$; $3\sigma=0{,}0372$. Límites: $0{,}0028$ y $0{,}0772$. Como $\hat p=0{,}084>0{,}0772$, **sí hay señal**: es un punto sobre el límite superior y se busca una causa asignable.

**Ejercicio 12.5** ★★☆. En un gráfico $c$ con $\bar c=4$ defectos por lote, calcula los límites y la probabilidad exacta (Poisson) de que un lote en control supere el límite superior. Compárala con 0,00135.

**Pista.** El límite inferior da $4-6=-2$, se deja en 0. Con límite superior 10, la señal es $C\ge11$.

**Solución.** $\mathrm{LCS}=4+3\cdot2=10$ y $\mathrm{LCI}=0$. $P(C>10)=1-P(C\le10)=1-0{,}99716=0{,}00284$: el doble de 0,00135. La Poisson con media chica es asimétrica y la normal subestima su cola derecha; por eso con $c$ pequeño conviene el límite de probabilidad exacto.

**Ejercicio 12.6** ★★☆. Demuestra que la mediana de una corrida geométrica de parámetro $p$ es $\lceil\ln(1/2)/\ln(1-p)\rceil$, y calcúlala para $p=0{,}0027$. ¿Por qué es menor que el ARL?

**Pista.** $P(N\le m)=1-(1-p)^m$; busca el menor $m$ con $P(N\le m)\ge1/2$.

**Solución.** $P(N\le m)=1-(1-p)^m\ge\tfrac12\iff(1-p)^m\le\tfrac12\iff m\ge\ln(1/2)/\ln(1-p)$ (el logaritmo de $1-p$ es negativo y cambia la desigualdad), y el menor entero es el techo. Con $p=0{,}0027$: $0{,}6931/0{,}0027037=256{,}4$, mediana 257, menor que la media 370,4 porque la distribución tiene una cola larga a la derecha: algunas corridas larguísimas suben el promedio.

**Ejercicio 12.7** ★★★. Demuestra que el EWMA con $\lambda=1$ es el gráfico de Shewhart, y que $\sigma_Z^2\to\sigma_{\bar x}^2\lambda/(2-\lambda)$. Calcula los límites asintóticos del EWMA de la llenadora con $\lambda=0{,}2$ y $L=2{,}859$, y la memoria efectiva con la que $Z_t$ decae al 5 % de su peso.

**Pista.** Con $\lambda=1$, $Z_t=\bar X_t$. El peso a $j$ pasos es $\lambda(1-\lambda)^j$; busca $j$ con $(1-\lambda)^j=0{,}05$.

**Solución.** Con $\lambda=1$, $Z_t=1\cdot\bar X_t+0\cdot Z_{t-1}=\bar X_t$ y $\sigma_Z^2=\sigma_{\bar x}^2\cdot1/1$: se grafica $\bar X_t$ con $\mu_0\pm L\sigma_{\bar x}$, el gráfico de Shewhart (con $L=3$). El límite de la varianza está demostrado en el capítulo. Con $\lambda=0{,}2$: $\sigma_Z=0{,}671\cdot0{,}3333=0{,}2236$ y los límites son $500\pm2{,}859\cdot0{,}2236=500\pm0{,}639$: 499,361 y 500,639. El peso baja al 5 % cuando $0{,}8^j=0{,}05$, o sea $j=\ln0{,}05/\ln0{,}8=13{,}4$: una observación de hace 14 subgrupos casi no cuenta.

**Ejercicio 12.8** ★★★. Demuestra que el logaritmo de la razón de verosimilitudes de una observación normal $z$ entre $N(\Delta,1)$ y $N(0,1)$ es $\Delta(z-\Delta/2)$, y deduce de ahí que el CUSUM con holgura $k=\Delta/2$ es una prueba secuencial de la razón de probabilidades que se reinicia. ¿Qué $k$ y qué $h$ corresponden a detectar un corrimiento de la media del subgrupo de una sigma con $\mathrm{ARL}_0=370{,}4$?

**Pista.** $\ln f_\Delta(z)-\ln f_0(z)=-\tfrac12(z-\Delta)^2+\tfrac12z^2$.

**Solución.** $-\tfrac12(z-\Delta)^2+\tfrac12z^2=\Delta z-\tfrac12\Delta^2=\Delta(z-\Delta/2)$. La SPRT suma esos logaritmos y decide por el cambio cuando la suma pasa un umbral: $\Delta\sum(z_t-\Delta/2)>\ln A$. Cuando la suma baja de 0 la evidencia es contraria al cambio y se vuelve a empezar en 0, que es el $\max(0,\cdot)$ de [(12.8)](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html#eq:mue12-cusum); $k=\Delta/2$ y $h=\ln A/\Delta$. Para $\Delta=1$ (una sigma de la media del subgrupo), $k=0{,}5$ y de la tabla $h=4{,}783$.

## Con la IA

### Prompt para la IA: Revisa mi gráfico de control

```
Te voy a pasar los subgrupos de un proceso, los límites que calculé y lo que concluí. Revisa, en orden: si calculé los límites con subgrupos de un proceso estable (fase I) o con datos que ya incluían un cambio, si la desviación que usé viene de dentro de los subgrupos (R barra sobre d2) y no de todos los datos juntos, si borré puntos fuera de los límites sin una causa asignable encontrada, si el tamaño del subgrupo permite detectar el cambio que me interesa (calcula el ARL), y si debería usar CUSUM o EWMA para un corrimiento pequeño. Dime cuántas falsas alarmas esperaría por semana con mi frecuencia de muestreo.
```

## La idea clave

Un gráfico de control es una prueba de hipótesis repetida en cada subgrupo: la línea central es la hipótesis nula, los límites a $\pm3$ errores estándar fijan la falsa alarma en $0{,}0027$ y la longitud de corrida es geométrica con media $1/p$ (370,4 con el proceso en control, 4,5 con un corrimiento de una sigma, 33 con uno de media sigma). Con $\sigma$ desconocida, los límites usan $\bar R/d_2$ y las constantes $A_2$, $D_3$ y $D_4$; para atributos, la binomial ($p$, $np$) y la Poisson ($c$, $u$). Se calculan primero en la fase I, donde se excluyen solo los puntos con causa asignable, y después se vigila en la fase II. Para corrimientos chicos, CUSUM y EWMA (con la varianza $\sigma^2\lambda/(2-\lambda)$) usan la memoria y avisan en 8 subgrupos lo que Shewhart tarda 33. **Un gráfico de control es una prueba de hipótesis que se repite: los límites fijan la tasa de falsas alarmas.**

## Pruébate

### Pruébate

- **¿Qué probabilidad de falsa alarma dan los límites a tres sigmas y cada cuánto ocurre una?**
  Respuesta: $2\Phi(-3)=0{,}0027$, una cada $1/0{,}0027=370$ subgrupos en promedio.
- **¿Por qué el gráfico $R$ se mira antes que el de medias?**
  Respuesta: Porque los límites del de medias dependen de $\bar R$: si la dispersión no es estable, esos límites no significan nada.
- **¿Por qué no se borra un punto fuera de los límites sin causa asignable?**
  Respuesta: Porque con 25 puntos una falsa alarma de 0,27 % cada uno es plausible, y borrarla angosta los límites y esconde variación que es del proceso.
- **¿Por qué el ARL de un corrimiento es $1/p$?**
  Respuesta: Porque la corrida es geométrica: la probabilidad de aviso en el subgrupo $k$ es $(1-p)^{k-1}p$, y su media es la serie geométrica $\sum(1-p)^{k-1}=1/p$.
- **¿Por qué el EWMA y el CUSUM detectan antes un corrimiento chico?**
  Respuesta: Porque acumulan la evidencia de varios subgrupos (la suma de pequeñas desviaciones del mismo signo crece), mientras que el de Shewhart juzga cada punto solo.
- **¿Qué pierde un EWMA con $\lambda$ chico?**
  Respuesta: Rapidez para los corrimientos grandes, porque su memoria larga tarda en olvidar los puntos centrados anteriores.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se diseñan los gráficos de Shewhart para observaciones individuales (gráfico I-MR, con rango móvil) cuando no se pueden formar subgrupos?
   Pista: busca «individuals moving range chart control limits 2.66».
2. ¿Cuánto se aparta el $\mathrm{ARL}_0$ real del nominal de 370 cuando los límites se estiman con 25 subgrupos de la fase I, y cuántos subgrupos hacen falta para que se acerque?
   Pista: busca «effect of parameter estimation on control chart performance Jensen».
3. ¿Qué son los gráficos multivariados ($T^2$ de Hotelling) y cuándo reemplazan a varios gráficos $\bar X$ separados?
   Pista: busca «Hotelling T2 control chart multivariate».
4. ¿Cómo se vigila un proceso cuyos subgrupos consecutivos están autocorrelacionados, y por qué los límites a tres sigmas fallan ahí?
   Pista: busca «control charts for autocorrelated processes residuals ARIMA Alwan Roberts».

## Para saber más

### Para saber más

- [Control chart](https://en.wikipedia.org/wiki/Control_chart) · definición, historia, tipos de gráficos y reglas, en inglés
- [Western Electric rules](https://en.wikipedia.org/wiki/Western_Electric_rules) · las reglas de zonas y su origen, en inglés
- [Nelson rules](https://en.wikipedia.org/wiki/Nelson_rules) · las ocho reglas de Nelson, en inglés
- [CUSUM](https://en.wikipedia.org/wiki/CUSUM) · el gráfico de sumas acumuladas de Page, en inglés
- [EWMA chart](https://en.wikipedia.org/wiki/EWMA_chart) · el gráfico de medias móviles con pesos exponenciales, en inglés
- [Sequential probability ratio test](https://en.wikipedia.org/wiki/Sequential_probability_ratio_test) · la prueba secuencial que está detrás del CUSUM, en inglés
- [What are variables control charts?, e-Handbook of Statistical Methods del NIST (instituto de estándares de EE. UU.)](https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc31.htm) · gráficos de medias, rangos y desviaciones, en inglés
- [Cusum control charts, e-Handbook del NIST](https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc323.htm) · diseño del CUSUM, en inglés
- [EWMA control charts, e-Handbook del NIST](https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc324.htm) · diseño del EWMA, en inglés
- [qcc: a quick tour](https://cran.r-project.org/web/packages/qcc/vignettes/qcc_a_quick_tour.html) · el paquete de R de la práctica, en inglés
