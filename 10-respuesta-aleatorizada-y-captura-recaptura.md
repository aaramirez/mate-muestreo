---
titulo: "Respuesta aleatorizada y captura-recaptura"
curso: "Muestreo y control de calidad"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Respuesta aleatorizada y captura-recaptura

*Si se pregunta a 500 hogares de Valle Claro «¿alguien usa la conexión de un vecino sin que lo sepa?», muchos dirán que no aunque sea sí, y ningún tamaño de muestra corrige a quien miente. Con una moneda cargada en la mano del entrevistado, que el entrevistador no ve, se puede estimar la proporción verdadera sin saber qué contestó cada uno. Y para contar algo que no se deja contar, como los peces de un lago, se marca una parte, se vuelve a capturar y se mira cuántos marcados aparecen.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hay dos situaciones donde el marco y la muestra de los capítulos anteriores no alcanzan. En la primera **sí se puede llegar a la unidad pero no se puede confiar en su respuesta**: la pregunta es sensible y quien contesta tiene motivos para mentir, como vimos con la no respuesta y la medición en el [cap. 9](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html). En la segunda **no hay marco**: no existe una lista de los peces de un lago ni de las personas que nadie registra, y el método se llama **captura-recaptura** (*capture–recapture* o *mark–recapture*). Las dos tienen la misma salida, que es **agregar azar a propósito** y luego calcular exactamente lo que ese azar cuesta.

**Observación 10.1** (Los dos casos del capítulo). **La pregunta sensible.** En Valle Claro se quiere saber qué proporción de hogares usa la conexión de internet de un vecino sin que este lo sepa. Se supone que la proporción verdadera es $\pi=0{,}15$ y se encuestan $n=500$ hogares. **El lago.** En un lago hay $N=1\,200$ peces que nadie puede listar; se marcan $M=200$, se sueltan y después se capturan $n=150$. Son números inventados para el curso, y el capítulo los usa en todos los cálculos.

## Preguntas sensibles y el sesgo de respuesta

> **Imagínalo así.** Votar con papeleta secreta: el escrutador cuenta los votos sin saber quién votó qué, y por eso la gente vota con libertad. La respuesta aleatorizada hace lo mismo con una pregunta de encuesta.

Una pregunta es **sensible** (*sensitive*) cuando contestarla con la verdad puede costar algo: ingresos no declarados, uso de drogas, evasión, conductas ilegales o simplemente vergonzosas. Quien contesta se protege diciendo que no. El resultado es un **sesgo de respuesta** (*response bias*) que no es de muestreo y por eso no baja con $n$, igual que el de la no respuesta.

Si de los hogares con el rasgo solo una fracción $t=0{,}6$ lo admite, la proporción estimada con preguntar directo es $t\pi=0{,}09$ en lugar de $0{,}15$, con un error estándar pequeño de $0{,}0128$ (sería $0{,}0160$ si todos dijeran la verdad) que hace parecer precisa una cifra falsa. Para corregirlo hay dos caminos: ganar confianza (anonimato, entrevistas por computador) o **cambiar la pregunta**, de modo que la respuesta sola no delate a nadie. El segundo es la **respuesta aleatorizada** (*randomized response*), propuesta por Stanley Warner en 1965. Su idea es que cada entrevistado mezcla su respuesta con un azar que solo él ve, y el investigador conoce las probabilidades del azar y las usa para deshacer la mezcla en el agregado.

## El modelo de Warner: el azar protege al entrevistado

En el **modelo de Warner** (*Warner's model*) cada hogar gira a solas un dispositivo, como una moneda cargada o una ruleta, que con probabilidad $p\neq\tfrac12$ le asigna la pregunta A, «¿usa la conexión de un vecino?», y con probabilidad $1-p$ la pregunta B, «¿*no* la usa?». Responde sí o no a la que le tocó y el entrevistador anota solo la respuesta.

*Diagrama: **El árbol de probabilidades de Warner.** Con $\pi=0{,}15$ y $p=0{,}7$, cada hogar sigue uno de cuatro caminos. Quien tiene el rasgo dice sí por la pregunta A (probabilidad $0{,}105$) o no por la B ($0{,}045$); quien no lo tiene dice no por la A ($0{,}595$) o sí por la B ($0{,}255$). La probabilidad de sí es $\lambda=0{,}105+0{,}255=0{,}36$, y un sí sale de dos caminos distintos: nadie sabe de cuál.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#10-diagrama-1))

*Diagrama: **El procedimiento paso a paso.** Se elige $p$ (nunca $\tfrac12$), cada hogar gira el dispositivo a solas, contesta la pregunta que le tocó, el entrevistador anota solo sí o no, se calcula la fracción de síes $\hat\lambda$ y de ahí la proporción estimada $\hat\pi$ con su error estándar.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#10-diagrama-2))

Sea $\lambda$ la probabilidad de responder sí. Por el árbol,

$$
\lambda=p\,\pi+(1-p)(1-\pi)=(2p-1)\,\pi+(1-p),\tag{10.1}
$$

una función lineal de $\pi$ con pendiente $2p-1\neq0$, y por eso se puede despejar. Si $\hat\lambda$ es la fracción de síes en la muestra, el **estimador de Warner** es

$$
\hat\pi=\frac{\hat\lambda-(1-p)}{2p-1}.\tag{10.2}
$$

**Teorema 10.2** (Warner: insesgado y su varianza). Se encuestan $n$ hogares independientes y cada uno tiene el rasgo con probabilidad $\pi$. Entonces $\hat\pi$ es insesgado para $\pi$ y

$$
\operatorname{Var}(\hat\pi)=\frac{\pi(1-\pi)}{n}+\frac{p(1-p)}{n\,(2p-1)^2}.\tag{10.3}
$$

Un estimador insesgado de la varianza es $\hat\lambda(1-\hat\lambda)\big/\big[(n-1)(2p-1)^2\big]$.

**Demostración · [Teorema 10.2](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#mue10-teo-warner).** Cada respuesta $Z_i$ vale 1 con probabilidad $\lambda$ y las $n$ son independientes, así que $\hat\lambda=\bar Z$ tiene $E(\hat\lambda)=\lambda$ y $\operatorname{Var}(\hat\lambda)=\lambda(1-\lambda)/n$. Como $\hat\pi$ es lineal en $\hat\lambda$, $E(\hat\pi)=[\lambda-(1-p)]/(2p-1)=\pi$ por [(10.1)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-lambda). Su varianza es $\operatorname{Var}(\hat\pi)=\lambda(1-\lambda)/[n(2p-1)^2]$. Falta ver que el numerador es lo prometido. Con $\lambda=(2p-1)\pi+(1-p)$ y $1-\lambda=p-(2p-1)\pi$, el producto es

$$
\lambda(1-\lambda)=(2p-1)\pi\,[p-(1-p)]-(2p-1)^2\pi^2+p(1-p)=(2p-1)^2\pi(1-\pi)+p(1-p).
$$

Dividido entre $n(2p-1)^2$ da [(10.3)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-var-warner). Para la varianza estimada, $E[\hat\lambda(1-\hat\lambda)]=\lambda(1-\lambda)(1-1/n)$, así que dividir entre $n-1$ en lugar de $n$ la hace insesgada. $\blacksquare$

∎

La varianza son **dos sumas con nombre**: la del muestreo, $\pi(1-\pi)/n$, que ya se pagaba con preguntar directo, y la del dispositivo, $p(1-p)/[n(2p-1)^2]$, que es el precio de la protección y explota cuando $p$ se acerca a $\tfrac12$, porque entonces las dos preguntas casi coinciden y la respuesta no informa.

**Ejemplo 10.3** (Valle Claro, $\pi=0{,}15$ y $n=500$). Preguntar directo y ser sincero tiene error estándar $\sqrt{0{,}15\cdot0{,}85/500}=0{,}0160$. Con Warner: $p=0{,}6$ da una varianza de $0{,}000255+0{,}012000=0{,}012255$ y un error estándar de $0{,}1107$ (siete veces más); $p=0{,}7$, $0{,}0537$; $p=0{,}8$, $0{,}0338$; $p=0{,}9$, $0{,}0232$. Para igualar a la pregunta directa harían falta $5\,647$ hogares con $p=0{,}7$, $2\,243$ con $0{,}8$ y $1\,051$ con $0{,}9$. Con $p=0{,}6$ más de $7\,\%$ de las encuestas dan una proporción negativa, que se trunca a cero.

*Diagrama: **El error estándar de Warner contra $p$**, con $\pi=0{,}15$ y $n=500$. Los puntos son los cuatro valores del ejemplo; la línea verde es preguntar directo y ser sincero, $0{,}0160$. La curva sube sin tope al acercarse a $p=\tfrac12$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#10-diagrama-3))

*Diagrama: **La varianza de Warner partida en sus dos sumas.** Con $p=0{,}6$ el dispositivo pone el $97{,}9\,\%$ de la varianza; con $0{,}9$, el $52{,}4\,\%$. Subir $p$ achica el costo del dispositivo hasta el piso del muestreo.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#10-diagrama-4))

### Elegir $p$: cuántos hogares cuesta la protección

De [(10.3)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-var-warner) se despeja el tamaño de muestra para un error estándar objetivo $e$: $n=\big[\pi(1-\pi)+p(1-p)/(2p-1)^2\big]/e^2$. Para $e=0{,}02$ (un margen de unos 4 puntos al 95 %) con $\pi=0{,}15$: $p=0{,}9$ pide $670$ hogares, $p=0{,}8$ pide $1\,430$, $p=0{,}7$ pide $3\,600$ y $p=0{,}6$ pide $15\,319$; preguntar directo y ser sincero pide $319$. Como regla, $p$ entre $0{,}7$ y $0{,}85$ equilibra protección y costo, y por debajo de $0{,}65$ casi nunca vale la pena. Con $n$ moderado y $\pi$ cercano a cero, además, $\hat\pi$ puede salir negativo: se reporta truncado en cero, y el intervalo con el error estándar teórico sigue siendo válido para $\hat\pi$ sin truncar.

### La protección y su precio

¿Cuánto protege un $p$? Un entrevistador que oye «sí» pasa de la probabilidad previa $\pi$ a la posterior $P(\text{rasgo}\mid\text{sí})=p\pi/\lambda$. Con $p=0{,}7$ esa probabilidad sube de $0{,}15$ a $0{,}29$, y con $p=0{,}9$ a $0{,}61$; el entrevistado cargado con un no parece inocente y con un sí sospechoso, pero nunca culpable. La medida habitual compara las probabilidades de una misma respuesta con y sin el rasgo: su razón máxima es $e^{\varepsilon}$, y la protección es $\varepsilon=\ln\big(p/(1-p)\big)$. En Warner un sí sale con probabilidad $p$ si se tiene el rasgo y $1-p$ si no, así que $e^{\varepsilon}=p/(1-p)$: con $p=0{,}7$, $e^{\varepsilon}=2{,}33$ y $\varepsilon=0{,}85$; con $p=0{,}9$, $e^{\varepsilon}=9$ y $\varepsilon=2{,}20$. Menos $\varepsilon$ protege más. Es la idea que, sin azar de moneda sino con ruido añadido, se llama hoy **privacidad diferencial** (*differential privacy*): agregar azar a propósito protege, y se paga con varianza que se puede calcular.

> **Laboratorio interactivo: Responde tú con una moneda: mueve la probabilidad de la pregunta directa y mira la varianza del estimador de la proporción sensible**
>
> Primero responde tú: elige tu situación y gira el dispositivo (con semilla), y verás qué pregunta te tocó sin que nadie lo sepa. Después mueve $p$ y $n$ y corre 1 000 encuestas: el histograma de $\hat\pi$ se ensancha al acercarte a $\tfrac12$, el error estándar observado coincide con [(10.3)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-var-warner), y aparece la fracción de estimaciones fuera de $[0,1]$. Predice antes: ¿cuánto sube el error estándar al pasar de $p=0{,}7$ a $0{,}6$?
>
> Cada hogar tiene el rasgo con probabilidad 0,15. El dispositivo elige la pregunta A (¿usa?) con probabilidad p y la B (¿NO usa?) con 1 − p; el entrevistador solo anota sí o no. La estimación es (fracción de síes − (1 − p)) / (2p − 1).
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#10-lab-1

### Práctica (en la terminal): Simula en Python el modelo de Warner con p de 0,6 a 0,9 y compara la varianza simulada con la fórmula

Simularás 10 000 encuestas de 500 hogares por cada valor de $p$, con $\pi=0{,}15$, y compararás la varianza con [(10.3)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-var-warner). Trabaja en la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html), con el entorno activado:

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. Guarda este programa como `warner.py` en la carpeta.

```
"""Modelo de Warner: varianza simulada contra la fórmula, con p de 0,6 a 0,9.
Uso: python warner.py   (en la carpeta muestreo, con el entorno activado; escribe warner.png)
Pregunta sensible: «¿alguien en el hogar usa la conexión de un vecino?», con prevalencia 0,15 y 500 hogares."""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

PI, N, REPS = 0.15, 500, 10_000
rng = np.random.default_rng(2026)

def var_warner(p, pi=PI, n=N):
    return pi * (1 - pi) / n + p * (1 - p) / (n * (2 * p - 1) ** 2)

def simula(p, reps=REPS):
    """reps encuestas de N hogares: cada hogar tiene el rasgo con prob. PI y el dispositivo saca la pregunta A con prob. p."""
    tienen = rng.binomial(N, PI, size=reps)
    si = rng.binomial(tienen, p) + rng.binomial(N - tienen, 1 - p)   # tienen+A dicen sí; no tienen+B dicen sí
    lam = si / N
    return (lam - (1 - p)) / (2 * p - 1)

filas, muestras = [], {}
for p in (0.55, 0.6, 0.7, 0.8, 0.9):
    est = simula(p)
    muestras[p] = est
    filas.append({"p": p, "var_formula": var_warner(p), "var_simulada": est.var(ddof=1),
                  "cociente": est.var(ddof=1) / var_warner(p), "media": est.mean(),
                  "ee_formula": np.sqrt(var_warner(p)), "fuera_0_1_%": 100 * np.mean((est < 0) | (est > 1))})
tabla = pd.DataFrame(filas)
print(tabla.round({"p": 2, "var_formula": 6, "var_simulada": 6, "cociente": 3, "media": 4, "ee_formula": 4, "fuera_0_1_%": 1}).to_string(index=False))
print(f"\nPreguntando directo (todos dicen la verdad): error estándar {np.sqrt(PI * (1 - PI) / N):.4f}")

fig, ax = plt.subplots(1, 2, figsize=(11, 4.2))
ps = np.linspace(0.52, 0.98, 200)
ax[0].semilogy(ps, var_warner(ps), color="tab:blue", label="fórmula")
ax[0].semilogy(tabla["p"], tabla["var_simulada"], "o", color="tab:red", label="simulada (10 000 encuestas)")
ax[0].axhline(PI * (1 - PI) / N, color="tab:green", linestyle="--", label="preguntando directo")
ax[0].set(xlabel="p, probabilidad de la pregunta directa", ylabel="varianza de la proporción estimada", title="La varianza explota cerca de p = 0,5")
ax[0].legend()
for p, c in ((0.6, "tab:red"), (0.9, "tab:blue")):
    ax[1].hist(muestras[p], bins=60, alpha=0.55, color=c, label=f"p = {p}")
ax[1].axvline(PI, color="tab:green", linestyle="--", label="verdad 0,15")
ax[1].set(xlabel="proporción estimada", ylabel="encuestas", title="Con p = 0,6 hay estimaciones negativas")
ax[1].legend()
plt.tight_layout()
plt.savefig("warner.png")
plt.show()
```

2. Córrelo:

```
python warner.py
```

Imprime una tabla con la varianza de la fórmula, la simulada y su cociente, y guarda `warner.png` (también la muestra en pantalla).

**Qué observar:** que la varianza explota cuando $p$ se acerca a $0{,}5$. El cociente simulada/fórmula queda entre $0{,}98$ y $1{,}02$ para todos los $p$: la fórmula es exacta. De $p=0{,}9$ a $0{,}6$ la varianza se multiplica por $23$; con $p=0{,}55$ el error estándar es $0{,}22$, mayor que la proporción que se quiere medir, y casi la cuarta parte de las encuestas (23,8 %) da una proporción fuera de $[0,1]$. La media simulada queda cerca de $0{,}15$: el estimador es insesgado, pero impreciso. Prueba `N = 2000` para ver cuánta muestra hace falta.

## El modelo de pregunta no relacionada y el costo en varianza

Otra forma de mezclar es que el dispositivo, con probabilidad $p'$, asigne la pregunta sensible y, con $1-p'$, una **pregunta no relacionada** (*unrelated question*) e inocua cuya probabilidad de sí $\pi_Y$ es **conocida**, como «¿nació usted en el primer semestre del año?» con $\pi_Y=\tfrac12$. Así el sí tampoco delata.

*Diagrama: **El modelo de pregunta no relacionada.** Con probabilidad $p'=0{,}4$ le toca la sensible y con $0{,}6$ la inocua, que da sí con probabilidad $\pi_Y=0{,}5$. El entrevistador anota solo sí o no, y la probabilidad de sí es $\lambda=0{,}36$, la misma que la de Warner con $p=0{,}7$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#10-diagrama-5))

Ahora $\lambda=p'\pi+(1-p')\pi_Y$.

**Teorema 10.4** (pregunta no relacionada). Con $\pi_Y$ conocida, el estimador $\hat\pi=\big[\hat\lambda-(1-p')\pi_Y\big]/p'$ es insesgado para $\pi$ y

$$
\operatorname{Var}(\hat\pi)=\frac{\lambda(1-\lambda)}{n\,p'^2}.\tag{10.4}
$$

**Demostración · [Teorema 10.4](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#mue10-teo-unrel).** Las $n$ respuestas son independientes y dan sí con probabilidad $\lambda=p'\pi+(1-p')\pi_Y$, así que $E(\hat\lambda)=\lambda$ y $\operatorname{Var}(\hat\lambda)=\lambda(1-\lambda)/n$. Despejando, $E(\hat\pi)=[\lambda-(1-p')\pi_Y]/p'=\pi$, y como $\hat\pi$ es $\hat\lambda/p'$ más una constante, su varianza es la de $\hat\lambda$ dividida entre $p'^2$. $\blacksquare$

∎

### Comparar con la misma protección

Para comparar justo hay que fijar la protección $\varepsilon$ y ver cuál varianza queda más baja. Con la pregunta no relacionada, la razón máxima entre las probabilidades de una respuesta es $e^{\varepsilon}=\big(p'+(1-p')m\big)/\big((1-p')m\big)$, con $m=\min(\pi_Y,1-\pi_Y)$, de donde $p'=m(e^{\varepsilon}-1)/[1+m(e^{\varepsilon}-1)]$.

**Proposición 10.5** (Warner y la no relacionada con $\pi_Y=\tfrac12$). Con $\pi_Y=\tfrac12$ el modelo de pregunta no relacionada con probabilidad $p'$ es el de Warner con $p=(1+p')/2$: mismas respuestas, misma protección, misma varianza.

**Demostración · [Proposición 10.5](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#mue10-prop-unrel).** Con $\pi_Y=\tfrac12$ la probabilidad de sí es $\lambda=p'\pi+(1-p')/2$. En Warner con $p=(1+p')/2$, $2p-1=p'$ y $1-p=(1-p')/2$, y [(10.1)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-lambda) da $\lambda=p'\pi+(1-p')/2$, la misma. Dos modelos con la misma $\lambda$ en función de $\pi$ y las mismas $n$ respuestas independientes dan los mismos estimadores y la misma varianza. $\blacksquare$

∎

**Ejemplo 10.6** (una pregunta inocua rara cuesta mucho). Con protección $\varepsilon=0{,}85$, es decir $e^{\varepsilon}=2{,}33$ (la de Warner con $p=0{,}7$), la pregunta no relacionada con $\pi_Y=0{,}5$ tiene el mismo error estándar, $0{,}0537$. Con $\pi_Y=0{,}3$ sube a $0{,}0684$; con $\pi_Y=0{,}7$, a $0{,}0780$; con $\pi_Y=0{,}1$, a $0{,}1170$; con $0{,}9$, a $0{,}1486$. Si la pregunta inocua casi nunca da sí, un sí delata, y para mantener la protección hay que mezclar más y se pierde información.

*Diagrama: **Misma protección, dos modelos.** El error estándar de la pregunta no relacionada según $\pi_Y$, para $\varepsilon=0{,}85$ ($e^{\varepsilon}=2{,}33$, azul) y $\varepsilon=1{,}39$ ($e^{\varepsilon}=4$, verde). Las líneas punteadas son Warner con la misma protección: ninguna curva baja de ellas, y se tocan en $\pi_Y=\tfrac12$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#10-diagrama-6))

Entonces, con la misma protección, en todos los casos calculados Warner no pierde. La no relacionada gana en otra cosa: la pregunta sensible aparece menos veces, lo que algunos entrevistados aceptan mejor, y la inocua puede elegirse con $\pi_Y$ cercana a $\tfrac12$ para empatar a Warner.

> **Laboratorio interactivo: Warner contra la pregunta no relacionada: con la misma protección para el entrevistado, compara lado a lado la varianza de los dos modelos**
>
> Fija la protección con la $p$ de Warner y mueve $\pi_Y$. El laboratorio corre 1 000 encuestas de cada modelo y muestra los dos histogramas con los mismos ejes y la curva del error estándar de la no relacionada contra $\pi_Y$. Predice antes: con $\pi_Y=0{,}1$, ¿el error estándar es menor, igual o mayor que el de Warner?
>
> La protección es ε, el logaritmo de la razón máxima entre las probabilidades de que una respuesta salga con y sin el rasgo: e^ε es esa razón, y Warner con p da e^ε = p / (1 − p), es decir ε = ln(p / (1 − p)). La pregunta no relacionada usa la probabilidad p' que da el mismo ε para el π_Y elegido. n = 500 y π = 0,15 en los dos modelos.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#10-lab-3

## Poblaciones móviles o escondidas

La respuesta aleatorizada protege a quien contesta. El otro problema es **contar a quien no está en ninguna lista**: personas sin vivienda estable, trabajadores informales, hogares con una conexión irregular, animales silvestres. Son **poblaciones escondidas** (*hidden populations*) o **móviles**, y el muestreo con marco no sirve porque no hay marco. La salida es usar **dos intentos de observarlos** y mirar cuántos aparecen en ambos.

> **Imagínalo así.** Para saber cuántos cuadernos hay en una bodega sin contarlos, se les pone un sello a 200, se revuelven con los demás y se saca un puñado. Si una sexta parte del puñado trae sello, los 200 sellados deben ser, más o menos, una sexta parte de todos: hay unos 1 200.

El mismo razonamiento vale cuando el «marcado» es **aparecer en una lista**. Si la facturación detecta 240 hogares con una conexión irregular, las visitas técnicas encuentran 180 y 36 están en las dos listas, la fracción de los hogares de las visitas que ya estaban en la facturación es $36/180=0{,}2$; si las listas son independientes, la facturación cubre una quinta parte del total y este es $240/0{,}2=1\,200$. Es la misma cuenta, con $M=240$, $n=180$ y $m=36$. Para poblaciones **cerradas** (*closed populations*, que no cambian entre las dos capturas) basta con dos capturas; para las **abiertas** (*open populations*), con nacimientos, muertes y migración, hay modelos con más capturas, como el de Jolly-Seber, que quedan fuera de este curso.

## Captura, marca y recaptura: el estimador de Lincoln-Petersen

En el lago se capturan $M=200$ peces, se marcan y se sueltan. Cuando los marcados se han mezclado, se capturan $n=150$ y se cuentan los $m$ marcados.

*Diagrama: **Captura, marca y recaptura.** Primero se marcan $M=200$ peces y se sueltan; después se espera a que se mezclen; por último se capturan $n=150$ y aparecen $m=25$ marcados. Si la fracción de marcados en la recaptura, $m/n$, es igual a la del lago, $M/N$, entonces $\hat N=Mn/m=1\,200$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#10-diagrama-7))

Si la recaptura es una muestra aleatoria, la fracción de marcados debe parecerse a la del lago: $m/n\approx M/N$. Despejando, el **estimador de Lincoln-Petersen** (*Lincoln-Petersen estimator*, LP) es

$$
\hat N_{LP}=\frac{M\,n}{m}.\tag{10.5}
$$

¿Por qué este y no otro? Porque es el de **máxima verosimilitud** (*maximum likelihood*). Con captura aleatoria sin reemplazo, $m$ tiene la distribución hipergeométrica del [cap. de probabilidad](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html): $P(m\mid N)=\binom{M}{m}\binom{N-M}{n-m}\big/\binom{N}{n}$, y la verosimilitud de $N$ es esa expresión vista como función de $N$ con $m$ fijo ([métodos de estimación](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html)).

**Teorema 10.7** (Lincoln-Petersen es el estimador de máxima verosimilitud). La verosimilitud $L(N)$ crece mientras $N\le Mn/m$ y decrece después, así que su máximo está en $\lfloor Mn/m\rfloor$. Cuando $Mn/m$ es un entero, $L$ toma el mismo valor en $Mn/m$ y en $Mn/m-1$.

**Demostración · [Teorema 10.7](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#mue10-teo-lp).** Se compara $L(N)$ con $L(N-1)$. El cociente de los factores de $L$ es

$$
\frac{L(N)}{L(N-1)}=\frac{N-M}{N-M-n+m}\cdot\frac{N-n}{N}.
$$

Es mayor o igual que 1 si y solo si $(N-M)(N-n)\ge N(N-M-n+m)$. Desarrollando, $N^2-N(M+n)+Mn\ge N^2-N(M+n)+Nm$, es decir $Mn\ge Nm$, o sea $N\le Mn/m$. Entonces $L$ no decrece hasta que $N$ pasa de $Mn/m$. $\blacksquare$

∎

En el lago, $E(m)=nM/N=25$, $\operatorname{Var}(m)=18{,}24$ (desviación $4{,}27$) y $\hat N_{LP}(25)=200\cdot150/25=1\,200$. Por el **método delta** (*delta method*, una aproximación de primer orden de la varianza de una función de $m$), su varianza es aproximadamente $N^2(N-M)(N-n)\big/\big[nM(N-1)\big]$, que en el lago da $42\,035$, un error estándar de $205{,}0$ (la desviación exacta es $228{,}3$ por la cola derecha). El estimador tiene dos defectos: no existe si $m=0$ (aquí con probabilidad $1{,}7\times10^{-13}$, pero con $n$ chico es real) y, por ser una hipérbola en $m$, **está sesgado hacia arriba**.

*Diagrama: **Por qué Lincoln-Petersen sube.** Arriba, la distribución de los marcados $m$ de la recaptura, centrada en 25. Abajo, la hipérbola $\hat N=Mn/m$: $m=20$ da $1\,500$ y $m=30$ da $1\,000$. Un error simétrico en $m$ produce errores asimétricos en $\hat N$, y el promedio queda por encima.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#10-diagrama-8))

Con $m>0$, el promedio de $\hat N_{LP}$ en el lago es $1\,237{,}7$ y su desviación $228{,}3$; la mediana sí es $1\,200$. Con $n=50$ el promedio sube a $1\,353{,}2$.

## La corrección de Chapman y su varianza

El **estimador de Chapman** (*Chapman estimator*) suma uno en el numerador y en el denominador:

$$
\hat N_C=\frac{(M+1)(n+1)}{m+1}-1.\tag{10.6}
$$

Está definido aun con $m=0$ y corrige casi todo el sesgo de Lincoln-Petersen.

**Teorema 10.8** (Chapman: el sesgo exacto). Con la distribución hipergeométrica de $m$,

$$
E(\hat N_C)=N-(n+1)\,\frac{\binom{N-M}{n+1}}{\binom{N}{n}}.\tag{10.7}
$$

En particular, si $M+n\ge N$ el sesgo es exactamente cero.

**Demostración · [Teorema 10.8](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#mue10-teo-chapman).** Se usa $\binom Mm\frac1{m+1}=\binom{M+1}{m+1}\frac1{M+1}$. Entonces

$$
E\!\left[\frac{M+1}{m+1}\right]=\frac1{\binom Nn}\sum_{m}\binom{M+1}{m+1}\binom{N-M}{n-m}=\frac1{\binom Nn}\sum_{j\ge1}\binom{M+1}{j}\binom{N-M}{n+1-j},
$$

con $j=m+1$. Por la identidad de Vandermonde la suma completa, desde $j=0$, vale $\binom{N+1}{n+1}$, y el término $j=0$ es $\binom{N-M}{n+1}$. Como $\binom{N+1}{n+1}\big/\binom Nn=(N+1)/(n+1)$,

$$
E\!\left[\frac{(M+1)(n+1)}{m+1}\right]=(N+1)-(n+1)\frac{\binom{N-M}{n+1}}{\binom Nn}.
$$

Restar 1 da [(10.7)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-sesgo-chapman). El binomial $\binom{N-M}{n+1}$ es cero cuando $N-M<n+1$, es decir $M+n\ge N$. $\blacksquare$

∎

Fuera de ese caso el sesgo no es cero, pero es minúsculo mientras $m=0$ sea improbable: en el lago es de $-1{,}4\times10^{-10}$ peces. Para la varianza hay una fórmula aproximada (Seber), que se usa estimada con los datos:

$$
\widehat{\operatorname{Var}}(\hat N_C)=\frac{(M+1)(n+1)(M-m)(n-m)}{(m+1)^2(m+2)}.\tag{10.8}
$$

**Ejemplo 10.9** (el lago con $m=25$). Con $M=200$, $n=150$ y $m=25$: $\hat N_C=201\cdot151/26-1=1\,166{,}3$ y la varianza de [(10.8)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-var-chapman) es $36\,375{,}6$, un error estándar de $190{,}7$. El intervalo al 95 % es $[792{,}5;\,1\,540{,}2]$. Sobre todas las recapturas posibles, Chapman promedia $1\,200{,}0$ con desviación $211{,}4$ (contra $228{,}3$ de Lincoln-Petersen), y ese intervalo cubre el $N$ verdadero en el $93{,}2\,\%$ de los casos.

*Diagrama: **Las dos distribuciones exactas.** Lincoln-Petersen (arriba) tiene cola a la derecha y media $1\,237{,}7$; Chapman (abajo) está centrado en $1\,200{,}0$ y es algo menos disperso. La línea verde es el valor verdadero.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#10-diagrama-9))

> **Laboratorio interactivo: Un lago con peces: marca, suelta y recaptura, y mira cómo se distribuye el estimador de Lincoln-Petersen y el de Chapman**
>
> Mueve el tamaño del lago $N$, los marcados $M$ y los recapturados $n$ y corre 5 000 recapturas. Verás la distribución de $m$, la de $\hat N_{LP}$ (sin las recapturas con $m=0$) y la de $\hat N_C$, con sus medias, sus desviaciones y la cobertura del intervalo de Chapman. Predice antes: con $N=1\,200$, $M=200$ y $n=150$, ¿el promedio de Lincoln-Petersen será menor, igual o mayor que $1\,200$?
>
> Se marcan M peces y se sueltan; después se capturan n al azar sin reemplazo y se cuentan los marcados m. Lincoln-Petersen es M n / m (no existe si m = 0 y esas recapturas se omiten); Chapman es (M + 1)(n + 1)/(m + 1) − 1. Los marcados y los recapturados no pueden pasar de los peces que hay: si M o n superan a N, se usa N.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#10-lab-2

## Supuestos y cuándo fallan

Las cuentas anteriores descansan en cuatro supuestos:

1. **Población cerrada**: no nacen, mueren ni migran peces entre las dos capturas.
2. **Marcas que no se pierden** ni se pasan por alto.
3. **Marcado sin efecto**: el pez marcado se comporta igual que el no marcado.
4. **Mezcla completa**: en la recaptura todos tienen la misma probabilidad de caer, marcados o no.

**Proposición 10.10** (hacia qué valor apunta Lincoln-Petersen cuando falla un supuesto). Si los marcados se capturan $c$ veces más fácil que los demás, si una fracción $l$ de las marcas se pierde y una fracción $d$ de los marcados muere o emigra, $\hat N_{LP}$ apunta, para $n$ y $M$ grandes, a

$$
\frac{(N-M)+M(1-d)\,c}{c\,(1-d)(1-l)}.\tag{10.9}
$$

**Demostración · [Proposición 10.10](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#mue10-prop-supuestos).** Sea $q$ la probabilidad de capturar a un pez no marcado. Se capturan $q(N-M)$ no marcados y $cqM(1-d)$ marcados vivos, de los que se reconocen $m=cqM(1-d)(1-l)$. El total capturado es $n=q(N-M)+cqM(1-d)$. Entonces $Mn/m=\big[(N-M)+cM(1-d)\big]\big/\big[c(1-d)(1-l)\big]$. $\blacksquare$

∎

**Ejemplo 10.11** (tres supuestos rotos). Con los valores del lago: $c=2$ da $700$ y $c=0{,}5$ da $2\,200$ (los «tímidos» hacen subir la estimación); con $20\,\%$ de marcas perdidas, $1\,500$; con $30\,\%$ de marcados que mueren o se van, $1\,629$. Aumentar $M$ o $n$ no corrige nada, porque el estimador converge al valor equivocado.

*Diagrama: **Tres supuestos rotos.** El valor al que apunta Lincoln-Petersen según la capturabilidad $c$ de los marcados, la fracción de marcas perdidas y la de marcados que se van. La línea verde es el lago real, $1\,200$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#10-diagrama-10))

Se previene con el diseño: marcas permanentes y fáciles de leer, recaptura poco después de soltar, tiempo para mezclar, y el mismo método de captura en las dos fases. Cuando la heterogeneidad es evidente se estratifica por tamaño, sexo o zona y se estima por estrato.

> **Laboratorio interactivo: Rompe un supuesto de la recaptura: haz que los peces marcados sean más fáciles de pescar y mira el sesgo de Lincoln-Petersen**
>
> Mueve el factor $c$, la fracción de marcas perdidas y la de marcados que se van, y corre 2 000 recapturas. El histograma queda centrado en el valor de [(10.9)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-sesgo-supuestos), no en $1\,200$, y la curva de abajo muestra hacia dónde apunta según $c$. Predice antes: con $c=2$, ¿el promedio será menor, igual o mayor que $1\,200$?
>
> El lago tiene N = 1 200 peces; se marcan M = 200 y se recaptura en promedio n = 150. Cada pez cae en la red de forma independiente; los marcados con probabilidad c veces mayor. Una fracción de las marcas se pierde (el pez marcado se cuenta como no marcado) y otra de los marcados muere o se va antes de la recaptura. El estimador sigue siendo M n / m.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#10-lab-4

> **En la práctica.** **Dónde se usa.** La respuesta aleatorizada se ha usado en encuestas sobre aborto, consumo de drogas y fraude fiscal, y su idea de agregar ruido calibrado es la base de los sistemas de privacidad diferencial que agregan estadísticas de uso sin identificar al usuario. La captura-recaptura estima poblaciones de fauna, y en salud pública y estadística oficial, personas sin registro, casos de enfermedades y víctimas, cruzando listas de fuentes distintas (hospitales, policía, registros civiles); con tres o más listas se modela la dependencia entre ellas.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Con $\pi=0{,}15$ y $p=0{,}8$, ¿cuál es la probabilidad $\lambda$ de sí? Si en una encuesta sale $\hat\lambda=0{,}35$, ¿cuánto vale $\hat\pi$?

**Pista.** Usa [(10.1)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-lambda) y [(10.2)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-warner).

**Solución.** $\lambda=0{,}6\cdot0{,}15+0{,}2=0{,}29$. Con $\hat\lambda=0{,}35$: $\hat\pi=(0{,}35-0{,}2)/0{,}6=0{,}25$.

**Ejercicio 10.2** ★☆☆. Calcula con [(10.3)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-var-warner) la varianza y el error estándar de Warner con $\pi=0{,}15$, $p=0{,}8$ y $n=500$.

**Pista.** El segundo término es $0{,}16/(500\cdot0{,}36)$.

**Solución.** $0{,}000255+0{,}000889=0{,}001144$, y el error estándar es $0{,}0338$.

**Ejercicio 10.3** ★★☆. ¿Cuántos hogares hacen falta con $p=0{,}9$ para igualar el error estándar de preguntar directo con 500?

**Pista.** Iguala $\pi(1-\pi)/n+\dots$ a $\pi(1-\pi)/500$.

**Solución.** La varianza con $n=500$ es $0{,}000536$ y la directa $0{,}000255$. Como la varianza es proporcional a $1/n$, $n=500\cdot0{,}000536/0{,}000255=1\,051$.

**Ejercicio 10.4** ★★☆. Se marcan $M=100$ peces y se recapturan $n=80$, con $m=8$ marcados. Calcula Lincoln-Petersen y Chapman, y el error estándar de Chapman.

**Pista.** Usa [(10.5)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-lp), [(10.6)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-chapman) y [(10.8)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-var-chapman).

**Solución.** $\hat N_{LP}=100\cdot80/8=1\,000$ y $\hat N_C=101\cdot81/9-1=908$. La varianza es $101\cdot81\cdot92\cdot72/(81\cdot10)=66\,902{,}4$ y el error estándar $258{,}7$.

**Ejercicio 10.5** ★★☆. Con la pregunta no relacionada, $p'=0{,}5$ y $\pi_Y=0{,}2$, resultó $\hat\lambda=0{,}3$. Calcula $\hat\pi$, la razón máxima $e^{\varepsilon}$ y la protección $\varepsilon$.

**Pista.** $m=\min(0{,}2;0{,}8)$.

**Solución.** $\hat\pi=(0{,}3-0{,}5\cdot0{,}2)/0{,}5=0{,}4$. Con $m=0{,}2$, $e^{\varepsilon}=(0{,}5+0{,}1)/0{,}1=6$, es decir $\varepsilon=\ln6=1{,}79$.

**Ejercicio 10.6** ★★★. Demuestra que si los marcados se capturan $c$ veces más fácil, $\hat N_{LP}$ apunta a $M+(N-M)/c$. Calcula el valor con $c=3$ en el lago.

**Pista.** Es [(10.9)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-sesgo-supuestos) con $l=d=0$.

**Solución.** Con $l=d=0$ la expresión es $[(N-M)+cM]/c=M+(N-M)/c$. Para $c=3$: $200+1\,000/3=533$.

**Ejercicio 10.7** ★★★. Demuestra que $\hat N_{LP}$ no tiene esperanza finita si $P(m=0)>0$, y explica por qué Chapman evita el problema.

**Pista.** ¿Qué valor toma $Mn/m$ cuando $m=0$?

**Solución.** Con $m=0$ el estimador no está definido (es $+\infty$), y con probabilidad positiva eso hace que la esperanza no exista. Chapman usa $m+1\ge1$ en el denominador: es finito siempre, y su esperanza se calculó exacta en [(10.7)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-sesgo-chapman).

## Con la IA

### Prompt para la IA: Diseña una encuesta con una pregunta sensible

```
Te describo una pregunta sensible (tema, población, tamaño de muestra posible y precisión que necesito). Propón un modelo de respuesta aleatorizada (Warner o pregunta no relacionada), elige $p$ para una protección razonable, calcula el error estándar y cuántos encuestados necesito para igualar el de preguntar directo, y dime qué dispositivo de azar usarías, cómo explicarlo a los entrevistados y qué supuestos podrían fallar.
```

## La idea clave

Cuando la verdad es peligrosa de decir o la población no tiene marco, se agrega azar a propósito: el dispositivo de Warner o la pregunta no relacionada mezclan cada respuesta con un azar con probabilidades conocidas, y la marca de la recaptura convierte a los peces en una muestra con una fracción conocida. En los dos casos el estimador sale de despejar una probabilidad conocida, es insesgado (Warner), casi insesgado (Chapman, exacto si $M+n\ge N$) o de máxima verosimilitud (Lincoln-Petersen), y su varianza, que se calcula exacta, es el precio de la protección. Cuando un supuesto falla, el estimador converge al valor equivocado y más muestra no lo arregla. **Agregar azar a propósito protege la privacidad y se paga con varianza, que se puede calcular.**

## Pruébate

### Pruébate

- **¿Qué anota el entrevistador en el modelo de Warner?**
  Respuesta: Solo sí o no, sin saber cuál pregunta contestó el hogar.
- **¿Qué pasa con la varianza de Warner cuando $p\to\tfrac12$?**
  Respuesta: Explota, porque $(2p-1)^2\to0$ y las dos preguntas ya no se distinguen.
- **¿Cuándo empata la pregunta no relacionada con Warner a igual protección?**
  Respuesta: Cuando $\pi_Y=\tfrac12$; con otra $\pi_Y$ tiene más varianza.
- **¿Por qué Lincoln-Petersen se sesga hacia arriba?**
  Respuesta: Porque $Mn/m$ es una hipérbola en $m$: los $m$ chicos suben $\hat N$ más de lo que los grandes lo bajan.
- **¿Por qué más peces marcados no arreglan un supuesto roto?**
  Respuesta: El estimador converge al valor equivocado de [(10.9)](https://aaramirez.github.io/mate-muestreo/10-respuesta-aleatorizada-y-captura-recaptura.html#eq:mue10-sesgo-supuestos), no a $N$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la privacidad diferencial local y cómo se elige $\varepsilon$ en un sistema real?
   Pista: busca «local differential privacy epsilon choice».
2. ¿Cómo se estima una población escondida con tres o más listas y dependencia entre ellas?
   Pista: busca «log-linear models capture-recapture multiple lists».
3. ¿Qué es el muestreo dirigido por los participantes (*respondent-driven sampling*) y cuándo sustituye a la captura-recaptura?
   Pista: busca «respondent driven sampling Heckathorn».
4. ¿Cómo estima el modelo de Jolly-Seber una población abierta?
   Pista: busca «Jolly-Seber open population capture-recapture».

## Para saber más

### Para saber más

- [Randomized response](https://en.wikipedia.org/wiki/Randomized_response) · el modelo de Warner y sus variantes, en inglés
- [Mark and recapture](https://en.wikipedia.org/wiki/Mark_and_recapture) · Lincoln-Petersen, Chapman y los modelos de población abierta, en inglés
- [Differential privacy](https://en.wikipedia.org/wiki/Differential_privacy) · el heredero moderno de la respuesta aleatorizada, en inglés
- [Social desirability bias](https://en.wikipedia.org/wiki/Social_desirability_bias) · por qué se miente en las encuestas, en inglés
- [Rcapture](https://cran.r-project.org/package=Rcapture) · modelos de captura-recaptura en R, en inglés
