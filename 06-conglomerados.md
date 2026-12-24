---
titulo: "Muestreo por conglomerados monoetápico"
curso: "Muestreo y control de calidad"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/mate-muestreo/06-conglomerados.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Muestreo por conglomerados monoetápico

*Ocho manzanas completas de Valle Claro suman unos 393 hogares, y entrevistarlas cuesta una fracción de lo que cuesta ir a 393 hogares dispersos por la ciudad. Pero el error estándar del ingreso medio es $166{,}7$ pesos, contra $44{,}6$ del aleatorio simple del mismo tamaño: los 393 hogares valen como 28. La culpa es de un número, la correlación intraclase del ingreso por manzana, $\rho=0{,}2418$, que multiplica la varianza por $1+(m-1)\rho$. Con el gasto ($\rho=0{,}05$) la pérdida es de 3 veces; con las personas por hogar ($\rho\approx0$) no hay pérdida. Este capítulo demuestra esa fórmula, calcula los estimadores cuando las manzanas son del mismo tamaño y cuando no lo son (con probabilidad igual y proporcional al tamaño) y termina con la cuenta de cuántas manzanas visitar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/06-conglomerados.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta el [cap. 5](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html) la unidad de muestreo fue el hogar. Pero no siempre hay una lista de hogares, y casi nunca es barato visitarlos uno por uno por toda la ciudad. Lo que sí existe es una lista de **grupos** de hogares: manzanas, colegios, edificios, aldeas. El **muestreo por conglomerados** (*cluster sampling*) sortea grupos y estudia **todas** las unidades de cada grupo elegido; es monoetápico porque hay una sola etapa de sorteo. El caso de elegir además algunos hogares dentro de cada grupo es el del [cap. 7](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html).

**Observación 6.1** (La encuesta de Valle Claro). La ciudad **ficticia** de la encuesta (cap. 1) tiene $N=9\,838$ hogares en $K=200$ manzanas de 20 a 80 hogares (media $49{,}19$, desviación $17{,}28$). Aquí el conglomerado es la manzana. Para el ingreso, $\bar Y=1\,493{,}82$ pesos y $S=902{,}01$. En este capítulo $K=200$ es el número de manzanas (conglomerados) y $N=9\,838$ el de hogares; se eligen $n$ manzanas. Las manzanas se numeran $0,\dots,199$ con manzana $=$ columna $\times10+$ fila del mapa.

*Diagrama: **Por qué conglomerados.** Con un marco de manzanas se sortean $n$ de ellas, se visitan todos los hogares de cada una y se estima con los totales de las manzanas. Abajo, Valle Claro: un aleatorio simple de 393 hogares visita unos 390 lugares distintos y tiene error estándar $44{,}6$; ocho manzanas completas visitan 8 lugares y tienen $166{,}7$ con el estimador de razón (*ratio estimator*, el del [cap. 4](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html)), un efecto de diseño de $14{,}0$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#06-diagrama-1))

## Descripción: cuándo el marco es de grupos y no de personas

> **Imagínalo así.** Un inspector de salud que debe revisar una muestra de las tiendas de una ciudad no sale con una lista de tiendas, sino con un mapa de calles. Sortea calles y revisa todas las tiendas de cada una. Recorre pocos lugares, pero las tiendas de una misma calle se parecen (mismo barrio, mismo alquiler), y 10 tiendas de una calle dicen menos que 10 tiendas de 10 calles.

Se usa cuando (1) no hay marco de las unidades finales pero sí de los grupos, (2) la población está dispersa y visitar cada unidad cuesta mucho, o (3) interesa estudiar el grupo mismo (el colegio, la familia). La **ventaja** es el costo; la **desventaja** es la precisión, porque las unidades de un mismo grupo tienden a parecerse y cada una aporta menos información nueva.

*Diagrama: **El mismo mapa, dos diseños.** Un aleatorio simple de 364 hogares los reparte por toda Valle Claro (364 lugares que visitar). Ocho manzanas completas elegidas al azar (las manzanas 5, 15, 34, 71, 74, 92, 125 y 164) dan el mismo número de hogares en ocho puntos del mapa.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#06-diagrama-2))

## Conglomerados de igual tamaño: estimadores de total, promedio y proporción y su precisión

Sea primero el caso en que las $K$ manzanas tienen el mismo número $M$ de hogares ($N=KM$). Si $\bar y_i$ es la media de la manzana $i$ y se sortean $n$ manzanas con igual probabilidad y sin reemplazo, los estimadores son

$$
\hat{\bar Y}=\bar y_{cl}=\frac1n\sum_{i\in s}\bar y_i,\qquad \hat Y=KM\,\bar y_{cl},\qquad \hat P=\frac1n\sum_{i\in s}p_i ,\tag{6.1}
$$

con $p_i$ la proporción de la manzana $i$. Es el promedio de las $n$ medias de manzana.

**Teorema 6.2** (el estimador de igual tamaño). $\bar y_{cl}$ es insesgado para $\bar Y$ y

$$
\operatorname{Var}(\bar y_{cl})=\Bigl(1-\frac nK\Bigr)\frac{S_b^2}{n},\qquad S_b^2=\frac1{K-1}\sum_{i=1}^K(\bar Y_i-\bar Y)^2 ,\tag{6.2}
$$

donde $\bar Y_i$ es la media de la manzana $i$ en la población. Un estimador insesgado de la varianza es $(1-\frac nK)\,s_b^2/n$, con $s_b^2$ la varianza de las $n$ medias muestrales. El factor $1-n/K$ es la **corrección por finitud** (*finite population correction*, `fpc` en el código de la práctica).

**Demostración · [Teorema 6.2](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#mue06-igual).** Como todas las manzanas tienen $M$ hogares, $\bar Y=\frac1K\sum_i\bar Y_i$ y $\bar y_{cl}$ es la media de un aleatorio simple de $n$ elementos de la población de $K$ valores $\bar Y_1,\dots,\bar Y_K$. Por el [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html), esa media es insesgada para $\bar Y$ con la varianza escrita, y $s_b^2$ es insesgada para $S_b^2$. $\blacksquare$

∎

La proporción es el caso $y\in\{0,1\}$. El total se estima con $KM\bar y_{cl}$ y su varianza es $(KM)^2$ veces la de $\bar y_{cl}$. Todo el cálculo opera con **una cifra por manzana**: la unidad efectiva de la muestra son $n$ números, no $nM$.

*Diagrama: **El estimador de igual tamaño.** De tres manzanas de cinco hogares se calcula la media de cada una y se promedian; la varianza es la de un aleatorio simple de medias de manzana, con corrección $1-n/K$, dividida entre $n$. La unidad de muestreo es la manzana.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#06-diagrama-3))

## La correlación intraclase y el efecto de diseño

La **correlación intraclase** (*intraclass correlation*) $\rho$ mide cuánto se parecen dos hogares de la misma manzana frente a dos hogares cualquiera. Con $K$ manzanas de $M$ hogares, $\rho=1-\dfrac{M}{M-1}\dfrac{SSW}{SST}$, donde $SST=\sum_{i,j}(y_{ij}-\bar Y)^2=(N-1)S^2$ es la suma de cuadrados total (*total sum of squares*) y $SSW=\sum_{i,j}(y_{ij}-\bar Y_i)^2$ la de dentro de las manzanas (*within*). Vale $1$ si los hogares de cada manzana son idénticos, $0$ si el agrupamiento no tiene relación con $y$ y llega a $-1/(M-1)$ si las medias de manzana son todas iguales. (Con tamaños desiguales se calcula por el análisis de varianza, ANOVA (*analysis of variance*), con el tamaño medio corregido; así sale el $0{,}2418$ del ingreso de Valle Claro. Es el mismo $\rho_w$ del [cap. 5](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html), para un sistemático con un solo conglomerado.)

El **efecto de diseño** (*design effect*) es el cociente entre la varianza del diseño y la del aleatorio simple del mismo número de hogares: $\operatorname{deff}=\operatorname{Var}(\bar y_{cl})/\operatorname{Var}(\bar y_{MAS})$, con MAS, *simple random sampling*, el muestreo aleatorio simple del [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html).

**Teorema 6.3** (el efecto de diseño de los conglomerados). Con $K$ manzanas de $M$ hogares ($N=KM$) y $n$ manzanas, comparadas con un aleatorio simple de $nM$ hogares,

$$
\operatorname{deff}=\frac{N-1}{N-M}\,\bigl[1+(M-1)\rho\bigr]\ \approx\ 1+(M-1)\rho .\tag{6.3}
$$

**Demostración · [Teorema 6.3](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#mue06-deff).** La suma de cuadrados entre manzanas (*between*) es $SSB=M\sum_i(\bar Y_i-\bar Y)^2=M(K-1)S_b^2$, y la descomposición $SST=SSB+SSW$ es la del ANOVA. De la definición de $\rho$, $SSW=SST(1-\rho)\frac{M-1}{M}$, y entonces

$$
SSB=SST\Bigl[1-(1-\rho)\frac{M-1}M\Bigr]=SST\,\frac{1+(M-1)\rho}{M}.
$$

Igualando las dos expresiones de $SSB$ y usando $SST=(N-1)S^2$: $S_b^2=\dfrac{(N-1)S^2\,[1+(M-1)\rho]}{M^2(K-1)}=\dfrac{(N-1)S^2\,[1+(M-1)\rho]}{M(N-M)}$, porque $M(K-1)=N-M$. Entonces

$$
\operatorname{Var}(\bar y_{cl})=\Bigl(1-\frac nK\Bigr)\frac{S_b^2}{n}=\Bigl(1-\frac nK\Bigr)\frac{S^2}{nM}\cdot\frac{(N-1)[1+(M-1)\rho]}{N-M},
$$

y el aleatorio simple de $nM$ hogares tiene $(1-\frac{nM}N)\frac{S^2}{nM}$ con el mismo $1-\frac nK=1-\frac{nM}N$. El cociente es la fórmula. Como $\frac{N-1}{N-M}\approx1$ cuando hay muchas manzanas, $\operatorname{deff}\approx1+(M-1)\rho$. $\blacksquare$

∎

Dos lecturas. Si $\rho=0$, el agrupar no cuesta nada: $\operatorname{deff}\approx1$. Si $\rho>0$, cada hogar de más en la misma manzana aporta menos información, y los $nM$ hogares valen como $nM/\operatorname{deff}$ de un aleatorio simple (el **tamaño efectivo**, *effective sample size*). Y como $\rho$ es de unos pocos centésimos para casi todas las variables, pero $M$ multiplica, **la manzana grande es la enemiga**: con $\rho=0{,}02$ una manzana de 50 hogares ya duplica la varianza.

*Diagrama: **Efecto de diseño contra $\rho$.** Rectas $1+(m-1)\rho$ para manzanas de 10, 25, 50 y 80 hogares, con las variables de Valle Claro sobre la de 50: ingreso ($\rho=0{,}24$; $12{,}65$), gasto ($0{,}05$; $3{,}24$), internet ($0{,}03$; $2{,}45$) y personas ($\approx0$; $0{,}95$).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#06-diagrama-5))

En Valle Claro con $m=49{,}19$: ingreso $12{,}65$, gasto $3{,}24$, internet $2{,}45$, personas $0{,}95$ (el $-0{,}0009$ de la correlación). El de las personas casi no pierde nada porque el número de personas de un hogar no se parece al de sus vecinos de manzana; el del ingreso pierde mucho porque el ingreso se parece dentro del barrio. La descomposición lo muestra:

*Diagrama: **De dónde viene el parecido.** Para el ingreso, $19{,}2$ % de la variación total es entre barrios, $6{,}4$ % entre manzanas del mismo barrio y $74{,}4$ % dentro de la manzana. Para las personas por hogar, casi todo ($98{,}1$ %) es dentro de la manzana.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#06-diagrama-4))

Como la mayor parte del parecido del ingreso es el del barrio, conviene **estratificar por barrio y conglomerar dentro** (el [cap. 3](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html) y el [cap. 7](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html) lo combinan): con 4 estratos, los conglomerados se sortean dentro de cada barrio y la varianza entre barrios desaparece.

> **Laboratorio interactivo: Mueve la correlación intraclase de las manzanas y mira cómo crece el efecto de diseño frente a un aleatorio simple del mismo tamaño**
>
> En una ciudad de juguete de 200 manzanas de 50 hogares (no es Valle Claro) eliges $\rho$ y el número de manzanas. Primero predices el efecto de diseño para $\rho=0{,}2$ y luego compruebas. Se sortean 2 000 muestras de manzanas completas y de hogares sueltos, con histogramas en la misma escala; la lectura da el efecto de diseño exacto, el de la fórmula $1+(M-1)\rho$ y el tamaño efectivo. ¿Con qué $\rho$ las manzanas completas valen como la mitad de los hogares sueltos?
>
> Una ciudad de juguete de 200 manzanas con 50 hogares cada una (no es Valle Claro; sus valores tienen media 1 494 y desviación 902 como el ingreso de la ciudad), en la que el parecido dentro de la manzana lo fija ρ. Se compara elegir n manzanas completas con elegir al azar los mismos n × 50 hogares. Mueve ρ: con ρ = 0 los dos diseños empatan, y cuanto más se parecen los hogares de una manzana, más se ensancha el histograma de arriba. En la tercera gráfica, el punto verde es el ingreso de Valle Claro (ρ = 0,24 con manzanas de 49 hogares).
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#06-lab-1

### Práctica (en la terminal): Declara en `survey` un diseño por conglomerados con `svydesign(ids = ~manzana)` y pide `deff = TRUE` en `svymean`

Vas a sortear 40 manzanas completas de Valle Claro, declarar el diseño en R y comparar el efecto de diseño que da `survey` con $1+(m-1)\rho$. El guion de R lee `valle_claro.csv`, que guardó el [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html) desde Python. Corre con R instalado o en [webR](https://webr.r-wasm.org/latest/), el R del navegador (el paquete `survey` está disponible allí). Trabaja en la carpeta `muestreo` del cap. 1, con el entorno activado:

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. En R. Guarda este guion como `conglomerados.R` en la carpeta (en R instalado: `install.packages("survey")` una sola vez).

```
# Conglomerados con survey: 40 manzanas de Valle Claro completas (cap. 6 de Muestreo y control de calidad)
library(survey)
d <- read.csv("valle_claro.csv")
set.seed(2026)
elegidas <- sample(unique(d$manzana), 40)
m <- d[d$manzana %in% elegidas, ]
m$K <- 200                                    # manzanas en la población (fpc: finite population correction)
cat("manzanas:", length(elegidas), " hogares:", nrow(m), "\n")
dis <- svydesign(ids = ~manzana, data = m, fpc = ~K)
print(svymean(~ingreso, dis, deff = TRUE))
print(svymean(~internet, dis, deff = TRUE))
print(svymean(~personas, dis, deff = TRUE))
# correlación intraclase por ANOVA con todas las manzanas de la ciudad
a <- anova(lm(ingreso ~ factor(manzana), data = d))
msb <- a[1, "Mean Sq"]; msw <- a[2, "Mean Sq"]
tam <- table(d$manzana); m0 <- (nrow(d) - sum(tam^2) / nrow(d)) / (length(tam) - 1)
rho <- (msb - msw) / (msb + (m0 - 1) * msw)
mbar <- nrow(m) / length(elegidas)
cat("rho =", round(rho, 4), " m =", round(mbar, 2), " 1 + (m - 1) rho =", round(1 + (mbar - 1) * rho, 2), "\n")
```

```
Rscript conglomerados.R
```

2. En Python, el mismo cálculo a mano (sin `survey`). Guarda este programa como `conglomerados.py`.

```
"""Conglomerados: 40 manzanas completas de Valle Claro, el efecto de diseño y su fórmula (cap. 6).
Uso: python conglomerados.py   (en la carpeta muestreo, con el entorno activado; escribe conglomerados.png)"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

from poblacion import ciudad

d = pd.DataFrame(ciudad())
K, N = d["manzana"].nunique(), len(d)
tam = d.groupby("manzana").size()
total = d.groupby("manzana")["ingreso"].sum()
rng = np.random.default_rng(2026)

# correlación intraclase por ANOVA con tamaños desiguales
g = d["ingreso"].mean()
ssb = (tam * (d.groupby("manzana")["ingreso"].mean() - g) ** 2).sum()
ssw = ((d["ingreso"] - d.groupby("manzana")["ingreso"].transform("mean")) ** 2).sum()
msb, msw = ssb / (K - 1), ssw / (N - K)
m0 = (N - (tam ** 2).sum() / N) / (K - 1)
rho = (msb - msw) / (msb + (m0 - 1) * msw)
print(f"rho = {rho:.4f}  m medio = {tam.mean():.2f}  1 + (m - 1) rho = {1 + (tam.mean() - 1) * rho:.2f}")

# 40 manzanas completas: estimador de razón y su error estándar por linealización
n = 40
mz = rng.choice(K, n, replace=False)
Y, M = total.to_numpy()[mz], tam.to_numpy()[mz]
R = Y.sum() / M.sum()
v_razon = (1 - n / K) / (n * M.mean() ** 2) * ((Y - R * M) ** 2).sum() / (n - 1)
# el aleatorio simple del mismo número de hogares
hogares = int(M.sum())
v_mas = (1 - hogares / N) * d["ingreso"].var(ddof=1) / hogares
print(f"{n} manzanas, {hogares} hogares: media estimada {R:.2f} (verdadera {g:.2f})")
print(f"EE de la razón = {v_razon ** 0.5:.2f}   EE del aleatorio simple = {v_mas ** 0.5:.2f}   efecto de diseño = {v_razon / v_mas:.2f}")

# el efecto de diseño exacto (con todas las manzanas) para n = 5 ... 40
ns = np.arange(5, 41, 5)
Ytot, Mtot = total.to_numpy(), tam.to_numpy()
Rt = Ytot.sum() / Mtot.sum()
sr2 = ((Ytot - Rt * Mtot) ** 2).sum() / (K - 1)
exacto = [((1 - k / K) / (k * Mtot.mean() ** 2) * sr2) / ((1 - k * Mtot.mean() / N) * d["ingreso"].var(ddof=1) / (k * Mtot.mean())) for k in ns]
print("efecto de diseño exacto de la razón:", np.round(exacto, 2))

fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
ejes[0].scatter(Mtot, Ytot / 1000, s=10)
ejes[0].plot([0, 85], [0, Rt * 85 / 1000], "k-")
ejes[0].set_xlabel("hogares de la manzana")
ejes[0].set_ylabel("total de ingreso (miles)")
ejes[1].plot(ns, exacto, "o-")
ejes[1].axhline(1 + (tam.mean() - 1) * rho, color="k", ls="--", lw=1)
ejes[1].set_xlabel("manzanas elegidas")
ejes[1].set_ylabel("efecto de diseño de la razón")
plt.tight_layout()
plt.savefig("conglomerados.png", dpi=120)
plt.show()
```

```
python conglomerados.py
```

**Qué observar:** `survey` da para el ingreso, con 40 manzanas (2 013 hogares), una media de $1\,557{,}6$ con error estándar $57{,}5$ y un `DEff` de $10{,}9$, cerca de $1+(m-1)\rho=12{,}93$ con $m=50{,}3$ de esta muestra ($12{,}65$ con el tamaño medio de la ciudad, $49{,}19$, y $\rho=0{,}2418$); para internet el `DEff` es $2{,}06$ (la fórmula daría $2{,}5$) y para personas $1{,}00$. Cada muestra de 40 manzanas fluctúa alrededor de la fórmula. En Python, con otra muestra de 40 manzanas (NumPy y R no comparten generador), el efecto de diseño de la razón sale $15{,}0$ y el exacto de la razón con **todas** las manzanas es $14{,}0$ para cualquier $n$: $12{,}65$ es la fórmula con el tamaño medio, y con tamaños desiguales el promedio que cuenta es mayor (sección siguiente).

## Conglomerados de tamaños diferentes: estimadores insesgados y de razón

Con manzanas de $M_i$ hogares (las de Valle Claro, de 20 a 80), $N=\sum_iM_i$ y $Y_i$ el total de la manzana $i$, hay dos estimadores del total con $n$ manzanas de igual probabilidad. El **insesgado** pesa cada manzana por $K/n$; el de **razón** estima el promedio por hogar y lo multiplica por el $N$ conocido:

$$
\hat Y_u=\frac Kn\sum_{i\in s}Y_i,\qquad \hat{\bar Y}_R=\frac{\sum_{i\in s}Y_i}{\sum_{i\in s}M_i},\qquad \hat Y_R=N\,\hat{\bar Y}_R .\tag{6.4}
$$

**Proposición 6.4** (el estimador insesgado del total). $\hat Y_u$ es insesgado para $Y$ y $\operatorname{Var}(\hat Y_u)=K^2\bigl(1-\frac nK\bigr)\dfrac{S_Y^2}{n}$, con $S_Y^2=\frac1{K-1}\sum_i(Y_i-\bar Y_K)^2$ la varianza de los totales de manzana y $\bar Y_K=Y/K$.

**Demostración · [Proposición 6.4](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#mue06-insesgado).** Es $K$ veces la media de un aleatorio simple de $n$ de los $K$ totales $Y_i$; se aplica el [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html). $\blacksquare$

∎

El problema del insesgado: **el total de la manzana depende de cuántos hogares tiene**. Una muestra que cae en manzanas grandes sobrestima el total y una que cae en chicas lo subestima, y $S_Y^2$ incluye esa variación. En Valle Claro la correlación entre $Y_i$ y $M_i$ es $0{,}73$. El de razón es la razón del [cap. 4](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html) con $y=Y_i$ y $x=M_i$ (con $X=N$ conocido): sesgado pero de sesgo pequeño, y por linealización (*linearization*: un desarrollo de Taylor de primer orden)

$$
\operatorname{Var}(\hat{\bar Y}_R)\approx\frac{1-n/K}{n\,\bar M^2}\,S_r^2,\qquad S_r^2=\frac1{K-1}\sum_{i=1}^K(Y_i-RM_i)^2,\quad R=\frac YN ,\tag{6.5}
$$

con $\bar M=N/K$. Quita de cada total la parte que explica el tamaño. Gana al insesgado si la correlación entre $Y_i$ y $M_i$ es suficientemente alta (condición $\rho_{YM}>\tfrac12C_x/C_y$ del cap. 4, con $\rho_{YM}$ la correlación entre $Y_i$ y $M_i$ (no la intraclase), y coeficientes de variación $0{,}35$ de los tamaños y $0{,}47$ de los totales: $0{,}73>0{,}37$).

**Ejemplo 6.5** (ocho manzanas de Valle Claro). Con $n=8$ (unos 393 hogares), el ingreso medio tiene error estándar $245{,}5$ con el insesgado, $166{,}7$ con la razón y $44{,}6$ con un aleatorio simple del mismo número de hogares. El efecto de diseño de la razón es $14{,}0$ **para todo $n$** (la corrección $1-n/K$ es la misma en las dos varianzas y se cancela). Es mayor que el $12{,}65$ de $1+(\bar m-1)\rho$ porque con tamaños desiguales el tamaño que manda es $b=\sum M_i^2/\sum M_i=55{,}2$ (el de una manzana elegida con probabilidad proporcional), que da $1+(b-1)\rho=14{,}1$. Con la muestra `default_rng(2026).choice(200, 8, replace=False)` (manzanas 5, 15, 34, 71, 74, 92, 125 y 164; 364 hogares) la razón estima $1\,718{,}4$ (error estándar estimado $156{,}6$; intervalo $[1\,411{,}4;\,2\,025{,}3]$) y el insesgado $1\,589{,}5$: una muestra que cayó en manzanas ricas; el verdadero es $1\,493{,}8$. Para internet con $n=8$: insesgado $0{,}081$, razón $0{,}039$, aleatorio simple $0{,}024$; para personas, razón $0{,}073$ y aleatorio simple $0{,}075$ (sin pérdida).

*Diagrama: **El total de cada manzana contra su tamaño.** Las 200 manzanas de Valle Claro con la recta por el origen $Y_i=RM_i$, $R=1\,493{,}8$ pesos por hogar: correlación $0{,}73$. El estimador de razón trabaja con los residuos $Y_i-RM_i$, mucho más pequeños que los totales.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#06-diagrama-7))

> **Laboratorio interactivo: Manzanas de tamaños muy distintos: mueve la variabilidad de los tamaños y mira cuál tiene menor varianza, el estimador insesgado o el de razón**
>
> En una ciudad de juguete de 200 manzanas (se construye aparte) eliges el coeficiente de variación de los tamaños, el número de manzanas y si el total de la manzana crece con su tamaño o no depende de él. La primera gráfica muestra el total contra el tamaño con la recta de la razón; la segunda, el error estándar relativo exacto de los tres estimadores contra la variabilidad. «Comprobar» simula 2 000 muestras. ¿En qué caso la razón pierde frente al insesgado?
>
> Una ciudad de juguete de 200 manzanas (se construye aparte; no es Valle Claro) cuyos tamaños tienen el coeficiente de variación que elijas. Arriba, el total de cada manzana contra su tamaño y la recta de la razón; abajo, el error estándar relativo exacto (en % de la media) de los tres estimadores contra la variabilidad de los tamaños. Cuando el total crece con el tamaño, el insesgado se arruina y la razón y la probabilidad proporcional lo evitan. Cuando el total no depende del tamaño, la razón pierde.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#06-lab-3

## Selección con probabilidad proporcional al tamaño

Si las manzanas grandes pesan más en el total, es natural **sortearlas más a menudo**: con probabilidad $p_i=M_i/N$ ($M_i$ hogares de la manzana $i$ entre los $N=9\,838$ de la ciudad, y $\sum_ip_i=1$ sobre las $K=200$ manzanas). Es la selección con **probabilidad proporcional al tamaño** (PPT, *probability proportional to size*, PPS). La más sencilla de analizar es **con reemplazo**: se hacen $n$ sorteos independientes con $p_i$ cada vez (una manzana puede salir dos veces y entonces cuenta dos veces).

**Teorema 6.6** (el estimador de Hansen-Hurwitz). Con $n$ sorteos independientes con probabilidades $p_i>0$, $\sum p_i=1$, el estimador $\hat Y_{HH}=\dfrac1n\sum_{t=1}^n\dfrac{Y_{i_t}}{p_{i_t}}$ es insesgado para $Y$ y

$$
\operatorname{Var}(\hat Y_{HH})=\frac1n\sum_{i=1}^Kp_i\Bigl(\frac{Y_i}{p_i}-Y\Bigr)^2 ,\tag{6.6}
$$

con estimador insesgado $\frac1{n(n-1)}\sum_t\bigl(Y_{i_t}/p_{i_t}-\hat Y_{HH}\bigr)^2$.

**Demostración · [Teorema 6.6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#mue06-hh).** Los $Z_t=Y_{i_t}/p_{i_t}$ son independientes e idénticamente distribuidos con $E Z_t=\sum_ip_i\,Y_i/p_i=Y$ y $\operatorname{Var}Z_t=\sum_ip_i(Y_i/p_i-Y)^2$. Entonces $\hat Y_{HH}=\bar Z$ tiene esperanza $Y$ y varianza $\operatorname{Var}(Z_t)/n$. La varianza muestral de $Z_1,\dots,Z_n$ es insesgada para $\operatorname{Var}Z_t$, y dividida entre $n$ da el estimador. $\blacksquare$

∎

Si $Y_i$ es **proporcional** a $M_i$, $Y_i/p_i=NY_i/M_i$ es constante y la varianza es **cero**: la probabilidad proporcional absorbe el tamaño de la manzana. Con $p_i=M_i/N$, $\hat Y_{HH}=\frac Nn\sum_t\bar y_{i_t}$ ($\bar y_i$ es la media de la manzana): es **la media de las medias de manzana** por $N$, y no hay que conocer los $M_i$ de las manzanas muestreadas salvo para sortear. En Valle Claro con $n=8$ el error estándar de la media es $161{,}4$ contra $166{,}7$ de la razón y $245{,}5$ del insesgado: la PPT y la razón son casi equivalentes cuando $Y_i\propto M_i$ (la PPT gana apenas, y a $n=20$ empatan).

**Cómo se sortea.** Dos métodos. Por **totales acumulados** (*cumulative totals*): se acumulan los tamaños, se sortea $u\in\{1,\dots,N\}$ y se toma la manzana cuyo tramo lo contiene. Por **Lahiri**: sin acumular, se sortea una manzana $i$ con igual probabilidad y un entero $r$ en $\{1,\dots,M_{\max}\}$, y se acepta $i$ si $r\le M_i$, o se rechaza y se repite.

**Proposición 6.7** (el método de Lahiri). En cada intento, la probabilidad de aceptar la manzana $i$ es $\frac1K\frac{M_i}{M_{\max}}$ y la de aceptar alguna es $\bar M/M_{\max}$. Dado que se acepta, $P(i)=M_i/N$.

**Demostración · [Proposición 6.7](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#mue06-lahiri).** Aceptar $i$ exige elegirla ($1/K$) y que $r\le M_i$ ($M_i/M_{\max}$). Sumando, $\sum_i\frac{M_i}{KM_{\max}}=\frac{\bar M}{M_{\max}}$. El cociente es $\frac{M_i/(KM_{\max})}{\bar M/M_{\max}}=\frac{M_i}{K\bar M}=\frac{M_i}N$. $\blacksquare$

∎

En Valle Claro, $M_{\max}=80$ y se acepta con probabilidad $49{,}19/80=0{,}615$: $1{,}63$ intentos por manzana. Lahiri sirve cuando el marco no tiene los totales acumulados a mano y es fácil de programar; el de acumulados cuesta una búsqueda binaria por sorteo.

*Diagrama: **Probabilidad proporcional por totales acumulados.** Los tamaños de las manzanas son tramos consecutivos de una recta de 1 a $N=9\,838$; se sortea un entero $u$ y se toma el tramo que lo contiene. Se muestran las primeras 12 manzanas, de tamaños 67, 34, 56, 66, 63, 80, 25, 52, 31, 25, 73 y 23.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#06-diagrama-8))

*Diagrama: **El método de Lahiri.** Se sortea una manzana $i$ de las 200 y un número $r$ entre 1 y 80; si $r\le M_i$ se acepta, y si no se rechaza y se vuelve a sortear. A la derecha, por qué sale proporcional a $M_i$, y los primeros intentos con semilla 2026.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#06-diagrama-9))

La PPT **sin** reemplazo (Horvitz-Thompson con $\pi_i=nM_i/N$) tiene varianza más pequeña, pero necesita las $\pi_{ij}$ y esquemas más elaborados (Sampford, Brewer); con $n$ pequeño frente a $K$ la diferencia es pequeña y por eso es común usar la fórmula con reemplazo como aproximación. En la PPT con reemplazo, el total es $N$ por el promedio simple de las medias de las $n$ manzanas sorteadas: el sorteo ya hizo la ponderación por tamaño.

*Diagrama: **El error contra el número de manzanas.** Error estándar del ingreso medio de Valle Claro: el aleatorio simple de los mismos hogares baja de $56{,}8$ ($n=5$) a $18{,}2$ ($n=40$); el insesgado de $312{,}9$ a $100{,}2$; la razón de $212{,}5$ a $68{,}1$ y la PPT de $204{,}2$ a $72{,}2$. Las tres quedan 3 a 5,5 veces sobre el aleatorio simple: el parecido dentro de la manzana no se quita con ningún estimador.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#06-diagrama-6))

> **Laboratorio interactivo: Manzanas de tamaños muy distintos: compara la selección con probabilidad igual y proporcional al tamaño**
>
> Eliges la ciudad (Valle Claro o una de juguete con manzanas muy desiguales), el número de manzanas y el método para sortear con probabilidad proporcional (acumulados o Lahiri). Se sortean 3 000 muestras y se estima el ingreso medio con el insesgado, la razón y Hansen-Hurwitz, con histogramas en la misma escala y la media verdadera. La lectura da el error estándar exacto y el observado, y con Lahiri los intentos rechazados. ¿Cuánto mejora la razón al insesgado en la ciudad desigual, y cuántos intentos cuesta cada manzana con Lahiri?
>
> Se sortean n manzanas completas y se estima el ingreso medio de la ciudad de tres maneras: con probabilidad igual y el total estimado dividido entre N (insesgado), con probabilidad igual y la razón total muestral sobre hogares muestrales, y con probabilidad proporcional al número de hogares y reemplazo (Hansen-Hurwitz). Los tres están en la misma escala. La ciudad de juguete se construye aparte, con 200 manzanas cuyos tamaños tienen coeficiente de variación 1; en Valle Claro el 0,35 hace menos dramática la diferencia. Con Lahiri se cuentan los intentos rechazados.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#06-lab-2

## Cálculo del tamaño de muestra

Para un margen $e$ con confianza $1-\alpha$ se parte del tamaño del aleatorio simple y se corrige por el efecto de diseño, y luego se pasa de hogares a manzanas:

$$
n_0=\Bigl(\frac{zS}{e}\Bigr)^2,\qquad c_0=\frac{n_0\,[1+(m-1)\rho]}{m},\qquad c=\frac{c_0}{1+c_0/K}.\tag{6.7}
$$

$c$ es el número de manzanas; el segundo paso es el de la sección 3 y el último, la corrección por población finita sobre las $K$ manzanas (no sobre los hogares).

**Ejemplo 6.8** (el ingreso medio con margen de 100 pesos). $n_0=(1{,}96\cdot902{,}01/100)^2=312{,}6$ hogares (303 con corrección por finitud). Con $\rho=0{,}2418$ y $m=49{,}19$: $\operatorname{deff}=12{,}65$, $3\,955$ hogares, $c_0=80{,}4$ y $c=57{,}3\to58$ manzanas (unos 2 850 hogares). El cálculo exacto con la fórmula de la razón y tamaños desiguales da $62$ manzanas ($3\,050$ hogares), porque el efecto de diseño verdadero es $14{,}0$: la fórmula se queda un poco corta. Con margen $50$ hacen falta $129$ manzanas (6 346 hogares, casi las dos terceras partes de la ciudad: un 65 %); con $150$, $34$; con $200$, $21$. Un aleatorio simple necesita $303$ hogares para $e=100$: los conglomerados piden unas 10 veces más entrevistas, a cambio de visitar $62$ manzanas.

*Diagrama: **El número de manzanas.** Cinco pasos con $e=100$: el tamaño sin agrupar ($312{,}6$ hogares), el efecto de diseño ($12{,}65$), los hogares con conglomerados ($3\,955$), las manzanas sin corregir ($80{,}4$) y la corrección por finitud ($57{,}3\to58$). A la derecha, la comparación con el aleatorio simple.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#06-diagrama-10))

Cuando $\rho$ no se conoce antes de la encuesta se toma de una anterior o de una variable parecida; las de ingreso y consumo suelen tener $\rho$ de $0{,}1$ a $0{,}3$ por manzana y las de características demográficas mucho menos. **La decisión de diseño** es el reparto entre muchas manzanas pequeñas (menos pérdida, más viajes) y pocas grandes (más pérdida, menos viajes): con costos $c_1$ por manzana y $c_2$ por hogar se resuelve en el [cap. 7](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html).

> **Laboratorio interactivo: La calculadora del número de manzanas: mueve el margen, la correlación intraclase y el tamaño de manzana y mira la cuenta paso a paso con el efecto de diseño**
>
> Eliges la variable (ingreso, gasto, internet o personas), la confianza, el margen $e$, $\rho$ y los hogares por manzana $m$. La lectura da la cuenta completa: $n_0$, el efecto de diseño, los hogares, las manzanas sin y con la corrección por finitud. La primera gráfica muestra las manzanas necesarias contra $\rho$ para varios tamaños de manzana; la segunda, los hogares que hay que entrevistar con cada diseño. ¿Con qué $\rho$ y qué $m$ la cuenta pide más de las 200 manzanas con $e=50$ en el ingreso?
>
> La cuenta de Valle Claro (200 manzanas, 9 838 hogares): n₀ = (zS/e)² es el tamaño del aleatorio simple sin corregir, se multiplica por el efecto de diseño 1 + (m − 1)ρ para tener los hogares, se divide entre m para tener manzanas y se corrige por finitud sobre las 200 manzanas. Mueve ρ y m para ver cuánto cuesta el parecido dentro de la manzana; con ρ alto y un margen estrecho, la cuenta pide más de las 200 manzanas y la conclusión es que hay que cambiar de diseño.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#06-lab-4

> **En la práctica.** **Dónde viven los conglomerados.** Casi todas las encuestas de hogares oficiales (las de propósitos múltiples, la *Current Population Survey* de EE. UU., las *Demographic and Health Surveys*) sortean primero áreas o manzanas con probabilidad proporcional al número de viviendas del censo, y los programas (`survey` en R, `samplics` en Python) las declaran con `ids =` y piden el efecto de diseño. El marco de áreas se construye con mapas y sistemas de información geográfica. En educación, el conglomerado es el colegio y $\rho$ es la correlación entre estudiantes de un mismo plantel, que explica por qué las evaluaciones nacionales visitan muchos colegios y pocos alumnos por colegio. En una auditoría, la factura o el lote es el conglomerado. Y las encuestas por internet y teléfono que pierden respuesta usan el mismo efecto de diseño al reponderar.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Una población de $K=100$ manzanas de $M=20$ hogares tiene $\rho=0{,}1$. Calcula el efecto de diseño aproximado con [(6.3)](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#eq:mue06-deff) y el tamaño efectivo de una muestra de 10 manzanas.

**Pista.** $\operatorname{deff}\approx1+(M-1)\rho$ y tamaño efectivo $=nM/\operatorname{deff}$.

**Solución.** $\operatorname{deff}\approx1+19\cdot0{,}1=2{,}9$ y el tamaño efectivo es $200/2{,}9\approx69$ hogares: los 200 hogares valen como 69 al azar.

**Ejercicio 6.2** ★★☆. Con $K=4$ manzanas de $M=2$ hogares y valores $(1,3),(2,4),(5,7),(6,8)$, sortea $n=2$ manzanas. Calcula $S_b^2$, $\operatorname{Var}(\bar y_{cl})$ con [(6.2)](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#eq:mue06-var) y compruébala sumando sobre las seis muestras posibles.

**Pista.** Las medias de manzana son $2,3,6,7$ y $\bar Y=4{,}5$.

**Solución.** $S_b^2=\frac{6{,}25+2{,}25+2{,}25+6{,}25}{3}=5{,}667$ y $\operatorname{Var}=(1-\tfrac24)\frac{5{,}667}{2}=1{,}417$. Las seis muestras dan promedios $2{,}5;4;4{,}5;4{,}5;5;6{,}5$, con media $4{,}5$ y varianza $\frac{4+0{,}25+0+0+0{,}25+4}6=1{,}417$.

**Ejercicio 6.3** ★★★. Demuestra que en [(6.3)](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#eq:mue06-deff) $\rho\ge-\frac1{M-1}$, y que $\rho=-\frac1{M-1}$ si y solo si todas las medias de manzana son iguales. ¿Cuánto vale entonces la varianza de $\bar y_{cl}$?

**Pista.** Usa $SSB=SST\,[1+(M-1)\rho]/M\ge0$.

**Solución.** $SSB\ge0$ obliga a $1+(M-1)\rho\ge0$. Vale cero si y solo si $SSB=0$, es decir, todas las $\bar Y_i$ coinciden con $\bar Y$, y entonces $S_b^2=0$ y $\operatorname{Var}(\bar y_{cl})=0$: cada manzana es un espejo de la población.

**Ejercicio 6.4** ★★☆. Demuestra que con $Y_i\propto M_i$ la varianza de Hansen-Hurwitz con $p_i=M_i/N$ es cero, y que la del estimador de razón es también cero. ¿Y la del insesgado?

**Pista.** Si $Y_i=cM_i$, $Y_i/p_i=cN$ para todo $i$ y $Y_i-RM_i=0$.

**Solución.** $Y_i/p_i=cN=Y$ constante, así que [(6.6)](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#eq:mue06-hh) da $0$. Con $R=c$, los residuos $Y_i-RM_i$ son cero y [(6.5)](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#eq:mue06-razon) da $0$. El insesgado tiene $S_Y^2=c^2S_M^2>0$ si los tamaños varían: paga el azar de caer en manzanas grandes.

**Ejercicio 6.5** ★☆☆. En Valle Claro, el ingreso medio con ocho manzanas tiene error estándar $166{,}7$ (razón) y el del aleatorio simple de 393 hogares es $44{,}6$. Calcula el efecto de diseño y el tamaño efectivo.

**Pista.** El efecto de diseño es el cociente de varianzas.

**Solución.** $(166{,}7/44{,}6)^2=13{,}97\approx14{,}0$ y el tamaño efectivo es $393/14\approx28$ hogares.

**Ejercicio 6.6** ★★☆. Con Lahiri y $M_{\max}=80$, una manzana de 20 hogares y una de 80, ¿cuánto más probable es aceptar la segunda en un intento? ¿Y en la muestra final?

**Pista.** Usa [Proposición 6.7](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#mue06-lahiri): $P(\text{aceptar }i)\propto M_i$.

**Solución.** En un intento, $\frac{80/80}{20/80}=4$ veces. En la muestra final también $4$ veces ($80/20$), porque la aceptación condicional conserva la proporción $M_i/N$.

**Ejercicio 6.7** ★☆☆. Para el gasto de Valle Claro ($S=569{,}29$, $\rho=0{,}0465$, $m=49{,}19$), calcula las manzanas necesarias para un margen de 40 pesos al 95 %.

**Pista.** Sigue [(6.7)](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html#eq:mue06-tamano): $n_0$, deff, $c_0$ y $c$.

**Solución.** $n_0=(1{,}96\cdot569{,}29/40)^2=778{,}3$; $\operatorname{deff}=1+48{,}19\cdot0{,}0465=3{,}24$; hogares $2\,522$; $c_0=51{,}3$ y $c=51{,}3/(1+0{,}256)=40{,}8\to41$ manzanas.

**Ejercicio 6.8** ★★★. Demuestra que la varianza de $\hat Y_{HH}$ con $p_i=M_i/N$ puede escribirse como $\frac{N^2}{n}\sum_ip_i(\bar Y_i-\bar Y)^2$, con $\bar Y_i=Y_i/M_i$. ¿Qué dice sobre cuándo la PPT es buena?

**Pista.** $Y_i/p_i=N\bar Y_i$ y $Y=N\bar Y$.

**Solución.** $\frac1n\sum p_i(N\bar Y_i-N\bar Y)^2=\frac{N^2}n\sum p_i(\bar Y_i-\bar Y)^2$: solo importa la variación de las **medias** de manzana, ponderada por tamaño, no la de los totales. La PPT es buena cuando las medias de manzana varían poco (hogares parecidos entre manzanas) aunque los tamaños sean muy distintos.

## Con la IA

### Prompt para la IA: Revisa el diseño por conglomerados de mi encuesta

```
Te paso el diseño de mi encuesta (el marco de grupos, cuántos grupos sorteo, cuántas unidades por grupo, cómo se elige cada grupo y los programas que uso para los errores estándar). Revisa, en orden: si el marco de grupos tiene tamaños conocidos; si uso probabilidad igual o proporcional y por qué; si estimo con razón o con el insesgado y si la correlación entre el total y el tamaño lo justifica; qué correlación intraclase espero de la variable principal y qué efecto de diseño da $1+(m-1)\rho$; cuántos grupos necesito con la corrección por finitud; y si declaré los grupos como `ids` al calcular errores estándar (los errores que ignoran el agrupamiento son demasiado pequeños). Señala el mayor riesgo y el cambio más barato.
```

## La idea clave

Los conglomerados ahorran costos pero cuestan precisión en la medida en que sus miembros se parecen entre sí. Con $\rho$ la correlación intraclase, la varianza se multiplica por el efecto de diseño $1+(M-1)\rho$; con manzanas de tamaño desigual el estimador de razón o la selección proporcional al tamaño (Hansen-Hurwitz, por acumulados o Lahiri) quitan la variación del tamaño, y el número de manzanas sale de $n_0$ multiplicado por el efecto de diseño y dividido entre $m$.

## Pruébate

### Pruébate

- **¿Cuál es la unidad de muestreo en un diseño por conglomerados?**
  Respuesta: El grupo (la manzana), no el hogar; la muestra efectiva son $n$ cifras de manzana.
- **¿Qué mide la correlación intraclase?**
  Respuesta: Cuánto se parecen dos unidades del mismo grupo frente a dos cualesquiera; $\rho>0$ ensancha la varianza.
- **¿Cuál es el efecto de diseño aproximado de los conglomerados?**
  Respuesta: $1+(M-1)\rho$: crece con el tamaño del grupo y con el parecido interno.
- **¿Por qué pierde el estimador insesgado con tamaños desiguales?**
  Respuesta: El total de la manzana crece con su tamaño, y caer en manzanas grandes o chicas mueve el estimador.
- **¿Cuándo la selección proporcional al tamaño tiene varianza cero?**
  Respuesta: Cuando el total de cada manzana es proporcional a su tamaño ($Y_i/p_i$ constante).
- **¿Por qué el método de Lahiri produce probabilidades proporcionales?**
  Respuesta: Aceptar $i$ tiene probabilidad $\frac1K\frac{M_i}{M_{\max}}$, proporcional a $M_i$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se estima la correlación intraclase a partir de una muestra y por qué su intervalo suele ser ancho?
   Pista: busca «estimating intraclass correlation cluster sample ANOVA estimator».
2. ¿Qué es la probabilidad proporcional al tamaño sin reemplazo (Sampford, Brewer, Midzuno) y cuándo conviene sobre Hansen-Hurwitz?
   Pista: busca «unequal probability sampling without replacement Sampford Brewer».
3. ¿Cómo se declara un diseño con estratos y conglomerados en `survey` y qué cambia en `deff`?
   Pista: busca «svydesign strata ids fpc deff».
4. ¿Cómo se usa el tamaño efectivo (Kish) para comparar encuestas con ponderaciones distintas?
   Pista: busca «Kish effective sample size unequal weights».
5. ¿Cómo eligen las encuestas de hogares el tamaño de la manzana o del segmento «óptimo»?
   Pista: busca «optimal cluster size survey cost variance».

## Para saber más

### Para saber más

- [Cluster sampling](https://en.wikipedia.org/wiki/Cluster_sampling) · definición, ventajas y el efecto de los grupos, en inglés
- [Design effect](https://en.wikipedia.org/wiki/Design_effect) · el efecto de diseño y el tamaño efectivo, en inglés
- [Probability-proportional-to-size sampling](https://en.wikipedia.org/wiki/Probability-proportional-to-size_sampling) · la selección proporcional al tamaño, en inglés
- [survey (R)](https://cran.r-project.org/package=survey) · diseños complejos con ids, strata y fpc, de Thomas Lumley
- [samplics](https://samplics-org.github.io/samplics/) · estimación de encuestas con diseños complejos en Python, en inglés
- [webR](https://webr.r-wasm.org/latest/) · R en el navegador, sin instalar nada
