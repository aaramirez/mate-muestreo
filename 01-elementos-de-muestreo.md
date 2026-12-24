---
titulo: "Elementos de muestreo"
curso: "Muestreo y control de calidad"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Elementos de muestreo

*Con 400 hogares sorteados de los 9 838 de una ciudad, el ingreso medio se estima con un error estándar de 44 pesos sobre una media de 1 494. Con 100 hogares elegidos «a ojo» alrededor de la plaza, el promedio se equivoca por 663 pesos, más de siete veces lo que el azar habría dado con el mismo número de hogares, y no hay fórmula que diga cuánto se equivocará la próxima vez. La diferencia no está en el tamaño sino en quién elige. Este capítulo fija el vocabulario del curso (población, marco, muestra, diseño), explica por qué el azar lo pone quien elige y no la población, y demuestra que el estimador de Horvitz-Thompson es insesgado para cualquier diseño con probabilidades de inclusión conocidas, con su varianza.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una oficina de estadística quiere saber cuánto gana un hogar típico de su ciudad, y cuántos tienen internet. Visitar los 9 838 hogares costaría meses y un ejército de entrevistadores; visitar cuatrocientos cuesta unos días. El **muestreo** (*sampling*) es la teoría que dice cuándo esa parte sirve para hablar del todo, cómo elegirla y cuánto se equivoca. Del curso de [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/03-metodos-de-estimacion.html) se usan sin repetirlos el estimador, el sesgo y el error cuadrático medio; de [Probabilidad](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html), la esperanza y la varianza.

**Observación 1.1** (La encuesta de Valle Claro). Valle Claro es una ciudad **ficticia**, como todo lo que recorre el curso. Su oficina de estadística hace una encuesta para medir el **ingreso** y el **gasto** mensuales de los hogares (en pesos) y si el hogar tiene **internet**. El marco es el registro de hogares del último censo, que da para cada hogar su barrio, su manzana y el número de personas. La ciudad tiene $N=9\,838$ hogares en 200 manzanas, de 20 a 80 hogares cada una, y 4 barrios: La Loma (1 487 hogares), Norte (2 867), Centro (1 543) y Sur (3 941). El ingreso medio es $\bar Y=1\,493{,}82$ pesos y 5 734 hogares (el 58,28 %) tienen internet. Como la ciudad es inventada, esos valores verdaderos se conocen, y así se puede comparar cada estimación con lo que se quería estimar. En la vida real no se conocen; para eso se muestrea.

*Diagrama: **La ciudad.** Las 200 manzanas de Valle Claro en 20 columnas por 10 filas, con los cuatro barrios como franjas verticales. Cada celda lleva su número de hogares y se pinta con más color cuanto mayor es el ingreso medio de la manzana: La Loma (2 142,89 pesos) y el Centro (1 891,80) son más oscuros que el Sur (1 082,24). A la derecha, los totales por barrio.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#01-diagrama-9))

## Población y muestra: ventajas y desventajas de muestrear frente a censar

> **Imagínalo así.** Para saber si la sopa tiene sal no se la bebe toda: se revuelve bien y se prueba una cucharada. Esa cucharada es una muestra. Dos cosas deciden si sirve: que se haya revuelto (que cada parte de la olla pueda llegar a la cuchara) y que la cuchara no sea diminuta.

La **población** (*population*) es el conjunto de unidades sobre las que se quiere saber algo: aquí, los hogares de Valle Claro. Se escribe $U=\{1,2,\dots,N\}$, con $N$ el **tamaño de la población** (*population size*). De cada unidad $i$ interesa un valor $y_i$ (su ingreso, por ejemplo), y lo que se busca es una cantidad poblacional, un **parámetro** (*parameter*, un número fijo que describe a toda la población): el total $Y=\sum_{i\in U}y_i$, la media $\bar Y=Y/N$ o la proporción $P$ de hogares con una característica. Una **muestra** (*sample*) $s$ es un subconjunto de $U$ de tamaño $n$, y la **fracción de muestreo** (*sampling fraction*) es $f=n/N$. Un **censo** (*census*) es el caso $s=U$.

¿Por qué no hacer siempre un censo? Muestrear tiene ventajas, y también desventajas:

|  | Muestra | Censo |
|---|---|---|
| Costo | proporcional a $n$ | proporcional a $N$ |
| Tiempo | los resultados salen pronto | meses o años, y el dato envejece |
| Calidad del trabajo | pocas personas bien entrenadas, más control de cada entrevista | muchos entrevistadores, más errores de medición |
| Precisión del resultado | tiene **error de muestreo**, que se mide | no tiene error de muestreo |
| Subgrupos pequeños | la muestra puede traer pocos o ninguno | se conocen todos |
| Medición destructiva | la única opción posible (probar la vida de un foco, abrir una botella) | imposible: no quedaría nada |

Un censo no está libre de error: los entrevistadores se equivocan, los hogares no contestan (**no respuesta**, *nonresponse*) o mienten, y los errores se acumulan con el tamaño del trabajo. Una buena muestra de 400 hogares puede dar un resultado **más exacto** que un censo apresurado. Lo que el censo sí elimina es el error de muestreo, y ese es el tema de este curso. Cuando hacen falta cifras de cada manzana, o cuando se quiere el padrón mismo del que saldrán las muestras, el censo es insustituible: el marco de Valle Claro es el censo.

## Tipos y clases de muestreo: probabilístico y no probabilístico

La pregunta que separa los tipos de muestreo es una sola: **¿cada unidad de la población tiene una probabilidad conocida y mayor que cero de entrar a la muestra?** Si la respuesta es sí, el muestreo es **probabilístico** (*probability sampling*) y, como se verá, se puede calcular el error de muestreo. Si no, es **no probabilístico** (*nonprobability sampling*).

*Diagrama: **Tipos de muestreo.** A la izquierda, los diseños probabilísticos que desarrolla el curso: aleatorio simple, estratificado, sistemático, por conglomerados, en etapas y con probabilidad proporcional al tamaño. A la derecha, los no probabilísticos: de conveniencia, por juicio, por cuotas, bola de nieve y voluntario. Los de la izquierda permiten calcular el error estándar; los de la derecha, no.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#01-diagrama-2))

Entre los **probabilísticos** se distinguen, según cómo se reparte el azar: el **aleatorio simple** (*simple random sampling*, cap. 2), en el que todas las muestras de tamaño $n$ tienen igual probabilidad; el **estratificado** (*stratified*, cap. 3), que sortea por separado dentro de grupos homogéneos; el **sistemático** (*systematic*, cap. 5), con un arranque al azar y luego uno de cada $k$; por **conglomerados** (*cluster*, cap. 6), que elige grupos enteros, como manzanas; en **etapas** (*multistage*, cap. 7), que sortea primero grupos y luego unidades dentro; y con **probabilidad proporcional al tamaño** (*probability proportional to size*, PPT), donde los grupos grandes entran con más probabilidad (cap. 6). Los diseños reales combinan varios.

Los **no probabilísticos** se llaman así porque no se puede dar la probabilidad con que cada unidad habría entrado. Son de **conveniencia** (*convenience*: quien está a mano), por **juicio** (*judgment*: un experto elige los casos «típicos»), por **cuotas** (*quota*: el entrevistador llena cupos de edad y sexo, pero escoge a quién), de **bola de nieve** (*snowball*: cada entrevistado trae a otro, útil para poblaciones ocultas) y **voluntarios** (*self-selected*: responde quien quiere, como en una encuesta en una página web). Sirven para explorar, para probar un cuestionario o cuando no hay marco; no sirven para estimar con un error conocido, porque el mecanismo que decide quién entra queda fuera de la fórmula.

El laboratorio hace la prueba con Valle Claro. Primero **elige tú** cien hogares «representativos», con clics sobre el mapa. Después se sortean muestras de cien hogares de la ciudad, muchas veces, y se compara la dispersión de lo que da el azar con tu promedio.

> **Laboratorio interactivo: El mapa de la ciudad: elige tú cien hogares «representativos» y compara su ingreso medio con el de cien hogares sorteados, muestra tras muestra**
>
> Cada clic en el mapa elige los 10 hogares sin elegir más cercanos al punto marcado; con 10 clics son 100. Dos botones traen elecciones «a ojo» típicas: 25 por barrio alrededor del centro de cada uno, y los 100 hogares de la plaza. «Sortear 1 000 veces» hace mil muestras aleatorias simples de 100 hogares y dibuja los promedios sobre la media verdadera. La lectura da el error de tu elección frente a la desviación observada de los sorteos. ¿Qué tan lejos queda tu elección de la nube de los sorteos? ¿Quién gana si eliges 25 hogares por barrio, y por qué sigue fallando?
>
> Cada clic en el mapa agrega los 10 hogares sin elegir más cercanos al punto donde hiciste clic, hasta completar 100: así se elige «a ojo». Los sorteos usan 100 hogares tomados al azar de los 9 838, todos con la misma probabilidad. La media verdadera (1 493,82 pesos) solo se conoce porque la ciudad es ficticia.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#01-lab-1

Con esos dos ejemplos el resultado es el siguiente. Los 100 hogares más cercanos a la plaza son todos del Centro y dan un ingreso medio de 2 157,1 pesos, **663,3 por encima** de la media verdadera; en 10 000 sorteos de 100 hogares hechos con NumPy la desviación del promedio es 88,9 (el laboratorio, con su propio generador, da cifras cercanas, de alrededor de 90; la fórmula del cap. 2 da 89,7), así que el error de la plaza es de 7,5 desviaciones: el azar casi nunca llega ahí. Elegir 25 hogares por barrio parece más cuidadoso, y da 1 902,8 (409,0 de error: 4,6 desviaciones), por dos razones: el centro de cada barrio no es su promedio, y sobre todo dar 25 a cada barrio es dar lo mismo a un barrio de 1 487 hogares y a uno de 3 941, y el Sur, el más pobre y grande, queda sub-representado. La persona que elige no puede saber de qué lado se equivoca, y nadie puede calcular qué tan grande será el error.

## Marcos muestrales: problemas y soluciones

Para sortear hace falta una lista. El **marco muestral** (*sampling frame*) es el material del que se saca la muestra: una lista de unidades o, más en general, cualquier procedimiento que permita identificar y llegar a cada una. Una **unidad de muestreo** (*sampling unit*) es lo que el marco lista y el diseño sortea; puede ser el hogar, la manzana o el recibo de luz. Una **unidad de observación** o **de análisis** (*element*) es de la que se toma el dato. A veces son distintas: se sortea una manzana y se mide a los hogares que la habitan.

El marco de Valle Claro es el registro de hogares del censo. La **población objetivo** (*target population*) es la que se quiere estudiar; la **población del marco** (*frame population*), la que el marco alcanza. Entre las dos aparecen los problemas.

*Diagrama: **Población, marco y muestra.** Dos círculos que se cruzan en la mayoría de los hogares. A la izquierda, hogares de la población que el marco no tiene (subcobertura: casas nuevas, construidas después del censo). A la derecha, registros del marco que no son de la población (sobrecobertura: casas demolidas, hogares mudados fuera de la ciudad). Un duplicado es el mismo hogar anotado dos veces. La muestra se elige dentro del marco, no dentro de la población, y algunos de sus elementos pueden estar fuera de esta.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#01-diagrama-1))

Los problemas habituales y lo que se hace con cada uno:

- **Marco incompleto** (*undercoverage*): faltan unidades de la población. Se complementa con otro marco (**marcos múltiples**, *multiple frames*: varias listas, cada una cubre lo que a las otras les falta) o se pasa a un **marco de áreas** (*area frame*), que no lista personas sino territorios: se sortean pedazos del mapa y se lista dentro de ellos.
- **Duplicados** (*duplication*): una unidad aparece varias veces. Se depura el marco, o cada unidad se **pondera** (*weight*: se le da un **peso**, el número de unidades que representa) con el inverso del número de veces que aparece, para que su probabilidad de entrar no quede inflada.
- **Elementos ajenos** (*overcoverage*, *foreign elements*): unidades en el marco que no son de la población. Se descartan al encontrarlas, con una pregunta de elegibilidad (¿este hogar es de la población?); así el tamaño del **dominio** (*domain*: el grupo que interesa, como los hogares elegibles) queda como una cantidad aleatoria, no conocida de antemano (cap. 2, subpoblaciones).
- **Marco de grupos y no de personas**: hay manzanas, no hogares. Se elige primero el grupo y luego se lista y se sortea dentro de él: es el muestreo en etapas (cap. 7).
- **Marco desactualizado**: el censo envejece. Se hace un **listado en campo** (*field listing*) de las manzanas elegidas antes de sortear los hogares, y se tratan los hogares nuevos.

*Diagrama: **Del problema del marco a su solución.** Cinco filas: marco incompleto (dos marcos o marco de áreas), duplicados (ponderar con el inverso de las veces que aparece), elementos ajenos (pregunta de elegibilidad y estimar $N$), marco de grupos (etapas) y marco desactualizado (listado en campo).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#01-diagrama-4))

El marco decide **a quién se puede preguntar**; la población, a quién se **quiere** preguntar. Cuando difieren, la encuesta contesta una pregunta distinta de la que se hizo, y no hay tamaño de muestra que lo arregle (cap. 9).

## Etapas de una investigación por muestreo

Una encuesta es un proceso con pasos que se deciden en un orden, y los errores de uno se pagan en los siguientes.

*Diagrama: **Etapas de una investigación por muestreo.** Fila de arriba: objetivos, población, marco, y diseño con tamaño de muestra. Fila de abajo: cuestionario con su prueba piloto (*pilot test*, un ensayo con pocos hogares), trabajo de campo, depuración, estimación e informe. Dos retornos: la prueba piloto corrige el cuestionario, y una no respuesta mayor que la prevista hace revisar el diseño y el tamaño.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#01-diagrama-3))

1. **Objetivos.** Qué se quiere saber y con qué precisión: «ingreso medio de los hogares con un margen de 50 pesos, y la proporción con internet con un margen de 3 puntos». Sin precisión pedida no hay tamaño de muestra posible.
2. **Población.** Quiénes entran (hogares particulares, no hogares colectivos), dónde y cuándo.
3. **Marco.** Conseguirlo o construirlo, y revisar sus problemas.
4. **Diseño y tamaño.** Tipo de muestra y cuántos (caps. 2 a 8), con el presupuesto en la mano.
5. **Cuestionario y prueba piloto.** Las preguntas se prueban con unos cuantos hogares antes del trabajo de campo.
6. **Trabajo de campo.** Visitas, llamadas, seguimiento de los que no contestan.
7. **Depuración y pesos.** Críticas de consistencia, tratamiento de la no respuesta (cap. 9) y el peso de cada hogar, que sale del diseño.
8. **Estimación.** El valor estimado y su error estándar, con el estimador que corresponde al diseño.
9. **Informe.** Con el método, la **tasa de respuesta** (*response rate*: la fracción de los elegidos que contestó) y la incertidumbre: un número sin su error no dice nada.

El diseño (4) se decide **antes** de la recolección, y es lo que da validez a todo lo que sigue. Un diseño que no se anota no se puede analizar: los pesos y las probabilidades de inclusión se guardan con los datos.

## El azar está en la selección, no en la población: el enfoque basado en el diseño

En la mayoría de los cursos de estadística, los datos $y_1,\dots,y_n$ son realizaciones de variables aleatorias que tienen una distribución. Aquí la **población finita** (*finite population*, un conjunto de $N$ unidades que se podrían listar) es otra cosa: los valores $y_1,\dots,y_N$ de los 9 838 hogares son **números fijos**, el ingreso real de cada uno este mes. El ingreso medio de Valle Claro, $1\,493{,}82$, no es una variable: es una constante que no se conoce.

Entonces, ¿dónde está el azar? **En qué hogares entran a la muestra.** Un **diseño muestral** (*sampling design*) es una distribución de probabilidad $p(\cdot)$ sobre las muestras posibles: $p(s)\ge0$ para cada subconjunto $s\subset U$ y $\sum_s p(s)=1$. Quien elige la muestra sortea una $s$ con esa distribución. Todo lo aleatorio que se diga del estimador es respecto de $p$: su esperanza, su varianza y su distribución se calculan sobre las muestras que el diseño podía haber dado, con $y_1,\dots,y_N$ quietos. Este es el **enfoque basado en el diseño** (*design-based approach*), el del curso.

*Diagrama: **Dos maneras de poner el azar.** A la izquierda, el enfoque basado en el diseño: la población es fija, y cada muestra es un sorteo distinto que da una estimación distinta del mismo total. A la derecha, el enfoque basado en el modelo: la muestra se toma como dada y el azar está en los valores, que se suponen salidos de un modelo con parámetros.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#01-diagrama-5))

El **enfoque basado en el modelo** (*model-based*) hace lo contrario: toma la muestra como fija y supone que los $y_i$ salen de un modelo (por ejemplo, $y_i=\beta x_i+\varepsilon_i$ con ruido $\varepsilon_i$). Es legítimo, y es el de la regresión de [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/01-regresion-simple.html). Pero sus conclusiones valen si el modelo es correcto, y se pierden si no lo es. El enfoque del diseño no pide ningún supuesto sobre los valores: su garantía se la da el sorteo, y por eso es la tradición de las encuestas oficiales. Los estimadores de razón y de regresión del cap. 4 se justifican por el diseño y se entienden mejor con un modelo al lado.

> **Laboratorio interactivo: Diseño contra población: fija la ciudad y repite el sorteo, luego fija el sorteo y cambia la ciudad, y mira cuál de las dos variaciones es el error de muestreo**
>
> El laboratorio muestra dos dispersiones del mismo error, «promedio de la muestra menos media de la ciudad». La de arriba repite 400 sorteos en la ciudad fija. La de abajo toma una muestra y cambia 400 veces los ingresos de la ciudad, multiplicando cada uno por un factor aleatorio de tamaño τ; en cada ciudad se recalcula el error de esa muestra, que parte de su error en la ciudad real. Antes de comprobar, apuesta cuál de las dos es el error de muestreo que garantiza el diseño. ¿Qué queda de la dispersión de abajo cuando τ vale cero?
>
> Arriba, el enfoque basado en el diseño: la ciudad de 9 838 hogares es fija (sus valores son números), el azar está en el sorteo y se repite 400 veces. Abajo, un enfoque alternativo: se fija una muestra y se imaginan 400 ciudades distintas, en cada una de las cuales el ingreso de cada hogar cambia al azar en una proporción de orden τ; el error de esa muestra se recalcula en cada ciudad, y parte de su error en la ciudad real (la línea oscura). Esa variación no la controla el estadístico: su tamaño es un supuesto sobre τ.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#01-lab-4

La mayor ventaja del enfoque basado en el diseño es que lo aleatorio **lo controla quien diseña**. La dispersión de arriba viene de un sorteo que alguien hace y cuya ley $p$ se conoce porque la escribió: no depende de ningún supuesto. La de abajo aparece solo si se supone que la ciudad es una entre muchas posibles, y su tamaño es el que quien analiza dé a $\tau$; con $\tau=0$ desaparece y queda un único valor, el error de la muestra que salió. El resto del capítulo usa $p$.

## Probabilidades de inclusión y el estimador de Horvitz-Thompson

Para cada unidad $i$ y cada par $i\ne j$, el diseño $p$ define las **probabilidades de inclusión** (*inclusion probabilities*):

$$
\pi_i=P(i\in s)=\sum_{s\ni i}p(s),\qquad \pi_{ij}=P(i\in s,\ j\in s)=\sum_{s\ni i,\,j}p(s),\qquad \pi_{ii}=\pi_i .\tag{1.1}
$$

Con la **indicadora de inclusión** (*inclusion indicator*) $I_i=\mathbf 1\{i\in s\}$, que vale 1 si el hogar $i$ entra a la muestra y 0 si no, $\pi_i=E(I_i)$ y $\pi_{ij}=E(I_iI_j)$. Se escribe $\Delta_{ij}=\pi_{ij}-\pi_i\pi_j=\operatorname{Cov}(I_i,I_j)$. El peso del hogar $i$ es $w_i=1/\pi_i$: cuántos hogares de la población representa uno sorteado, si entra.

**Definición 1.2** (diseño de tamaño fijo). Un diseño es de **tamaño fijo** $n$ (*fixed-size design*) si $p(s)=0$ siempre que $|s|\ne n$.

**Proposición 1.3** (la suma de las probabilidades de inclusión). En cualquier diseño, $\sum_{i\in U}\pi_i=E(|s|)$, el **tamaño esperado** (*expected size*, el promedio de $|s|$ sobre las muestras posibles) de la muestra. En un diseño de tamaño fijo $n$, $\sum_{i}\pi_i=n$, $\sum_{j\ne i}\pi_{ij}=(n-1)\pi_i$ y $\sum_{j\in U}\Delta_{ij}=0$ para cada $i$.

**Demostración · [Proposición 1.3](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#mue01-suma-pi).** El tamaño de la muestra es $|s|=\sum_iI_i$, y al tomar esperanza, $E|s|=\sum_i\pi_i$. Si el tamaño es fijo, $|s|=n$ con probabilidad 1 y $\sum_i\pi_i=n$. Además $I_i\sum_jI_j=I_i\,n$, y al tomar esperanza $\sum_{j}\pi_{ij}=n\pi_i$; como el término $j=i$ vale $\pi_i$, queda $\sum_{j\ne i}\pi_{ij}=(n-1)\pi_i$. Por último $\sum_j\Delta_{ij}=\sum_j\pi_{ij}-\pi_i\sum_j\pi_j=n\pi_i-\pi_in=0$. $\blacksquare$

∎

El estimador natural del total usa los pesos. El **estimador de Horvitz-Thompson** (*Horvitz-Thompson estimator*, HT) es

$$
\hat Y_{HT}=\sum_{i\in s}\frac{y_i}{\pi_i}=\sum_{i\in s}w_iy_i=\sum_{i\in U}I_i\,\frac{y_i}{\pi_i},\tag{1.2}
$$

que exige $\pi_i>0$ para todo $i$ (si no, hay unidades que ninguna muestra ve). La última igualdad lo escribe como una suma sobre **toda** la población en la que la única variable aleatoria es $I_i$. La figura lo muestra: cada hogar sorteado «vale por» $w_i$ hogares.

*Diagrama: **Horvitz-Thompson como pesos.** A la izquierda, el mapa de Valle Claro con 60 hogares sorteados con probabilidad proporcional al número de personas y tamaño esperado 400: el tamaño del punto es su peso $w=1/\pi$. A la derecha, el peso según el número de personas: un hogar de una persona pesa 52,2 y uno de ocho personas, 6,5. El estimador del total es la suma de cada valor observado por su peso.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#01-diagrama-7))

**Teorema 1.4** (Horvitz-Thompson es insesgado para el total). Si $\pi_i>0$ para todo $i\in U$, entonces $E(\hat Y_{HT})=Y=\sum_{i\in U}y_i$, para **cualquier** diseño.

**Demostración · [Teorema 1.4](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#mue01-ht-insesgado).** Los $y_i$ y los $\pi_i$ son constantes; solo $I_i$ es aleatoria. Por la linealidad de la esperanza en la última forma de [(1.2)](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#eq:mue01-ht), $E(\hat Y_{HT})=\sum_{i\in U}\dfrac{y_i}{\pi_i}E(I_i)=\sum_{i\in U}\dfrac{y_i}{\pi_i}\pi_i=\sum_{i\in U}y_i$. $\blacksquare$

∎

Es poco más que una línea, y por eso valen tanto las probabilidades de inclusión conocidas: **dan un estimador insesgado (que en promedio acierta) sin ningún supuesto sobre los datos**. El laboratorio lo muestra en una población de seis hogares donde se puede enumerar todo.

> **Laboratorio interactivo: Horvitz-Thompson paso a paso: en una población de seis hogares, enumera todas las muestras posibles con su probabilidad y su estimación, y comprueba que el promedio ponderado es el total**
>
> Los seis hogares tienen ingresos 800, 1 100, 1 400, 1 700, 2 500 y 4 000 (total 11 500). El diseño elige dos con probabilidad proporcional a $a_ia_j$, donde $a_i$ es el «puntaje» del hogar $i$ (no es el peso $1/\pi_i$), y tú mueves los puntajes. Antes de empezar apuesta si el promedio ponderado de las 15 estimaciones queda por debajo, igual o por encima del total. Con «Siguiente muestra» se suma una fila por vez a la tabla y una barra al dibujo (ancho: la probabilidad; alto: la estimación). ¿Qué pesos hacen la dispersión de las estimaciones más chica? ¿Y qué pasa con la columna «6·ȳ», que ignora las probabilidades?
>
> Población de juguete de seis hogares (no es Valle Claro) con ingresos mensuales 800, 1 100, 1 400, 1 700, 2 500 y 4 000. El diseño elige dos hogares: la probabilidad de la muestra {i, j} es proporcional a a_i·a_j, donde a_i es el puntaje del hogar i (no es el peso 1/π_i). π_i es la suma de las probabilidades de las muestras donde aparece el hogar i. Horvitz-Thompson estima el total con y_i/π_i + y_j/π_j; la última columna ignora las probabilidades, 6 · (y_i + y_j)/2.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#01-lab-3

Con los puntajes $a_i$ del laboratorio por omisión (1, 1, 2, 2, 3, 4) las probabilidades de inclusión son

$$
\pi=(0{,}1791,\ 0{,}1791,\ 0{,}3284,\ 0{,}3284,\ 0{,}4478,\ 0{,}5373),
$$

que suman 2; el promedio ponderado de las 15 estimaciones de Horvitz-Thompson es exactamente 11 500, su varianza es $1\,866\,999$ (desviación $1\,366$), mientras que el promedio ponderado de $6\bar y$ da 13 880,6: un **sesgo de 2 380,6**, porque ese estimador ignora que el hogar F entra con probabilidad 0,54 y el A con 0,18.

*Diagrama: **La urna con todas las muestras.** A la izquierda, los seis hogares con su probabilidad de inclusión (suman 2). A la derecha, las 15 muestras posibles, una barra cada una: el ancho es su probabilidad y el alto su estimación de Horvitz-Thompson. El área total, que es el promedio ponderado, es 11 500, el total verdadero (línea discontinua).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#01-diagrama-6))

**La varianza.** Como $\hat Y_{HT}=\sum_iI_iz_i$ con $z_i=y_i/\pi_i$ constantes, la varianza sale de la de una suma de variables dependientes.

**Teorema 1.5** (varianza de Horvitz-Thompson). Si $\pi_i>0$ para todo $i$,

$$
\operatorname{Var}(\hat Y_{HT})=\sum_{i\in U}\sum_{j\in U}\Delta_{ij}\,\frac{y_i}{\pi_i}\frac{y_j}{\pi_j}=\sum_{i\in U}\frac{1-\pi_i}{\pi_i}\,y_i^2+\sum_{i\ne j}\Big(\frac{\pi_{ij}}{\pi_i\pi_j}-1\Big)y_iy_j .\tag{1.3}
$$

Si el diseño es de tamaño fijo, además,

$$
\operatorname{Var}(\hat Y_{HT})=-\frac12\sum_{i\ne j}\Delta_{ij}\Big(\frac{y_i}{\pi_i}-\frac{y_j}{\pi_j}\Big)^2 \quad\text{(forma de Sen-Yates-Grundy)}.\tag{1.4}
$$

**Demostración · [Teorema 1.5](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#mue01-var-ht).** Con $z_i=y_i/\pi_i$, $\operatorname{Var}\big(\sum_iI_iz_i\big)=\sum_i\sum_jz_iz_j\operatorname{Cov}(I_i,I_j)=\sum_i\sum_j\Delta_{ij}z_iz_j$. Para $j=i$, $\Delta_{ii}=\pi_i-\pi_i^2=\pi_i(1-\pi_i)$ y $z_i^2\Delta_{ii}=y_i^2(1-\pi_i)/\pi_i$. Para $j\ne i$, $\Delta_{ij}z_iz_j=(\pi_{ij}/(\pi_i\pi_j)-1)y_iy_j$. Eso prueba [(1.3)](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#eq:mue01-var-ht). Para [(1.4)](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#eq:mue01-syg), desarrolla $-\frac12\sum_i\sum_j\Delta_{ij}(z_i-z_j)^2=-\frac12\sum_i z_i^2\sum_j\Delta_{ij}-\frac12\sum_jz_j^2\sum_i\Delta_{ij}+\sum_i\sum_j\Delta_{ij}z_iz_j$; los dos primeros términos valen cero porque $\sum_j\Delta_{ij}=0$ en un diseño de tamaño fijo ([Proposición 1.3](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#mue01-suma-pi)), y el tercero es la varianza. El término $i=j$ de $(z_i-z_j)^2$ es cero, y por eso la suma de la forma de Sen-Yates-Grundy es solo sobre $i\ne j$. $\blacksquare$

∎

Dos lecturas. En el **muestreo de Poisson** (*Poisson sampling*) cada hogar entra por su cuenta, con su probabilidad $\pi_i$, sin importar los demás: $\pi_{ij}=\pi_i\pi_j$, $\Delta_{ij}=0$ para $i\ne j$ y la varianza se reduce a $\sum_i\frac{1-\pi_i}{\pi_i}y_i^2$. A cambio el tamaño de la muestra es aleatorio (media $\sum\pi_i$, varianza $\sum\pi_i(1-\pi_i)$). En un diseño de tamaño fijo, la forma de Sen-Yates-Grundy es útil: si $\Delta_{ij}\le0$ (las unidades se «repelen») y $y_i/\pi_i$ es casi constante en todo $i$, la varianza es casi cero. Esa es la idea de elegir $\pi_i$ **proporcional a $y_i$**, o a una variable conocida que se le parece: el cap. 6 la desarrolla con probabilidades proporcionales al tamaño. Un **estimador insesgado de la varianza** es $\sum_{i\in s}\sum_{j\in s}\frac{\Delta_{ij}}{\pi_{ij}}z_iz_j$, si todos los $\pi_{ij}>0$.

La **media** se estima con $\hat{\bar Y}=\hat Y_{HT}/N$ cuando se conoce $N$. Si $\pi_i$ cambia con una variable que se parece a $y$, la ganancia puede ser grande: con 400 hogares esperados de Valle Claro, estimar el gasto total con probabilidad igual para todos da un error estándar de 575 155 pesos; con probabilidad proporcional al número de personas (cuyo coeficiente de correlación con el gasto es 0,85), 540 396. Pero con el ingreso, que casi no se parece al número de personas (correlación 0,22), pasa lo contrario: 840 737 con probabilidad igual y 946 236 con la proporcional a las personas. Las probabilidades desiguales ayudan solo si se parecen a lo que se mide.

> **Laboratorio interactivo: Mueve las probabilidades de inclusión de cada hogar y mira cómo Horvitz-Thompson sigue siendo insesgado**
>
> Cada hogar de Valle Claro entra a la muestra con su propia probabilidad, proporcional a (personas)$^\gamma$, con $\gamma$ entre −1 y 2, y tú eliges el tamaño esperado y qué se estima (gasto o ingreso). El laboratorio repite 2 000 muestras y dibuja dos histogramas del total: el de Horvitz-Thompson y el que ignora las probabilidades. ¿Para qué $\gamma$ queda el histograma de Horvitz-Thompson más angosto al estimar el gasto? ¿Y el ingreso? ¿Por qué el estimador sin pesos solo acierta con $\gamma=0$?
>
> Cada hogar entra a la muestra por su cuenta, con su propia probabilidad π_i (muestreo de Poisson), así que el tamaño de la muestra varía alrededor del esperado. Con γ = 0 todos los hogares tienen la misma probabilidad. Arriba, el estimador de Horvitz-Thompson, que pesa a cada hogar con 1/π_i; abajo, el que ignora las probabilidades y multiplica por N el promedio de la muestra.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#01-lab-2

### Práctica (en la terminal): Crea la carpeta de prácticas del curso, guarda la ciudad de Valle Claro, y estima el gasto total de la ciudad con Horvitz-Thompson y probabilidades de inclusión desiguales

Vas a crear la carpeta `muestreo`, con su entorno virtual, que usan todas las prácticas del curso; a guardar en ella el programa que genera Valle Claro (los mismos 9 838 hogares de los laboratorios); y a correr 5 000 muestras de un diseño con probabilidades desiguales para comprobar que el promedio de las estimaciones coincide con el total real. El temario pide una población de 10 000 hogares: aquí se usa la de 9 838, que es la del curso. Necesitas Python 3.10 o más reciente.

```
# Windows
mkdir $HOME\muestreo
cd $HOME\muestreo
python -m venv .venv
.venv\Scripts\activate
pip install numpy scipy pandas matplotlib

# macOS y Linux
mkdir -p ~/muestreo
cd ~/muestreo
python3 -m venv .venv
source .venv/bin/activate
pip install numpy scipy pandas matplotlib
```

1. Guarda este programa como `poblacion.py` dentro de `muestreo`. Es la ciudad: el mismo generador (`mulberry32` con semilla 1955 y Box-Muller) que usan los laboratorios, de modo que los hogares coinciden.

```
"""La ciudad del curso Muestreo y control de calidad (mate-muestreo): Valle Claro.

Genera la población finita de hogares con el mismo algoritmo que `poblacion.js` (mulberry32 + Box-Muller),
de modo que los laboratorios (JavaScript) y las cifras del texto (Python) usan exactamente los mismos hogares.

Uso como módulo:  from poblacion import ciudad;  h = ciudad()   (lista de dicts, uno por hogar)
Uso directo:      python poblacion.py   (resumen)
"""
import math

SEMILLA_CIUDAD = 1955
# Barrios: nombre, columnas del mapa (20 x 10 manzanas), log del ingreso típico, prob. de apartamento
BARRIOS = [
    ("La Loma", range(0, 3), math.log(2100), 0.20),
    ("Norte", range(3, 9), math.log(1400), 0.40),
    ("Centro", range(9, 12), math.log(1700), 0.80),
    ("Sur", range(12, 20), math.log(1000), 0.30),
]
COLUMNAS, FILAS = 20, 10

def mulberry32(a):
    a &= 0xFFFFFFFF

    def r():
        nonlocal a
        a = (a + 0x6D2B79F5) & 0xFFFFFFFF
        t = a
        t = ((t ^ (t >> 15)) * (1 | t)) & 0xFFFFFFFF
        t = (t + (((t ^ (t >> 7)) * (61 | t)) & 0xFFFFFFFF) ^ t) & 0xFFFFFFFF
        return ((t ^ (t >> 14)) & 0xFFFFFFFF) / 4294967296

    return r

def ciudad(semilla=SEMILLA_CIUDAD):
    r = mulberry32(semilla)

    def normal():
        u1 = r()
        u2 = r()
        return math.sqrt(-2 * math.log(1 - u1)) * math.cos(2 * math.pi * u2)

    hogares = []
    manzana = 0
    for col in range(COLUMNAS):
        h = next(k for k, b in enumerate(BARRIOS) if col in b[1])
        _, _, mu, papto = BARRIOS[h]
        for fila in range(FILAS):
            m = 20 + int(61 * r())          # tamaño de la manzana: 20 a 80 hogares
            efecto = 0.15 * normal()        # efecto de la manzana en el log del ingreso
            for _ in range(m):
                personas = min(8, 1 + int(-math.log(1 - r()) * 1.6))
                ingreso = math.exp(mu + efecto + 0.08 * (personas - 2.5) + 0.45 * normal())
                ingreso = 10 * round(ingreso / 10)
                gasto = 10 * round((280 * personas + 0.30 * ingreso) * math.exp(0.12 * normal()) / 10)
                pint = 1 / (1 + math.exp(-(0.3 + 1.4 * math.log(ingreso / 1200))))
                internet = 1 if r() < pint else 0
                apto = 1 if r() < papto else 0
                hogares.append(dict(id=len(hogares), barrio=h, manzana=manzana, col=col, fila=fila,
                                    personas=personas, ingreso=ingreso, gasto=gasto,
                                    internet=internet, apartamento=apto))
            manzana += 1
    return hogares

if __name__ == "__main__":
    hs = ciudad()
    print("N =", len(hs), " total ingreso =", sum(x["ingreso"] for x in hs),
          " total gasto =", sum(x["gasto"] for x in hs), " total personas =", sum(x["personas"] for x in hs),
          " con internet =", sum(x["internet"] for x in hs))
```

2. Guarda este programa como `ht_valle_claro.py` en la misma carpeta. También escribe `valle_claro.csv`, la ciudad en una tabla, que leerán los guiones de R de otros capítulos.

```
"""Muestreo con probabilidades de inclusión desiguales y estimador de Horvitz-Thompson en Valle Claro.

Uso: python ht_valle_claro.py   (en la carpeta muestreo, con el entorno activado;
guarda valle_claro.csv y ht_valle_claro.png)
"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

from poblacion import ciudad

hogares = pd.DataFrame(ciudad())
hogares.to_csv("valle_claro.csv", index=False)          # la ciudad, para los guiones de R de otros capítulos
N = len(hogares)
gasto = hogares["gasto"].to_numpy(float)
personas = hogares["personas"].to_numpy(float)
total = gasto.sum()
print(f"N = {N} hogares, gasto mensual total = {total:,.0f} pesos")

n_esperado = 400
diseños = {
    "igual para todos": np.full(N, n_esperado / N),
    "proporcional a las personas": n_esperado * personas / personas.sum(),
}
rng = np.random.default_rng(2026)
B = 5000
resultados = {}
for nombre, pi in diseños.items():
    ht, ingenuo, tam = np.empty(B), np.empty(B), np.empty(B)
    for b in range(B):
        entra = rng.random(N) < pi                      # cada hogar entra por su cuenta, con probabilidad pi
        ht[b] = (gasto[entra] / pi[entra]).sum()        # Horvitz-Thompson: suma de y / pi
        ingenuo[b] = N * gasto[entra].mean()            # ignora las probabilidades
        tam[b] = entra.sum()
    var_teorica = ((1 - pi) / pi * gasto**2).sum()      # varianza exacta de HT en el muestreo de Poisson
    resultados[nombre] = (ht, ingenuo)
    print(f"\n{nombre}: pi entre {pi.min():.4f} y {pi.max():.4f}, suman {pi.sum():.1f}")
    print(f"  tamaño medio de la muestra   {tam.mean():.1f}")
    print(f"  Horvitz-Thompson: promedio   {ht.mean():,.0f}   (error {100 * (ht.mean() / total - 1):+.3f} %)")
    print(f"  desviación observada {ht.std(ddof=1):,.0f}   teórica {np.sqrt(var_teorica):,.0f}")
    print(f"  N * promedio de la muestra: {ingenuo.mean():,.0f}   (error {100 * (ingenuo.mean() / total - 1):+.1f} %)")

fig, ejes = plt.subplots(1, 3, figsize=(13, 3.8), sharey=True)
for eje, (nombre, (ht, ingenuo)) in zip(ejes, resultados.items()):
    eje.hist(ht / 1e6, bins=40, color="#7a4fd6", alpha=0.8)
    eje.axvline(total / 1e6, color="green", ls="--", label="total verdadero")
    eje.set_title(f"HT, probabilidad {nombre}", fontsize=10)
    eje.set_xlabel("millones de pesos")
ejes[0].legend()
ejes[2].hist(resultados["proporcional a las personas"][1] / 1e6, bins=40, color="#d4492f", alpha=0.8)
ejes[2].axvline(total / 1e6, color="green", ls="--")
ejes[2].set_title("sin pesos, probabilidad proporcional a las personas", fontsize=10)
ejes[2].set_xlabel("millones de pesos")
plt.tight_layout()
plt.savefig("ht_valle_claro.png", dpi=120)
plt.show()
```

3. Ejecútalo:

```
python ht_valle_claro.py
```

**Qué observar:** el gasto mensual total de la ciudad es $10\,323\,050$ pesos. Con probabilidad igual para todos los hogares y 400 esperados, el promedio de las 5 000 estimaciones de Horvitz-Thompson es $10\,319\,984$ (un error de $-0{,}03\,\%$), con desviación observada $568\,267$ y teórica $575\,155$. Con probabilidad proporcional al número de personas, el promedio es $10\,320\,391$ y la desviación baja a $538\,144$ (teórica $540\,396$): el estimador sigue siendo insesgado y mejor, porque el tamaño del hogar se parece al gasto. El estimador que ignora los pesos, $N\bar y$, acierta con probabilidad igual y con la desigual **da 13 703 622, un 32,7 % de más**: los hogares grandes gastan más y entran más seguido. Si `plt.show()` abre una ventana, ciérrala: `ht_valle_claro.png` ya quedó guardado.

## Estimadores y el error de muestreo

Un **estimador** (*estimator*) $\hat\theta=\hat\theta(s)$ es una función de la muestra, y como $s$ es aleatoria, $\hat\theta$ es una variable aleatoria con **distribución muestral** (*sampling distribution*) inducida por el diseño: toma el valor $\hat\theta(s)$ con probabilidad $p(s)$. Lo que se discute del estimador se lee de esa distribución: su esperanza $E(\hat\theta)=\sum_sp(s)\hat\theta(s)$, su varianza $\operatorname{Var}(\hat\theta)$ y su **error estándar** (*standard error*) $\operatorname{EE}(\hat\theta)=\sqrt{\operatorname{Var}(\hat\theta)}$. El **sesgo** (*bias*) es $B(\hat\theta)=E(\hat\theta)-\theta$; si es cero, el estimador es **insesgado** (*unbiased*).

El **error de muestreo** (*sampling error*) de una muestra es $\hat\theta(s)-\theta$: lo que se equivocó la muestra que salió. No se conoce (no se conoce $\theta$), pero su tamaño típico sí: es el error estándar.

**Proposición 1.6** (el error cuadrático medio). Si $\hat\theta$ tiene varianza finita, su **error cuadrático medio** (*mean squared error*, ECM) es $\operatorname{ECM}(\hat\theta)=E\big[(\hat\theta-\theta)^2\big]=\operatorname{Var}(\hat\theta)+B(\hat\theta)^2$.

**Demostración · [Proposición 1.6](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#mue01-ecm).** Suma y resta $E(\hat\theta)$: $\hat\theta-\theta=\big(\hat\theta-E\hat\theta\big)+B$. Al elevar al cuadrado, el término cruzado es $2B\,E\big[\hat\theta-E\hat\theta\big]=0$, y queda $\operatorname{Var}(\hat\theta)+B^2$. $\blacksquare$

∎

Un estimador insesgado tiene ECM igual a su varianza, y por eso casi todo el curso es sobre varianzas. Pero el insesgado no siempre es el mejor: los estimadores de razón y de regresión del cap. 4, sesgados, pueden tener menor ECM cuando la variable auxiliar está bien correlacionada con la de interés (cap. 4). El **coeficiente de variación** (*coefficient of variation*, CV) $\operatorname{CV}(\hat\theta)=\operatorname{EE}(\hat\theta)/|\theta|$ mide el error en proporción del valor. Con $n$ grande el estimador suele ser aproximadamente normal (el **teorema central del límite** o *central limit theorem*: las sumas de muchos términos se parecen a una normal; para poblaciones finitas se enuncia en el cap. 2), y entonces $\hat\theta\pm1{,}96\operatorname{EE}$ es un **intervalo de confianza** (*confidence interval*) del 95 %: un rango que, repetido el procedimiento con muchas muestras, contiene el valor verdadero en el 95 % de ellas.

*Diagrama: **El error total como diana.** Cuatro dianas según el sesgo (columnas) y la varianza (filas). La varianza baja con más muestra; el sesgo no, y viene del marco, de la no respuesta y de la medición. El error cuadrático medio es el sesgo al cuadrado más la varianza. El diseño con probabilidades conocidas controla las dos cosas: la varianza se calcula y la insesgadez se obtiene con los pesos.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#01-diagrama-8))

Lo que el diseño y el tamaño controlan es el error de muestreo. Hay otros errores que un censo también tiene, y que **no** bajan con $n$.

*Diagrama: **El error total.** El error de una encuesta se parte en error de muestreo (se mide con la varianza del diseño y baja al crecer $n$) y errores ajenos al muestreo: cobertura del marco, no respuesta, medición y procesamiento. Los segundos no bajan con $n$ y pueden dominar: un marco incompleto sesga aunque la muestra sea enorme.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#01-diagrama-10))

En 1936, la revista *The Literary Digest* envió diez millones de papeletas, recibió más de dos millones de respuestas y predijo mal la elección presidencial de Estados Unidos: su marco eran guías telefónicas y listas de suscriptores, una población con más dinero que el país. Una encuesta de unos cincuenta mil entrevistados, con cuotas, acertó. Es el ejemplo clásico de que importa más cómo se elige que cuántos son. En Valle Claro pasa como con la plaza: más hogares del mismo barrio no bajan el error de 663 pesos.

> **En la práctica.** **Dónde vive el diseño muestral hoy.** Las encuestas oficiales de hogares de los institutos de estadística, la *Current Population Survey* (Encuesta de Población Actual) de Estados Unidos, que mide el desempleo, y las *Demographic and Health Surveys* (DHS), las Encuestas de Demografía y Salud, publican, con cada base de datos, **los pesos y el diseño** (estratos y conglomerados), porque sin ellos los resultados no se pueden estimar. En R, el paquete `survey` (Lumley) declara un diseño con `svydesign` y calcula estimadores y errores estándar; `sampling` selecciona muestras y calcula probabilidades de inclusión; en Python, `samplics` hace lo mismo. Los marcos de áreas se construyen con sistemas de información geográfica y teselas de mapa (*map tiles*: la zona dividida en cuadros). Las encuestas por teléfono y por internet han bajado la tasa de respuesta y las empresas usan paneles en línea (*online panels*: personas que aceptaron responder encuestas por internet); muchos son de voluntarios y se corrigen con calibración (*calibration*: ajustar los pesos para que la muestra reproduzca totales conocidos, cap. 9).

## Ejercicios

**Ejercicio 1.1** ★☆☆. Una población de $N=5$ hogares tiene ingresos $2,4,6,8,10$. El diseño elige 2 hogares y las 10 muestras posibles tienen igual probabilidad. Calcula $\pi_i$ y $\pi_{ij}$, enumera las estimaciones de Horvitz-Thompson del total y comprueba que su promedio es el total. ¿Cuál es su varianza?

**Pista.** Por simetría todas las $\pi_i$ son iguales y suman 2. Cada muestra tiene probabilidad $1/10$.

**Solución.** $\pi_i=2/5$ y $\pi_{ij}=1/10$. La estimación de la muestra $\{i,j\}$ es $\frac52(y_i+y_j)$, con valores $15,20,25,25,30,30,35,35,40,45$ y promedio $30=Y$. La varianza es $\frac1{10}\sum(\hat Y-30)^2=75$ (desviación $8{,}66$).

**Ejercicio 1.2** ★☆☆. En Valle Claro se aplica un muestreo de Poisson con $\pi_i=400/9\,838$ para todos los hogares. ¿Cuál es el tamaño esperado, la varianza del tamaño y el peso $w_i$ de cada hogar sorteado?

**Pista.** Aplica [Proposición 1.3](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#mue01-suma-pi) y recuerda que en Poisson las indicadoras son independientes (Bernoulli).

**Solución.** Tamaño esperado $\sum\pi_i=400$; varianza $\sum\pi_i(1-\pi_i)=400(1-400/9\,838)=383{,}7$ (desviación $19{,}6$ hogares); peso $w=1/\pi=24{,}595$: cada hogar sorteado representa 24,6 hogares.

**Ejercicio 1.3** ★★☆. Demuestra que en cualquier diseño $\operatorname{Var}(|s|)=\sum_i\sum_j\Delta_{ij}$, y deduce de aquí que en un diseño de tamaño fijo $\sum_i\sum_j\Delta_{ij}=0$.

**Pista.** $|s|=\sum_iI_i$ y la varianza de una suma son las covarianzas de todas las parejas.

**Solución.** $\operatorname{Var}(\sum_iI_i)=\sum_i\sum_j\operatorname{Cov}(I_i,I_j)=\sum_i\sum_j\Delta_{ij}$. Si $|s|=n$ siempre, su varianza es cero, y entonces la suma doble vale cero (también por $\sum_j\Delta_{ij}=0$ de [Proposición 1.3](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#mue01-suma-pi)).

**Ejercicio 1.4** ★★☆. Se quiere estimar el tamaño $N$ de la población con $\hat N=\sum_{i\in s}1/\pi_i$. Demuestra que es insesgado en cualquier diseño. ¿Cuándo tiene varianza cero? ¿Y con el muestreo de Poisson con $\pi_i=400/N$?

**Pista.** Aplica [Teorema 1.4](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#mue01-ht-insesgado) con $y_i=1$ para todo $i$.

**Solución.** Con $y_i\equiv1$, $\hat Y_{HT}=\hat N$ y el teorema da $E\hat N=N$. Tiene varianza cero en un diseño de tamaño fijo con $\pi_i=n/N$ para todo $i$, porque $\hat N=n\cdot N/n=N$ siempre. En el muestreo de Poisson el tamaño de la muestra es aleatorio y $\hat N=|s|\,N/400$ varía: su varianza es $(N/400)^2\operatorname{Var}|s|=(24{,}595)^2\cdot383{,}7=232\,128$ (desviación $481{,}8$ hogares).

**Ejercicio 1.5** ★★☆. En el diseño de seis hogares del capítulo (la probabilidad de $\{i,j\}$ es proporcional a $a_ia_j$) demuestra que $\pi_i=a_i\,(a_+-a_i)\big/\sum_{j<k}a_ja_k$, con $a_+=\sum a_j$, y comprueba con los puntajes $(1,1,2,2,3,4)$ que $\pi_A=12/67$ y $\pi_F=36/67$.

**Pista.** La muestras que contienen a $i$ son $\{i,j\}$ con $j\ne i$; suma $a_ia_j$ sobre $j$.

**Solución.** $\sum_{j\ne i}a_ia_j=a_i(a_+-a_i)$ y $\sum_{j<k}a_ja_k=\frac12\big(a_+^2-\sum a_j^2\big)=\frac12(169-35)=67$. Con $a_+=13$: $\pi_A=1\cdot12/67=0{,}1791$ y $\pi_F=4\cdot9/67=0{,}5373$.

**Ejercicio 1.6** ★★☆. Demuestra que en el muestreo de Poisson $\Delta_{ij}=0$ para $i\ne j$, y que $\operatorname{Var}(\hat Y_{HT})=\sum_i\frac{1-\pi_i}{\pi_i}y_i^2$. Calcúlala para el gasto de Valle Claro con $\pi_i=400/9\,838$ y comprueba que da un error estándar de $575\,155$.

**Pista.** Las $I_i$ son independientes, así que $\pi_{ij}=\pi_i\pi_j$. Con $\pi$ igual, la suma es $\frac{1-\pi}{\pi}\sum y_i^2$.

**Solución.** Por independencia $\pi_{ij}=\pi_i\pi_j$ y $\Delta_{ij}=0$; en [(1.3)](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html#eq:mue01-var-ht) solo queda el término diagonal. Con $\pi=400/9\,838$, $\frac{1-\pi}\pi=23{,}595$ y $\sum y_i^2=1{,}402\times10^{10}$; la varianza es $3{,}308\times10^{11}$ y el error estándar $575\,155$ (el script de la práctica lo imprime).

**Ejercicio 1.7** ★★★. Con el muestreo de Poisson de probabilidad $\pi_i$ proporcional al número de personas y tamaño esperado 400, el estimador sin pesos $N\bar y_s$ es aproximadamente $N\sum_i\pi_iy_i/\sum_i\pi_i$ en esperanza. Calcúlalo para el gasto de Valle Claro y compáralo con el total verdadero.

**Pista.** Con $\pi_i\propto x_i$, el cociente es $\sum x_iy_i/\sum x_i$, el gasto medio por persona ponderado por personas.

**Solución.** $N\sum_i x_ig_i/\sum_ix_i=13\,703\,176$ pesos contra el total $10\,323\,050$: un sesgo de $+32{,}7\,\%$, que es lo que la práctica obtiene (13 703 622). No es un error de cálculo, es el diseño: los hogares con más personas gastan más y entran con más probabilidad, y $N\bar y_s$ no se entera.

**Ejercicio 1.8** ★★★. Sea $\hat Y$ un estimador insesgado del total $Y$ con varianza $V$. Entre los estimadores $c\hat Y$, $0<c\le1$, halla el $c$ que minimiza el error cuadrático medio y su ECM. Con el gasto de Valle Claro, el de Horvitz-Thompson con probabilidad igual y 400 esperados tiene $V=3{,}308\times10^{11}$: calcula $c^*$.

**Pista.** $\operatorname{ECM}(c\hat Y)=c^2V+(c-1)^2Y^2$; deriva.

**Solución.** $c^*=Y^2/(Y^2+V)$ y $\operatorname{ECM}(c^*\hat Y)=Y^2V/(Y^2+V)<V$. Con $Y=10\,323\,050$ y $V=3{,}308\times10^{11}$, $c^*=0{,}9969$: el ahorro es del $0{,}3\,\%$. Un estimador sesgado con menor ECM existe, pero la mejora es mínima cuando el CV de $\hat Y$ es chico; el insesgado pierde poco.

## Con la IA

### Prompt para la IA: Revisa el diseño de mi encuesta

```
Te describo una encuesta que quiero hacer: la población, el marco de donde saco las unidades, cómo las elijo y cuántas, y cómo voy a calcular el total o el promedio. Revisa, en orden: si cada unidad de mi población tiene una probabilidad de entrar conocida y mayor que cero, qué parte de la población el marco no alcanza (subcobertura) y qué parte de lo que lista no es de la población (sobrecobertura), si el estimador que propongo usa los pesos $1/\pi_i$, y cuál de mis errores es de muestreo y cuál no bajaría aunque aumente el tamaño de la muestra.
```

## La idea clave

En el muestreo de poblaciones finitas, los valores de la población son números fijos y el azar lo pone quien elige la muestra: el **diseño** $p(s)$ da a cada unidad su probabilidad de inclusión $\pi_i$. Con $\pi_i>0$ conocidas, el estimador de Horvitz-Thompson $\sum_{i\in s}y_i/\pi_i$ es insesgado para el total en cualquier diseño, con una varianza que depende de las $\pi_{ij}$ (y que en tamaño fijo es la de Sen-Yates-Grundy). El error de muestreo se mide con el error estándar y baja con $n$; los errores del marco, de la no respuesta y de la medición no bajan, y por eso el marco y el diseño valen más que el tamaño. **En el muestreo de poblaciones finitas el azar lo pone quien elige la muestra, y por eso se puede medir el error.**

## Pruébate

### Pruébate

- **¿Qué distingue un muestreo probabilístico de uno no probabilístico?**
  Respuesta: Que cada unidad tenga una probabilidad de entrar conocida y mayor que cero; solo así se puede calcular el error de muestreo.
- **¿Qué es la sobrecobertura de un marco y qué se hace con ella?**
  Respuesta: Que el marco lista unidades que no son de la población (demolidas, mudadas); se descartan al encontrarlas con una pregunta de elegibilidad.
- **¿Dónde está el azar en el enfoque basado en el diseño?**
  Respuesta: En qué unidades entran a la muestra; los valores $y_i$ de la población son números fijos.
- **¿Por qué Horvitz-Thompson es insesgado en cualquier diseño?**
  Respuesta: Porque $E(I_i)=\pi_i$ y cada $y_i$ se divide por $\pi_i$, así que cada término aporta $y_i$ en promedio.
- **¿Qué vale $\sum_i\pi_i$ en un diseño de tamaño fijo $n$?**
  Respuesta: Vale $n$, porque $\sum_iI_i=n$ y se toma esperanza.
- **¿Por qué más muestra no arregla un marco que omite a un grupo?**
  Respuesta: Porque eso es sesgo, no varianza: baja la varianza al crecer $n$, pero el error ajeno al muestreo se queda.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Bajo qué condiciones el estimador de Horvitz-Thompson es aproximadamente normal en una población finita?
   Pista: busca «Hájek central limit theorem finite population sampling».
2. ¿Qué cuenta el ejemplo del circo y los elefantes de Basu sobre el estimador de Horvitz-Thompson?
   Pista: busca «Basu's elephants Horvitz-Thompson».
3. ¿Qué es un panel probabilístico en línea y en qué se distingue de una encuesta de voluntarios?
   Pista: busca «probability-based online panel recruitment address-based sampling».
4. ¿Cómo se construye un marco de áreas con mapas y qué son las teselas o cuadrículas?
   Pista: busca «area frame sampling grid cells household survey».
5. ¿Qué es el censo de población y vivienda, cada cuánto se hace y qué cobertura tiene?
   Pista: busca «population and housing census coverage evaluation».

## Para saber más

### Para saber más

- [Horvitz–Thompson estimator](https://en.wikipedia.org/wiki/Horvitz%E2%80%93Thompson_estimator) · el estimador, su varianza y la forma de Sen-Yates-Grundy, en inglés
- [Sampling (statistics)](https://en.wikipedia.org/wiki/Sampling_%28statistics%29) · panorama de los tipos de muestreo, en inglés
- [Sampling frame](https://en.wikipedia.org/wiki/Sampling_frame) · marcos y sus problemas de cobertura, en inglés
- [The Literary Digest](https://en.wikipedia.org/wiki/The_Literary_Digest) · la encuesta de 1936 que falló con millones de respuestas, en inglés
- [Survey methodology](https://en.wikipedia.org/wiki/Survey_methodology) · las etapas y los errores de una encuesta, en inglés
- [survey: analysis of complex survey samples](https://cran.r-project.org/package=survey) · el paquete de R de Thomas Lumley, con su manual
- [samplics](https://samplics-org.github.io/samplics/) · selección de muestras y estimación en Python
- [Current Population Survey](https://www.census.gov/programs-surveys/cps.html) · la encuesta mensual de hogares de Estados Unidos, con su documentación del diseño
- [The DHS Program](https://dhsprogram.com/) · encuestas de demografía y salud con muestras por conglomerados en decenas de países
