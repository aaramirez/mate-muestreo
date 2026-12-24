---
titulo: "Muestreo de aceptación por atributos"
curso: "Muestreo y control de calidad"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Muestreo de aceptación por atributos

*Cada semana llegan a la embotelladora lotes de 5 000 tapas. Abrirlas todas con la lupa cuesta días y, además, no sería infalible; aceptarlas sin mirar es apostar la línea. El camino intermedio es sacar 80 tapas al azar y rechazar el lote si hay tres defectuosas o más. Ese plan acepta el 95,3 % de los lotes con 1 % de defectuosas, pero también acepta el 23 % de los que traen 5 %: no es una prueba de que el lote esté bien, es una apuesta con probabilidades conocidas. Este capítulo calcula esas probabilidades (la curva característica de operación), muestra cómo se escoge el plan para que proteja al productor y al consumidor en los puntos que ambos firman, compara el plan simple con el doble y con el secuencial de Wald (el simple pide 132 tapas siempre; el de Wald, en promedio, de 71 a 85 en los dos puntos del contrato), lee de pasada las tablas de las normas y calcula qué calidad sale cuando los lotes rechazados se inspeccionan enteros.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta aquí el curso estimó parámetros de una población: un total, una media, una proporción. En esta parte final la pregunta cambia: ya no se quiere un número sino una **decisión sobre un lote**: ¿se recibe o se devuelve? El azar de la selección es el mismo, pero el resultado es una regla de decisión y lo que se calcula es su **probabilidad de acertar**. Del [cap. 11](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html) se usa la idea de tolerancia y del [cap. 12](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html) la de que toda regla de vigilancia se evalúa por sus probabilidades de error; las distribuciones binomial e hipergeométrica y su relación están en [Probabilidad](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html), y el lenguaje de riesgos de primera y segunda especie, en [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html).

**Observación 13.1** (Las tapas del proveedor). La embotelladora ficticia de los capítulos 11 y 12 compra las tapas a un proveedor. Los lotes llegan de **$N=5\,000$ tapas**. Una tapa es **defectuosa** si no cierra bien (el atributo es de sí o no: cierra o no cierra). Si el lote tiene una fracción $p$ de defectuosas, tiene $D=Np$ tapas defectuosas. El plan de recepción de la embotelladora, que recorre todo el capítulo, es el **plan simple $(n,c)=(80,2)$**: se sacan 80 tapas al azar, se cuentan las defectuosas $d$ y se acepta el lote si $d\le2$. Todo es ficticio, como se dijo en el [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html).

## Ventajas, desventajas, campos de aplicación y el problema de los litigios

> **Imagínalo así.** Un comprador de fruta mete la mano en tres cajas de un camión de cien. Si encuentra mucha fruta golpeada, devuelve el camión; si poca, lo recibe. Decide con lo que vio y acepta que a veces se equivoca. El muestreo de aceptación es esa mano en la caja, con las probabilidades de equivocarse calculadas de antemano.

El **muestreo de aceptación** (*acceptance sampling*) es la inspección de una muestra de un lote para decidir si el lote se acepta o se rechaza. Se usa en la recepción de materias primas, en la inspección final de lo producido y en cualquier punto donde un lote cambia de dueño. Frente a inspeccionar todo (**inspección al 100 %**) tiene ventajas claras:

- **Cuesta menos**: con $n=80$ de $5\,000$ se mira el 1,6 % de las tapas.
- **Es la única opción si la prueba destruye** la unidad (una tapa sometida a torsión hasta romperla no se puede vender).
- **Presiona al proveedor**: lo que se rechaza se devuelve entero.

Y desventajas que hay que decir sin rodeos:

- **Hay riesgo**: se aceptarán lotes malos y se rechazarán lotes buenos, y eso es una propiedad del método, no una falla del inspector.
- **Es una barrera al final, no una mejora**: Deming insistía en que inspeccionar no crea calidad; la crea quien hace el proceso.
- **No sirve de mucho si la calidad es casi perfecta** ni si el lote es heterogéneo (los lotes mezclados de varios turnos violan el muestreo al azar).

### El problema de los litigios

Un plan de aceptación es un **contrato**. Productor y consumidor fijan, antes de que llegue ningún lote, qué se muestrea, cuánto, y qué cuenta como aceptación. Eso previene un tipo de disputa: la que nace cuando el lote rechazado «seguro estaba bien» y el proveedor reclama, o cuando el lote aceptado resultó malo en la línea y el consumidor reclama. Dos fuentes concretas de litigio se previenen en el contrato:

1. **Quién saca la muestra y cómo.** Si el proveedor elige las 80 tapas, elegirá las mejores. La muestra debe sacarse al azar y por el comprador, como en los capítulos 1 y 2.
2. **Los reintentos.** Si un lote rechazado se vuelve a someter hasta que pase, el riesgo del consumidor se infla. Con el plan de las tapas, un lote con 5 % de defectuosas se acepta una vez de cada cuatro (0,2306); si se permite repetir hasta tres veces, la probabilidad de que algún intento lo acepte sube a $1-(1-0{,}2306)^3=0{,}5446$. Los lotes rechazados no se «re-muestrean»: se devuelven o se inspeccionan enteros.

*Diagrama: **El procedimiento de recepción.** Llega el lote de 5 000 tapas, se saca una muestra al azar de 80, se inspecciona y se cuentan las defectuosas $d$. Si $d\le c=2$ se acepta; si no, se rechaza, y el lote rechazado se devuelve o se inspecciona al ciento por ciento sustituyendo los defectuosos. El plan queda definido por tres decisiones: $n$, $c$ y qué se hace con lo rechazado.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#13-diagrama-1))

## La curva característica de operación: riesgo del productor y del consumidor

El dato que describe a un plan no es su nombre sino su **curva característica de operación** (*operating characteristic curve*, **curva CO** o curva OC): la probabilidad de aceptar el lote, $P_a$, como función de la calidad del lote. Para un lote con fracción defectuosa $p$ y un plan $(n,c)$ simple:

**Definición 13.2** (probabilidad de aceptación). Para el plan simple $(n,c)$ y un lote de calidad $p$, la **probabilidad de aceptación** es $P_a(p)=P(d\le c)$, donde $d$ es el número de defectuosas en la muestra. La gráfica de $P_a$ contra $p$ es la curva característica del plan.

Hay dos modelos exactos para $d$, según qué se esté inspeccionando:

- **Tipo A** (el lote es lo que importa, un lote finito aislado): la muestra se saca sin reemplazo de un lote de $N$ con $D=Np$ defectuosas, y $d$ es **hipergeométrica**,

$$
P_a(p)=\sum_{k=0}^{c}\frac{\binom Dk\binom{N-D}{n-k}}{\binom Nn} .\tag{13.1}
$$

- **Tipo B** (los lotes salen de un proceso continuo con fracción defectuosa $p$ y lo que importa es el proceso): cada unidad es defectuosa con probabilidad $p$ independiente, y $d$ es **binomial**,

$$
P_a(p)=\sum_{k=0}^{c}\binom nk p^k(1-p)^{n-k} .\tag{13.2}
$$

Una es el límite de la otra cuando el lote es grande frente a la muestra.

**Proposición 13.3** (de la hipergeométrica a la binomial). Si $N\to\infty$ con $D/N\to p$ y $n$ y $k$ fijos, entonces $\binom Dk\binom{N-D}{n-k}\big/\binom Nn\to\binom nk p^k(1-p)^{n-k}$.

**Demostración · [Proposición 13.3](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#mue13-prop-limite).** Escribe el cociente como $\binom nk\dfrac{D(D-1)\cdots(D-k+1)\;(N-D)(N-D-1)\cdots(N-D-n+k+1)}{N(N-1)\cdots(N-n+1)}$. El numerador tiene $k+(n-k)=n$ factores y el denominador también. Cada factor $D-i$ dividido entre $N$ tiende a $p$ y cada $N-D-j$ dividido entre $N$ tiende a $1-p$, y cada $N-m$ dividido entre $N$ tiende a 1. Al repartir una $N$ a cada factor queda $\binom nk\,p^k(1-p)^{n-k}$ en el límite. $\blacksquare$

∎

Con $N=5\,000$ y $n=80$ la diferencia es mínima: en $p=2\,\%$ la binomial da $P_a=0{,}7844$ y la hipergeométrica $0{,}7853$. Con un lote de 200 tapas, donde la muestra es el 40 %, la hipergeométrica da $0{,}0149$ en $8\,\%$ contra $0{,}0404$ de la binomial: es más empinada porque la varianza de $d$ se multiplica por $(N-n)/(N-1)$, el factor de corrección del [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html). El capítulo usa la binomial, salvo que el lote sea chico.

*Diagrama: **La curva característica del plan $(80,2)$.** En el eje horizontal la fracción defectuosa del lote, en el vertical la probabilidad de aceptar. La curva ideal sería un escalón (aceptar todo lote con menos de 3 %, rechazar el resto), punteado. La curva real nace en 1, pasa por $0{,}9534$ en $p=1\,\%$ y por $0{,}10$ en $p=6{,}52\,\%$, y baja a casi cero hacia el 12 %. Lo que falta para llegar a 1 en el $p$ bueno es el riesgo del productor; la altura en el $p$ malo, el del consumidor.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#13-diagrama-2))

### Los dos riesgos

Como cualquier regla de decisión basada en una muestra, el plan se equivoca de dos maneras, y las dos tienen nombre. Cada riesgo es el error de una prueba de hipótesis sobre el lote, idea con la que cierra el capítulo:

- El **riesgo del productor** (*producer's risk*, $\alpha$) es la probabilidad de rechazar un lote **bueno**. Se mide en un nivel de calidad que el productor considera bueno, el **nivel de calidad aceptable** (**NCA**, *acceptable quality level*, AQL; las normas actuales lo llaman también *acceptance quality limit*): $\alpha=1-P_a(p_0)$.
- El **riesgo del consumidor** (*consumer's risk*, $\beta$) es la probabilidad de aceptar un lote **malo**. Se mide en un nivel de calidad que el consumidor considera inaceptable, la **calidad límite** (**CL**, *limiting quality* o *rejectable quality level*, también llamado LTPD, *lot tolerance percent defective*): $\beta=P_a(p_1)$.

Son los riesgos de primera y segunda especie de [Neyman-Pearson](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html), con $H_0\colon p=p_0$ (lote bueno) contra $H_1\colon p=p_1$. Con el plan de las tapas y $p_0=1\,\%$, el riesgo del productor es $\alpha=1-0{,}9534=0{,}0466$ (casi el 5 % de convención), y la calidad límite que le corresponde a $\beta=0{,}10$ es $p_1=6{,}52\,\%$. No hay plan con muestra finita que acepte todos los buenos y rechace todos los malos: la única forma de acercarse al escalón ideal es aumentar $n$, y cuesta.

Que la curva baje siempre con $p$ lo asegura una fórmula que se usará de nuevo al final del capítulo.

**Lema 13.4** (la derivada de la probabilidad de aceptación). Sea $Y\sim\text{Bin}(n-1,p)$. En el modelo binomial, $\dfrac{d}{dp}P_a(p)=-n\,P(Y=c)$. En particular $P_a$ es estrictamente decreciente en $p\in(0,1)$.

**Demostración · [Lema 13.4](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#mue13-lema-deriv).** Deriva término a término $\sum_{k\le c}\binom nk p^k(1-p)^{n-k}$: cada sumando da $\binom nk\big[kp^{k-1}(1-p)^{n-k}-(n-k)p^k(1-p)^{n-k-1}\big]$. Con $k\binom nk=n\binom{n-1}{k-1}$ y $(n-k)\binom nk=n\binom{n-1}{k}$, el sumando es $n\,[\,b(k-1)-b(k)\,]$, con $b(j)=\binom{n-1}{j}p^j(1-p)^{n-1-j}$ y $b(-1)=0$. La suma telescópica de $k=0$ a $c$ vale $n\,[\,b(-1)-b(c)\,]=-n\,b(c)$. $\blacksquare$

∎

> **Laboratorio interactivo: Mueve n y el número de aceptación c y mira cómo cambia la curva característica y los dos riesgos**
>
> El laboratorio dibuja la curva característica del plan $(n,c)$ con el modelo binomial o con la hipergeométrica de un lote de 5 000 o de 200 tapas. Marca el riesgo del productor en el nivel de calidad aceptable (1 %), la calidad límite donde $P_a=0{,}10$ y el $p$ que eliges arrastrando sobre la gráfica. El botón «Sortear 1 000 lotes» saca, con semilla, 1 000 muestras de lotes con ese $p$ y dibuja la fracción aceptada junto al valor exacto. La lectura da $\alpha$, el $P_a$ en 5 %, la calidad límite y la simulación. Prueba subir $n$ con $c$ fijo, y luego $c$ con $n$ fijo: ¿cuál de los dos mueve la calidad límite y cuál endereza la curva? ¿Cuántas tapas hacen falta para que $\alpha$ y $\beta$ sean ambos menores que 0,05 con las exigencias de 1 % y 6,5 %?
>
> Arrastra sobre la gráfica o usa el deslizador de p. El riesgo del productor es lo que le falta a la curva para llegar a 1 en el nivel de calidad aceptable (1 %); el del consumidor es la altura de la curva en la calidad límite, que aquí es el p donde Pa baja a 0,10. Con el modelo del lote de 200 tapas, n no puede pasar de 200.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#13-lab-1

*Diagrama: **Tipo A y tipo B.** Tres curvas del plan $(80,2)$: la binomial (azul), la hipergeométrica de un lote de 5 000 tapas (verde punteada, casi encimada) y la hipergeométrica de un lote de 200 tapas (roja), más empinada porque la muestra es el 40 % del lote. Con lotes grandes frente a la muestra las dos formas coinciden.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#13-diagrama-3))

## Plan simple: procedimiento general, NCA y calidad límite

El plan simple $(n,c)$ ya se definió. Falta decir **cómo se elige**. Los contratos no dicen «$n=80$ y $c=2$»: dicen «el consumidor acepta 5 % de riesgo con 1 % de defectuosas y no más de 10 % de riesgo con 5 %». Esos dos puntos de la curva, $(p_0,1-\alpha)$ y $(p_1,\beta)$, determinan el plan.

**El procedimiento general.** Se fijan $p_0$, $\alpha$, $p_1$ y $\beta$. Para cada $c=0,1,2,\dots$ se buscan el menor $n$ que cumple $P_a(p_1)\le\beta$ (llamémoslo $n_\beta$, protege al consumidor) y el mayor $n$ que cumple $P_a(p_0)\ge1-\alpha$ ($n_\alpha$, protege al productor). Como $P_a$ baja con $n$ en los dos puntos, el plan cumple los dos contratos si y solo si $n_\beta\le n_\alpha$, y el plan mínimo es $n=n_\beta$. El primer $c$ para el que esto pasa da el plan.

**Ejemplo 13.5** (el plan para $p_0=1\,\%$, $\alpha=0{,}05$, $p_1=5\,\%$, $\beta=0{,}10$). Con $c=0$ hacen falta $n_\beta=45$ tapas para que $P_a(5\,\%)\le0{,}10$ (porque $0{,}95^n\le0{,}10$ pide $n\ge44{,}9$), pero $P_a(1\,\%)=0{,}99^n\ge0{,}95$ pide $n\le5$: no hay plan. Con $c=1$ y $c=2$, $n_\beta=77$ y $105$ contra $n_\alpha=35$ y $82$: tampoco. Con $c=3$, $n_\beta=132$ y $n_\alpha=137$: sirven $n=132$ a $137$. El **plan mínimo es $(132,3)$**, con $P_a(1\,\%)=0{,}9557$ y $P_a(5\,\%)=0{,}0992$. El plan $(80,2)$ de las tapas es más barato (80 contra 132) a cambio de proteger menos al consumidor: cumple $\alpha\approx0{,}047$ pero en $p=5\,\%$ acepta el 23 % de los lotes.

*Diagrama: **Cómo se calcula el plan.** A la izquierda, el flujo: fijar los dos puntos, y para cada $c$ buscar $n_\beta$ y $n_\alpha$; si $n_\beta\le n_\alpha$ el plan existe y es $n=n_\beta$; si no, se prueba con $c+1$. A la derecha, la búsqueda para $p_0=1\,\%$, $p_1=5\,\%$: con $c=0$, 1 y 2 no existe plan, y con $c=3$ sirven los $n$ de 132 a 137.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#13-diagrama-4))

**La forma de la curva.** Dos perillas, dos efectos distintos. Subir $n$ con $c$ fijo **corre la curva a la izquierda y la endereza**: exige más calidad y discrimina mejor. Subir $c$ con $n$ fijo **la corre a la derecha** sin cambiar mucho su pendiente: acepta más. Para endurecer sin cambiar la discriminación se sube $n$ y $c$ juntos.

*Diagrama: **El efecto de $n$ y de $c$.** A la izquierda, tres planes con $c=2$ y $n=40$, 80 y 160: la curva se endereza y se corre a la izquierda. A la derecha, tres planes con $n=80$ y $c=0$, 2 y 4: la curva se desplaza a la derecha con casi la misma pendiente.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#13-diagrama-5))

## Plan doble y plan múltiple

Un lote muy bueno se acepta con cualquier muestra pequeña, y uno muy malo se rechaza igual. El **plan doble** (*double sampling plan*) aprovecha eso: se saca una primera muestra chica y solo si es dudosa se saca una segunda. Los parámetros son $(n_1,c_1,r_1\,|\,n_2,c_2)$:

1. Se saca una muestra de $n_1$ y se cuenta $d_1$.
2. Si $d_1\le c_1$ se **acepta**; si $d_1\ge r_1$ se **rechaza**.
3. Si $c_1<d_1<r_1$, se saca otra de $n_2$, con $d_2$ defectuosas, y se acepta si $d_1+d_2\le c_2$, y se rechaza si no.

El de las tapas es $(50,0,3\,|\,50,3)$: se acepta con 0 defectuosas en las primeras 50, se rechaza con 3 o más, y con 1 o 2 se saca una segunda muestra de 50 y se acepta si el total es a lo más 3.

*Diagrama: **El plan doble de las tapas.** La primera muestra de 50 tiene tres salidas: aceptar con $d_1=0$, rechazar con $d_1\ge3$ o seguir con $d_1\in\{1,2\}$. La segunda muestra de 50 decide con el total: aceptar si $d_1+d_2\le3$, rechazar con 4 o más.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#13-diagrama-6))

Se acepta por tres caminos disjuntos, y la probabilidad de aceptar y el número medio de tapas inspeccionadas salen de sumar:

$$
P_a=P(d_1\le c_1)+\sum_{j=c_1+1}^{r_1-1}P(d_1=j)\,P(d_2\le c_2-j),\tag{13.3}
$$

$$
\text{ASN}=n_1+n_2\,P(c_1<d_1<r_1).\tag{13.4}
$$

El **número medio de unidades inspeccionadas** (**ASN**, *average sample number*) es $n_1$ siempre más $n_2$ cuando se necesita la segunda muestra, y esa probabilidad depende de $p$. Con $p=2\,\%$ salen $P_a=0{,}8433$ y $\text{ASN}=77{,}87$ (el ejercicio 4 los calcula a mano).

Con $p=1\,\%$ el doble acepta el 97,5 % y gasta 69,06 tapas por lote; con $p=8\,\%$ acepta el 4,25 % y gasta 60,53. La protección es casi la del simple $(80,2)$ y la cantidad promedio queda por debajo de 80 en todas partes; el ahorro es mayor cuando el lote es muy bueno o muy malo, y casi nulo en la zona de duda ($p=3\,\%$: 79,64).

**Plan múltiple** (*multiple sampling plan*). Es el mismo esquema con más de dos muestras (hasta siete en las tablas clásicas): en cada paso se acepta, se rechaza o se sigue, con límites acumulados. Reduce más la muestra media, pero se vuelve difícil de administrar. El caso límite, una unidad por paso, es el secuencial de la sección siguiente.

*Diagrama: **Doble contra simple.** A la izquierda, las dos curvas características, casi juntas. A la derecha, el número medio de tapas inspeccionadas: 80 fijo en el simple; 50 cuando el lote es muy bueno o muy malo y hasta 79,64 en $p=3\,\%$ en el doble.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#13-diagrama-7))

> **Laboratorio interactivo: Plan doble contra plan simple con la misma curva característica: mira el número medio de tapas inspeccionadas por cada uno según la calidad del lote**
>
> El laboratorio dibuja, con deslizadores, un plan simple $(n,c)$ y uno doble $(n_1,c_1,r_1\,|\,n_2,c_2)$: arriba las dos curvas características, abajo el número medio de tapas inspeccionadas (el simple es una recta). El botón «Sortear 2 000 lotes» saca, con semilla, lotes con el $p$ elegido y compara lo observado con la fórmula [(13.3)](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#eq:mue13-doble). La lectura da, en ese $p$, la diferencia de $P_a$ y las tapas ahorradas. Mueve $c_2$ hasta que las dos curvas casi coincidan; luego mueve $r_1$ y mira cuándo el doble deja de ahorrar. ¿Para qué calidad del lote el ahorro es máximo, y para cuál es nulo?
>
> El plan doble acepta si d₁ ≤ c₁, rechaza si d₁ ≥ r₁ y, entre los dos, saca la segunda muestra y acepta si d₁ + d₂ ≤ c₂. Con los valores iniciales (50, 0, 3, 50, 3) las dos curvas son casi la misma; mueve alguno y mira la diferencia de protección y de tapas inspeccionadas. Si r₁ ≤ c₁, se corrige a c₁ + 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#13-lab-4

### Práctica (en la terminal): Dibuja la curva característica del plan simple y del doble de las tapas con AcceptanceSampling en R, o con scipy.stats.binom y hypergeom, y compara cuántas tapas inspecciona cada uno

Vas a calcular las probabilidades de aceptar de los dos planes, el número medio de tapas del doble, y a comprobar con una simulación que la fórmula [(13.3)](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#eq:mue13-doble) es correcta. Trabaja en la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html), con el entorno activado:

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. Guarda este programa como `aceptacion_tapas.py` en la carpeta.

```
"""Curva característica de un plan simple y de uno doble para las tapas del proveedor (lotes de 5 000).
Uso: python aceptacion_tapas.py   (en la carpeta muestreo, con el entorno activado; escribe aceptacion_tapas.png)
"""
import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

N = 5000
ps = np.linspace(0, 0.12, 241)

def pa_simple(p, n=80, c=2, tipo="B"):
    if tipo == "B":                      # binomial: el lote sale de un proceso largo
        return stats.binom.cdf(c, n, p)
    D = np.round(N * p).astype(int)      # hipergeométrica: un lote de N con D defectuosas
    return stats.hypergeom.cdf(c, N, D, n)

def doble(p, n1=50, c1=0, r1=3, n2=50, c2=3):
    b1, b2 = stats.binom(n1, p), stats.binom(n2, p)
    medio = range(c1 + 1, r1)
    pa = b1.cdf(c1) + sum(b1.pmf(d) * b2.cdf(c2 - d) for d in medio)
    asn = n1 + n2 * sum(b1.pmf(d) for d in medio)
    return pa, asn

print("   p     simple(B)  simple(A)   doble    ASN doble")
for p in (0.01, 0.02, 0.03, 0.05, 0.08):
    pa, asn = doble(p)
    print(f"{p:6.3f}   {pa_simple(p):.4f}     {pa_simple(np.array([p]), tipo='A')[0]:.4f}    {pa:.4f}     {asn:6.2f}")

# Dos puntos de la curva del plan simple
p95 = ps[np.argmin(np.abs(pa_simple(ps) - 0.95))]
fino = np.linspace(0, 0.12, 120001)
p10 = fino[np.argmin(np.abs(pa_simple(fino) - 0.10))]
print(f"Pa = 0,10 en p = {p10:.4f}; riesgo del productor en 1 %: {1 - pa_simple(0.01):.4f}")

# Simulación (semilla 2026): 20 000 lotes con p = 3 % por el plan doble
rng = np.random.default_rng(2026)
p, R = 0.03, 20000
d1 = rng.binomial(50, p, R)
d2 = rng.binomial(50, p, R)
acepta = (d1 == 0) | (((d1 >= 1) & (d1 <= 2)) & (d1 + d2 <= 3))
inspeccionadas = 50 + 50 * ((d1 >= 1) & (d1 <= 2))
print(f"simulado con p = 3 %: Pa = {acepta.mean():.4f} (exacta {doble(p)[0]:.4f}), tapas por lote = {inspeccionadas.mean():.2f} (exacta {doble(p)[1]:.2f})")

fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
ejes[0].plot(ps, pa_simple(ps), label="simple n = 80, c = 2")
ejes[0].plot(ps, [doble(q)[0] for q in ps], "--", label="doble 50 (0, 3) + 50 (3)")
ejes[0].set_xlabel("fracción defectuosa del lote, p")
ejes[0].set_ylabel("probabilidad de aceptar")
ejes[0].legend()
ejes[1].axhline(80, label="simple: 80")
ejes[1].plot(ps, [doble(q)[1] for q in ps], "--", label="doble: ASN")
ejes[1].set_xlabel("fracción defectuosa del lote, p")
ejes[1].set_ylabel("tapas inspeccionadas en promedio")
ejes[1].legend()
plt.tight_layout()
plt.savefig("aceptacion_tapas.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python aceptacion_tapas.py
```

3. El mismo cálculo en R con el paquete `AcceptanceSampling` (en R instalado: `install.packages("AcceptanceSampling")`; en el navegador, en [webR](https://webr.r-wasm.org/latest/), donde el paquete sí está disponible: `webr::install("AcceptanceSampling")`). Guarda este guion como `aceptacion_tapas.R`:

```
# Plan simple y plan doble de las tapas con el paquete AcceptanceSampling
# Uso: Rscript aceptacion_tapas.R   (en la carpeta muestreo)
library(AcceptanceSampling)
pd <- c(0.01, 0.02, 0.03, 0.05, 0.08)

simple <- OC2c(n = 80, c = 2, type = "binomial", pd = pd)
lote   <- OC2c(n = 80, c = 2, type = "hypergeom", N = 5000, pd = pd)
doble  <- OC2c(n = c(50, 50), c = c(0, 3), r = c(3, 4), type = "binomial", pd = pd)
print(round(data.frame(p = pd, simple = simple@paccept, simple_lote = lote@paccept, doble = doble@paccept), 4))

# ¿cumple el plan simple las dos exigencias del contrato?
print(assess(OC2c(80, 2), PRP = c(0.01, 0.95), CRP = c(0.0652, 0.10)))

# Búsqueda del plan simple mínimo con p0 = 1 %, alfa = 0,05, p1 = 5 %, beta = 0,10
print(find.plan(PRP = c(0.01, 0.95), CRP = c(0.05, 0.10), type = "binomial"))

# Curva completa y figura
curva <- seq(0, 0.12, by = 0.0025)
png("aceptacion_tapas_R.png", width = 700, height = 450)
plot(OC2c(80, 2, pd = curva), type = "l", main = "Curva característica: simple n = 80, c = 2")
dev.off()
```

```
Rscript aceptacion_tapas.R
```

**Qué observar:** el doble inspecciona en promedio menos de 80 tapas en todo $p$: 69,06 en $p=1\,\%$, 77,87 en $2\,\%$, 79,64 en $3\,\%$ (casi nada de ahorro en la zona de duda), 73,18 en $5\,\%$ y 60,53 en $8\,\%$; y acepta un poco más que el simple (0,9752 contra 0,9534 en $1\,\%$). La binomial y la hipergeométrica de 5 000 tapas difieren en la tercera cifra (0,7844 contra 0,7853 en $2\,\%$). La calidad límite del plan $(80,2)$, $P_a=0{,}10$, está en $p=0{,}0652$ y el riesgo del productor en $1\,\%$ es $0{,}0466$. La simulación de 20 000 lotes con $p=3\,\%$ da $P_a=0{,}6325$ y $79{,}92$ tapas, contra los exactos $0{,}6334$ y $79{,}64$. El guion de R (probado en webR, donde el paquete carga) da las mismas probabilidades y su `find.plan` devuelve el plan mínimo $(132,3)$ del ejemplo de diseño.

## El plan secuencial: la prueba de razón de probabilidades de Wald

El plan doble decide después de una o dos muestras. El **plan secuencial** (*sequential sampling*) lleva la idea al extremo: se inspecciona **una unidad a la vez** y, después de cada una, se decide aceptar, rechazar o seguir. Lo inventó Abraham Wald durante la Segunda Guerra Mundial para inspeccionar municiones y lo publicó en 1945; es la **prueba secuencial de razón de probabilidades** (*sequential probability ratio test*, SPRT).

> **Imagínalo así.** Un médico no fija de antemano cuántos pacientes verá antes de decidir si un tratamiento sirve: sigue mirando mientras la evidencia es dudosa y para cuando es contundente, para un lado o para el otro. Si el efecto es enorme, para pronto; si es dudoso, sigue más.

**La construcción.** Se contrastan $H_0\colon p=p_0$ (lote bueno) contra $H_1\colon p=p_1>p_0$ (lote malo). Después de inspeccionar $k$ tapas con $d$ defectuosas, la razón de verosimilitudes (la verosimilitud bajo $H_1$ sobre la de $H_0$, [razón de verosimilitudes](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html)) es

$$
L_k=\frac{p_1^{\,d}(1-p_1)^{k-d}}{p_0^{\,d}(1-p_0)^{k-d}} .\tag{13.5}
$$

Se fijan dos números $B<1<A$ y se sigue inspeccionando mientras $B<L_k<A$. Si $L_k\ge A$ se **rechaza** el lote ($H_1$), y si $L_k\le B$ se **acepta** ($H_0$). Lo que falta es elegir $A$ y $B$ para que los errores sean $\alpha$ y $\beta$.

**Teorema 13.6** (las aproximaciones de Wald). Sean $\alpha'$ y $\beta'$ las probabilidades de error **reales** del plan con fronteras $A$ y $B$ (rechazar un lote con $p_0$ y aceptar uno con $p_1$). Si el plan termina con probabilidad 1, entonces $\alpha'\le(1-\beta')/A$ y $\beta'\le B(1-\alpha')$. En particular, con $A=\dfrac{1-\beta}{\alpha}$ y $B=\dfrac{\beta}{1-\alpha}$ se tiene $\alpha'\le\dfrac{\alpha}{1-\beta}$, $\beta'\le\dfrac{\beta}{1-\alpha}$ y $\alpha'+\beta'\le\alpha+\beta$.

**Demostración · [Teorema 13.6](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#mue13-teo-wald).** Sea $R$ el suceso «el plan rechaza», y para cada trayectoria que termina en rechazo se tiene $L_k\ge A$. La razón de verosimilitudes es la razón de las probabilidades de esa trayectoria bajo $H_1$ y bajo $H_0$, así que, sumando sobre las trayectorias que rechazan, $P_1(R)=\sum_{\text{trayectorias}}L_k\,P_0(\text{trayectoria})\ge A\,P_0(R)$. Como $P_1(R)=1-\beta'$ y $P_0(R)=\alpha'$, queda $1-\beta'\ge A\alpha'$. Igual para el suceso «acepta» $S$: en cada trayectoria $L_k\le B$, luego $P_1(S)\le B\,P_0(S)$, o sea $\beta'\le B(1-\alpha')$. Con los valores de $A$ y $B$ dados, las dos desigualdades son $\alpha'(1-\beta)\le\alpha(1-\beta')\le\alpha$ y $\beta'(1-\alpha)\le\beta(1-\alpha')\le\beta$, de donde salen las cotas individuales. Al sumarlas, $\alpha'-\alpha'\beta+\beta'-\alpha\beta'\le\alpha-\alpha\beta'+\beta-\beta\alpha'$, y al cancelar $-\alpha\beta'$ y $-\alpha'\beta$ de los dos lados queda $\alpha'+\beta'\le\alpha+\beta$. $\blacksquare$

∎

Que el plan termina con probabilidad 1 sale de que $\ln L_k$ es una caminata aleatoria de pasos independientes no nulos: desde cualquier punto de la banda, $m$ pasos del mismo signo la sacan con probabilidad al menos $\delta>0$, y seguir dentro tras $jm$ pasos tiene probabilidad a lo más $(1-\delta)^j\to0$.

**Las fronteras son rectas.** Tomando logaritmos, con $g_1=\ln\frac{p_1}{p_0}$ y $g_2=\ln\frac{1-p_0}{1-p_1}$, resulta $\ln L_k=d\,g_1-(k-d)g_2=d\,(g_1+g_2)-k\,g_2$. Con $A=(1-\beta)/\alpha$ y $B=\beta/(1-\alpha)$:

$$
\text{aceptar si } d\le-h_1+s\,k,\qquad \text{rechazar si } d\ge h_2+s\,k,\tag{13.6}
$$

con $h_1=\dfrac{\ln\frac{1-\alpha}{\beta}}{g_1+g_2}$, $h_2=\dfrac{\ln\frac{1-\beta}{\alpha}}{g_1+g_2}$ y pendiente común $s=\dfrac{g_2}{g_1+g_2}$. Son dos rectas paralelas en el plano $(k,d)$.

**Ejemplo 13.7** (el plan secuencial de las tapas). Con $p_0=1\,\%$, $p_1=5\,\%$, $\alpha=0{,}05$ y $\beta=0{,}10$ salen $g_1=1{,}6094$, $g_2=0{,}0412$, $h_1=1{,}364$, $h_2=1{,}751$ y $s=0{,}02499$: se acepta si $d\le-1{,}364+0{,}02499\,k$ y se rechaza si $d\ge1{,}751+0{,}02499\,k$. Como la frontera de aceptar es negativa hasta $k=54{,}6$, **no se puede aceptar antes de la tapa 55** (con cero defectuosas), y como $d=2$ cruza la de rechazar mientras $2\ge1{,}751+0{,}02499k$, o sea hasta $k=9$, **se rechaza ya con las dos primeras tapas defectuosas**. El plan simple que cumple los mismos riesgos pide 132 tapas siempre.

**Cuántas tapas pide.** Con las aproximaciones de Wald, para un lote de calidad $p$ la probabilidad de aceptar y el número medio de tapas salen de la identidad de Wald: $P_a=0{,}95$ con unas $80{,}6$ tapas para $p=1\,\%$; $P_a\approx0{,}41$ y unas 92 para $3\,\%$; $P_a=0{,}10$ y unas $57{,}5$ para $5\,\%$. Esas cifras **subestiman** el tamaño medio: la aproximación supone que el recorrido cae justo sobre la frontera, pero la sobrepasa, y el paso $\ln(p_1/p_0)=1{,}6$ es grande frente a las fronteras ($h_1=1{,}364$ y $h_2=1{,}751$ defectuosas). La cadena exacta, que sigue tapa a tapa la probabilidad de cada valor de $d$ dentro de la banda, da $P_a=0{,}971$ y $85{,}1$ tapas con $1\,\%$; $0{,}4405$ y $112{,}9$ con $3\,\%$; $0{,}1006$ y $71{,}0$ con $5\,\%$. La simulación con semilla 2026 de lotes de 5 000 tapas (83,8; 113,2 y 71,6 tapas) coincide con lo exacto, no con la aproximación. Los riesgos reales cumplen las cotas de Wald: en $5\,\%$ se acepta 0,1006, bajo $\beta/(1-\alpha)=0{,}105$. El plan ahorra donde se le pide: en $1\,\%$ y $5\,\%$ inspecciona entre 71 y 85 tapas contra 132 del simple; en la zona de duda (alrededor del 3 %) pide más: 113 tapas, más que las 80 del simple $(80,2)$.

**Óptimo.** Entre todos los planes con errores no mayores que $\alpha$ y $\beta$, el secuencial de Wald minimiza el número medio de unidades en $p_0$ y en $p_1$ (Wald y Wolfowitz, 1948). Su contra es administrativa: el número de tapas inspeccionadas no se conoce de antemano, y la inspección debe ser realmente por unidad.

*Diagrama: **El plan secuencial.** En el eje horizontal las tapas inspeccionadas $k$ y en el vertical las defectuosas acumuladas $d$. Entre las rectas $d=-1{,}364+0{,}025k$ y $d=1{,}751+0{,}025k$ se sigue; bajo la primera se acepta y sobre la segunda se rechaza. Dos recorridos simulados (semilla 2026): un lote con 1 % de defectuosas, que se acepta al llegar a la zona verde, y uno con 5 %, que se rechaza pronto.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#13-diagrama-8))

> **Laboratorio interactivo: El plan secuencial en vivo: inspecciona tapas una a una y mira cuándo cruza la frontera de aceptar o rechazar**
>
> El laboratorio arma un lote de 5 000 tapas con la fracción $p$ de defectuosas que elijas, mezcladas con semilla, y lo inspecciona tapa por tapa, de una en una, de diez en diez o hasta que el plan decida. La gráfica dibuja el recorrido de defectuosas acumuladas entre las dos fronteras. **Antes de empezar, apuesta** si el plan aceptará o rechazará, y al decidir se compara con tu apuesta. «Correr 500 lotes» repite con ese $p$ y la lectura compara la fracción aceptada y las tapas medias con el cálculo exacto y con las aproximaciones de Wald, que subestiman el tamaño medio porque ignoran el sobrepaso de la frontera. ¿Con qué $p$ pide el plan más tapas? ¿Alguna vez acepta antes de la tapa 55?
>
> El lote tiene 5 000 tapas con exactamente la fracción p de defectuosas, mezcladas con la semilla. Plan de Wald con p₀ = 1 %, p₁ = 5 %, α = 0,05, β = 0,10: aceptar si d ≤ −1,364 + 0,025 k, rechazar si d ≥ 1,751 + 0,025 k. Antes de empezar, apuesta; al decidir se compara con tu apuesta. «Correr 500 lotes» se compara con el cálculo exacto y con la aproximación de Wald, que por ignorar el sobrepaso da menos tapas de las reales.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#13-lab-2

## Sistemas de tablas: Dodge-Romig y la norma ABC-STD-105 (hoy ISO 2859)

En la práctica nadie calcula el plan cada vez. Las industrias adoptaron **sistemas de tablas** donde se entra con unos datos del contrato y se lee el plan. Dos familias llevan la historia.

**Dodge-Romig.** Harold Dodge y Harry Romig, de los Laboratorios Bell, publicaron en 1944 *Sampling Inspection Tables* (segunda edición, 1959): tablas para planes simples y dobles en dos versiones, una **indexada por la calidad límite** (LTPD, con riesgo del consumidor de 0,10) y otra **por el AOQL** (*average outgoing quality limit*, el límite de la calidad media de salida, que se define en la sección siguiente). Dentro de cada celda eligen el plan que **minimiza la inspección total** (la que incluye inspeccionar al 100 % los lotes rechazados) para la calidad media que se espera del proceso del proveedor.

**MIL-STD-105.** El Departamento de Defensa de Estados Unidos publicó esta norma (*military standard*, estándar militar) con varias revisiones; de las últimas hay fuente pública: la 105D (1963) y la 105E (1989). La 105D se desarrolló con los servicios militares de Canadá, el Reino Unido y Estados Unidos y lleva por eso también la designación **ABC-STD-105** (*America-Britain-Canada*, de ahí la sigla del título). Se entra con el **tamaño del lote** y un **nivel de inspección** (*inspection level*: I, II o III en general, más cuatro especiales) que dan una **letra clave** (*code letter*); con la letra clave y el **NCA** del contrato, la tabla da el tamaño de muestra $n$ y los números de aceptación $\text{Ac}$ y rechazo $\text{Re}$. La norma militar se canceló en 1995; sus sucesoras son **ANSI/ASQ** (*American National Standards Institute* y *American Society for Quality*) Z1.4 en Estados Unidos y **ISO 2859-1** (de la *International Organization for Standardization*; «Sampling procedures for inspection by attributes, Part 1: Sampling schemes indexed by acceptance quality limit (AQL) for lot-by-lot inspection»). Las normas se revisan: comprueba en el sitio de la ISO cuál es la edición vigente.

**Las reglas de cambio.** Lo que distingue al sistema de tablas es que es un **esquema** que cambia de rigor según el historial del proveedor, con tres estados: **normal** (*normal*), **riguroso** (*tightened*) y **reducido** (*reduced*). En esencia: de normal a riguroso si dos de cinco lotes consecutivos se rechazan; de riguroso a normal tras cinco lotes aceptados; de normal a reducido tras diez aceptados con producción estable; y de reducido a normal si un lote se rechaza o el proceso se vuelve irregular. Esas reglas protegen al consumidor, cosa que un plan suelto no hace: castigan al proveedor que manda lotes malos esperando que algunos pasen. Los números exactos están en la norma y no se reproducen aquí; los planes de este curso son propios.

*Diagrama: **Cómo funciona un sistema de tablas.** Arriba: el tamaño del lote y el nivel de inspección dan la letra clave, y esta con el NCA del contrato da $n$, $\text{Ac}$ y $\text{Re}$. Abajo: las reglas de cambio entre inspección normal, rigurosa y reducida (dos de cinco rechazados, cinco aceptados, diez aceptados con producción estable, un rechazo o irregularidad).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#13-diagrama-9))

Con esto se entiende por qué la curva característica es la herramienta que une todo: **cada celda de cada tabla es un plan simple con su curva**, y elegir entre normas o entre niveles es elegir entre curvas.

## Inspección rectificadora: calidad media de salida y su límite

Hasta ahora se aceptaba o se devolvía el lote. En la **inspección rectificadora** (*rectifying inspection*), un lote rechazado no se devuelve: se inspecciona **entero** y se sustituyen los defectuosos por buenos; y a los lotes aceptados se les sustituyen las defectuosas que cayeron en la muestra. Es lo que hace una planta con sus propios lotes antes de pasarlos a la siguiente etapa. La pregunta ahora es **qué calidad sale** del proceso de inspección sin importar qué calidad entró.

**Definición 13.8** (calidad media de salida y su límite). La **calidad media de salida** (**AOQ**, *average outgoing quality*) es la fracción defectuosa promedio de los lotes que salen de la inspección rectificadora cuando la entrada tiene fracción defectuosa $p$. Su máximo sobre $p$ es el **límite de la calidad media de salida** (**AOQL**, *average outgoing quality limit*). La **inspección total media** (**ATI**, *average total inspection*) es el número medio de unidades inspeccionadas por lote.

**Proposición 13.9** (AOQ y ATI). Con lotes de $N$ y fracción defectuosa $p$, en el modelo binomial para $P_a$,

$$
\text{AOQ}(p)=\frac{p\,P_a(p)\,(N-n)}{N},\qquad \text{ATI}(p)=n+\big(1-P_a(p)\big)(N-n).\tag{13.7}
$$

**Demostración · [Proposición 13.9](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#mue13-prop-aoq).** Un lote que llega tiene en promedio $Np$ defectuosas. Con probabilidad $1-P_a$ se rechaza, se inspecciona entero y sale sin defectuosas: aporta 0. Con probabilidad $P_a$ se acepta, y las $n$ unidades de la muestra salen (con las defectuosas ya cambiadas) sin defectuosas, de modo que las que quedan son las de las otras $N-n$ unidades, en promedio $p(N-n)$: aporta $p(N-n)$ defectuosas de un total de $N$ unidades. Por esperanza total el promedio de defectuosas por unidad que sale es $P_a\cdot p(N-n)/N+(1-P_a)\cdot0$. Para el ATI, el lote aceptado cuesta $n$ inspecciones y el rechazado cuesta $n$ de la muestra más las $N-n$ restantes. $\blacksquare$

∎

La AOQ vale 0 en $p=0$ (no hay defectuosas) y vale casi 0 con $p$ grande (se rechaza casi todo y se rectifica todo), de modo que tiene un máximo en el medio. Es una cota de la peor calidad que el consumidor puede recibir **en promedio**, sin importar cómo mande los lotes el proveedor.

**El máximo.** Si $n$ es chico frente a $N$, el factor $(N-n)/N$ no cambia dónde está el máximo, y $\text{AOQ}'=0$ equivale a $P_a+p\,P_a'=0$. Con el lema de la derivada de $P_a$, la condición es

$$
P_a(p^*)=n\,p^*\,P(Y=c),\qquad Y\sim\text{Bin}(n-1,p^*),\tag{13.8}
$$

y $\text{AOQL}\approx p^*P_a(p^*)(N-n)/N$. Para el plan $(80,2)$, con $N=5\,000$, el máximo está en $p^*=0{,}0281$ y vale $\text{AOQL}=0{,}01684$; en ese punto $P_a=0{,}6091$ y los dos lados de [(13.8)](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#eq:mue13-estac) valen $0{,}6091$. En palabras: aunque el proveedor mande lotes de justo 2,81 % de defectuosas (el peor caso), el consumidor recibe en promedio como mucho 1,68 %. El precio es el ATI: en el punto del AOQL se inspeccionan unas 2 000 de las 5 000 tapas de cada lote.

*Diagrama: **La inspección rectificadora.** A la izquierda, el flujo: se saca la muestra; si $d\le c$ se acepta y se cambian las defectuosas de la muestra; si no, se inspecciona todo el lote. A la derecha, la curva AOQ del plan $(80,2)$ con lotes de 5 000: sube, llega al máximo de $0{,}01684$ en $p=2{,}81\,\%$ y baja.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#13-diagrama-10))

> **Laboratorio interactivo: Inspección rectificadora: mueve la fracción defectuosa del proveedor y mira la curva de calidad media de salida y su máximo**
>
> El laboratorio dibuja la curva AOQ del plan $(n,c)$ con lotes de tamaño $N$, con su máximo (el AOQL) marcado, y debajo la inspección total media ATI. Eliges la fracción defectuosa $p$ del proveedor arrastrando sobre la gráfica, y el botón «Sortear 300 lotes» aplica la inspección rectificadora a 300 lotes con esa $p$ y dibuja la calidad de salida observada junto a la curva. La curva usa la hipergeométrica exacta del lote y la lectura da también el valor de [(13.7)](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#eq:mue13-aoq). Sube $n$ a 300: ¿qué le pasa al AOQL y qué le pasa al ATI? ¿Con qué $p$ es mayor la inspección y con cuál la calidad de salida?
>
> Cada lote llega con exactamente Np defectuosas. Si la muestra tiene a lo más c, se acepta y se cambian las defectuosas de la muestra por buenas; si no, se inspecciona el lote entero y se entrega sin defectuosas. La curva usa la hipergeométrica exacta del lote; la fórmula p·Pa·(N − n)/N del texto da casi lo mismo (con n = 80, c = 2 y N = 5 000, el AOQL es 0,01694 con la hipergeométrica y 0,01684 con la binomial).
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#13-lab-3

El plan de las tapas protege bien, pero el AOQL no es gratis: con un proveedor que realmente manda 1 % de defectuosas, el ATI es 309 tapas por lote (el 6 % del lote) y la AOQ 0,00938.

## Ejercicios

**Ejercicio 13.1** ★☆☆. Con el plan $(80,2)$ y $p=2\,\%$, calcula $P_a$ con la aproximación de Poisson de media $np$ y compárala con el valor binomial $0{,}7844$.

**Pista.** Con $\lambda=np=1{,}6$, $P_a=e^{-\lambda}(1+\lambda+\lambda^2/2)$.

**Solución.** $e^{-1{,}6}=0{,}2019$ y $1+1{,}6+1{,}28=3{,}88$, así que $P_a=0{,}7834$, a una milésima del binomial.

**Ejercicio 13.2** ★★☆. Con $c=0$, demuestra que $P_a=(1-p)^n$ y halla el menor $n$ con $P_a(5\,\%)\le0{,}10$. ¿Cuántas tapas puede revisar un plan con $c=0$ si además quiere $P_a(1\,\%)\ge0{,}95$?

**Pista.** Despeja $n$ con logaritmos: $n\ge\ln\beta/\ln(1-p_1)$ y $n\le\ln(1-\alpha)/\ln(1-p_0)$.

**Solución.** $P(d=0)=(1-p)^n$. $n\ge\ln0{,}10/\ln0{,}95=44{,}9$, o sea 45. Y $0{,}99^n\ge0{,}95$ pide $n\le5{,}1$: 5. No existe un plan con $c=0$ que cumpla las dos exigencias ($45>5$); hace falta $c\ge3$.

**Ejercicio 13.3** ★★☆. Para el plan doble $(50,0,3\,|\,50,3)$, calcula $P_a$ y el ASN con $p=2\,\%$ y verifica que coinciden con $0{,}8433$ y $77{,}87$. Con las cifras $P(d_1=0)=0{,}3642$, $P(d_1=1)=0{,}3716$, $P(d_1=2)=0{,}1858$.

**Pista.** Con $d_1=1$ hace falta $d_2\le2$ en 50 tapas; con $d_1=2$, $d_2\le1$. Usa $P(d_2\le2)=0{,}9216$ y $P(d_2\le1)=0{,}7358$.

**Solución.** $P_a=0{,}3642+0{,}3716\cdot0{,}9216+0{,}1858\cdot0{,}7358=0{,}3642+0{,}3425+0{,}1367=0{,}8433$; $\text{ASN}=50+50\cdot(0{,}3716+0{,}1858)=77{,}87$.

**Ejercicio 13.4** ★★☆. Calcula con [(13.7)](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#eq:mue13-aoq) la AOQ y el ATI del plan $(80,2)$ con lotes de 5 000 cuando el proveedor manda $p=2\,\%$ (con $P_a=0{,}7844$).

**Pista.** $\text{AOQ}=p\,P_a\,(N-n)/N$ y $\text{ATI}=n+(1-P_a)(N-n)$.

**Solución.** $\text{AOQ}=0{,}02\cdot0{,}7844\cdot4\,920/5\,000=0{,}01544$ y $\text{ATI}=80+0{,}2156\cdot4\,920=1\,141$ tapas.

**Ejercicio 13.5** ★★☆. Para un plan con $c=0$ y $n$ chico frente a $N$, demuestra que $\text{AOQ}\approx p(1-p)^n$ y que el máximo está en $p^*=1/(n+1)$; con $n=80$ calcula el AOQL aproximado.

**Pista.** Deriva $p(1-p)^n$ respecto de $p$ e iguala a cero.

**Solución.** $\frac{d}{dp}\,p(1-p)^n=(1-p)^{n-1}\big[(1-p)-np\big]$, que se anula en $p^*=1/(n+1)$. Con $n=80$, $p^*=0{,}0123$ y el AOQL vale $0{,}0123\cdot(0{,}9877)^{80}=0{,}00457$ (el máximo numérico de $p(1-p)^{80}$ da $0{,}00457$). Con la aproximación de Poisson se obtiene $1/(en)=0{,}0046$.

**Ejercicio 13.6** ★★★. En el plan secuencial de las tapas, demuestra que no puede aceptarse antes de la tapa 55 y que sí puede rechazarse a la segunda. ¿Cuántas defectuosas puede tener un lote aceptado en la tapa 100?

**Pista.** Usa [(13.6)](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#eq:mue13-fronteras) con $h_1=1{,}364$, $h_2=1{,}751$, $s=0{,}02499$, y que $d$ es entero.

**Solución.** Aceptar exige $d\ge0$ y $d\le-1{,}364+0{,}02499k$, o sea $k\ge54{,}6$: 55. Rechazar con $k=2$ y $d=2$: $2\ge1{,}751+0{,}05=1{,}80$. Sí. En $k=100$ se acepta si $d\le-1{,}364+2{,}499=1{,}135$, o sea $d\le1$.

**Ejercicio 13.7** ★★★. Comprueba con un programa que el máximo de la AOQ del plan $(80,2)$ con $N=5\,000$ cumple la condición [(13.8)](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html#eq:mue13-estac) y que el plan $(132,3)$ tiene un AOQL menor. ¿Qué cuesta ese AOQL menor?

**Pista.** Calcula $P_a(p^*)$ y $n\,p^*\,P(Y=c)$ con `scipy.stats.binom.cdf` y `binom.pmf(c, n - 1, p)`, y barre $p$ para el máximo.

**Solución.** Con $p^*=0{,}0281$: $P_a=0{,}6091$ y $80\cdot0{,}0281\cdot\text{binom.pmf}(2,79,0{,}0281)=0{,}6091$. El plan $(132,3)$ da $\text{AOQL}=0{,}01433$ contra $0{,}01684$: protege más al consumidor y cuesta más tapas inspeccionadas por lote.

## Con la IA

### Prompt para la IA: Revisa mi plan de aceptación

```
Te paso el contrato de recepción de un material: el tamaño del lote, el NCA con su riesgo del productor, la calidad límite con su riesgo del consumidor y el plan $(n,c)$ que usamos. Revisa, en orden: si el plan cumple los dos puntos de la curva (calcula $P_a$ en cada uno con la binomial y con la hipergeométrica), si el modelo del lote es el correcto (tipo A o tipo B), si conviene un plan doble o secuencial para ahorrar muestra y cuánto, qué AOQL tendría si rectificamos los lotes rechazados, y qué pasa si el proveedor puede volver a someter lotes rechazados. Muéstrame el código que usaste para calcular y dime qué supuesto es el más frágil.
```

## La idea clave

Un plan de aceptación es una **prueba de hipótesis sobre el lote**, y su **curva característica** $P_a(p)$ dice cuánto protege a cada parte: el riesgo del productor es $1-P_a(p_0)$ en el NCA y el del consumidor es $P_a(p_1)$ en la calidad límite. El plan simple $(n,c)$ se elige con dos puntos de la curva (para las tapas, $(132,3)$ si se exige $\alpha=0{,}05$ en 1 % y $\beta=0{,}10$ en 5 %; el $(80,2)$ protege menos al consumidor). Subir $n$ endereza la curva; subir $c$ solo la corre. El plan doble inspecciona menos en promedio (ASN entre 50 y 80 contra 80), y el secuencial de Wald, con fronteras rectas $d\le-1{,}364+0{,}025k$ y $d\ge1{,}751+0{,}025k$, pide, en promedio, entre 71 y 85 tapas en los dos puntos protegidos contra 132 del simple. Los sistemas de tablas (Dodge-Romig, MIL-STD-105, hoy ISO 2859-1) no cambian la teoría: cada celda es un plan con su curva. Con inspección rectificadora, $\text{AOQ}=pP_a(N-n)/N$ tiene un máximo, el AOQL ($0{,}01684$ en $2{,}81\,\%$ para las tapas), que acota la peor calidad que sale.

*Un plan de aceptación es una prueba de hipótesis sobre el lote, y su curva característica dice cuánto protege a cada parte.*

## Pruébate

### Pruébate

- **¿Qué mide el riesgo del productor y qué el del consumidor?**
  Respuesta: El del productor es $1-P_a(p_0)$, la probabilidad de rechazar un lote bueno en el NCA; el del consumidor es $P_a(p_1)$, la de aceptar uno malo en la calidad límite.
- **¿Qué cambia al subir $n$ con $c$ fijo, y qué al subir $c$ con $n$ fijo?**
  Respuesta: Subir $n$ corre la curva a la izquierda y la endereza; subir $c$ la corre a la derecha casi sin cambiar su pendiente.
- **¿Cuándo da lo mismo la binomial y la hipergeométrica?**
  Respuesta: Cuando la muestra es una fracción pequeña del lote; si es grande (40 %, por ejemplo) la hipergeométrica es más empinada.
- **¿Por qué el plan doble inspecciona menos en promedio, y cuándo ahorra poco?**
  Respuesta: Porque decide con la primera muestra cuando el lote es muy bueno o muy malo; en la zona de duda casi siempre necesita la segunda y ahorra poco.
- **¿Qué garantiza que $\alpha'+\beta'\le\alpha+\beta$ en el plan de Wald?**
  Respuesta: Las desigualdades $1-\beta'\ge A\alpha'$ y $\beta'\le B(1-\alpha')$, que salen de que la razón de verosimilitudes supera $A$ al rechazar y queda bajo $B$ al aceptar.
- **¿Qué es el AOQL y por qué existe?**
  Respuesta: El máximo de la calidad media de salida de la inspección rectificadora: con lotes muy buenos no hay defectuosas y con muy malos se inspecciona todo, de modo que el peor caso está en el medio.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el muestreo de aceptación por **saltos de lote** (*skip-lot*) y cuándo se justifica para un proveedor de historial perfecto?
   Pista: busca «skip-lot sampling plan Dodge».
2. ¿Cómo se elige un plan con **costos** de inspección, de aceptar un defecto y de rechazar un lote bueno, en lugar de fijar dos puntos de la curva?
   Pista: busca «economic design acceptance sampling Bayesian».
3. ¿Qué cambia cuando la inspección **no es perfecta** (a veces una tapa buena se marca defectuosa y al revés)?
   Pista: busca «acceptance sampling inspection errors misclassification».
4. ¿Qué es un plan de muestreo **por defectos por unidad** (en vez de unidades defectuosas) y qué distribución usa?
   Pista: busca «acceptance sampling Poisson defects per unit».
5. ¿Qué es el MIL-STD-1916 y por qué se propone como alternativa a los planes por AQL?
   Pista: busca «MIL-STD-1916 DoD preferred methods acceptance».

## Para saber más

### Para saber más

- [Acceptance sampling](https://en.wikipedia.org/wiki/Acceptance_sampling) · definición, riesgos y planes por atributos y variables, en inglés
- [Sequential probability ratio test](https://en.wikipedia.org/wiki/Sequential_probability_ratio_test) · la prueba de Wald y sus fronteras, en inglés
- [MIL-STD-105](https://en.wikipedia.org/wiki/MIL-STD-105) · versiones, cancelación en 1995 y sucesores, en inglés
- [AcceptanceSampling](https://cran.r-project.org/package=AcceptanceSampling) · el paquete de R de la práctica (OC2c, assess, find.plan), en inglés
- [Wald (1945), Sequential tests of statistical hypotheses](https://projecteuclid.org/journals/annals-of-mathematical-statistics/volume-16/issue-2/Sequential-Tests-of-Statistical-Hypotheses/10.1214/aoms/1177731118.full) · el artículo original, en inglés
- [Norma E1994](https://store.astm.org/e1994-09r18.html) · práctica de ASTM (American Society for Testing and Materials, hoy ASTM International) para planes por AOQL y LTPD en la línea de Dodge-Romig, en inglés
