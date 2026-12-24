---
titulo: "Muestreo de aceptación por variables y para producción continua"
curso: "Muestreo y control de calidad"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Muestreo de aceptación por variables y para producción continua

*Para decidir si un lote de botellas llega con el volumen mínimo de 495 ml, contar cuántas están bajo el límite exige 132 botellas por muestra si se quiere un riesgo del productor de 0,05 en 1 % y un riesgo del consumidor de 0,10 en 5 %. Medir el volumen de cada botella y mirar su media y su dispersión pide 55 si la desviación estándar es desconocida y 19 si se conoce: casi siete veces menos que los 132 por atributos. La razón es que contar tira casi toda la información (una botella con 494,9 ml y otra con 490 ml cuentan igual), y medir la conserva. El precio es una suposición: que el volumen es normal, y con colas pesadas el plan subestima la fracción fuera del límite: unas 12 veces si la media del lote es 500 ml, y más cuanto más lejos esté la media del límite. El capítulo calcula el plan por variables con las dos condiciones de la curva, lo compara con atributos, lee de pasada la norma ISO 3951 y trata el otro problema de recepción: la línea que no viene en lotes. Para ella, el plan CSP-1 de Dodge inspecciona todo hasta ver 100 botellas buenas seguidas, luego solo una de cada diez, y deja salir como máximo 1,09 % de defectuosas pase lo que pase.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [capítulo anterior](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html) decidía sobre un lote contando unidades defectuosas, y calculaba la curva característica de cada plan con la binomial. Aquí se hace lo mismo con una diferencia: en vez de contar, se **mide**, y la decisión usa la media y la dispersión de las mediciones. La media de una muestra de una normal es normal, así que las probabilidades de aceptación salen de la normal y de la $t$ no central (*noncentral t*), que se ven en [Probabilidad](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html) y en [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html). Del [cap. 11](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html) se usan la tolerancia y la idea de la fracción fuera de ella bajo normalidad, y del [cap. 12](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html), la embotelladora.

**Observación 14.1** (La embotelladora). La embotelladora de los capítulos 11 y 12 llena botellas de 500 ml con tolerancia $500\pm5$ ml: el **límite inferior de especificación** (*lower specification limit*) es $L=495$ ml, y una botella bajo ese límite es defectuosa (poco contenido). El proceso tiene desviación estándar $\sigma=1{,}5$ ml. En este capítulo se vigilan **lotes de botellas llenadas** (por turno, por boquilla) y la pregunta es qué fracción $p$ de un lote queda bajo 495 ml: la misma $p$ que en el capítulo anterior, con $p_0=1\,\%$ (el **NCA**, *nivel de calidad aceptable*, en inglés *acceptable quality level* o AQL; riesgo $\alpha=0{,}05$) y $p_1=5\,\%$ (calidad límite, riesgo $\beta=0{,}10$). En la última sección, la misma línea de llenado se mira sin lotes, como flujo. Todo es ficticio, como se dijo en el [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html).

## Por qué medir ahorra muestra frente a contar defectuosas

> **Imagínalo así.** Un médico que solo anota «tiene fiebre» o «no tiene fiebre» necesita ver a muchos pacientes para saber si una epidemia avanza. Uno que anota la temperatura de cada paciente la ve venir con pocos: un 38,9 y un 37,6 son distintos aunque los dos tengan «fiebre», y un 36,9 sin fiebre ya está más cerca del umbral que un 36,0. Medir conserva la distancia al límite; contar la pierde.

Una botella con 494,9 ml y otra con 490 ml cuentan igual en un plan por atributos: una defectuosa. Una con 495,1 ml y otra con 500 ml también: ninguna. El plan por **variables** (*variables sampling*) mide cada unidad y estima, con la media $\bar x$ y la desviación $s$ de la muestra, **qué tan lejos está el lote del límite**. Eso permite decidir con mucho menos muestra, por la misma razón por la que la media de $n$ mediciones de una cantidad es más precisa que el conteo de cuántas pasaron un umbral.

*Diagrama: **Contar contra medir.** Las mismas 20 botellas de un lote. A la izquierda, por atributos, una cuadrícula de sí y no: cuántas quedan bajo 495 ml y nada más. A la derecha, por variables, el volumen de cada una, su media y su desviación estándar, y la campana normal ajustada: el área bajo 495 es la estimación de la fracción defectuosa del lote.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#14-diagrama-1))

**El ahorro tiene precio.** (1) Medir cuesta más que mirar: una balanza o un sensor contra una galga; el plan ahorra unidades, no necesariamente dinero, y conviene cuando medir es caro por unidad (pruebas destructivas, laboratorio) o cuando la muestra es lo caro. (2) El plan supone una **forma** de la distribución, casi siempre normal, y si no se cumple el resultado puede engañar. (3) Un plan por variables sirve para **una** característica a la vez, y para un límite de especificación con su NCA; con límites a los dos lados hay que decidir cómo repartir el NCA. (4) Un plan por atributos puede juntar todos los defectos de una unidad en un solo «cumple o no cumple»; uno por variables mide una característica a la vez.

## Procedimiento general con desviación conocida y desconocida

Sea $X$ el volumen de una botella de un lote, normal con media $\mu$ (que varía de lote a lote) y desviación $\sigma$. Con un límite inferior $L$, la fracción defectuosa del lote es

$$
p=P(X<L)=\Phi\!\Big(\frac{L-\mu}{\sigma}\Big),\qquad\text{o sea}\qquad \frac{\mu-L}{\sigma}=z_{1-p}=:u_p .\tag{14.1}
$$

Aquí $\Phi$ es la función de distribución normal estándar y $z_{q}$ su cuantil $q$. El número $u_p$ mide cuántas desviaciones separa la media del límite: $u_{1\%}=2{,}326$ y $u_{5\%}=1{,}645$. **Un lote con media 498,49 ml tiene 1 % de botellas bajo 495 ml, y uno con media 497,47 ml tiene 5 %** (con $\sigma=1{,}5$). La media del lote es la única diferencia entre los lotes buenos y los malos.

### Desviación conocida

El plan $(n,k)$ con $\sigma$ conocida: se miden $n$ botellas y se **acepta si $\bar x\ge L+k\sigma$**, o sea si el **índice de calidad** (*quality index*) $(\bar x-L)/\sigma\ge k$.

**Proposición 14.2** (la curva característica con $\sigma$ conocida). Para el plan $(n,k)$ con $\sigma$ conocida, la probabilidad de aceptar un lote con fracción defectuosa $p$ es $P_a(p)=\Phi\big(\sqrt n\,(u_p-k)\big)$.

**Demostración · [Proposición 14.2](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#mue14-prop-pa).** En un lote con media $\mu$, $\bar x\sim N(\mu,\sigma^2/n)$. Se acepta si $\bar x\ge L+k\sigma$, es decir, si $Z=\dfrac{\bar x-\mu}{\sigma/\sqrt n}\ge\dfrac{L+k\sigma-\mu}{\sigma/\sqrt n}=\sqrt n\Big(k-\dfrac{\mu-L}\sigma\Big)=\sqrt n\,(k-u_p)$. Como $Z$ es normal estándar, $P(Z\ge-t)=\Phi(t)$ con $t=\sqrt n(u_p-k)$. $\blacksquare$

∎

**Cómo se eligen $n$ y $k$.** Con los dos puntos del contrato, $P_a(p_0)=1-\alpha$ y $P_a(p_1)=\beta$, se tienen dos ecuaciones con dos incógnitas.

**Teorema 14.3** (el plan por variables con $\sigma$ conocida). Sean $u_0=u_{p_0}$ y $u_1=u_{p_1}$, con $u_0>u_1$. El plan $(n,k)$ que cumple $P_a(p_0)=1-\alpha$ y $P_a(p_1)=\beta$ es

$$
n=\Big(\frac{z_{1-\alpha}+z_{1-\beta}}{u_0-u_1}\Big)^2,\qquad k=\frac{u_0\,z_{1-\beta}+u_1\,z_{1-\alpha}}{z_{1-\alpha}+z_{1-\beta}} .\tag{14.2}
$$

**Demostración · [Teorema 14.3](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#mue14-teo-plan).** Por la proposición, $P_a(p_0)=1-\alpha$ equivale a $\sqrt n\,(u_0-k)=z_{1-\alpha}$, y $P_a(p_1)=\beta$ a $\sqrt n\,(u_1-k)=z_\beta=-z_{1-\beta}$. Al restar la segunda de la primera, $\sqrt n\,(u_0-u_1)=z_{1-\alpha}+z_{1-\beta}$, que da $n$. Al sustituir en la primera, $k=u_0-z_{1-\alpha}/\sqrt n=u_0-z_{1-\alpha}\dfrac{u_0-u_1}{z_{1-\alpha}+z_{1-\beta}}$, y al juntar las fracciones sale la fórmula de $k$. $\blacksquare$

∎

**Ejemplo 14.4** (el plan para el volumen de llenado). Con $p_0=1\,\%$, $\alpha=0{,}05$, $p_1=5\,\%$, $\beta=0{,}10$: $z_{0,95}=1{,}645$, $z_{0,90}=1{,}282$, $u_0=2{,}326$, $u_1=1{,}645$. Entonces $n=\big(2{,}927/0{,}681\big)^2=18{,}44$ y $k=(2{,}326\cdot1{,}282+1{,}645\cdot1{,}645)/2{,}927=1{,}943$. Como $n$ debe ser entero, se toma $n=19$ y $k$ en el intervalo $[1{,}939;\,1{,}949]$ (el que cumple exactamente el riesgo del consumidor y el que cumple el del productor). Con **$n=19$ y $k=1{,}94$**: $P_a(1\,\%)=0{,}9539$ y $P_a(5\,\%)=0{,}0991$. Se aceptan los lotes cuya media de 19 botellas pase de $495+1{,}94\cdot1{,}5=497{,}91$ ml. El plan por atributos con los mismos riesgos pedía 132 botellas.

*Diagrama: **De dónde salen $n$ y $k$.** La media de 19 botellas de un lote bueno (1 %, media 498,49) y de uno malo (5 %, media 497,47), cada una con desviación estándar $1{,}5/\sqrt{19}=0{,}34$ ml. El umbral $L+k\sigma=497{,}91$ ml deja a la izquierda el 4,6 % de la campana buena (riesgo del productor) y a la derecha el 9,9 % de la mala (riesgo del consumidor).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#14-diagrama-2))

*Diagrama: **El diseño del plan.** A la izquierda, el flujo: fijar los dos puntos del contrato; calcular $u_0$ y $u_1$; $n$ y $k$ con [(14.2)](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#eq:mue14-plan); redondear $n$ y verificar los dos riesgos. A la derecha, las botellas que pide cada plan con los mismos riesgos: 132 por atributos, 55 por variables con $\sigma$ desconocida y 19 por variables con $\sigma$ conocida.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#14-diagrama-3))

### Desviación desconocida

Lo normal es no conocer $\sigma$ y estimarla con la desviación estándar $s$ de la muestra. El plan es $(n,k)$ con la regla **aceptar si $\bar x-ks\ge L$**, es decir, si el índice de calidad $Q=(\bar x-L)/s$ pasa de $k$. Ahora $s$ también varía de muestra en muestra y el índice se ensancha; la distribución exacta es una $t$ no central.

**Proposición 14.5** (la curva característica con $\sigma$ desconocida). Con $\sigma$ desconocida, $\sqrt n\,(\bar x-L)/s$ tiene una distribución $t$ **no central** con $n-1$ grados de libertad y parámetro de no centralidad $\delta=\sqrt n\,u_p$, de modo que $P_a(p)=P\big(t'_{n-1,\delta}\ge k\sqrt n\big)$. Para $n$ no pequeño, $P_a(p)\approx\Phi\!\Big(\dfrac{u_p-k}{\sqrt{1/n+k^2/(2(n-1))}}\Big)$.

La idea de la aproximación (el enunciado se demuestra con el método delta): $\bar x$ y $s$ son independientes, $\operatorname{Var}(\bar x)=\sigma^2/n$ y $\operatorname{Var}(s)\approx\sigma^2/(2(n-1))$ para datos normales. Entonces $\bar x-ks$ es casi normal con media $\mu-k\sigma$ y varianza $\sigma^2\big(1/n+k^2/(2(n-1))\big)$, y de ahí sale la fórmula. Sustituir $\sigma^2/n$ por esa varianza en el teorema anterior da el tamaño aproximado

$$
n\approx\Big(1+\frac{k^2}{2}\Big)\Big(\frac{z_{1-\alpha}+z_{1-\beta}}{u_0-u_1}\Big)^2 ,\tag{14.3}
$$

el de $\sigma$ conocida multiplicado por $1+k^2/2$. Con $k=1{,}943$ el factor es $2{,}89$ y $n\approx53{,}3$. El cálculo exacto con la $t$ no central da **$n=55$ y $k=1{,}95$** (con $k$ en el intervalo $[1{,}948;\,1{,}952]$): $P_a(1\,\%)=0{,}9511$ y $P_a(5\,\%)=0{,}0987$. Desconocer $\sigma$ cuesta 2,9 veces más botellas, y aun así son 2,4 veces menos que las 132 de los atributos.

*Diagrama: **Tres planes con los mismos riesgos.** Las curvas características del plan por atributos (132 botellas, $c=3$), del plan por variables con $\sigma$ conocida (19, $k=1{,}94$) y con $\sigma$ desconocida (55, $k=1{,}95$). Las tres pasan por los dos puntos del contrato ($0{,}95$ en 1 % y $0{,}10$ en 5 %) y entre ellos difieren poco; en la cola de los lotes malos el de atributos con 132 cae más rápido.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#14-diagrama-4))

> **Laboratorio interactivo: Atributos contra variables: con la misma protección, mira cuántas botellas pide cada plan**
>
> El laboratorio fija los dos puntos del contrato (el NCA $p_0$ con su riesgo $\alpha$, y la calidad límite $p_1$ con su riesgo $\beta$) y calcula el plan por atributos (el menor $n$ con su $c$), el plan por variables con $\sigma$ desconocida y el de $\sigma$ conocida. Las barras dan las botellas de cada uno y debajo se dibujan las tres curvas características con los dos puntos marcados. El botón «Sortear 2 000 lotes» genera, con semilla, lotes de botellas con volumen normal y la fracción $p$ bajo 495 ml que elijas, y marca en la gráfica la fracción aceptada por cada plan. Acerca $p_1$ a $p_0$: ¿qué pasa con el tamaño de cada plan? ¿Qué cociente de ahorro da con $p_1=3\,\%$ y con $p_1=10\,\%$?
>
> Todos los planes se diseñan para los mismos dos puntos (p₀ con riesgo α, p₁ con riesgo β) sobre el límite inferior de 495 ml. Los lotes sorteados tienen botellas con volumen normal y desviación estándar 1,5 ml, con la media que da la fracción p bajo 495. Con σ desconocida el n y el k son los exactos, con la t no central (una tabla precalculada para cada combinación de los deslizadores: 55 botellas en el caso base). La aproximación normal del texto, n ≈ (1 + k²/2) n₀, da una o dos botellas menos (54 en el caso base).
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#14-lab-1

> **Laboratorio interactivo: Desviación conocida o desconocida: con la misma protección, compara cuántas botellas pide cada procedimiento**
>
> El laboratorio diseña los dos planes por variables para $p_0=1\,\%$, $\alpha=0{,}05$, $\beta=0{,}10$ y la $p_1$ que elijas, y sortea, con semilla, 2 000 lotes con la fracción $p$ bajo 495 ml. Dibuja el histograma del índice de calidad: $(\bar x-L)/\sigma$ con $\sigma$ conocida, y $(\bar x-L)/s$ con $\sigma$ desconocida, que es más ancho, con la línea de $k$ (se acepta a su derecha). La tercera gráfica da las dos curvas características. La lectura compara las desviaciones del índice y el cociente de tamaños con $1+k^2/2$. Con $p=p_1$, ¿cuántos lotes acepta cada plan? ¿Qué pasa con el cociente de tamaños al acercar $p_1$ a $p_0$?
>
> Cada lote tiene la media que da la fracción p bajo 495 ml, y se miden n botellas. Con σ conocida el índice es (x̄ − 495) / 1,5; con σ desconocida es (x̄ − 495) / s, y como s también varía el índice se ensancha: por eso hacen falta más botellas, unas (1 + k²/2) veces más.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#14-lab-3

*Diagrama: **Cuánta muestra pide cada plan.** Botellas contra la calidad límite $p_1$ (con $p_0=1\,\%$, $\alpha=0{,}05$, $\beta=0{,}10$): atributos 390, 198, 132, 110, 65 y 52 para $p_1$ de 3, 4, 5, 6, 8 y 10 %; variables con $\sigma$ desconocida 138, 79, 55, 42, 28 y 21; con $\sigma$ conocida 44, 26, 19, 15, 11 y 8 (los $n$ de $43{,}1$; $25{,}8$; $18{,}4$; $14{,}4$; $10{,}1$ y $7{,}8$ subidos al entero). Los tres crecen deprisa cuando los dos niveles de calidad se parecen, pero medir ahorra entre 2,3 y 9 veces.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#14-diagrama-5))

## El procedimiento de Bowker y Goode

Los planes por variables se desarrollaron en los años cuarenta y cincuenta, y Albert Bowker y Henry Goode los reunieron en el libro *Sampling Inspection by Variables* (McGraw-Hill, 1952), con planes y tablas para diseñar a partir de dos puntos de la curva, con $\sigma$ conocida o desconocida. La idea es la de la sección anterior: expresar la regla de aceptación como $\bar x-ks\ge L$ (o $\bar x-k\sigma\ge L$) y elegir $(n,k)$ de modo que la curva pase por los dos puntos del contrato. Como la $t$ no central no tiene fórmula cerrada sencilla, lo que permite calcular a mano es la **aproximación normal** de la sección anterior, y las tablas la refinan. Hoy el cálculo exacto es una línea de código: con SciPy, `scipy.stats.nct` da la cola de la $t$ no central, y con ella se busca el menor $n$ para el que existe un $k$ que cumple los dos puntos. El paquete `qcc` de R y las hojas de cálculo de los programas comerciales de calidad lo hacen por dentro.

**El método de la fracción estimada** (*estimated percent nonconforming method*). El criterio $\bar x-ks\ge L$ tiene una forma equivalente que se ve en las normas: estimar la fracción de botellas bajo $L$ con $\hat p=\Phi\big((L-\bar x)/s\big)$ (o mejor, con el estimador insesgado de mínima varianza de esa fracción, que corrige el sesgo de usar $s$) y aceptar si $\hat p$ no pasa de un máximo $M$. Es la forma de la norma **MIL-STD-414** (*military standard*, estándar militar) llamada «Forma 2»; la comparación de $(\bar x-L)/s$ con $k$ es la «Forma 1». Con el mismo plan las dos dan la misma decisión, porque $\hat p$ es una función decreciente de $Q$; $M$ es el $\hat p$ que corresponde a $Q=k$.

*Diagrama: **Las dos formas de la regla.** Se miden las $n$ botellas y se calculan $\bar x$ y $s$ (o se usa $\sigma$). Forma $k$: se acepta si $Q=(\bar x-L)/s\ge k$. Forma $M$: se estima la fracción bajo $L$ y se acepta si no pasa de $M$. Debajo, las normas que usan esta estructura: MIL-STD-414 (1957), **ANSI/ASQ** Z1.9 (*American National Standards Institute* y *American Society for Quality*) e **ISO** 3951-1 (*International Organization for Standardization*).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#14-diagrama-6))

## Sistemas de tablas: MIL-STD-414 (hoy ANSI/ASQ Z1.9 e ISO 3951)

El mismo camino que siguieron los atributos lo siguieron las variables. La **MIL-STD-414**, *Sampling Procedures and Tables for Inspection by Variables for Percent Defective*, se emitió el 11 de junio de 1957, y se apoya en el trabajo de Lieberman y Resnikoff (1955) sobre planes por variables. Su sucesora civil en Estados Unidos es **ANSI/ASQ Z1.9**, y la familia internacional es **ISO 3951**. La ISO 3951-1 («Sampling procedures for inspection by variables, Part 1: Specification for single sampling plans indexed by acceptance quality limit (AQL) for lot-by-lot inspection for a single quality characteristic and a single AQL») cubre el caso de una característica y un NCA; la ISO 3951-2 trata varias características independientes. Las familias son parecidas en espíritu, pero no des por hechas tablas intercambiables: usa las del contrato, en su edición vigente. Los nombres de los sistemas de atributos y de variables se parecen (la 414 se llama a veces «hermana» de la 105) y comparten la entrada: tamaño del lote y nivel de inspección dan una letra clave y, con el NCA, la tabla da $n$ y $k$ (o $M$), con las mismas reglas de cambio entre inspección normal, rigurosa y reducida del [cap. 13](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html).

Lo que debes saber al usar estas tablas: (1) **valen para una característica con distribución normal**, y las normas piden comprobarlo con una gráfica de probabilidad normal; (2) distinguen dos casos, $\sigma$ conocida y desconocida, y el segundo (el método de $s$) es el más usado; (3) el NCA se aplica a **cada límite** por separado si hay dos, o a los dos juntos con una regla combinada; (4) como los planes de atributos, protegen en el largo plazo gracias a las reglas de cambio, no lote a lote. Los números exactos de $n$ y $k$ de las tablas no se reproducen: los planes de este curso son propios y los que se calculan con [(14.2)](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#eq:mue14-plan) cumplen los puntos que dices, no los de la tabla de nadie.

**Dónde vive hoy.** En la recepción de materias primas con pruebas de laboratorio (la concentración de un ingrediente, la resistencia de un material), en la inspección de granel, y en los programas estadísticos (`qcc` de R, y los comerciales Minitab y **JMP**, un producto de SAS) que calculan los planes por variables para dos puntos de la curva.

## Producción continua: la dificultad de formar lotes

Todo lo anterior supone un **lote**: un montón de unidades que llega, se muestrea y se decide. Una línea de llenado no produce lotes, produce un **flujo**. Se pueden formar lotes artificialmente (todo lo de un turno, cada 5 000 botellas), pero hay tres problemas:

- **La espera.** El lote debe cerrarse y guardarse mientras se inspecciona; la decisión llega tarde, cuando las botellas ya salieron o se acumularon.
- **La mezcla.** Un cambio de boquilla, una avería o un turno distinto a mitad de lote dejan botellas buenas y malas mezcladas, y el plan ve un promedio que no describe a ninguna.
- **La naturaleza del lote.** Un lote no es una población fija con $p$ constante, sino un trozo de un proceso que cambia; y la distribución de $p$ entre lotes importa. Para eso están los gráficos de control del [cap. 12](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html).

*Diagrama: **Con lotes y sin lotes.** Arriba, la línea cortada en lotes de 5 000 botellas: el lote 2 mezcla botellas de antes y después de un cambio de boquilla y hay que esperar a que se cierre. Abajo, un plan continuo: se inspecciona a lo largo de la línea, y al hallar una defectuosa se pasa a inspeccionarlo todo hasta tener $i$ buenas seguidas.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#14-diagrama-7))

Los **planes de muestreo continuo** (*continuous sampling plans*) deciden por unidad, en el flujo, sin esperar un lote. Son planes de **inspección rectificadora**: lo inspeccionado se corrige o se retira, y lo que pasa sin inspeccionar es lo que determina la calidad de salida, como en la última sección del capítulo anterior.

**Cuando la normalidad falla.** Antes de pasar al muestreo continuo, un aviso sobre el plan por variables. Todo el cálculo de $P_a$ y de la fracción defectuosa $p=\Phi((L-\mu)/\sigma)$ usa la normal. Con una distribución de **colas pesadas** (*heavy tails*: los valores extremos son más probables que en la normal) la cola bajo $L$ es mayor que la que ve la normal. Para un lote con media 500 ml y desviación 1,5, la normal da una fracción bajo 495 ml de $0{,}0004$; una $t$ de 3 grados de libertad escalada a la misma media y desviación da $0{,}0052$: **unas 12 veces más**. El plan, que solo usa $\bar x$ y $s$, no lo nota. Y el cociente no tiene tope: crece cuanto más lejos está la media del límite (2,5 veces con media 499 ml, 12 con 500, 97 con 501 y unas 1 300 con 502). La consecuencia sobre la curva característica es más suave (con el mismo $p$ verdadero de 3 %, el plan acepta 0,50 de los lotes de colas pesadas contra 0,39 de los normales) pero la **estimación** de la fracción defectuosa del lote, que es lo que importa al consumidor, se equivoca en la cola por un factor que crece sin límite.

*Diagrama: **La normalidad falla.** A la izquierda, la normal y una $t$ de 3 grados de libertad escalada, con la misma media (499) y la misma desviación (1,5) y el límite $L=495$: la cola bajo 495 es 0,0038 con la normal y 0,0096 con las colas pesadas. A la derecha, la fracción bajo 495 contra la media del lote, en escala logarítmica: con media 500 ml, 0,0004 contra 0,0052.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#14-diagrama-8))

> **Laboratorio interactivo: Cuando la normalidad falla: dale colas pesadas al volumen de llenado y mira cómo el plan por variables estima mal la fracción fuera de tolerancia**
>
> El laboratorio compara el volumen de llenado normal con uno de colas pesadas (una $t$ de 10, 5 o 3 grados de libertad) con la misma media y la misma desviación estándar de 1,5 ml, y aplica el plan por variables de $\sigma$ desconocida del texto ($n=55$, $k=1{,}95$). Dibuja las densidades con el área bajo 495 ml, y la curva característica del plan contra la fracción **verdadera** bajo 495, con lotes normales y con colas pesadas (250 lotes simulados por cada media). El botón «Sortear 1 000 lotes» acepta o rechaza lotes con la media que elijas. La lectura da la fracción que ve la normal y la verdadera. ¿Con qué media el plan «ve» un lote casi perfecto que en realidad tiene más del 0,5 % bajo 495? ¿Cuánto cambia la curva característica, y cuánto la estimación de $p$? Sube la media hacia 500,5: ¿tiene tope el cociente entre la fracción verdadera y la que ve la normal?
>
> Las dos distribuciones tienen la misma media y la misma desviación estándar (1,5 ml): solo cambian las colas. El plan es el de σ desconocida del texto (n = 55, k = 1,95), que supone normalidad. La segunda gráfica se calcula con 250 lotes simulados por cada media, así que tiene algo de ruido. El cociente entre la fracción verdadera y la que ve la normal no tiene tope: con la t de 3 grados de libertad es 2,5 con media 499 ml y 12 con 500, y sigue creciendo al alejarse la media del límite.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#14-lab-4

## Planes de muestreo continuo de Dodge (CSP-1) para inspección por atributos

Harold Dodge propuso en 1943 el primer plan de muestreo continuo, el **CSP-1** (*continuous sampling plan*), en el artículo «A sampling inspection plan for continuous production» (*Annals of Mathematical Statistics*, 14, 1943). Se define con dos números, la **cantidad de unidades buenas seguidas** $i$ y la **fracción de muestreo** $f$:

1. **Fase de inspección total.** Se inspecciona el 100 % de las unidades, cada una apenas sale, hasta contar $i$ unidades buenas seguidas.
2. **Fase de muestreo.** Se inspeccionan solo unidades elegidas al azar, con probabilidad $f$ cada una, y las demás pasan sin mirar.
3. Si en el muestreo se halla una defectuosa, se **vuelve a la fase 1**, y se empieza de nuevo a contar buenas seguidas.

Toda defectuosa que se inspecciona se retira o se repone. Para la línea de llenado, el plan $i=100$, $f=1/10$: se pesan todas las botellas hasta ver 100 buenas seguidas, luego una de cada diez, y la primera mala que aparezca devuelve la línea a pesarlas todas.

*Diagrama: **El plan CSP-1.** Arriba, las dos fases y sus transiciones: $i$ buenas seguidas pasan al muestreo, y una defectuosa hallada regresa a la inspección total. Abajo, la cadena de Markov del contador de buenas seguidas: los estados $0,1,\dots,i-1$ avanzan con probabilidad $q=1-p$ y vuelven a 0 con $p$; el estado de muestreo se abandona con probabilidad $fp$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#14-diagrama-9))

**La cadena de Markov.** Cada unidad es defectuosa con probabilidad $p$ de forma independiente. El estado es el número de buenas seguidas $0,1,\dots,i-1$ más el estado de muestreo, y las transiciones son las del diagrama: de un estado $j<i-1$ se avanza con probabilidad $q$ y se regresa a 0 con $p$; de $i-1$ se pasa al muestreo con $q$; del muestreo se regresa a 0 con probabilidad $fp$ (la unidad es defectuosa y la eligieron) y se queda con $1-fp$. La teoría de las cadenas de Markov, en particular la de los ciclos de regeneración, está en [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/06-cadenas-de-markov.html); aquí se usa lo que da: cada ida y vuelta por la fase 1 y la fase 2 es un **ciclo** independiente de los demás.

**Proposición 14.6** (fracción inspeccionada y calidad media de salida de CSP-1). Con $q=1-p$, la fracción de unidades inspeccionadas a la larga es

$$
F=\frac{1}{(1-q^i)+q^i/f},\tag{14.4}
$$

y la **calidad media de salida** (AOQ, *average outgoing quality*: la fracción defectuosa de lo que sale, con las defectuosas halladas retiradas o repuestas) es $\text{AOQ}(p)=p\,(1-F)$. Su máximo, $\text{AOQL}$ (*average outgoing quality limit*), es el límite de la calidad media de salida.

**Demostración · [Proposición 14.6](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#mue14-prop-csp1).** Cada ciclo tiene una fase 1 de $U$ unidades (todas inspeccionadas) y una fase 2 de $V$ unidades, de las cuales se inspeccionan $fV$ en promedio. Por el teorema de renovación-recompensa, la fracción inspeccionada es $F=\dfrac{E[U]+E[\text{inspeccionadas en la fase 2}]}{E[U]+E[V]}$. Para $E[U]$, el número de unidades hasta tener $i$ buenas seguidas, condiciona en la posición de la primera mala: con probabilidad $q^{j-1}p$ la primera mala es la $j$-ésima ($j\le i$) y se gastan $j$ unidades y se empieza de nuevo, y con probabilidad $q^i$ se completan $i$ buenas sin ninguna mala. Entonces $E[U]=\sum_{j=1}^iq^{j-1}p\,(j+E[U])+i\,q^i$, de donde $E[U]\,q^i=\sum_{j=1}^iq^{j-1}p\,j+i\,q^i=\dfrac{1-q^i}{p}$ (la suma es $\big[1-(i+1)q^i+iq^{i+1}\big]/p$) y

$$
E[U]=\frac{1-q^i}{p\,q^i}.
$$

En la fase 2 cada unidad tiene probabilidad $fp$ de ser defectuosa e inspeccionada (el suceso que termina la fase), así que $V$ es geométrica con $E[V]=1/(fp)$, y se inspeccionan $f\,E[V]=1/p$ unidades en promedio. Con $E[U]+1/p=\dfrac{1}{p\,q^i}$ y $E[U]+\dfrac1{fp}=\dfrac{(1-q^i)+q^i/f}{p\,q^i}$, el cociente es [(14.4)](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#eq:mue14-F). Para la AOQ, las unidades inspeccionadas salen sin defectos y las no inspeccionadas (una fracción $1-F$) conservan su fracción defectuosa $p$ por independencia: $\text{AOQ}=p\,(1-F)$. $\blacksquare$

∎

El AOQ vale 0 con $p\to0$ (casi no hay defectos) y con $p\to1$ (se inspecciona todo), así que tiene un máximo, que se calcula numéricamente (no hay fórmula cerrada sencilla). Para $i=100$ y $f=1/10$ el **AOQL es $0{,}01090$ en $p=2{,}07\,\%$**: pase lo que pase, a la larga no salen más de 1,09 % de botellas defectuosas. Con $p=1\,\%$ se inspecciona la fracción $F=0{,}2329$ y la AOQ es $0{,}00767$; con $p=2\,\%$, $F=0{,}4559$ y AOQ $0{,}01088$; con $p=5\,\%$, $F=0{,}9494$ (casi todo) y AOQ $0{,}00253$. Las otras versiones del plan, el **CSP-2** y el **CSP-3** (*continuous sampling plans* de Dodge y Torrey, 1951), suavizan el regreso a la inspección total para no inspeccionar todo por una defectuosa aislada.

*Diagrama: **Las curvas del plan CSP-1 con $i=100$ y $f=1/10$.** A la izquierda, la calidad media de salida contra la fracción defectuosa de la línea: sube, llega al máximo ($0{,}01090$ en 2,07 %) y baja. A la derecha, la fracción inspeccionada: 0,155, 0,233, 0,456 y 0,949 con 0,5 %, 1 %, 2 % y 5 %.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#14-diagrama-10))

> **Laboratorio interactivo: El plan CSP-1: mueve la frecuencia de inspección y el número de unidades sin defecto y mira la calidad media de salida**
>
> El laboratorio simula, con semilla, 20 000 botellas de una línea con fracción defectuosa $p$ y las inspecciona con CSP-1 de $i$ y $f$ elegidos: las 600 primeras se dibujan en una tira (inspeccionadas o no, defectuosas halladas y las que pasaron, con la fase de cada una). Debajo, la curva de la AOQ con su máximo y la fracción inspeccionada $F$, cada una con el punto simulado junto a la teoría de [(14.4)](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#eq:mue14-F). Arrastrar sobre la curva de AOQ mueve $p$. Sube $i$ y mira bajar el AOQL; luego baja $f$ y mira cuánto se ahorra. ¿Con qué $p$ pasa la línea más tiempo en inspección total? ¿Cuántas botellas defectuosas pasan sin ser vistas, y por qué el AOQL no depende de que la línea sea muy mala?
>
> Primera gráfica: las 600 primeras botellas de la simulación, en seis filas de 100. Cada cuadro es una botella: lleno si se inspeccionó, vacío si pasó sin mirar; los rojos son defectuosas, con borde si pasaron sin ser vistas. La barra de abajo de cada fila marca la fase. Se retira o repone toda defectuosa que se halla.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#14-lab-2

### Práctica (en la terminal): Simula un plan por variables con k fijo sobre lotes normales y compara su curva característica con la de un plan por atributos de igual n, y luego simula CSP-1 sobre la línea de llenado

Vas a medir cuánta pendiente gana la curva por medir en vez de contar, ver cómo se equivoca si las colas son pesadas, y comprobar con una simulación las fórmulas de CSP-1. Trabaja en la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html), con el entorno activado:

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. Guarda este programa como `plan_variables.py` en la carpeta.

```
"""Plan por variables (s-method) contra plan por atributos de igual n, sobre el volumen de llenado de la embotelladora.
Lote: botellas con volumen ~ normal(mu, 1,5); límite inferior L = 495 ml. La fracción bajo L es p = norm.cdf((L - mu)/1,5).
Plan por variables (n = 55, k = 1,95): se acepta si (media - L)/s >= k.  Plan por atributos de igual n: (55, c = 1).
Uso: python plan_variables.py   (en la carpeta muestreo, con el entorno activado; escribe plan_variables.png)
"""
import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

rng = np.random.default_rng(2026)
L, SIGMA, N, K, C = 495.0, 1.5, 55, 1.95, 1
REP = 4000

def acepta_variables(x):
    return (x.mean(axis=1) - L) / x.std(axis=1, ddof=1) >= K

def curva(p_verdadera, generador):
    """Acepta de variables y de atributos con REP muestras por cada media del lote."""
    pv, pa_var, pa_atr = [], [], []
    for mu in np.linspace(496.0, 499.8, 24):
        x = generador(mu)                        # REP x N botellas
        pv.append(p_verdadera(mu))
        pa_var.append(acepta_variables(x).mean())
        pa_atr.append(((x < L).sum(axis=1) <= C).mean())
    return np.array(pv), np.array(pa_var), np.array(pa_atr)

normal = lambda mu: rng.normal(mu, SIGMA, (REP, N))
p_normal = lambda mu: stats.norm.cdf((L - mu) / SIGMA)
# colas pesadas: t de 3 grados de libertad con la misma media y la misma desviación estándar (1,5)
ESC = SIGMA / np.sqrt(3.0)
pesadas = lambda mu: mu + ESC * rng.standard_t(3, (REP, N))
p_pesadas = lambda mu: stats.t.cdf((L - mu) / ESC, 3)

pv, pa_v, pa_a = curva(p_normal, normal)         # curvas para la figura
print("Lotes normales, con la media exacta de cada p (media = L + u_p * sigma), 4 000 muestras de 55:")
print("   p exacta   Pa variables   Pa atributos(55, 1)")
for q in (0.005, 0.01, 0.02, 0.03, 0.05, 0.08):
    x = normal(L - stats.norm.ppf(q) * SIGMA)
    print(f"   {q:.4f}      {acepta_variables(x).mean():.3f}          {((x < L).sum(axis=1) <= C).mean():.3f}")
pv2, pa_v2, _ = curva(p_pesadas, pesadas)
print("Mismo p verdadero, lotes normales y con colas pesadas (t de 3 g. l., misma media y desviación estándar):")
print("   p exacta   Pa lotes normales   Pa colas pesadas")
for q in (0.01, 0.03, 0.05):
    xn = normal(L - stats.norm.ppf(q) * SIGMA)
    xp = pesadas(L - ESC * stats.t.ppf(q, 3))
    print(f"   {q:.3f}         {acepta_variables(xn).mean():.3f}               {acepta_variables(xp).mean():.3f}")
print("La fracción que ve la normal y la verdadera, según la media del lote:")
for mu in (499.0, 500.0, 501.0, 502.0):
    x = pesadas(mu)
    print(f"   media {mu}: verdadera bajo 495 = {p_pesadas(mu):.4f}, la que diría la normal = {p_normal(mu):.6f} "
          f"(cociente {p_pesadas(mu) / p_normal(mu):.1f}); el plan acepta {acepta_variables(x).mean():.3f}")

fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
ejes[0].plot(pv, pa_v, "o-", label="variables n = 55, k = 1,95")
ejes[0].plot(pv, pa_a, "s--", label="atributos n = 55, c = 1")
ejes[0].set_xlim(0, 0.1)
ejes[0].set_xlabel("fracción verdadera bajo 495 ml")
ejes[0].set_ylabel("probabilidad de aceptar")
ejes[0].set_title("lotes normales")
ejes[0].legend()
ejes[1].plot(pv, pa_v, "o-", label="variables, lotes normales")
ejes[1].plot(pv2, pa_v2, "^-", label="variables, colas pesadas")
ejes[1].set_xlim(0, 0.1)
ejes[1].set_xlabel("fracción verdadera bajo 495 ml")
ejes[1].set_title("la normalidad falla")
ejes[1].legend()
plt.tight_layout()
plt.savefig("plan_variables.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python plan_variables.py
```

3. Guarda este otro como `csp1.py`, que simula una línea de 400 000 botellas con el plan CSP-1 ($i=100$, $f=1/10$) y la compara con la teoría:

```
"""Plan de muestreo continuo CSP-1 de Dodge para la línea de llenado: se inspecciona todo hasta tener i = 100 botellas
buenas seguidas, luego solo 1 de cada 10 (f = 1/10), y se vuelve a inspeccionar todo al hallar una defectuosa.
Uso: python csp1.py   (en la carpeta muestreo, con el entorno activado; escribe csp1.png)
"""
import matplotlib.pyplot as plt
import numpy as np

I, F_MUESTREO = 100, 0.10

def teoria(p, i=I, f=F_MUESTREO):
    q = 1 - p
    F = 1 / ((1 - q**i) + q**i / f)          # fracción inspeccionada
    return F, p * (1 - F)                    # (F, AOQ)

def simular(p, n_unid=400_000, i=I, f=F_MUESTREO, rng=None):
    """Una línea de n_unid botellas: devuelve (fracción inspeccionada, fracción defectuosa que sale)."""
    rng = rng or np.random.default_rng(2026)
    defect = rng.random(n_unid) < p            # defectuosa o no
    elegida = rng.random(n_unid) < f           # en fase de muestreo, se inspecciona con probabilidad f
    inspeccionadas = sale_mala = 0
    racha, muestreo = 0, False
    for k in range(n_unid):
        if muestreo:
            if elegida[k]:
                inspeccionadas += 1
                if defect[k]:                 # se halló: se retira y se vuelve al 100 %
                    muestreo, racha = False, 0
            elif defect[k]:
                sale_mala += 1                # no se inspeccionó: pasa con su defecto
        else:
            inspeccionadas += 1
            if defect[k]:
                racha = 0
            else:
                racha += 1
                if racha == i:
                    muestreo = True
    return inspeccionadas / n_unid, sale_mala / n_unid

print("   p      F teórica  F simulada   AOQ teórica  AOQ simulada")
for p in (0.005, 0.01, 0.02, 0.05, 0.10):
    F, aoq = teoria(p)
    Fs, aoqs = simular(p)
    print(f"{p:6.3f}    {F:.4f}     {Fs:.4f}       {aoq:.5f}      {aoqs:.5f}")

ps = np.linspace(0.0005, 0.15, 600)
aoq = np.array([teoria(p)[1] for p in ps])
j = int(aoq.argmax())
print(f"AOQL = {aoq[j]:.5f} en p = {ps[j]:.4f}")

fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
ejes[0].plot(ps, aoq)
ejes[0].plot(ps[j], aoq[j], "ro")
ejes[0].set_xlabel("fracción defectuosa que produce la línea, p")
ejes[0].set_ylabel("calidad media de salida (AOQ)")
ejes[1].plot(ps, [teoria(p)[0] for p in ps])
ejes[1].set_xlabel("fracción defectuosa que produce la línea, p")
ejes[1].set_ylabel("fracción inspeccionada")
plt.tight_layout()
plt.savefig("csp1.png", dpi=120)
plt.show()
```

```
python csp1.py
```

**Qué observar:** con lotes normales, en los $p$ exactos del contrato y con el mismo $n=55$, la curva por variables es más empinada: acepta $0{,}951$ en $p=1\,\%$ contra $0{,}895$ de atributos con $c=1$, y $0{,}107$ en $5\,\%$ (el valor exacto es $0{,}0987$; la diferencia es ruido de las 4 000 muestras) contra $0{,}242$ (exacto $0{,}2319$): el plan por variables cumple el contrato, y el de atributos de 55 con $c=1$ deja pasar casi uno de cada cuatro lotes malos. Con colas pesadas (una $t$ de 3 grados de libertad con la misma media y desviación) y el mismo $p$ verdadero, el plan acepta más en la cola mala (con $p=3\,\%$, $0{,}50$ contra $0{,}39$ de los lotes normales) y, sobre todo, se equivoca en lo que cree: un lote con media 500 ml parece tener $0{,}0004$ bajo 495 y tiene $0{,}0052$ (12 veces más); con media 501 ml el cociente es 97 y con 502, unas 1 300: no tiene tope. En CSP-1, la fracción inspeccionada simulada es $0{,}153$, $0{,}232$ y $0{,}948$ con $p=0{,}5$, 1 y 5 %, contra $0{,}155$, $0{,}233$ y $0{,}949$ de la fórmula, y la calidad de salida simulada $0{,}0042$, $0{,}0078$ y $0{,}0027$ contra $0{,}0042$, $0{,}0077$ y $0{,}0025$; el máximo teórico es $0{,}01090$ en $p=0{,}0207$. Con $p=2\,\%$ el ruido es mayor porque el plan oscila entre fases (simulada $0{,}484$ contra $0{,}456$): con una sola línea larga el ciclo es largo y hacen falta más botellas para promediarlo.

## Ejercicios

**Ejercicio 14.1** ★☆☆. Diseña con [(14.2)](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#eq:mue14-plan) el plan por variables con $\sigma$ conocida para $p_0=2\,\%$, $p_1=8\,\%$ y $\alpha=\beta=0{,}05$. Usa $u_{2\%}=2{,}054$, $u_{8\%}=1{,}405$, $z_{0,95}=1{,}645$.

**Pista.** $n=\big(2z_{0,95}/(u_0-u_1)\big)^2$ y $k$ es el promedio de $u_0$ y $u_1$ cuando $\alpha=\beta$.

**Solución.** $n=(3{,}290/0{,}649)^2=25{,}7$, o sea 26, y $k=(2{,}054+1{,}405)/2=1{,}729$ (con $\alpha=\beta$, $k$ queda a la mitad).

**Ejercicio 14.2** ★☆☆. Con el plan $(n=19,\ k=1{,}94)$, $\sigma$ conocida, calcula $P_a$ para un lote con 3 % de botellas bajo 495 ml. Usa $u_{3\%}=1{,}881$.

**Pista.** $P_a=\Phi\big(\sqrt n\,(u_p-k)\big)$.

**Solución.** $\sqrt{19}\,(1{,}881-1{,}94)=4{,}359\cdot(-0{,}059)=-0{,}258$ y $\Phi(-0{,}258)=0{,}398$. El plan por atributos (132, 3) da 0,438 en el mismo $p$.

**Ejercicio 14.3** ★★☆. Demuestra que, en el plan con $\sigma$ conocida, $P_a$ es decreciente en $p$ y que, al crecer $n$ con $k$ fijo, la curva tiende a un escalón en $p^*=\Phi(-k)$. Calcula $p^*$ para $k=1{,}94$.

**Pista.** $u_p=z_{1-p}$ decrece con $p$. El argumento $\sqrt n\,(u_p-k)$ tiende a $+\infty$ si $u_p>k$ y a $-\infty$ si $u_p<k$.

**Solución.** $u_p=\Phi^{-1}(1-p)$ es decreciente en $p$, y $\Phi$ es creciente, así que $P_a$ decrece. Con $n\to\infty$, $P_a\to1$ si $u_p>k$ y a 0 si $u_p<k$; $u_p=k$ equivale a $p=1-\Phi(k)=\Phi(-k)$. Con $k=1{,}94$, $p^*=\Phi(-1{,}94)=0{,}0262$: el plan ideal acepta todo lote con menos de 2,62 % de botellas bajo 495 ml.

**Ejercicio 14.4** ★★☆. Con la aproximación [(14.3)](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#eq:mue14-n-desconocida), calcula $n$ para $\sigma$ desconocida a partir de $n_0=18{,}44$ y $k=1{,}943$, y compáralo con el valor exacto 55. ¿Qué pasa con el factor $1+k^2/2$ si el contrato exige más separación entre $p_0$ y $p_1$?

**Pista.** $1+k^2/2=1+1{,}888$.

**Solución.** $2{,}888\cdot18{,}44=53{,}3$, y el exacto es 55 (la aproximación normal queda un poco corta). Si $p_1$ sube y se separa de $p_0$, $u_1$ baja y $k$, que es un promedio de $u_0$ y $u_1$, también baja; con él baja $1+k^2/2$, así que desconocer $\sigma$ cuesta relativamente menos.

**Ejercicio 14.5** ★★☆. Calcula la fracción inspeccionada $F$ y la AOQ del plan CSP-1 con $i=100$ y $f=1/10$ cuando $p=2\,\%$, sabiendo que $q^{100}=0{,}1326$.

**Pista.** Usa [(14.4)](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#eq:mue14-F) y $\text{AOQ}=p(1-F)$.

**Solución.** $F=1/\big((1-0{,}1326)+0{,}1326\cdot10\big)=1/(0{,}8674+1{,}326)=0{,}4559$ y $\text{AOQ}=0{,}02\cdot0{,}5441=0{,}01088$, casi el máximo $0{,}01090$.

**Ejercicio 14.6** ★★☆. Con $f=1/10$, ¿cuál es el menor $i$ (múltiplo de 5) para que el AOQL de CSP-1 sea a lo más $0{,}5\,\%$? Calcúlalo con un programa que recorra $p$ y maximice $p(1-F)$.

**Pista.** Para cada $i$ calcula $\text{AOQ}(p)=p(1-F(p))$ en una rejilla de $p$ entre 0 y 0,3 y toma el máximo; $F$ está en [(14.4)](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#eq:mue14-F).

**Solución.** Con $i=200$ el AOQL es $0{,}548\,\%$ y con $i=300$, $0{,}366\,\%$; el menor $i$ múltiplo de 5 con AOQL $\le0{,}5\,\%$ es $i=220$ ($0{,}498\,\%$, en $p=0{,}95\,\%$). Subir $i$ baja el AOQL porque la línea pasa a muestreo solo cuando ya demostró estar muy limpia.

**Ejercicio 14.7** ★★★. Demuestra el valor $E[U]=(1-q^i)/(p\,q^i)$ del número esperado de unidades hasta tener $i$ buenas seguidas mediante la recursión sobre la primera defectuosa, y calcúlalo con $i=100$ para $p=1\,\%$ y para $p=2\,\%$. (Es el largo de la fase 1 de CSP-1.)

**Pista.** Condiciona en $j$, la posición de la primera defectuosa: si $j>i$, termina en $i$ unidades; si $j\le i$, gastó $j$ y empieza de nuevo.

**Solución.** $E=\sum_{j=1}^iq^{j-1}p\,(j+E)+i\,q^i$ y $\sum_{j=1}^iq^{j-1}p=1-q^i$, así que $E\,q^i=\sum_{j=1}^iq^{j-1}p\,j+i\,q^i$. La suma de $jq^{j-1}p$ es $[1-(i+1)q^i+iq^{i+1}]/p$; con $+iq^i$ queda $(1-q^i)/p$. Con $p=1\,\%$, $q^{100}=0{,}366$ y $E=0{,}634/(0{,}01\cdot0{,}366)=173$ unidades; con $p=2\,\%$, $q^{100}=0{,}1326$ y $E=0{,}8674/(0{,}02\cdot0{,}1326)=327$. Cuanto peor la línea, más tarda en reunir una racha de 100 buenas.

**Ejercicio 14.8** ★★★. Con scipy, calcula la fracción verdadera bajo 495 ml de un lote con media 500 ml cuando el volumen es una $t$ de 3 grados de libertad con desviación estándar 1,5 y compárala con la de la normal. Repite con medias de 499, 501 y 502 ml: ¿el cociente tiene tope? ¿Por qué un plan por variables no la detecta?

**Pista.** La $t_3$ tiene varianza 3, así que la escala es $1{,}5/\sqrt3$. Usa `stats.t.cdf((495 - 500) / escala, 3)`.

**Solución.** La normal da $\Phi(-5/1{,}5)=0{,}00043$; la $t_3$ escalada da $0{,}0052$, unas 12 veces más. El cociente crece sin tope al alejar la media del límite: 2,5 con media 499, 97 con 501 y unas 1 300 con 502. El plan solo usa $\bar x$ y $s$, y estos dos números son los mismos en las dos distribuciones: lo único que ve es una media lejos del límite y una dispersión de 1,5.

## Con la IA

### Prompt para la IA: Revisa mi plan de aceptación por variables

```
Te paso los datos de un material: el límite de especificación, el NCA con su riesgo del productor, la calidad límite con su riesgo del consumidor, la desviación estándar del proceso (si la conozco) y una muestra de mediciones de un lote. Diseña el plan por variables con $\sigma$ conocida y desconocida (la $t$ no central de `scipy.stats.nct`), comprueba con una simulación de semilla fija que cumple los dos puntos, compáralo con el plan por atributos de los mismos riesgos y dime cuánta muestra ahorra. Antes de aceptar el plan, revisa la normalidad de mi muestra con una gráfica de probabilidad normal y dime qué le pasa al plan si las colas son más pesadas. Muéstrame el código.
```

## La idea clave

Medir en lugar de contar da más información por unidad: el plan por variables $(n,k)$ acepta si $\bar x-k\sigma\ge L$ (o con $s$), tiene curva $P_a(p)=\Phi\big(\sqrt n\,(u_p-k)\big)$ con $\sigma$ conocida, y $n$ y $k$ salen de dos puntos del contrato con [(14.2)](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html#eq:mue14-plan). Para la embotelladora ($p_0=1\,\%$, $p_1=5\,\%$, $\alpha=0{,}05$, $\beta=0{,}10$), 19 botellas si se conoce $\sigma$, 55 si no y 132 por atributos. El costo es suponer la forma de la distribución: con colas pesadas el plan no ve la cola y subestima la fracción fuera del límite: unas 12 veces con media 500 ml, y más cuanto más lejos esté la media del límite. Las normas (MIL-STD-414, ANSI/ASQ Z1.9, ISO 3951-1) ponen esto en tablas con las mismas reglas de cambio que las de atributos. Cuando la producción no viene en lotes, el CSP-1 de Dodge inspecciona todo hasta $i$ buenas seguidas, luego una fracción $f$, y vuelve a todo si halla una mala: inspecciona la fracción $F=1/\big((1-q^i)+q^i/f\big)$ y deja salir, como máximo, el AOQL de la curva $p(1-F)$ ($0{,}0109$ con $i=100$ y $f=1/10$).

*Medir en lugar de contar da más información por unidad, a cambio de suponer la forma de la distribución.*

## Pruébate

### Pruébate

- **¿Por qué un plan por variables necesita menos muestra que uno por atributos?**
  Respuesta: Porque usa el valor de cada medición, no solo si pasó un umbral, y así estima la distancia del lote al límite con más precisión.
- **¿Qué fija el plan $(n,k)$ con $\sigma$ conocida?**
  Respuesta: Dos puntos de la curva: $\sqrt n(u_0-k)=z_{1-\alpha}$ y $\sqrt n(u_1-k)=-z_{1-\beta}$, que dan $n$ y $k$.
- **¿Cuánto cuesta desconocer $\sigma$?**
  Respuesta: Unas $1+k^2/2$ veces más muestra (aquí casi tres veces), porque $s$ también varía y ensancha el índice de calidad.
- **¿Qué supone un plan por variables y qué pasa si falla?**
  Respuesta: Una distribución normal; con colas más pesadas la cola bajo el límite es mayor que la que ve el plan y la fracción defectuosa se subestima.
- **¿Por qué es difícil formar lotes en una producción continua?**
  Respuesta: Hay que esperar a cerrar el lote, y los cambios del proceso a mitad de lote mezclan unidades buenas y malas.
- **¿Qué hace CSP-1 y qué garantiza?**
  Respuesta: Inspecciona todo hasta $i$ buenas seguidas, luego una fracción $f$, y vuelve a todo al hallar una defectuosa; garantiza un límite de la calidad media de salida (AOQL).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué pruebas formales de normalidad hay y cuándo fallan o no sirven?
   Pista: busca «Shapiro-Wilk Anderson-Darling normality test power small samples».
2. ¿Qué hacen los planes de variables cuando la característica tiene **dos** límites de especificación?
   Pista: busca «ISO 3951 double specification limit combined control».
3. ¿Cómo se diseña un CSP-2 para un AOQL dado y cuánto menos inspecciona que un CSP-1?
   Pista: busca «Dodge Torrey CSP-2 design AOQL tables».
4. ¿Cómo se usa el **muestreo por unidad monetaria** en auditoría, y qué se parece al plan por variables?
   Pista: busca «monetary unit sampling audit».
5. ¿Qué es el plan por variables **no paramétrico** y qué pasa si no se conoce la distribución?
   Pista: busca «nonparametric variables sampling plan acceptance».

## Para saber más

### Para saber más

- [Acceptance sampling](https://en.wikipedia.org/wiki/Acceptance_sampling) · atributos y variables, riesgos y planes, en inglés
- [Noncentral t-distribution](https://en.wikipedia.org/wiki/Noncentral_t-distribution) · la distribución que da la curva con \sigma desconocida, en inglés
- [scipy.stats.nct](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.nct.html) · la t no central en SciPy, en inglés
- [MIL-STD-105](https://en.wikipedia.org/wiki/MIL-STD-105) · la norma hermana de atributos y su historia, en inglés
- [Dodge (1943), A sampling inspection plan for continuous production](https://projecteuclid.org/journals/annals-of-mathematical-statistics/volume-14/issue-3/A-Sampling-Inspection-Plan-for-Continuous-Production/10.1214/aoms/1177731467.full) · el artículo que define el CSP-1, en inglés
- [AcceptanceSampling](https://cran.r-project.org/package=AcceptanceSampling) · atributos y variables en R, en inglés
