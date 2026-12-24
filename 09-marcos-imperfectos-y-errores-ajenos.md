---
titulo: "Marcos imperfectos y errores ajenos al muestreo"
curso: "Muestreo y control de calidad"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Marcos imperfectos y errores ajenos al muestreo

*La fórmula del capítulo 2 promete que, con 400 hogares sorteados, el ingreso medio de Valle Claro se estima con un margen de 87 pesos al 95 %. Pero si los hogares que ganan más responden menos, el promedio de quienes contestan queda 137 pesos por debajo de la verdad, y con 4 000 entrevistas el margen anunciado baja a 22 pesos mientras el error sigue en 137: el intervalo falla en casi todas las muestras. Este capítulo trata de los errores que no vienen del azar de la muestra y que no bajan con más muestra: el marco que no cubre a todos, la gente que no contesta, la que contesta mal y el entrevistador que influye. Se demuestra de dónde sale cada sesgo, cómo se corrige con marcos adicionales, con submuestras de no respondientes, con pesos o con imputación, y por qué al final lo que importa es el error cuadrático medio (*mean squared error*), que suma el sesgo al cuadrado y la varianza.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html.

El material de Matemática está en proceso de curado: puede tener errores.

Las fórmulas de varianza de los capítulos anteriores miden cuánto cambia el estimador si se repite el sorteo. Suponen, sin decirlo, que el marco lista a todos, que todos contestan y que contestan la verdad. Cuando eso falla, el estimador es **insesgado para la población equivocada** y el error estándar sigue dando un número pequeño y engañoso. Son los **errores ajenos al muestreo** (*non-sampling errors*): vienen de la cobertura, la no respuesta (*nonresponse*), la medición y el procesamiento, y **no se achican al aumentar $n$**. Se miden juntos con el error cuadrático medio (*mean squared error*, ECM): varianza más sesgo al cuadrado.

**Observación 9.1** (La encuesta de Valle Claro). La ciudad ficticia del curso: $N=9\,838$ hogares, ingreso medio $\bar Y=1\,493{,}82$ pesos y $S=902{,}01$, con el registro del último censo como marco. Con $n=400$ el error estándar de la media es $44{,}17$ ([cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html)). Aquí se le agregan los defectos reales: viviendas nuevas que el registro no tiene, hogares que no contestan, un ingreso que se omite y entrevistadores que lo anotan distinto. Las cifras son cálculos exactos sobre la ciudad o simulaciones con semilla 2026.

## Problemas del marco: falta de cobertura, duplicados, unidades ajenas y agrupamientos

> **Imagínalo así.** Una guía telefónica de hace diez años no incluye a quien se mudó después, y trae a quien ya murió y a quien aparece dos veces por tener dos líneas. El problema no es el tamaño de la lista sino quién está en ella.

El **marco** (*frame*) es la lista o el procedimiento que permite alcanzar a las unidades de la población objetivo ([cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html)). Un marco **perfecto** tiene cada unidad de la población exactamente una vez y ninguna otra. Los defectos reales son cuatro:

- **Falta de cobertura** o subcobertura (*undercoverage*): unidades de la población que no están en el marco. Su probabilidad de inclusión es $\pi_i=0$ y ninguna muestra las alcanza.
- **Unidades ajenas** o sobrecobertura (*overcoverage*): entradas del marco que no pertenecen a la población, como una vivienda demolida, un local comercial o un hogar que ya se mudó.
- **Duplicados**: una misma unidad con varias entradas, que la hace más probable de lo previsto.
- **Agrupamientos** (*clustering*): la unidad del marco no es la de análisis, como una lista de viviendas cuando se quiere medir hogares, y una vivienda puede contener varios.

*Diagrama: **Población, marco y muestra como círculos que no coinciden.** El círculo azul es la población objetivo, los 9 838 hogares de Valle Claro, y el verde es el marco, el registro del censo con 8 887 hogares cubiertos. Las 951 viviendas nuevas (el 9,7 %) quedan fuera del marco: son la subcobertura. Dentro del marco hay entradas ajenas (puntos rojos fuera de la población) y un hogar con dos entradas (puntos morados). A la derecha, una tabla con el efecto y el remedio de cada defecto.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#09-diagrama-1))

### La falta de cobertura es sesgo, y no baja con $n$

Sea $U$ la población, $A\subset U$ el marco con $N_A$ unidades y $U_f=U\setminus A$ las que faltan, con $N_f=N-N_A$ y $W_f=N_f/N$. Se sortea un muestreo aleatorio simple de $n$ unidades **del marco**.

**Proposición 9.2** (el sesgo por falta de cobertura). La media muestral $\bar y$ es insesgada para la media del marco $\bar Y_A$, no para $\bar Y$, y su sesgo es

$$
E(\bar y)-\bar Y=\bar Y_A-\bar Y=W_f\,(\bar Y_A-\bar Y_f),\tag{9.1}
$$

con $\bar Y_f$ la media de las unidades que faltan. No depende de $n$.

**Demostración · [Proposición 9.2](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#mue09-prop-cobertura).** Con el muestreo aleatorio simple del [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html), $E(\bar y)=\bar Y_A$. Por otro lado la media de la población es el promedio ponderado de las dos partes, $\bar Y=(1-W_f)\bar Y_A+W_f\bar Y_f$. Restando, $\bar Y_A-\bar Y=W_f\bar Y_A-W_f\bar Y_f=W_f(\bar Y_A-\bar Y_f)$. $\blacksquare$

∎

El sesgo es el **peso de lo que falta por cuánto se diferencia de lo que hay**: una fracción pequeña que se parece al resto casi no sesga, y una fracción grande o muy distinta sí.

**Ejemplo 9.3** (las viviendas nuevas). El registro es del último censo y no tiene las viviendas que se construyeron después: 951 hogares, el $9{,}7\,\%$ de la ciudad, y como son construcciones nuevas ganan más. El marco A tiene 8 887 hogares con ingreso medio $\bar Y_A=1\,443{,}78$; las nuevas tienen $\bar Y_f=1\,961{,}45$. Entonces el sesgo es $0{,}0967\times(1\,443{,}78-1\,961{,}45)=-50{,}04$ pesos, el $113\,\%$ del error estándar de $n=400$. Con $n=10\,000$ el sesgo queda intacto.

### Unidades ajenas: se descartan, no se reponen

Si el marco tiene $M$ entradas, de las cuales $N$ son unidades de la población y $M-N$ son ajenas, sea $u_j=1$ si la entrada $j$ es válida y $0$ si no, y $y_j=0$ para las ajenas.

**Proposición 9.4** (entradas ajenas). Con un muestreo aleatorio simple de $n$ entradas, el estimador $\hat Y=\frac Mn\sum_{j\in s}u_jy_j$ es insesgado para el total $Y$ de las unidades válidas. Además, condicionado en el número $n_u$ de entradas válidas que cayeron en la muestra, estas forman un muestreo aleatorio simple de las $N$ unidades válidas, y su media $\bar y_u$ es insesgada para $\bar Y$ con varianza $(1-n_u/N)S^2/n_u$.

**Demostración · [Proposición 9.4](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#mue09-prop-ajenas).** Con $z_j=u_jy_j$, el total del marco es $\sum_jz_j=Y$ y el [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html) da que $\frac Mn\sum_sz_j$ es insesgado. Para la segunda parte, por simetría todos los subconjuntos de tamaño $n_u$ de las $N$ unidades válidas tienen la misma probabilidad de ser los que cayeron en la muestra, dado que son $n_u$. $\blacksquare$

∎

Hay que registrar cuántas entradas ajenas aparecieron, porque el $n$ efectivo es aleatorio y menor: con un 8 % de ajenas, 400 entradas dejan unos 368 hogares.

### Duplicados: peso inverso a las entradas

**Proposición 9.5** (estimador de multiplicidad). Sea un marco con $M=\sum_ik_i$ entradas, donde el hogar $i$ aparece $k_i\ge1$ veces. Con un muestreo aleatorio simple de $n$ entradas, y si de cada hogar sorteado se conoce su $k_i$,

$$
\hat Y=\frac Mn\sum_{j\in s}\frac{y_j}{k_j}\tag{9.2}
$$

es insesgado para el total $Y$, mientras que $\frac Mn\sum_{j\in s}y_j$ estima $\sum_ik_iy_i\ne Y$.

**Demostración · [Proposición 9.5](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#mue09-prop-mult).** Defino sobre las $M$ entradas la variable $v_j=y_{i(j)}/k_{i(j)}$. Como el hogar $i$ tiene $k_i$ entradas, $\sum_jv_j=\sum_ik_i\,y_i/k_i=Y$. Un muestreo aleatorio simple de entradas estima el total de $v$ con $\frac Mn\sum_sv_j$, insesgado por el [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html). El estimador ingenuo es el mismo con $v_j=y_j$, cuyo total es $\sum_ik_iy_i$. $\blacksquare$

∎

**Ejemplo 9.6** (los apartamentos del Centro, dos veces). Supón que el censo anotó dos veces a los 1 230 hogares en apartamento del Centro. El registro tiene $M=11\,068$ entradas y la media simple de las entradas da $1\,537{,}20$ contra la verdadera $1\,493{,}82$: sesgo de $+43{,}38$, porque los duplicados ganan más ($1\,884{,}2$) y pesan doble. Con la multiplicidad, cada entrada duplicada pesa $1/2$ y la media ponderada $\sum y_j/k_j\big/\sum 1/k_j$ recupera la verdadera. Para aplicarla hay que **preguntar**: «¿en cuántos lugares del registro podría estar su hogar?».

### Agrupamientos

Si el marco lista viviendas y se miden hogares, la unidad de selección es el grupo. Hay dos salidas: tomar **todos** los hogares de la vivienda sorteada (conglomerados, [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html)) o **sortear uno** y ponderarlo por el número de hogares de su vivienda ([cap. 7](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html)). Lo que no se puede es entrevistar al primero que abre la puerta.

## Estimación con marcos imperfectos y con marcos múltiples

Ante un marco incompleto hay tres caminos: **completarlo** (registros administrativos, listar de nuevo en campo), **corregirlo con totales conocidos** (posestratificar o calibrar, *calibration*, más adelante) o **usar un segundo marco** que cubra lo que falta. El tercero es el de los **marcos múltiples** (*multiple frame surveys*), muy usados en encuestas por teléfono: un marco de líneas fijas y otro de celulares, que se superponen.

Aquí el segundo marco, el **marco B**, es un listado de recorrido de campo con **todas las viviendas nuevas** y una quinta parte de las demás. Los dos marcos reparten la población en tres **dominios**: $a$ (solo en A: 7 122 hogares), $ab$ (en los dos: 1 765) y $b$ (solo en B: 951, las nuevas). Se sortea un muestreo aleatorio simple $s_A$ de $n_A$ hogares del marco A y, aparte e independientemente, otro $s_B$ de $n_B$ del marco B.

*Diagrama: **Dos marcos que se superponen.** El marco A (registro del censo) y el marco B (recorrido de campo) se cruzan en el dominio común $ab$. A la derecha, el estimador de Hartley, que reparte el dominio común con un peso $\theta$ desde A y $1-\theta$ desde B, y la comparación de los resultados con 400 entrevistas: solo con A, sesgo de $-50{,}0$ y error estándar de $41{,}2$; con 300 en A y 100 en B, sesgo cero y error estándar de $50{,}1$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#09-diagrama-2))

El dominio común se estima con las dos muestras y hay que decidir cuánto pesa cada una. El **estimador de Hartley** (*Hartley's dual-frame estimator*) pesa con $\theta\in[0,1]$:

$$
\hat Y_H=\hat Y_a+\theta\,\hat Y_{ab}^{(A)}+(1-\theta)\,\hat Y_{ab}^{(B)}+\hat Y_b,\tag{9.3}
$$

donde cada $\hat Y_\bullet$ es el estimador de expansión del total de ese dominio con la muestra que lo contiene ($\hat Y_a$ y $\hat Y_{ab}^{(A)}$ con $s_A$; $\hat Y_{ab}^{(B)}$ y $\hat Y_b$ con $s_B$).

**Teorema 9.7** (Hartley: insesgado para todo $\theta$, con su varianza). Sea $z_i=y_i\,(\mathbf 1_{a}+\theta\,\mathbf 1_{ab})$ para los hogares del marco A y $v_i=y_i\,((1-\theta)\mathbf 1_{ab}+\mathbf 1_{b})$ para los del marco B. Entonces $\hat Y_H=\frac{N_A}{n_A}\sum_{s_A}z_i+\frac{N_B}{n_B}\sum_{s_B}v_i$ es insesgado para el total $Y$ para todo $\theta$, con

$$
\operatorname{Var}(\hat Y_H)=N_A^2\frac{1-n_A/N_A}{n_A}S_{z}^2+N_B^2\frac{1-n_B/N_B}{n_B}S_{v}^2,\tag{9.4}
$$

donde $S_z^2$ y $S_v^2$ son las varianzas poblacionales de $z$ en A y de $v$ en B.

**Demostración · [Teorema 9.7](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#mue09-teo-hartley).** Cada suma es un estimador de expansión de un muestreo aleatorio simple, insesgado para el total de su variable ([cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html)): el primero para $\sum_Az_i=Y_a+\theta Y_{ab}$ y el segundo para $\sum_Bv_i=(1-\theta)Y_{ab}+Y_b$. Los dos totales suman $Y_a+Y_{ab}+Y_b=Y$, sea cual sea $\theta$. Como las dos muestras son independientes, la varianza es la suma de las varianzas de los dos estimadores de expansión, cada una con la fórmula del muestreo aleatorio simple. $\blacksquare$

∎

Con $\theta=1$ el dominio común se estima solo con A y con $\theta=0$ solo con B. La varianza [(9.4)](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#eq:mue09-var-hartley) es una parábola en $\theta$ cuyo mínimo se halla derivando. Hay que conocer el dominio de cada hogar sorteado («¿está usted también en el otro listado?») y los tamaños $N_A$ y $N_B$ de los dos marcos, que dan los dos listados.

**Ejemplo 9.8** (400 entrevistas, dos maneras). Solo con el marco A: sesgo $-50{,}04$, error estándar $41{,}18$ y raíz del ECM $64{,}81$. Con Hartley, $n_A=300$, $n_B=100$ y $\theta=0{,}5$: insesgado y con error estándar de $50{,}08$ (la simulación de 20 000 muestras da $49{,}73$); con $n_B=50$ sube a $54{,}83$ y con $n_B=150$ a $51{,}21$. El segundo marco no es gratis: se paga varianza para quitar sesgo. Aun así, $50{,}1<64{,}8$.

> **Laboratorio interactivo: Un marco con el 10 % de viviendas nuevas faltantes: mira el sesgo del ingreso medio y cómo lo corrige un marco adicional**
>
> El laboratorio sortea 400 entrevistas de dos maneras. En la primera, todas en el registro (marco A): su media simulada queda por debajo de la verdadera, con el sesgo de [(9.1)](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#eq:mue09-sesgo-cob). En la segunda, el deslizador $n_B$ manda parte de las entrevistas al listado de campo y se estima con Hartley, con el $\theta$ que elijas. El mapa muestra los dominios y la muestra; la tercera gráfica muestra el error estándar de Hartley según $n_B$ contra lo que cuesta quedarse con A. Predice antes de mover: ¿hay un $n_B$ que dé el menor error estándar? ¿Cuánto cambia con $\theta$?
>
> El registro (marco A) no tiene las viviendas nuevas, que son el 9,7 % de los hogares y ganan más. El listado de campo (marco B) tiene todas las nuevas y una quinta parte de los demás hogares. Con 400 entrevistas en total, la primera gráfica las hace todas en A (sesgo); la segunda reparte n_B en B y el resto en A y estima con Hartley: Ŷ = Ŷ_a + θ Ŷ_ab(A) + (1 − θ) Ŷ_ab(B) + Ŷ_b. En la tercera, la curva es el error estándar de Hartley con el θ que elijas y la línea punteada es lo que cuesta quedarse solo con A.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#09-lab-2

## La no respuesta: total y parcial

> **Imagínalo así.** Una encuesta a la salida del cine que cuenta solo a quienes se detienen a contestar no mide al público de la sala. Lo que importa no es cuánta gente contestó sino en qué se diferencia de quien no contestó.

La **no respuesta** es el hogar sorteado que no entrega el dato. Es **total** (*unit nonresponse*) si falta toda la entrevista y **parcial** (*item nonresponse*) si contesta pero omite alguna pregunta, como el ingreso. La **tasa de respuesta** (*response rate*) por sí sola mide mal la calidad: lo que decide el sesgo es si quien responde se parece a quien no.

**Definición 9.9** (mecanismos de no respuesta). Sea $R_i=1$ si el hogar $i$ responde, $y_i$ su variable de interés y $x_i$ lo que se sabe de él en el marco. La no respuesta es **completamente al azar** (MCAR, *missing completely at random*) si $P(R_i=1\mid y_i,x_i)$ es constante; **al azar condicionado a lo observado** (MAR, *missing at random*) si depende solo de $x_i$; y **no ignorable** (MNAR, *missing not at random*) si depende de $y_i$ aun dado $x_i$.

En Valle Claro la probabilidad de responder baja con el ingreso: $p_i=1/\big(1+e^{-(a-b\ln(y_i/1200))}\big)$, con $a$ elegido para que el promedio de $p_i$ sea $0{,}70$. Con $b=0$ es MCAR; con $b=1$ los de mayor ingreso responden mucho menos (de $0{,}95$ a $0{,}24$) y como el barrio solo explica una parte del ingreso, es MNAR respecto del ingreso.

### El modelo determinista de dos estratos

Sea la población dividida en **respondedores** (*respondents*), con $N_r$ unidades y media $\bar Y_r$, y **no respondedores**, con $N_{nr}$ y media $\bar Y_{nr}$; $W_r=N_r/N$ y $W_{nr}=1-W_r$. Cada hogar tiene su tipo desde antes de sortear.

**Teorema 9.10** (el sesgo por no respuesta). Si se sortea un muestreo aleatorio simple de $n$ hogares y solo se usa la media $\bar y_r$ de los $n_r$ que responden, entonces $E(\bar y_r\mid n_r)=\bar Y_r$, su sesgo es

$$
\bar Y_r-\bar Y=W_{nr}\,(\bar Y_r-\bar Y_{nr}),\tag{9.5}
$$

y su error cuadrático medio es, aproximadamente, $\operatorname{ECM}(\bar y_r)\approx\dfrac{(1-n_r/N_r)S_r^2}{n_r}+W_{nr}^2(\bar Y_r-\bar Y_{nr})^2$.

**Demostración · [Teorema 9.10](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#mue09-teo-sesgo-nr).** Dado $n_r$, los $n_r$ hogares que responden son un muestreo aleatorio simple del estrato de respondedores, así que $E(\bar y_r\mid n_r)=\bar Y_r$ y $\operatorname{Var}(\bar y_r\mid n_r)=(1-n_r/N_r)S_r^2/n_r$ ([cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html)). Como $\bar Y=W_r\bar Y_r+W_{nr}\bar Y_{nr}$, se tiene $\bar Y_r-\bar Y=(1-W_r)\bar Y_r-W_{nr}\bar Y_{nr}=W_{nr}(\bar Y_r-\bar Y_{nr})$. El error cuadrático medio es varianza más sesgo al cuadrado (sección final), y se reemplaza $n_r$ por su valor esperado $nW_r$ en la varianza. $\blacksquare$

∎

La fórmula [(9.5)](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#eq:mue09-sesgo-nr) es la de la cobertura con otro nombre: **no responder equivale a faltar en el marco**. Con probabilidades $p_i$ vale lo mismo en esperanza, con $W_r=\bar p$, $\bar Y_r=\sum p_iy_i/\sum p_i$ y $\bar Y_{nr}=\sum(1-p_i)y_i/\sum(1-p_i)$.

**Ejemplo 9.11** (el ingreso de quien contesta). Con $b=1$: $W_r=0{,}70$, $\bar Y_r=1\,357{,}00$ y $\bar Y_{nr}=1\,813{,}06$, de modo que el sesgo es $0{,}30\times(1\,357{,}00-1\,813{,}06)=-136{,}82$ pesos. Con $n=400$, $S_r=786{,}7$ y el error estándar es $46{,}05$; el error cuadrático medio es $20\,839$ (raíz $144{,}4$) y el sesgo es el $89{,}8\,\%$ de él. El intervalo «$\bar y_r\pm1{,}96\,\mathrm{EE}$» cubre el valor verdadero en el $16\,\%$ de las muestras, no en el $95\,\%$.

*Diagrama: **El modelo de dos estratos.** El histograma del ingreso de quienes responden (azul, 70 % de los hogares) y de quienes no responden (rojo, 30 %): los que no responden ganan más. Sus medias son 1 357,0 y 1 813,1, y la de todos es 1 493,8. A la derecha, el sesgo como $W_{nr}$ por la diferencia de medias, $-136{,}8$ pesos, sin ninguna $n$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#09-diagrama-3))

Al crecer la muestra el error estándar cae casi ocho veces y el error total apenas se mueve:

| $n$ | error estándar | sesgo | raíz del ECM | parte del ECM por el sesgo |
|---|---|---|---|---|
| 100 | 93,6 | −136,8 | 165,7 | 68 % |
| 400 | 46,1 | −136,8 | 144,4 | 90 % |
| 1 000 | 28,2 | −136,8 | 139,7 | 96 % |
| 4 000 | 11,5 | −136,8 | 137,3 | 99,3 % |

*Diagrama: **El error cuadrático medio contra $n$.** En escala logarítmica, la varianza baja como $1/n$ (con la corrección por población finita al final) y el sesgo al cuadrado, $18\,718$, es una recta horizontal. Se cruzan en $n=48$: desde ahí el error cuadrático medio es casi todo sesgo, y con $n=4\,000$ lo es en el $99{,}3\,\%$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#09-diagrama-4))

> **Laboratorio interactivo: La no respuesta selectiva: haz que los hogares de mayor ingreso respondan menos y mira cómo el sesgo no baja al aumentar n**
>
> El laboratorio sortea 1 000 muestras aleatorias simples de $n$ hogares de Valle Claro y, en cada una, deja que cada hogar responda con la probabilidad logística del texto (la tasa media se fija en 70 %). El deslizador $b$ mueve la selectividad y el de $n$ el tamaño. La gráfica compara las 1 000 medias de quienes responden con la media verdadera, que se marca con una línea discontinua; la lectura da el sesgo teórico y el observado, el error estándar y la fracción del error cuadrático medio que es sesgo. Antes de correr, apuesta: ¿qué le pasa al sesgo si pasas de $n=100$ a $n=3\,200$?
>
> La tasa de respuesta media es siempre 70 %: la selectividad b solo cambia quién responde (con b = 0 responde igual de probable cada hogar). La probabilidad de responder es logística y baja con el logaritmo del ingreso. Cada muestra es un MAS de n hogares; la media se calcula solo con los que responden.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#09-lab-1

### Seguir a una submuestra de los que no contestaron

Hansen y Hurwitz propusieron en 1946 corregir el sesgo en el diseño. Tras el primer intento, de los $n_2$ hogares que no respondieron se elige al azar una submuestra de $r=n_2/K$ y se les hace un seguimiento intensivo (visitas repetidas, otro modo de contacto, incentivos) hasta que respondan **todos**. Cada submuestreado representa a $K$ no respondedores.

**Teorema 9.12** (Hansen-Hurwitz, insesgado). Sea un muestreo aleatorio simple de $n$ hogares: $n_1$ responden en el primer intento y $n_2=n-n_1$ no, y de estos se toma una submuestra aleatoria simple de $r=n_2/K$ que responden todos, con media $\bar y_{2r}$. El estimador

$$
\bar y^{*}=\frac{n_1\bar y_1+n_2\bar y_{2r}}{n}\tag{9.6}
$$

es insesgado para $\bar Y$ y

$$
\operatorname{Var}(\bar y^{*})=\frac{(1-f)S^2}{n}+\frac{W_{nr}\,(K-1)\,S_{nr}^2}{n},\tag{9.7}
$$

donde $S_{nr}^2$ es la varianza poblacional del estrato de no respondedores y se desprecia la posibilidad de $n_2<2$.

**Demostración · [Teorema 9.12](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#mue09-teo-hh).** Condiciona en la muestra del primer paso $s$, que fija $n_1$, $n_2$ y quiénes son los dos grupos. Dado $s$, $\bar y_{2r}$ es la media de un muestreo aleatorio simple de los $n_2$ no respondedores, y por tanto $E(\bar y^*\mid s)=\frac{n_1\bar y_1+n_2\bar y_{2}}{n}=\bar y_n$, la media de **toda** la muestra como si todos hubieran respondido. Entonces $E(\bar y^*)=E(\bar y_n)=\bar Y$.

Para la varianza, $\operatorname{Var}(\bar y^*)=E[\operatorname{Var}(\bar y^*\mid s)]+\operatorname{Var}(E(\bar y^*\mid s))$. El segundo término es $\operatorname{Var}(\bar y_n)=(1-f)S^2/n$. En el primero, solo $\bar y_{2r}$ es aleatorio dado $s$: $\operatorname{Var}(\bar y^*\mid s)=\frac{n_2^2}{n^2}\,\frac{(1-r/n_2)\,s_2^2}{r}=\frac{n_2(K-1)\,s_2^2}{n^2}$, con $s_2^2$ la varianza de los $n_2$ no respondedores y $r=n_2/K$. Como el primer paso es aleatorio simple, $E(n_2)=nW_{nr}$ y, dado $n_2$, los no respondedores son un muestreo aleatorio simple del estrato, de modo que $E(s_2^2\mid n_2)=S_{nr}^2$. Entonces $E[\operatorname{Var}(\bar y^*\mid s)]=\frac{(K-1)}{n^2}\,E(n_2)\,S_{nr}^2=\frac{(K-1)W_{nr}S_{nr}^2}{n}$. $\blacksquare$

∎

*Diagrama: **Seguimiento de una submuestra de los que no respondieron.** De 400 hogares sortea responden unos 280; de los 120 que no, se elige 1 de cada $K=3$, es decir 40, y se les persigue hasta que respondan. La media pondera a cada submuestreado con $K=3$ veces el peso de uno que respondió a la primera. El estimador es insesgado, a cambio de un error estándar mayor que el que se tendría si todos hubieran respondido.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#09-diagrama-5))

**Ejemplo 9.13** (40 hogares seguidos con insistencia). Con $b=1$, $n=400$ y $K=3$: unos 280 responden a la primera, 120 no, y se persigue a 40. La varianza [(9.7)](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#eq:mue09-var-hh) vale $1\,951{,}4+0{,}30\cdot2\cdot1\,059{,}3^2/400=3\,634{,}7$ y el error estándar es $60{,}29$. Frente a los $44{,}17$ de la respuesta completa, es el precio de seguir a un tercio; frente a la raíz del ECM de $144{,}4$ de quedarse con los respondedores, es una mejora de 2,4 veces con 40 visitas intensivas en lugar de 120.

La demostración supone que **todos** los submuestreados contestan; si no, el sesgo reaparece, más pequeño, y se combina con ajustes de peso.

## Ajustes por no respuesta: reponderar e imputar

Sin seguimiento, se ajusta con lo que se sabe de todos los sorteados (el barrio, las personas, que vienen en el marco) y con totales de la población conocidos por fuera de la encuesta.

*Diagrama: **Reponderar o imputar.** Si falta toda la entrevista, se repondera: clases de ponderación (*weighting classes*) con variables conocidas de toda la muestra, el peso de cada respondedor dividido entre la tasa de respuesta de su clase y calibración a totales conocidos. Si falta una pregunta, se imputa: la media global, la de la clase, un donante o un modelo. En los dos caminos el supuesto es el mismo: la omisión se explica con lo que se observó (MAR).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#09-diagrama-6))

### Clases de ponderación

Se agrupa a los sorteados en clases $h=1,\dots,L$ con variables del marco, de modo que respondedores y no respondedores se parezcan **dentro de cada clase**. Con $W_h=N_h/N$ conocido y $\bar y_{hr}$ la media de los respondedores de la clase,

$$
\bar y_w=\sum_{h=1}^LW_h\,\bar y_{hr},\tag{9.8}
$$

que equivale a darle a cada respondedor de la clase $h$ el peso $N_h/n_{hr}$, es decir, el de diseño $N/n$ dividido entre la tasa de respuesta de su clase si $n_h/n\approx W_h$.

**Proposición 9.14** (sesgo de las clases de ponderación). Con las clases fijas y $n_{hr}\ge1$, el sesgo esperado de [(9.8)](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#eq:mue09-clases) es $\sum_hW_h\,W_{h,nr}\,(\bar Y_{hr}-\bar Y_{h,nr})$: se anula si, dentro de cada clase, quienes responden y quienes no tienen la misma media.

**Demostración · [Proposición 9.14](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#mue09-prop-clases).** Dentro de la clase $h$, el [Teorema 9.10](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#mue09-teo-sesgo-nr) da $E(\bar y_{hr})=\bar Y_{hr}$ y $\bar Y_{hr}-\bar Y_h=W_{h,nr}(\bar Y_{hr}-\bar Y_{h,nr})$. Como $\bar Y=\sum_hW_h\bar Y_h$, restando se obtiene el resultado. $\blacksquare$

∎

Las clases solo corrigen **lo que explican**; el barrio explica una parte de quién responde, no el ingreso dentro del barrio:

| Ajuste | Sesgo del ingreso medio |
|---|---|
| ninguno | −136,8 |
| clases por barrio | −110,4 |
| barrio por personas (1, 2, 3, 4 o más) | −104,7 |
| deciles del ingreso (inalcanzable) | −13,1 |

Con el barrio, el sesgo baja un 19 % y el error estándar no sube ($46{,}4$ a $43{,}5$ en la simulación). Las clases por decil casi eliminan el sesgo, pero **no se pueden formar**: el ingreso de quien no responde es justo lo que no se sabe.

*Diagrama: **Clases de ponderación por barrio.** A la izquierda, la tasa de respuesta por barrio: de $0{,}618$ en La Loma a $0{,}757$ en el Sur, frente a $0{,}70$ en total. A la derecha, el sesgo del ingreso medio con cada ajuste: $136{,}8$ sin ajustar, $110{,}4$ por barrio, $104{,}7$ por barrio y personas y $13{,}1$ por decil de ingreso, que sería ideal pero no existe para quien no responde.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#09-diagrama-7))

### Calibración: ajustar los pesos a totales conocidos

Con los totales $T_x=\sum_Ux_i$ de varias variables auxiliares, se buscan **pesos calibrados** $w_i$ que los reproduzcan en los respondedores, $\sum_{r}w_ix_i=T_x$, lo más cerca posible de los pesos de diseño $d_i$. La **calibración lineal** (*linear calibration*) usa la distancia cuadrática:

**Proposición 9.15** (los pesos de la calibración lineal). Los pesos $w_i$ que minimizan $\sum_r(w_i-d_i)^2/d_i$ con la restricción $\sum_rw_ix_i=T_x$ son

$$
w_i=d_i\,(1+x_i^{\!\top}\lambda),\qquad \lambda=\Big(\sum_rd_ix_ix_i^{\!\top}\Big)^{-1}\Big(T_x-\sum_rd_ix_i\Big),\tag{9.9}
$$

siempre que la matriz sea invertible. El estimador $\sum_rw_iy_i$ coincide con el estimador de regresión generalizado, el del [cap. 4](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html).

**Demostración · [Proposición 9.15](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#mue09-prop-calib).** El lagrangiano es $\sum_r\frac{(w_i-d_i)^2}{2d_i}-\lambda^{\!\top}\big(\sum_rw_ix_i-T_x\big)$. Derivando respecto de $w_i$ e igualando a cero, $(w_i-d_i)/d_i=x_i^{\!\top}\lambda$, que es la forma de [(9.9)](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#eq:mue09-calib). Al imponer la restricción, $\sum_rd_ix_i+\sum_rd_ix_ix_i^{\!\top}\lambda=T_x$ y se despeja $\lambda$. Con $A=\sum_rd_ix_ix_i^{\!\top}$, $\sum_rw_iy_i=\sum_rd_iy_i+\lambda^{\!\top}\sum_rd_ix_iy_i$ y, como $A$ es simétrica, $\lambda^{\!\top}\sum_rd_ix_iy_i=(T_x-\sum_rd_ix_i)^{\!\top}A^{-1}\sum_rd_ix_iy_i=(T_x-\hat T_x)^{\!\top}\hat\beta$, con $\hat T_x=\sum_rd_ix_i$ y $\hat\beta$ la regresión ponderada de $y$ sobre $x$: es el estimador de regresión, $\hat Y_{HT}+(T_x-\hat T_x)^{\!\top}\hat\beta$. $\blacksquare$

∎

El **raking** (*iterative proportional fitting*) ajusta los marginales de uno en uno con una distancia que mantiene los pesos positivos: es lo típico en las encuestas electorales, alineadas a edad, sexo y región. La calibración reduce el sesgo hasta donde las auxiliares expliquen la respuesta y el ingreso, y cuesta varianza si los pesos **se dispersan sin explicar nada**, lo que mide el **tamaño efectivo de Kish** (*effective sample size*):

**Proposición 9.16** (el efecto de los pesos (Kish)). Si las $y_i$ son independientes con la misma varianza $\sigma^2$ y los pesos $w_i$ no se relacionan con ellas, la media ponderada $\bar y_w=\sum w_iy_i/\sum w_i$ tiene varianza

$$
\operatorname{Var}(\bar y_w)=\frac{\sigma^2}{n_r}\,(1+\mathrm{cv}_w^2),\qquad n_{\text{ef}}=\frac{(\sum w_i)^2}{\sum w_i^2}=\frac{n_r}{1+\mathrm{cv}_w^2},\tag{9.10}
$$

con $\mathrm{cv}_w$ el coeficiente de variación de los pesos.

**Demostración · [Proposición 9.16](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#mue09-prop-kish).** Por independencia, $\operatorname{Var}(\sum w_iy_i)=\sigma^2\sum w_i^2$, y se divide entre $(\sum w_i)^2$. Como $\sum w_i^2=n_r\bar w^2(1+\mathrm{cv}_w^2)$ y $\sum w_i=n_r\bar w$, el cociente es $\frac1{n_r}(1+\mathrm{cv}_w^2)$. $\blacksquare$

∎

En la práctica del capítulo el tamaño efectivo de Kish es $251{,}7$ de 258, y el error estándar **baja** ($46{,}1$ a $42{,}7$) porque las auxiliares sí explican el ingreso; Kish vale cuando los pesos no explican nada.

### Práctica (en la terminal): Con survey::calibrate, reajusta los pesos de una muestra con no respuesta selectiva a totales conocidos de Valle Claro y compara el sesgo y la varianza del ingreso medio

Sortearás 400 hogares, harás que los de mayor ingreso respondan menos y compararás la media de quienes responden, la posestratificada por barrio y la calibrada a barrio, apartamento y personas. Trabaja en la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html), con el entorno activado (y con `valle_claro.csv` ya guardado allí por el cap. 1):

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. Guarda este programa como `calibracion.py` en la carpeta.

```
"""Calibración de pesos con no respuesta selectiva: Valle Claro, ingreso medio.
Uso: python calibracion.py   (en la carpeta muestreo, con el entorno activado; lee valle_claro.csv y escribe calibracion.png)
Compara la media de quienes responden, la posestratificada por barrio y la calibrada a totales conocidos
(barrio, apartamento y personas), con 5 000 muestras de 400 hogares."""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

ciudad = pd.read_csv("valle_claro.csv")
N = len(ciudad)
Y = ciudad["ingreso"].to_numpy(float)
verdad = Y.mean()
print(f"Ingreso medio verdadero: {verdad:.2f}")

# Probabilidad de responder: baja con el ingreso y su media es 0,70 (se busca la constante a por bisección)
z = np.log(Y / 1200)
lo, hi = -20.0, 20.0
for _ in range(100):
    a = (lo + hi) / 2
    if (1 / (1 + np.exp(-(a - z)))).mean() < 0.70:
        lo = a
    else:
        hi = a
p = 1 / (1 + np.exp(-(a - z)))

# Totales conocidos de toda la población (los da el registro del censo)
barrio = ciudad["barrio"].to_numpy()
X = np.column_stack([np.ones(N), barrio == 1, barrio == 2, barrio == 3,
                     ciudad["apartamento"], ciudad["personas"]]).astype(float)
totales = X.sum(axis=0)
Nh = np.bincount(barrio)

def estimaciones(s, resp):
    r = s[resp]                                   # hogares que responden
    ingenuo = Y[r].mean()
    post = sum(Nh[h] / N * Y[r][barrio[r] == h].mean() for h in range(4))
    d = np.full(len(r), N / len(s))               # peso de diseño del MAS
    Xr = X[r]
    lam = np.linalg.solve(Xr.T @ (d[:, None] * Xr), totales - Xr.T @ d)
    w = d * (1 + Xr @ lam)                        # calibración lineal (estimador de regresión generalizado)
    return ingenuo, post, (w * Y[r]).sum() / N, w

rng = np.random.default_rng(2026)
s = rng.choice(N, 400, replace=False)
resp = rng.random(400) < p[s]
ing, post, cal, w = estimaciones(s, resp)
print(f"\nUna muestra de 400 hogares: responden {resp.sum()}")
print(f"  ingenuo {ing:.2f} · posestratificado {post:.2f} · calibrado {cal:.2f}")
print(f"  pesos calibrados: de {w.min():.1f} a {w.max():.1f}; tamaño efectivo de Kish {w.sum()**2 / (w**2).sum():.1f} de {resp.sum()}")

res = []
for _ in range(5000):
    s = rng.choice(N, 400, replace=False)
    res.append(estimaciones(s, rng.random(400) < p[s])[:3])
res = np.array(res)
print("\n5 000 muestras:")
print(f"{'':12s}{'sesgo':>9s}{'error estándar':>16s}{'raíz del ECM':>14s}")
for k, nombre in enumerate(("ingenuo", "posestrat.", "calibrado")):
    e = res[:, k]
    print(f"{nombre:12s}{e.mean() - verdad:9.2f}{e.std(ddof=1):16.2f}{np.sqrt(((e - verdad) ** 2).mean()):14.2f}")

fig, ejes = plt.subplots(1, 3, figsize=(11, 3.4), sharex=True, sharey=True)
for k, (ax, nombre) in enumerate(zip(ejes, ("ingenuo", "posestratificado", "calibrado"))):
    ax.hist(res[:, k], bins=40, color="tab:blue", alpha=0.8)
    ax.axvline(verdad, color="tab:green", ls="--", lw=2)
    ax.set_title(nombre)
    ax.set_xlabel("ingreso medio estimado")
plt.tight_layout()
plt.savefig("calibracion.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python calibracion.py
```

3. Ahora en R con `survey`. Si tienes R, guarda este guion como `calibracion.R` y córrelo con `Rscript calibracion.R` (antes, `install.packages("survey")`); si no, pégalo en [webR](https://webr.r-wasm.org/latest/), que corre R en el navegador y trae `survey` (sube antes `valle_claro.csv` desde el panel de archivos).

```
# Calibración de pesos con no respuesta selectiva: Valle Claro, ingreso medio (media verdadera 1 493,82)
library(survey)

ciudad <- read.csv("valle_claro.csv")
ciudad$barrio <- factor(ciudad$barrio, labels = c("La Loma", "Norte", "Centro", "Sur"))
N <- nrow(ciudad)
verdad <- mean(ciudad$ingreso)
cat("Ingreso medio verdadero:", round(verdad, 2), "\n")

# Probabilidad de responder: baja con el ingreso y su media es 0,70
z <- log(ciudad$ingreso / 1200)
a <- uniroot(function(a) mean(plogis(a - z)) - 0.70, c(-20, 20))$root
p <- plogis(a - z)

# Totales conocidos de toda la población (los da el registro del censo)
pob_barrio <- data.frame(barrio = levels(ciudad$barrio), Freq = as.vector(table(ciudad$barrio)))
totales <- c(`(Intercept)` = N, colSums(model.matrix(~ barrio + apartamento + personas, ciudad))[-1])

estima <- function(s, resp) {
  r <- ciudad[s[resp], ]
  r$peso <- N / length(s)                       # peso de diseño del MAS
  dis <- svydesign(ids = ~1, weights = ~peso, data = r)
  list(ingenuo   = svymean(~ingreso, dis),
       posestrat = svymean(~ingreso, postStratify(dis, ~barrio, pob_barrio)),
       calibrado = svymean(~ingreso, calibrate(dis, ~ barrio + apartamento + personas, totales)))
}

set.seed(2026)
s <- sample.int(N, 400)
resp <- runif(400) < p[s]
cat("\nUna muestra de 400 hogares: responden", sum(resp), "\n")
uno <- estima(s, resp)
print(data.frame(estimacion = sapply(uno, coef), error_estandar = sapply(uno, SE)), digits = 6)

res <- t(replicate(300, {
  s <- sample.int(N, 400)
  e <- estima(s, runif(400) < p[s])
  sapply(e, coef)
}))
cat("\n300 muestras:\n")
print(data.frame(sesgo = colMeans(res) - verdad, error_estandar = apply(res, 2, sd),
                 raiz_ecm = sqrt(colMeans((res - verdad)^2))), digits = 5)
```

**Qué observar:** con 5 000 muestras, la media de quienes responden tiene sesgo $-136{,}87$ (error estándar $46{,}10$); posestratificada por barrio, $-110{,}42$ ($43{,}20$); calibrada, $-104{,}36$ ($42{,}73$). El sesgo baja un 19 % y un 24 % **pero no desaparece**: el barrio, los apartamentos y las personas explican poco de quién responde, que depende del ingreso. La varianza no crece sino que **baja**, porque esas variables sí explican parte del ingreso y los pesos varían poco (Kish $251{,}7$ de 258). En R, con 300 muestras, los sesgos salen $-135{,}2$, $-109{,}2$ y $-103{,}4$. Cambia la selectividad (`np.log(Y / 1200)` por `0.5 * np.log(Y / 1200)`) y mira cada sesgo.

### Imputar: completar lo que falta

Para la **no respuesta parcial** se **imputa** (*impute*): se reemplaza el dato faltante por un valor plausible. Con $n_r$ respondedores de $n$ hogares, hay cuatro métodos:

- **Media global**: se llena con $\bar y_r$.
- **Media de la clase** (aquí, el barrio).
- **Donante** (*hot deck*): se copia el valor de un respondedor al azar de la misma clase.
- **Modelo**: la predicción de una regresión, con o sin residuo aleatorio.

**Proposición 9.17** (la media imputada achata la varianza). Si los $n-n_r$ valores faltantes se reemplazan por la media $\bar y_r$ de los $n_r$ respondedores, la media del conjunto completo sigue siendo $\bar y_r$ y su varianza muestral es

$$
s_{\text{imp}}^2=\frac{n_r-1}{n-1}\,s_r^2,\tag{9.11}
$$

con $s_r^2$ la varianza de los respondedores.

**Demostración · [Proposición 9.17](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#mue09-prop-imputa).** La media del conjunto completo es $\big(n_r\bar y_r+(n-n_r)\bar y_r\big)/n=\bar y_r$. La suma de cuadrados alrededor de ella tiene $n_r$ términos de los respondedores, que suman $(n_r-1)s_r^2$, y $n-n_r$ términos nulos, de modo que $s_{\text{imp}}^2=(n_r-1)s_r^2/(n-1)$. $\blacksquare$

∎

La media global **tampoco corrige el sesgo** de la media. Resultados con 2 000 muestras de 1 000 hogares y 25 % de omisión del ingreso, mayor en La Loma y menor en el Sur:

| Método | Sesgo | Error estándar de la media | Desviación del ingreso |
|---|---|---|---|
| sin omisión (verdadero) | 0,5 | 27,5 | 901,8 |
| solo casos completos | −50,0 | 31,1 | 873,0 |
| media global | −50,0 | 31,1 | 755,9 |
| media de la clase | 0,6 | 32,3 | 787,0 |
| donante de la clase | 0,1 | 35,2 | 901,8 |

El donante conserva la distribución y la desviación, a cambio de más variabilidad en la media. Cada método **supone MAR dado el barrio**: si la omisión crece además con el ingreso (caso $s=1$ del laboratorio, MNAR), la media por clase y el donante quedan en $-98{,}8$ y $-99{,}3$, mejores que los $-155{,}6$ de los casos completos pero lejos de cero.

*Diagrama: **Cuatro maneras de ver el ingreso.** Una muestra de 1 000 hogares con 25 % de omisión: el histograma del ingreso verdadero, el que sale al imputar la media global (con un pico en la media y desviación de 747 contra 962), el de la media de la clase (cuatro picos) y el del donante, que conserva la forma casi igual a la verdadera.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#09-diagrama-8))

Tratar los datos completados como reales **aparenta más información de la que hay** y achica los errores estándar. La salida es la **imputación múltiple** (*multiple imputation*) de Rubin: se imputa $M$ veces con ruido, se estima en cada conjunto y se combina con $T=\bar U+(1+1/M)B$, con $\bar U$ la media de las varianzas dentro y $B$ la varianza entre los $M$ estimadores (se enuncia sin demostrar).

> **Laboratorio interactivo: Imputar el ingreso: elige imputación por la media, por clases o por un donante y mira cómo cambian la media, la varianza y el histograma del ingreso**
>
> El laboratorio sortea 1 000 hogares, hace que omitan el ingreso con la tasa que elijas (mayor en La Loma) y los completa con el método que elijas. La primera gráfica es el histograma del ingreso después de imputar, con el contorno del verdadero y los valores imputados resaltados; la segunda, las medias de 400 muestras. Con el deslizador $s$ la omisión depende también del ingreso. Antes de revelar, apuesta: ¿qué método conserva la desviación?
>
> Cada muestra es un MAS de 1 000 hogares. La omisión del ingreso es mayor en La Loma (barrio de ingresos altos) y menor en el Sur; con s > 0 depende además del propio ingreso. Las clases son los cuatro barrios, que se conocen en todo el marco. La imputación por la media usa los valores observados; el donante copia el ingreso de un hogar del mismo barrio que sí respondió.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#09-lab-3

## Errores de medición y del entrevistador

> **Imagínalo así.** Si un cocinero sirve siempre porciones más generosas, las diferencias entre mesas serán del cocinero y no de los comensales. En una encuesta, el entrevistador es el cocinero.

El **error de medición** (*measurement error*) es la diferencia entre el valor registrado y el verdadero: se recuerda mal el gasto, se redondea el ingreso, la pregunta se entiende de otra manera o se miente por vergüenza (el [cap. 10](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html) trata de eso). Una parte viene del **entrevistador** (el **efecto del entrevistador**, *interviewer effect*), que explica una pregunta de otro modo o anota distinto lo que oye.

El modelo más simple: el valor registrado es $y_i^{\text{obs}}=y_i+b_{k(i)}+e_i$, con $b_k$ el efecto del entrevistador $k$ (el mismo para todas sus entrevistas) y $e_i$ un error de cada respuesta. Se supone $b_k\sim N(\mu_b,\sigma_b^2)$ independientes y que los hogares se reparten al azar entre los entrevistadores (diseño **entrecruzado**, *interpenetrated*), $J=n/m$ entrevistadores con $m$ entrevistas cada uno.

**Proposición 9.18** (la varianza que agregan los entrevistadores). Con $\bar y^{\text{obs}}=\bar y+\bar b+\bar e$, donde $\bar b$ es el promedio de los $J$ efectos de entrevistador, $E(\bar y^{\text{obs}})-\bar Y=\mu_b$ y

$$
\operatorname{Var}(\bar y^{\text{obs}})=\frac{(1-f)S^2}{n}+\frac{\sigma_b^2\,m}{n}+\operatorname{Var}(\bar e).\tag{9.12}
$$

**Demostración · [Proposición 9.18](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#mue09-prop-entrevistador).** Como las entrevistas se asignan al azar, los $b_k$ son independientes de la muestra y de los $y_i$. Cada entrevistador tiene el mismo $m$, así que $\bar b=\frac1J\sum_{k=1}^Jb_k$ tiene media $\mu_b$ y varianza $\sigma_b^2/J=\sigma_b^2m/n$. Los tres sumandos son independientes y la varianza de $\bar y$ es la del [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html). $\blacksquare$

∎

El segundo término lleva $m$: **cada entrevistador que se carga de entrevistas multiplica su efecto**. Medido como correlación entre las respuestas de un mismo entrevistador, $\rho_{\text{int}}\approx\sigma_b^2/(\sigma_b^2+S^2)$, el aumento es, a grandes rasgos, el factor $1+(m-1)\rho_{\text{int}}$ de Kish, la misma forma que el efecto de diseño de los conglomerados ([cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html)); su base es $\operatorname{Var}(y^{\text{obs}})/n$, no la varianza de muestreo sola. Un $\rho_{\text{int}}$ minúsculo pesa porque se multiplica por $m-1$.

**Ejemplo 9.19** (cuántas entrevistas por persona). Con $n=400$, $S^2=902{,}01^2$ y entrevistadores que difieren $\sigma_b=50$ pesos ($\rho_{\text{int}}=0{,}003$): con $m=10$ la varianza sube $3{,}2\,\%$, con $m=40$, $12{,}8\,\%$ (de $1\,951$ a $2\,201$), y con $m=100$, $32\,\%$, en relación con la de muestreo sola; el factor de Kish, con otra base, da $2{,}8\,\%$, $11{,}9\,\%$ y $30{,}3\,\%$. Con $\sigma_b=100$ y $m=40$, sube el $51\,\%$. El sesgo común $\mu_b$ (por ejemplo $-40$ si todos redondean a la baja) no depende de $m$.

*Diagrama: **Varianza de la media según las entrevistas por entrevistador.** Con $n=400$ fijo, la razón de la varianza con efecto de entrevistador a la varianza sin él crece como una recta en $m$: con $\sigma_b=25$ casi no cambia, con $\sigma_b=50$ llega a 1,32 con 100 entrevistas por entrevistador, y con $\sigma_b=100$ a 2,28. A la derecha, el modelo y la fórmula.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#09-diagrama-9))

Contra esto hay diseño: **acotar la carga** de cada entrevistador, **asignar al azar** los hogares (para medir $\sigma_b$ sin confundirlo con el barrio), capacitar y supervisar, **reentrevistar** una submuestra para estimar cuánto cambia la respuesta (*response variance*).

> **Laboratorio interactivo: El efecto del entrevistador: mueve su sesgo y el número de entrevistas por entrevistador y mira cómo crece la varianza del promedio**
>
> El laboratorio sortea 400 hogares y, a cada entrevistador, le da un efecto $b_k\sim N(\mu_b,\sigma_b^2)$ que se suma a todas sus entrevistas. El deslizador de $\mu_b$ mueve el sesgo común, el de $\sigma_b$ lo que difieren entre sí y el de $m$ el reparto de las 400 entrevistas. La primera gráfica son 1 000 medias; la segunda, la varianza teórica descompuesta en la parte del muestreo y la de los entrevistadores. Predice antes: con $\mu_b=-40$, ¿qué cambia si pasas de 40 a 400 entrevistas por entrevistador, el sesgo, la varianza o los dos?
>
> Cada una de las 400 respuestas es el ingreso verdadero más el sesgo de su entrevistador: b_k ~ N(μ_b, σ_b²), el mismo para todas las entrevistas de esa persona. Los 400 hogares son un MAS y se reparten al azar entre n/m entrevistadores. Con m = 400 hay un solo entrevistador. La varianza de la media es (1 − f) S²/n + σ_b² m/n, y el sesgo común μ_b se suma a todo sin importar m.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#09-lab-4

## El error total: sesgo más varianza

El error cuadrático medio reúne las dos clases de error en un solo número, y es lo que se compara de verdad.

**Proposición 9.20** (el error cuadrático medio). Para un estimador $\hat\theta$ de $\theta$, $\operatorname{ECM}(\hat\theta)=E(\hat\theta-\theta)^2=\operatorname{Var}(\hat\theta)+\big(E\hat\theta-\theta\big)^2$.

**Demostración · [Proposición 9.20](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#mue09-prop-ecm).** Se suma y se resta $E\hat\theta$ dentro del cuadrado: $E[(\hat\theta-E\hat\theta)+(E\hat\theta-\theta)]^2=\operatorname{Var}(\hat\theta)+(E\hat\theta-\theta)^2+2(E\hat\theta-\theta)E(\hat\theta-E\hat\theta)$, y el último término es cero porque $E(\hat\theta-E\hat\theta)=0$. $\blacksquare$

∎

Para el ingreso medio, la varianza baja con $n$ como $S^2/n$ y el sesgo cuadrado $B^2$ no. Los dos se igualan en $n^*\approx S^2/B^2$ (sin la corrección por población finita). En la no respuesta de Valle Claro, $n^*=48$: reducir el sesgo rinde más que sumar entrevistas.

*Diagrama: **El error total como diana.** Cuatro dianas: poco sesgo y poca varianza (disparos juntos y en el centro), poco sesgo y mucha varianza (dispersos alrededor del centro), mucho sesgo y poca varianza (juntos pero lejos del centro) y mucho sesgo y mucha varianza. Más muestra encoge la dispersión, no acerca los disparos al centro. El error cuadrático medio es la varianza más el sesgo al cuadrado.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#09-diagrama-10))

Esto se llama el **error total de la encuesta** (*total survey error*): cobertura, muestreo, no respuesta, medición y procesamiento.

**Ejemplo 9.21** (el presupuesto de errores de Valle Claro). Las tres fuentes juntas, con $n=400$ del marco A, no respuesta con $b=1$ y entrevistadores con $\mu_b=-40$, $\sigma_b=50$ y $m=40$: sesgo por cobertura $-50{,}04$; por no respuesta dentro del marco A, $-123{,}93$ (menor que $-136{,}82$ porque el marco ya no tiene a las nuevas, que ganan más); por entrevistadores, $-40$. Suman $-213{,}97$. La varianza es $1\,880{,}7$ de muestreo más $250{,}0$ de entrevistadores. El error cuadrático medio es $47\,916$ (raíz $218{,}9$) y el sesgo cuadrado es el $95{,}6\,\%$. **El error estándar que la fórmula del [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html) reportaría es $43{,}4$ pesos ($46{,}2$ con los entrevistadores); el error típico real, $218{,}9$, es cinco veces mayor.** Los sesgos interactúan, así que la suma es aproximada.

Reportar solo el margen de muestreo es reportar lo más pequeño: una encuesta honesta informa además la tasa de respuesta, los ajustes de peso, el marco y el error de medición.

> **En la práctica.** **Dónde vive el error ajeno al muestreo.** Las encuestas de hogares de los institutos de estadística publican el peso de cada hogar ya ajustado por no respuesta y calibrado a proyecciones de población por edad, sexo y región; Las tasas de respuesta telefónicas y en línea han caído por décadas, y la calibración (*raking*) es central en las encuestas electorales. En software, `survey` de R (Lumley) tiene `postStratify`, `rake` y `calibrate`, y `samplics` pondera en Python; para imputación múltiple están `mice` en R y la imputación iterativa de `scikit-learn` y `statsmodels`.

## Ejercicios

**Ejercicio 9.1** ★☆☆. El registro de Valle Claro cubre 8 887 hogares con ingreso medio de 1 443,78 pesos y las 951 viviendas nuevas que faltan ganan 1 961,45. Calcula el sesgo de la media del marco con [(9.1)](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#eq:mue09-sesgo-cob).

**Pista.** $W_f=951/9\,838$.

**Solución.** $0{,}0967\,(1\,443{,}78-1\,961{,}45)=-50{,}04$ pesos.

**Ejercicio 9.2** ★☆☆. De 400 hogares, 280 responden a la primera con media 1 380 pesos; de los 120 restantes se sigue a 40 con éxito, con media 1 800. Calcula $\bar y^*$ de [(9.6)](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#eq:mue09-hh).

**Pista.** Cada uno de los 40 representa a $K=3$ hogares.

**Solución.** $(280\cdot1\,380+120\cdot1\,800)/400=1\,506$ pesos.

**Ejercicio 9.3** ★☆☆. Clasifica en MCAR, MAR o MNAR: (a) todos los hogares omiten el ingreso con la misma probabilidad; (b) lo omiten más en La Loma, sin más diferencias; (c) lo omiten más los que más ganan, aun dentro del mismo barrio.

**Pista.** ¿De qué depende la probabilidad de omitir?

**Solución.** (a) MCAR, (b) MAR dado el barrio, (c) MNAR.

**Ejercicio 9.4** ★★☆. Demuestra que, si todos los hogares ganan lo mismo $c$, la media con multiplicidad $\sum_sy_j/k_j\big/\sum_s1/k_j$ devuelve $c$, y que la media ingenua de las entradas es $\sum_ik_iy_i/\sum_ik_i$, que cuenta cada hogar $k_i$ veces.

**Pista.** Si $y_j=c$, el numerador es $c\sum1/k_j$.

**Solución.** El cociente es $c\sum1/k_j\big/\sum1/k_j=c$. La media ingenua da más peso a los hogares con $k_i$ grande: con $k_i=2$ en los apartamentos del Centro sale $1\,537{,}20$ en lugar de $1\,493{,}82$.

**Ejercicio 9.5** ★★☆. Con $n=1\,000$ y 750 respondedores de desviación 872,97, calcula con [(9.11)](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html#eq:mue09-imput) la desviación del conjunto con la media imputada. ¿Con qué omisión baja a la mitad?

**Pista.** $s_{\text{imp}}=s_r\sqrt{(n_r-1)/(n-1)}$.

**Solución.** $872{,}97\sqrt{749/999}=755{,}9$. La mitad pide $(n_r-1)/(n-1)=1/4$: una omisión de $75\,\%$.

**Ejercicio 9.6** ★★★. Demuestra que el $K$ que minimiza el producto varianza por costo de Hansen-Hurwitz, con $C=n\,(c_0+c_2W_{nr}/K)$, es $K^*=\sqrt{c_2\,[V_1-W_{nr}S_{nr}^2]\big/(c_0S_{nr}^2)}$, con $V_1=(1-f)S^2$. Calcula $K^*$ con $c_2/c_0=20$ en Valle Claro ($V_1=780\,600$, $W_{nr}=0{,}30$, $S_{nr}=1\,059{,}3$).

**Pista.** Deriva $\big(V_1-W_{nr}S_{nr}^2+W_{nr}S_{nr}^2K\big)\big(c_0+c_2W_{nr}/K\big)$ respecto de $K$.

**Solución.** Igualando a cero queda $W_{nr}S_{nr}^2c_0=c_2W_{nr}(V_1-W_{nr}S_{nr}^2)/K^2$, que da $K^*$. Con $W_{nr}S_{nr}^2=336\,600$ y $S_{nr}^2=1\,122\,000$, el cociente interno es $0{,}396$ y $K^*=\sqrt{20\cdot0{,}396}=2{,}8$: el $K=3$ del ejemplo es casi óptimo.

**Ejercicio 9.7** ★★★. Con $n=400$, $\sigma_b=50$ y varianza de muestreo $1\,951{,}4$, ¿cuántas entrevistas por entrevistador, como máximo, si el efecto de los entrevistadores no debe subir la varianza más de $10\,\%$? ¿Cuántos entrevistadores hacen falta?

**Pista.** Pide $\sigma_b^2m/n\le0{,}1\cdot1\,951{,}4$.

**Solución.** $m\le0{,}1\cdot1\,951{,}4\cdot400/2\,500=31{,}2$, o sea $m=31$, y $400/31=12{,}9$: al menos 13 entrevistadores.

## Con la IA

### Prompt para la IA: Diagnostica los errores ajenos al muestreo de mi encuesta

```
Te cuento el diseño de una encuesta (población objetivo, marco, método de contacto, tasa de respuesta, preguntas sensibles y número de entrevistadores). Revisa en orden: quién queda fuera del marco y si se parece a quien está; si hay entradas duplicadas o ajenas; cuánta no respuesta hay y de qué variables conocidas depende; qué ajuste propones y qué supuesto (MAR o MNAR) esconde; cuántas entrevistas hace cada entrevistador. Dime qué fuente de error domina y qué mediría primero.
```

## La idea clave

La falta de cobertura y la no respuesta tienen el mismo sesgo, el peso de lo que falta por cuánto se diferencia de lo que hay, y no depende de $n$. Hartley con un segundo marco y Hansen-Hurwitz con una submuestra de no respondientes lo corrigen **en el diseño** y sin sesgo, con más varianza; las clases de ponderación, la calibración y la imputación lo corrigen **con un modelo** y solo hasta donde las variables auxiliares explican la respuesta. El error cuadrático medio es la varianza más el sesgo al cuadrado, y cuando el sesgo domina, más muestra no compra precisión. **El error ajeno al muestreo no baja con el tamaño de la muestra: se previene en el diseño o se corrige con un modelo.**

## Pruébate

### Pruébate

- **¿De qué depende el sesgo por cobertura?**
  Respuesta: De $W_f(\bar Y_A-\bar Y_f)$: lo que falta y cuánto se diferencia de lo que hay, no de $n$.
- **¿Cómo se corrige un duplicado?**
  Respuesta: Con peso $1/k$ para el hogar con $k$ entradas, lo que exige conocer $k$.
- **¿Diferencia entre MAR y MNAR?**
  Respuesta: En MAR la omisión depende solo de lo observado y se corrige con eso; en MNAR depende del propio valor que falta.
- **¿Qué hace la media imputada con la varianza?**
  Respuesta: La multiplica por $(n_r-1)/(n-1)$: la achata.
- **¿Por qué el error estándar subestima el error real?**
  Respuesta: Solo recoge la varianza de muestreo y deja fuera el sesgo de cobertura, no respuesta y medición.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la regresión y posestratificación multinivel (MRP, *multilevel regression and poststratification*) y cómo corrige encuestas con mucha no respuesta?
   Pista: busca «multilevel regression and poststratification Gelman».
2. ¿Cómo funciona la imputación múltiple por ecuaciones encadenadas (MICE, *multiple imputation by chained equations*)?
   Pista: busca «multiple imputation by chained equations van Buuren».
3. ¿Cómo se estima la propensión a responder para formar clases de ponderación?
   Pista: busca «response propensity weighting adjustment».
4. ¿Cómo se estima el componente de medición del error total (reentrevistas, estudios de validación)?
   Pista: busca «reinterview study measurement error survey».

## Para saber más

### Para saber más

- [Paquete survey](https://cran.r-project.org/package=survey) · análisis de encuestas con diseño complejo en R, con postStratify, rake y calibrate, en inglés
- [samplics](https://samplics-org.github.io/samplics/) · muestreo, ponderación y estimación de encuestas en Python, en inglés
- [Participation bias](https://en.wikipedia.org/wiki/Participation_bias) · el sesgo por no respuesta y sus causas, en inglés
- [Imputation (statistics)](https://en.wikipedia.org/wiki/Imputation_%28statistics%29) · los métodos de imputación y la imputación múltiple, en inglés
- [Iterative proportional fitting](https://en.wikipedia.org/wiki/Iterative_proportional_fitting) · el raking, en inglés
- [mice](https://cran.r-project.org/package=mice) · imputación múltiple por ecuaciones encadenadas en R, en inglés
