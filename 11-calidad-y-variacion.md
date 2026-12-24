---
titulo: "Calidad, variación y costos de calidad"
curso: "Muestreo y control de calidad"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Calidad, variación y costos de calidad

*Una llenadora de botellas de 500 ml tiene media 501 y desviación 1,5, y la tolerancia es de 500 ± 5. Nadie reclama: solo 0,39 % de las botellas queda fuera. Pero un mes tiene 500 000 botellas, y ese 0,39 % son casi 1 900 botellas que se reponen, se rechazan o llegan a un cliente. Este capítulo enseña a mirar la calidad como variación que se mide: la que es del sistema y la que tiene una causa que se puede quitar, la capacidad del proceso con Cp y Cpk (con la demostración de la fracción fuera de tolerancia bajo la normal), por qué las tolerancias de piezas que se ensamblan no se suman, la diferencia entre calidad de diseño y de conformidad, los costos de calidad (prevención, evaluación y fallas) y la secuencia del control estadístico que el resto del curso desarrolla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html.

El material de Matemática está en proceso de curado: puede tener errores.

Los capítulos anteriores enseñaron a elegir y medir una muestra; este y el siguiente usan esa muestra para vigilar un proceso que produce sin parar. La [probabilidad](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html) aporta la normal, la [inferencia](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html) los intervalos de confianza y el [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html) la carpeta `muestreo` y el entorno donde corre la práctica. Aquí se fija el vocabulario de la calidad y se mide qué tan bien cumple un proceso lo que se le pide; el [cap. 12](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html) enseña a vigilarlo en el tiempo con **gráficos de control** (*control charts*), y los [cap. 13](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html) y [14](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html) a decidir si un lote se acepta.

**Observación 11.1** (La embotelladora). Una embotelladora ficticia llena botellas de **500 ml** con una tolerancia de $500\pm5$ ml: el **límite inferior de especificación** (*lower specification limit*, LIE) es 495 y el **superior** (*upper specification limit*, LSE) 505. La llenadora de la línea 2 tiene hoy una media de $\mu=501$ ml y una desviación estándar de $\sigma=1{,}5$ ml, y produce 500 000 botellas al mes. Cada 30 minutos el operador toma un **subgrupo** (*rational subgroup*) de $n=5$ botellas seguidas y las pesa. Una botella no conforme descubierta en la planta cuesta 5 pesos (se vuelve a llenar o se desecha) y una descubierta por el cliente cuesta 60 (reposición, flete y reclamo). Los números son inventados, pero con ellos todo el curso mide el mismo proceso.

## Orden y desarrollo: intercambiabilidad, diseño, normas y tolerancias

> **Imagínalo así.** Una tapa de rosca sirve en cualquier botella de la marca porque nadie prueba tapa por tapa: se acordó cuánto puede medir cada pieza y se exige que todas estén dentro. Es como una llave que abre cualquier cerradura de su serie: la comodidad viene de aceptar una pequeña diferencia entre piezas y no de hacerlas idénticas.

La **intercambiabilidad** (*interchangeability*) es la propiedad que hizo posible la producción en serie: las piezas se fabrican por separado, en cualquier planta y en cualquier fecha, y se ensamblan sin ajustar una por una. A fines del siglo XVIII y comienzos del XIX los armeros franceses y estadounidenses la buscaron para reparar fusiles con piezas de repuesto; su costo fue pasar del «ajustar hasta que encaje» al «medir hasta que quede dentro». Para que funcione hay tres decisiones, que son el orden del desarrollo de un producto:

1. **Diseño.** Se decide qué función debe cumplir cada pieza y con qué valor nominal. El cuello de la botella tiene un diámetro exterior nominal de 28,00 mm y la tapa un diámetro interior de 28,40, de modo que hay una holgura nominal de 0,40 mm.
2. **Tolerancia.** Como ninguna pieza sale exactamente en su valor nominal, se fija cuánto puede desviarse: $28{,}00\pm0{,}10$ para el cuello y $28{,}40\pm0{,}10$ para la tapa. Una **tolerancia** (*tolerance*) es la diferencia permitida entre el límite superior y el inferior de especificación, aquí $\mathrm{LSE}-\mathrm{LIE}$.
3. **Norma.** Si cada empresa mide a su modo no hay intercambio posible entre proveedores. Las **normas** (*standards*) fijan unidades, métodos de medición, ajustes y tolerancias comunes (en el ámbito internacional, las de la Organización Internacional de Normalización (*International Organization for Standardization*, ISO), entre ellas la serie ISO 7870 sobre gráficos de control).

Con esas tolerancias, la holgura entre cuello y tapa puede ir desde $0{,}40-0{,}20=0{,}20$ hasta $0{,}40+0{,}20=0{,}60$ mm en el peor caso, y cualquier tapa sirve en cualquier botella mientras ambas piezas estén en tolerancia. El ancho de la tolerancia es una decisión de ingeniería y de costo: tolerancias angostas aseguran el ensamble y encarecen la producción; anchas la abaratan hasta que el ensamble falla.

*Diagrama: **La cadena de la calidad.** Del cliente a la especificación, de ahí al proceso y al producto, y otra vez al cliente. La calidad de diseño (¿se pidió lo correcto?) se decide antes del proceso y la de conformidad (¿se hizo lo pedido?) en él; los datos de la inspección, de los gráficos de control y de los reclamos vuelven al proceso y al diseño.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#11-diagrama-1))

*Diagrama: **Cuello, tapa y holgura.** El cuello mide $28{,}00\pm0{,}10$ y la tapa $28{,}40\pm0{,}10$ (mm). Las dos bandas no se tocan, y la holgura, la diferencia entre ambas, queda entre 0,20 y 0,60 mm en el peor caso: una tapa cualquiera sirve en una botella cualquiera.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#11-diagrama-2))

## La variación en un proceso: causas comunes y asignables

Ningún proceso repite el mismo valor: la llenadora no echa 500,000 ml dos veces seguidas, por temperatura, presión del jarabe, desgaste de la válvula y mil cosas más. Lo que importa es **de qué tipo** es la variación, porque de eso depende qué hacer. Walter Shewhart, en los laboratorios de Bell Telephone, lo distinguió en 1924 y lo desarrolló en su libro de 1931:

- Las **causas comunes** (*common causes*, que Shewhart llamó *chance causes*) son muchas, pequeñas, siempre presentes y forman parte del sistema: la variación que queda cuando todo funciona «normalmente». Un proceso que solo tiene causas comunes es **estable** o **bajo control estadístico**: su futuro es predecible dentro de un rango.
- Las **causas asignables** (*assignable causes*, que Deming llamó *special causes*) son pocas, grandes, intermitentes y tienen un origen que se puede identificar: una boquilla recién cambiada, un lote de tapas fuera de medida, una válvula atascada, un operador nuevo.

La distinción manda sobre la acción. Una causa asignable se **busca y se elimina**: es del operador, del turno o del lote, y la corrige quien está cerca del proceso. Una causa común solo se reduce **cambiando el sistema** (otra llenadora, otro material, otro método), y eso es decisión de la gerencia. Confundirlas cuesta caro en los dos sentidos: ajustar la máquina por cada oscilación de las causas comunes (lo que Deming llamó **sobreajuste**, *tampering*) aumenta la variación, y no buscar la causa de un salto asignable deja un problema vivo.

*Diagrama: **Un día y medio de la llenadora (60 subgrupos, uno cada 30 minutos) visto como serie de tiempo.** Las medias de los 60 subgrupos oscilan alrededor de 500 con el ruido normal del sistema (causas comunes). Dos episodios se salen de ese ruido: una válvula atascada (un pico) y un cambio de boquilla que sube la media 1,5 ml. Las comunes se reducen cambiando el sistema; las asignables se buscan y se eliminan.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#11-diagrama-4))

> **Laboratorio interactivo: ¿Causas comunes o asignables? Predice qué tramos de la semana tienen una causa asignable y compruébalo**
>
> El laboratorio genera una semana de 160 subgrupos (uno cada 30 minutos) de la llenadora, dividida en 10 tramos, con la semilla 2026. En esa semana hay tres causas asignables de tipos distintos (un salto de la media, una deriva y una racha de tres subgrupos altos), que no se te dicen. Marca los tramos donde crees que hay una causa asignable y pulsa «Comprobar»: el laboratorio muestra los límites a tres sigmas y las causas verdaderas. ¿Qué tramos marcaste por una racha que era puro azar? ¿Cuál causa fue la más difícil de ver y por qué? «Otra semana» cambia la semilla.
>
> Una semana de la embotelladora: cinco días, dos turnos de ocho horas por día y un subgrupo de cinco botellas cada 30 minutos (16 por turno). En el proceso hay causas comunes siempre y tres tramos con una causa asignable de tipos distintos. Marca (con los botones o con un clic en la gráfica) los tramos donde creas que algo cambió y pulsa «Comprobar»: aparecen los límites de control de tres sigmas y la causa de cada tramo. Pasar tres sigmas no es la única señal: mira cuáles causas no cruzan ningún límite.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#11-lab-3

**El patrón de este capítulo:** la variación no se elimina: se separa la común, que es del sistema, de la asignable, que tiene una causa que se puede quitar. Todo el control estadístico de calidad es la herramienta que hace esa separación con datos y no con intuición.

## Tolerancia estadística y capacidad del proceso: Cp y Cpk

La tolerancia dice qué se pide; la **capacidad** dice qué entrega el proceso. Si el proceso es estable y normal con media $\mu$ y desviación $\sigma$, el 99,73 % de sus valores cae en $\mu\pm3\sigma$: ese ancho, $6\sigma$, es la **tolerancia natural** (*natural tolerance*) del proceso. Se compara con el ancho de lo que se pide mediante dos índices. Sea $d=(\mathrm{LSE}-\mathrm{LIE})/2$ la semitolerancia y $m=(\mathrm{LSE}+\mathrm{LIE})/2$ el centro de la especificación:

$$
C_p=\frac{\mathrm{LSE}-\mathrm{LIE}}{6\sigma},\qquad
C_{pk}=\min\!\Big(\frac{\mathrm{LSE}-\mu}{3\sigma},\ \frac{\mu-\mathrm{LIE}}{3\sigma}\Big)=\frac{d-|\mu-m|}{3\sigma}.\tag{11.1}
$$

$C_p$ mide la **capacidad potencial** (*potential capability*): qué tan ancha es la tolerancia frente a la dispersión, sin mirar dónde está centrado el proceso. $C_{pk}$ mide la **capacidad real** (*actual capability*): cuántas veces $3\sigma$ cabe entre la media y el límite más cercano. Como $\min$ nunca supera a $d/(3\sigma)$, $C_{pk}\le C_p$, con igualdad si y solo si $\mu=m$. En la llenadora, $C_p=10/(6\cdot1{,}5)=1{,}111$, pero la media está 1 ml descentrada y el límite más cercano es el 505: $C_{pk}=(505-501)/(3\cdot1{,}5)=0{,}889$.

*Diagrama: **La llenadora frente a la tolerancia.** Campana de media 501 y $\sigma=1{,}5$ sobre los límites 495 y 505: 0,383 % de las botellas queda sobre 505 ml y 0,003 % bajo 495, en total 3 862 ppm (*parts per million*, partes por millón). Si la misma llenadora estuviera centrada en 500, saldrían 858 ppm.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#11-diagrama-3))

*Diagrama: **Cp y Cpk en tres procesos.** Centrada en 500 con $\sigma=1{,}5$: $C_p=C_{pk}=1{,}11$ y 858 ppm. Descentrada en 501: $C_p$ sigue en 1,11 pero $C_{pk}=0{,}89$ y salen 3 862 ppm. Más precisa, con $\sigma=1{,}0$ centrada: $C_p=C_{pk}=1{,}67$ y 0,57 ppm. Descentrar no cambia $C_p$ y baja $C_{pk}$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#11-diagrama-5))

**Teorema 11.2** (la fracción fuera de tolerancia bajo la normal). Sea $X\sim N(\mu,\sigma^2)$ y $p=P(X<\mathrm{LIE})+P(X>\mathrm{LSE})$ la fracción fuera de tolerancia. Entonces $p=\Phi\!\big(\tfrac{\mathrm{LIE}-\mu}{\sigma}\big)+\Phi\!\big(\tfrac{\mu-\mathrm{LSE}}{\sigma}\big)$, donde $\Phi$ es la función de distribución normal estándar, y

$$
\Phi(-3C_{pk})\ \le\ p\ \le\ 2\,\Phi(-3C_{pk}),\tag{11.2}
$$

con $p=2\Phi(-3C_p)$ cuando el proceso está centrado ($\mu=m$) y $p=\Phi(-3C_{pk})$ aproximadamente cuando está muy descentrado. Además $C_p$ no depende de $\mu$.

**Demostración · [Teorema 11.2](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#mue11-fraccion-fuera).** Estandarizar $Z=(X-\mu)/\sigma$ da las dos colas de $p$. Por [(11.1)](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#eq:mue11-cp-cpk), $C_{pk}=(d-|\mu-m|)/(3\sigma)$, así que el límite más cercano está a distancia $d-|\mu-m|=3\sigma C_{pk}$ de la media y su cola vale $\Phi(-3C_{pk})$. El límite lejano está a distancia $d+|\mu-m|\ge d-|\mu-m|$, y por tanto su cola, $\Phi\big(-(d+|\mu-m|)/\sigma\big)$, es a lo más $\Phi(-3C_{pk})$ y es positiva. Sumando las dos colas, $\Phi(-3C_{pk})<p\le2\Phi(-3C_{pk})$, y la cota superior se alcanza cuando $\mu=m$, donde las dos distancias son iguales a $d=3\sigma C_p$. En ese caso $p=2\Phi(-3C_p)$. Por último, $C_p$ solo contiene $\mathrm{LSE}-\mathrm{LIE}$ y $\sigma$, no $\mu$. $\blacksquare$

∎

Con la llenadora, $3C_{pk}=2{,}667$ y la cota inferior es $\Phi(-2{,}667)=3\,830$ ppm, la superior 7 661 ppm, y el valor exacto es 3 862 ppm: casi toda la fracción fuera sale por el límite cercano. Centrada en 500, $C_p=C_{pk}=1{,}111$ y $p=2\Phi(-3{,}333)=858$ ppm. Para centrar un proceso se tabula $p=2\Phi(-3C_{pk})$:

| $C_{pk}$ (centrado) | fracción fuera de tolerancia |
|---|---|
| 2/3 (0,667) | 4,55 % |
| 1 | 2 700 ppm |
| 4/3 (1,333) | 63,3 ppm |
| 5/3 (1,667) | 0,57 ppm |
| 2 | 1,97 partes por mil millones |

De ahí vienen los criterios habituales: $C_{pk}\ge4/3$ (que se suele escribir 1,33) se pide a procesos establecidos y $C_{pk}\ge5/3$ (1,67) a características críticas. **Seis sigma** (*Six Sigma*) es el caso de $C_p=2$: la tolerancia cabe $12\sigma$, y si además se admite que la media se corre 1,5 desviaciones con el tiempo, la fracción fuera queda en 3,4 ppm. Cuando se quiere penalizar también el desvío del objetivo $T$ se usa $C_{pm}=\dfrac{\mathrm{LSE}-\mathrm{LIE}}{6\sqrt{\sigma^2+(\mu-T)^2}}$, que en la llenadora vale $10/(6\sqrt{3{,}25})=0{,}9245$.

**Una advertencia que importa.** Estos índices suponen un proceso **estable** y una distribución **normal**, y la $\sigma$ debe ser la de las causas comunes (en la práctica, $\bar R/d_2$ dentro de los subgrupos, como se explica en el [cap. 12](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html)). Calcular $C_{pk}$ sobre un proceso con causas asignables da un número sin sentido, porque no describe nada que vaya a repetirse. Primero se estabiliza el proceso con los gráficos de control y después se mide su capacidad.

*Diagrama: **Cuántas botellas salen fuera según $C_{pk}$.** En escala logarítmica, la franja entre $\Phi(-3C_{pk})$ (todo el error en un solo límite) y $2\Phi(-3C_{pk})$ (proceso centrado) contiene la fracción fuera para cualquier descentrado. Con $C_{pk}=1$ salen 2 700 ppm si está centrado; con $4/3$, 63; con $5/3$, 0,57. La llenadora actual, con $C_{pk}=0{,}89$, cae en 3 862 ppm.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#11-diagrama-6))

> **Laboratorio interactivo: La llenadora: mueve la media y la desviación frente a 500 ± 5 y lee la fracción fuera, Cp y Cpk**
>
> El laboratorio dibuja la campana del llenado sobre los límites 495 y 505 con las colas fuera de tolerancia sombreadas, y abajo $C_p$ y $C_{pk}$ contra la media. Con dos deslizadores cambias $\mu$ y $\sigma$, y «Llenar 2 000 botellas» simula con la semilla 2026 un lote y lo compara con la teoría. ¿Qué $\sigma$ hace falta para que la llenadora actual (media 501) tenga $C_{pk}=4/3$? ¿Y si en lugar de reducir $\sigma$ se vuelve a centrar en 500? ¿Cuál de las dos cosas cambia $C_p$?
>
> La tolerancia es 500 ± 5 ml. Mueve la media: Cp (línea azul de abajo) no cambia, porque solo mira el ancho de la campana frente al de la tolerancia, y Cpk (en verde) baja en cuanto la campana se acerca a un límite. Mueve σ: una campana más angosta sube los dos. «Llenar 2 000 botellas» sortea el llenado con la semilla y deja el histograma para comparar con la campana teórica; al mover los deslizadores se reescala la misma muestra.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#11-lab-1

**La tolerancia estadística de un ensamble.** Cuando varias piezas se ensamblan, la tolerancia del conjunto no es la suma de las tolerancias. El método de **peor caso** o **aritmético** (*worst case*) suma los extremos: es seguro y caro, porque supone que todas las piezas salen en su extremo a la vez y del lado peor. El método **estadístico** (*statistical tolerancing*) usa que las desviaciones se combinan al azar.

**Teorema 11.3** (la varianza de una suma). Sean $X_1,\dots,X_n$ independientes con varianzas $\sigma_i^2$ y $G=\sum_i c_iX_i$. Entonces $E(G)=\sum c_i\mu_i$ y $\operatorname{Var}(G)=\sum c_i^2\sigma_i^2$. Si además cada $X_i$ es normal, $G$ es normal.

**Demostración · [Teorema 11.3](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#mue11-suma-tolerancias).** La esperanza es lineal. Para la varianza, $\operatorname{Var}(G)=E\big[(\sum c_i(X_i-\mu_i))^2\big]=\sum_i c_i^2\sigma_i^2+\sum_{i\ne j}c_ic_j\operatorname{Cov}(X_i,X_j)$, y las covarianzas son 0 por independencia. La suma de normales independientes es normal (se demuestra con la función generadora de momentos, en [Probabilidad, cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html)). $\blacksquare$

∎

La desviación estándar **no** se suma; lo que se suma son las varianzas. Para la holgura $G=\text{tapa}-\text{cuello}$ (coeficientes $+1$ y $-1$, que se elevan al cuadrado), con cada pieza de tolerancia $\pm0{,}10$ tomada como $\pm3\sigma$ (así $\sigma=0{,}0333$ mm), queda

$$
\sigma_G=\sqrt{\sigma_{\text{tapa}}^2+\sigma_{\text{cuello}}^2}=\sqrt{2}\cdot0{,}0333=0{,}0471,\qquad 3\sigma_G=0{,}141.\tag{11.3}
$$

La tolerancia aritmética de la holgura es $\pm(0{,}10+0{,}10)=\pm0{,}20$, y la estadística $\pm\sqrt{0{,}10^2+0{,}10^2}=\pm0{,}141$: dentro de $0{,}40\pm0{,}141$ queda el 99,73 % de los ensambles, y fuera de $\pm0{,}20$ (4,24 desviaciones) solo $2{,}2\times10^{-5}$. Hacia el otro lado, si se exige que la holgura esté en $\pm0{,}20$, el método aritmético obliga a $\pm0{,}10$ por pieza y el estadístico permite $\pm0{,}141$: **41 % más de holgura** para cada pieza, con una fracción fuera de 0,27 %. Con $n$ piezas iguales de $\pm t$ la tolerancia aritmética crece como $nt$ y la estadística como $\sqrt n\,t$. La diferencia es grande con muchas piezas, y se paga con tres supuestos: piezas independientes, procesos centrados y casi normales. Si el cuello sale descentrado 1 desviación, la media de la holgura baja de 0,400 a 0,367 y se pierde margen; si las piezas se correlacionan ($\rho=0{,}5$ entre cuello y tapa) la desviación de la diferencia baja a 0,033, la de la suma sube a 0,058, y el efecto depende de cuál de las dos combinaciones importa.

*Diagrama: **Tolerancia aritmética y estadística de la holgura.** Cada pieza de $\pm0{,}10$ tiene $\sigma=0{,}0333$. Las varianzas se suman, no las desviaciones: $\sigma_G=\sqrt{0{,}0333^2+0{,}0333^2}=0{,}0471$. El peor caso da una holgura de 0,20 a 0,60; la estadística, $0{,}40\pm0{,}141$ con el 99,73 % de los ensambles. Con $n$ piezas, la aritmética crece como $n$ y la estadística como $\sqrt n$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#11-diagrama-7))

> **Laboratorio interactivo: Tolerancias que se suman: cuello y tapa, y qué pasa cuando hay más piezas o un descentrado**
>
> Con la semilla 2026, el laboratorio arma 5 000 ensambles de $n$ piezas (de 2 a 6) y dibuja el histograma de la holgura, con la tolerancia aritmética y la estadística marcadas. Cambias $n$, el $C_p$ de las piezas y cuánto se descentra la primera (de $-1{,}5\sigma$ a $+1{,}5\sigma$). ¿Con cuántas piezas la tolerancia estadística es la mitad de la aritmética? ¿Cuánto se corre la media de la holgura cuando la primera pieza está descentrada 1,5 desviaciones y cuántos ensambles caen fuera de la tolerancia aritmética?
>
> Cada pieza (el cuello de la botella y la tapa en n = 2; con más piezas, la junta, el sello, …) tiene tolerancia ±0,10 mm y variación normal con σ = 0,10 / (3 Cp). La holgura es la suma de las desviaciones de las piezas (con el signo que corresponda). La tolerancia aritmética supone que todas salen en su peor extremo a la vez: ±n · 0,10. La estadística usa que las varianzas se suman: ±3 √n σ. Con Cp = 1 y n = 2 son ±0,20 y ±0,141. Descentra una pieza: la estadística ya no vale tal cual.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#11-lab-4

## Calidad de diseño y calidad de producto

Los dos significados de «calidad» se mezclan en las conversaciones y conviene separarlos. La **calidad de diseño** (*quality of design*, o *grade*) es el nivel que se decidió ofrecer: una botella de vidrio con tapa de rosca metálica y una de plástico con tapa simple son productos de distinto grado, y ninguno es «mejor» sin saber qué pide el cliente. La **calidad de conformidad** (*quality of conformance*) es qué tan bien el producto cumple lo que se decidió: de 500 ml con $\pm5$, ¿cuántas están dentro? El control estadístico es una técnica de calidad de **conformidad**; la de diseño se estudia con encuestas, análisis del valor y diseño de experimentos (que se ve en [otro curso](https://aaramirez.github.io/mate-diseno-de-experimentos/01-metodo-experimental.html)).

*Diagrama: **Dos calidades.** A la izquierda lo que quiere el cliente (500 ml, sin derrames, que abra con facilidad); en el centro lo que dice la especificación (500 ± 5 ml, torque de tapa, tolerancias de piezas); a la derecha lo que sale de la línea (media 501, $\sigma=1{,}5$, 3 862 ppm fuera, $C_{pk}=0{,}89$). La calidad de diseño es la relación entre la primera y la segunda columna; la de conformidad, entre la segunda y la tercera.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#11-diagrama-8))

La conformidad tiene un matiz: cumplir la tolerancia no es lo mismo que estar en el objetivo. Una botella de 504,9 ml «cumple» y una de 495,1 también, y un cliente que compra una caja nota que están bastante lejos del 500. La **función de pérdida de Taguchi** (*Taguchi loss function*) modela esa idea con una pérdida $L(x)=k(x-T)^2$ que crece cuadráticamente con el desvío del objetivo $T$, sin un escalón en el límite. Su valor esperado es $E[L]=k\big(\sigma^2+(\mu-T)^2\big)$, la misma combinación de dispersión y descentrado que está dentro de $C_{pm}$: un proceso en el centro y muy preciso es, a la vez, el de menor pérdida y el de mayor $C_{pm}$. Se verá en los ejercicios.

## Costos de calidad: de prevención, de evaluación y de fallas

Hablar de calidad ante una gerencia exige hablar de dinero. Los **costos de calidad** (*costs of quality*) se clasifican, siguiendo a Juran y a Feigenbaum, en tres grupos:

- **Prevención** (*prevention*): lo que se gasta para que no haya defectos (diseño de la tolerancia, capacitación, mantenimiento preventivo de la llenadora, gráficos de control).
- **Evaluación** (*appraisal*): lo que se gasta para encontrar los defectos que hay (inspección, ensayos, calibración).
- **Fallas** (*failure*): lo que cuestan los defectos que ocurrieron. Son **internas** si se descubren antes de entregar (reproceso, desecho: 5 pesos por botella) y **externas** si las descubre el cliente (reposición, reclamo, pérdida de ventas: 60 pesos).

Prevención y evaluación son costos de **conformidad** (se gastan para cumplir); las fallas son costos de **no conformidad**. Para ver cómo se reparten, se necesita un modelo, aunque sea una caricatura, y con la embotelladora se arma uno con tres supuestos que se pueden discutir:

1. La fracción defectuosa baja con la prevención $P$ (pesos al mes): $q(P)=0{,}0005+0{,}0395\,e^{-P/25\,000}$. Sin prevención, 4 %; con prevención infinita, 0,05 %.
2. La evaluación $A$ detecta antes de la entrega una fracción $d(A)=0{,}97\,(1-e^{-A/12\,000})$ de los defectuosos (nunca toda la fracción).
3. Cada falla interna cuesta 5 pesos y cada una externa, 60. Con $V=500\,000$ botellas al mes, el costo total es

$$
C(P,A)=P+A+\underbrace{V\,q\,d\cdot5}_{\text{fallas internas}}+\underbrace{V\,q\,(1-d)\cdot60}_{\text{fallas externas}}.\tag{11.4}
$$

Sin gastar nada en prevención ni evaluación, $q=4\,\%$ y todo defecto llega al cliente: $C=1\,200\,000$ pesos al mes, todo en fallas externas. **Hoy**, con $P=10\,000$ y $A=5\,000$, $q=2{,}70\,\%$ y $d=0{,}331$: fallas internas 22 293, externas 541 816 y total 579 109, de los que el 97 % son fallas. Si se duplica el gasto en conformidad ($P=20\,000$, $A=10\,000$) el total baja a 302 229, y duplicándolo otra vez ($40\,000$ y $20\,000$) a 130 878. El mínimo del modelo, con un presupuesto de conformidad de $B=P+A=84\,000$ repartido en 55 500 de prevención (66 %) y 28 500 de evaluación, tiene $q=0{,}48\,\%$ y $d=0{,}880$, con fallas internas de 10 535, externas de 17 276 y un total de **111 812** pesos al mes, de los cuales las fallas son solo 25 %. La lección es la forma de la curva en U de la figura: gastar poco en conformidad sale carísimo, y a partir del óptimo gastar más ya no rinde.

*Diagrama: **El costo total de la calidad como curva en U.** Contra el presupuesto de conformidad $B$ (prevención más evaluación, repartido de la mejor manera): la conformidad sube en línea recta, las fallas bajan y el total tiene un mínimo de 111 812 en $B=84\,000$. Sin gastar nada, 1 200 000; hoy, 579 109. Mientras se esté a la izquierda del mínimo, cada peso gastado en conformidad evita varios en fallas.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#11-diagrama-9))

El reparto óptimo cambia con el presupuesto: con $B=10\,000$ conviene gastarlo todo en evaluación (606 716 de total, porque aún no hay con qué prevenir); con 30 000, 12 % en prevención (247 956); con 60 000, 55 % (127 820) y con 80 000, 65 % (112 129). La prevención rinde más cuanto más se gasta, hasta que sus rendimientos decrecientes la igualan con la evaluación. Es un modelo de juguete, pero la conclusión (la mayor parte del costo visible de la calidad está en las fallas, y reducirla pasa por prevenir y no por inspeccionar más) es la de la literatura.

> **Laboratorio interactivo: Reparte un presupuesto entre prevención, evaluación y fallas**
>
> El laboratorio fija un presupuesto de conformidad $B$ (de 0 a 150 000 pesos al mes) y un porcentaje que va a prevención; el resto va a evaluación. Muestra las barras apiladas de tu reparto, del de hoy y del óptimo, y la curva en U del total contra $B$. ¿Cuánto cuesta gastar todo el presupuesto en evaluación? ¿Y todo en prevención? Con $B=84\,000$, ¿qué porcentaje a prevención lo acerca más al óptimo? Los botones «Hoy» (B = 15 000, con $P=10\,000$ y $A=5\,000$: total 579 109), «Óptimo» ($P=55\,500$ y $A=28\,500$: total 111 812) y «Cero» (sin gastar nada: 1 200 000) cargan los casos del texto.
>
> Modelo ficticio de la embotelladora, 500 000 botellas al mes: cada peso de prevención baja la fracción de botellas no conformes (de 4 % sin prevención a casi 0,05 %), cada peso de evaluación sube la probabilidad de atrapar una mala antes de salir, una falla interna cuesta 5 pesos (reproceso o merma) y una externa 60 (reclamo, reposición, retiro). Reparte B entre prevención y evaluación y mira cuánto de lo que se paga son fallas. Sin evaluación, las fallas son todas externas.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#11-lab-2

## El control estadístico de calidad: objeto, instrumentos y secuencia

El **control estadístico de calidad** (*statistical quality control*) tiene por objeto mantener un proceso estable y capaz con el mínimo de inspección posible, usando muestras para tomar decisiones sobre un flujo continuo. Sus instrumentos más conocidos son las **siete herramientas básicas** (que Kaoru Ishikawa difundió en Japón):

1. **Hoja de verificación** (*check sheet*): para recoger datos con orden.
2. **Histograma**: la forma de la distribución (la campana de la llenadora).
3. **Diagrama de Pareto**: las pocas causas que explican la mayoría de los defectos.
4. **Diagrama de causa y efecto** (de Ishikawa o espina de pescado): para ordenar las causas posibles.
5. **Diagrama de dispersión**: la relación entre dos variables.
6. **Estratificación**: separar los datos por turno, máquina o lote.
7. **Gráfico de control**: la herramienta que distingue causas comunes de asignables en el tiempo.

La secuencia en que se aplican es la del ciclo de Deming (planificar, hacer, verificar y actuar): se recogen datos y se mira su forma; se buscan causas; se vigila el proceso con gráficos; se corrige; y, si el proceso es estable, se mide su capacidad con $C_p$ y $C_{pk}$. Eso es lo que sigue en este curso: el [cap. 12](https://aaramirez.github.io/mate-muestreo/12-graficos-de-control.html) desarrolla el gráfico de control, y los [cap. 13](https://aaramirez.github.io/mate-muestreo/13-aceptacion-por-atributos.html) y [14](https://aaramirez.github.io/mate-muestreo/14-aceptacion-por-variables-y-continua.html) el otro instrumento, la inspección por muestreo de lotes. Cuando se quiere ir más lejos y buscar qué factores mejoran un proceso, entra el [diseño de experimentos](https://aaramirez.github.io/mate-diseno-de-experimentos/12-superficies-de-respuesta.html).

*Diagrama: **Las siete herramientas y su secuencia.** Recoger los datos (hoja de verificación), mirarlos (histograma, Pareto, dispersión, estratificación), buscar las causas (diagrama de causa y efecto) y vigilar el proceso (gráfico de control). Las seis primeras sirven para entender; la séptima, para sostener lo entendido.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/11-calidad-y-variacion.html#11-diagrama-10))

### Práctica (en la terminal): Capacidad de la llenadora: Cp y Cpk de 100 llenados, con intervalos de confianza, con `qcc` de R y con NumPy y SciPy

Vas a simular 100 llenados (20 subgrupos de 5 botellas) de la llenadora descentrada, calcular $C_p$ y $C_{pk}$ con la desviación de dentro de los subgrupos, ver cómo cambian al centrar la llenadora y al duplicar su dispersión, y repetir el cálculo con la función `process.capability` del paquete `qcc` de R. Trabaja en la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html), con el entorno activado:

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. Guarda este programa como `capacidad.py` en la carpeta. Genera los datos con la semilla 2026 y los guarda en `llenados.csv` para que el guion de R lea exactamente los mismos.

```
"""Capacidad de la llenadora: Cp y Cpk de 100 llenados simulados (20 subgrupos de 5), con intervalos de confianza.
Uso: python capacidad.py   (en la carpeta muestreo, con el entorno activado)"""
import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

rng = np.random.default_rng(2026)
LIE, LSE, OBJETIVO = 495.0, 505.0, 500.0
D2 = 2.326                                      # media del rango de 5 normales estándar

# 100 llenados: 20 subgrupos de 5 botellas, con la llenadora descentrada 1 ml (media 501) y sigma = 1,5
llenados = rng.normal(501.0, 1.5, (20, 5))
np.savetxt("llenados.csv", llenados, delimiter=",", fmt="%.3f")   # para el guion de R

def capacidad(x, lie=LIE, lse=LSE, nivel=0.95):
    """Cp y Cpk con la sigma de dentro de los subgrupos (R barra sobre d2) e intervalos como los de qcc."""
    n = x.size
    media = x.mean()
    sigma = np.ptp(x, axis=1).mean() / D2
    cp = (lse - lie) / (6 * sigma)
    cpk = min(lse - media, media - lie) / (3 * sigma)
    z = stats.norm.ppf(0.5 + nivel / 2)
    ic_cp = (cp * np.sqrt(stats.chi2.ppf(0.5 - nivel / 2, n - 1) / (n - 1)),
             cp * np.sqrt(stats.chi2.ppf(0.5 + nivel / 2, n - 1) / (n - 1)))
    err = np.sqrt(1 / (9 * n * cpk**2) + 1 / (2 * (n - 1)))
    ic_cpk = (cpk * (1 - z * err), cpk * (1 + z * err))
    fuera = stats.norm.cdf(lie, media, sigma) + stats.norm.sf(lse, media, sigma)
    return media, sigma, cp, cpk, ic_cp, ic_cpk, fuera

def mostrar(titulo, x):
    media, sigma, cp, cpk, ic_cp, ic_cpk, fuera = capacidad(x)
    print(f"{titulo}")
    print(f"  media {media:.3f}   sigma (R/d2) {sigma:.3f}   desviación de los 100 datos {x.std(ddof=1):.3f}")
    print(f"  Cp  = {cp:.4f}   IC 95 %: [{ic_cp[0]:.4f}, {ic_cp[1]:.4f}]")
    print(f"  Cpk = {cpk:.4f}   IC 95 %: [{ic_cpk[0]:.4f}, {ic_cpk[1]:.4f}]")
    print(f"  fuera de tolerancia esperado {100 * fuera:.3f} %   observado {100 * np.mean((x < LIE) | (x > LSE)):.1f} %")
    return media, sigma

m, s = mostrar("Llenadora tal como está", llenados)
mostrar("Misma llenadora, centrada en 500 (se resta lo que se descentró)", llenados - (llenados.mean() - OBJETIVO))
mostrar("Misma media, pero con la dispersión al doble", OBJETIVO + 1 + 2 * (llenados - llenados.mean()))

fig, ax = plt.subplots(figsize=(8, 3.6))
ax.hist(llenados.ravel(), bins=14, density=True, alpha=0.6, label="100 llenados")
t = np.linspace(491, 511, 400)
ax.plot(t, stats.norm.pdf(t, m, s), lw=2, label="normal ajustada")
for v in (LIE, LSE):
    ax.axvline(v, color="red", ls="--")
ax.axvline(OBJETIVO, color="gray", ls=":")
ax.set_xlabel("volumen (ml)")
ax.set_title("Llenado frente a la tolerancia 500 ± 5 ml")
ax.legend()
plt.tight_layout()
plt.savefig("capacidad.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python capacidad.py
```

3. Ahora el mismo cálculo con `qcc`. El paquete corre en R; si no lo tienes, puedes probarlo en el navegador, sin instalar nada, en [webR](https://webr.r-wasm.org/latest/) (se probó allí con `qcc` 2.7). Guarda este guion como `capacidad.R`, que lee el `llenados.csv` del paso anterior:

```
# Capacidad de la llenadora con qcc (lee los mismos 100 llenados que guardó capacidad.py)
library(qcc)
llenados <- as.matrix(read.csv("llenados.csv", header = FALSE))
q <- qcc(llenados, type = "xbar", plot = FALSE)
pc <- process.capability(q, spec.limits = c(495, 505), target = 500)
print(round(pc$indices, 4))
# la misma llenadora centrada en 500: Cp no cambia, Cpk sube hasta Cp
centrada <- llenados - (mean(llenados) - 500)
qc <- qcc(centrada, type = "xbar", plot = FALSE)
pc2 <- process.capability(qc, spec.limits = c(495, 505), target = 500)
print(round(pc2$indices, 4))
```

4. Y ejecútalo con R:

```
Rscript capacidad.R
```

**Qué observar:** con los 100 llenados, la media es $501{,}067$, la desviación de dentro de los subgrupos ($\bar R/d_2$) $1{,}414$ (la de los 100 datos juntos, $1{,}535$) y $C_p=1{,}178$ con intervalo del 95 % $[1{,}014;\ 1{,}342]$, pero $C_{pk}=0{,}927$ con $[0{,}782;\ 1{,}071]$: el intervalo ya deja ver que con 100 datos $C_{pk}$ está lejos de ser exacto. Se esperaría un $0{,}272\ \%$ fuera de tolerancia, y se observó 1 botella de cada 100 (1,0 %), pero un solo dato no desmiente a la teoría. **Al centrar la llenadora en 500, $C_p$ no cambia (1,178) y $C_{pk}$ sube hasta igualarlo (1,178, intervalo $[1{,}002;\ 1{,}355]$) y lo esperado fuera baja a 0,041 %.** Con la dispersión al doble y la misma media, $C_p=0{,}589$, $C_{pk}=0{,}471$ y 9,56 % fuera: duplicar $\sigma$ destruye la capacidad mucho más que 1 ml de descentrado. En R, `qcc` da $C_{pk}=0{,}9267$ y $C_{pm}=0{,}9405$ (se corrió en webR con `qcc` 2.7); en Python, $C_{pk}=0{,}9268$: la diferencia de la cuarta cifra viene de que el guion de Python usa $d_2=2{,}326$ redondeado y `qcc` el valor sin redondear. Si `plt.show()` abre una ventana, ciérrala: `capacidad.png` ya quedó guardado.

> **En la práctica.** **Dónde vive el análisis de capacidad.** Los índices $C_p$ y $C_{pk}$ aparecen en las órdenes de compra de la industria automotriz y de dispositivos médicos, que piden valores mínimos al proveedor. Los programas de control de calidad (Minitab, Statgraphics) los calculan junto a la normalidad y el gráfico de control; en R, `qcc::process.capability` y `qicharts2`; en Python, `scipy.stats`. Y el análisis del costo de la mala calidad (el 97 % de lo que se gasta «hoy» en la embotelladora ficticia son fallas) es el argumento con el que las áreas de calidad piden presupuesto de prevención: en vez de mostrar defectos, muestran dinero.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Una llenadora tiene media 499 ml y $\sigma=1{,}2$ ml, con la tolerancia $500\pm5$. Calcula $C_p$, $C_{pk}$ y la fracción fuera de tolerancia. ¿Cuál de los dos límites causa casi todo el problema?

**Pista.** $\Phi(-3{,}333)=4{,}29\times10^{-4}$ y $\Phi(-5)=2{,}9\times10^{-7}$.

**Solución.** $C_p=10/(6\cdot1{,}2)=1{,}389$. El límite inferior está a 4 ml de la media y el superior a 6: $C_{pk}=4/3{,}6=1{,}111$. Fuera: $\Phi\big((495-499)/1{,}2\big)+\Phi\big((499-505)/1{,}2\big)=\Phi(-3{,}333)+\Phi(-5)=4{,}29\times10^{-4}+2{,}9\times10^{-7}\approx429$ ppm. El inferior aporta casi todo: es el límite más cercano.

**Ejercicio 11.2** ★☆☆. Con $V=500\,000$ botellas al mes, una fracción defectuosa de 1 % y un detector que atrapa el 80 % de los defectuosos antes de la entrega, calcula los costos de fallas internas (5 pesos) y externas (60 pesos). ¿Qué proporción del costo de fallas es externa?

**Pista.** Defectuosas: $500\,000\cdot0{,}01=5\,000$. Las internas son el 80 % de ellas; las externas, el 20 %.

**Solución.** Internas: $5\,000\cdot0{,}8\cdot5=20\,000$. Externas: $5\,000\cdot0{,}2\cdot60=60\,000$. El total de fallas es 80 000 y la parte externa es el 75 %, aunque solo el 20 % de las fallas llegó al cliente: cada una cuesta doce veces más.

**Ejercicio 11.3** ★★☆. Demuestra que $C_{pk}=C_p(1-k)$ con $k=|\mu-m|/d$, y que por tanto $C_{pk}\le C_p$ con igualdad si y solo si el proceso está centrado. Calcula $k$ para la llenadora actual.

**Pista.** Usa $C_p=d/(3\sigma)$ y $C_{pk}=(d-|\mu-m|)/(3\sigma)$.

**Solución.** $C_{pk}=\dfrac{d-|\mu-m|}{3\sigma}=\dfrac d{3\sigma}\Big(1-\dfrac{|\mu-m|}d\Big)=C_p(1-k)$. Como $k\ge0$, $C_{pk}\le C_p$, con igualdad si y solo si $k=0$, es decir, $\mu=m$. En la llenadora, $k=1/5=0{,}2$ y $C_{pk}=1{,}111\cdot0{,}8=0{,}889$.

**Ejercicio 11.4** ★★☆. Un ensamble de tres piezas de $\pm0{,}10$ mm cada una (tomadas como $\pm3\sigma$, independientes y centradas) tiene como longitud total la suma de las tres. Calcula la tolerancia aritmética, la estadística y la fracción de ensambles fuera de la aritmética.

**Pista.** $\sigma$ de cada pieza: $0{,}10/3$. La de la suma es $\sqrt3$ veces esa.

**Solución.** Aritmética: $\pm0{,}30$. Estadística: $\sigma=0{,}0333\sqrt3=0{,}0577$ y $3\sigma=\pm0{,}173$. La fracción fuera de $\pm0{,}30$ (5,2 desviaciones) es $2\Phi(-5{,}196)=2{,}0\times10^{-7}$: 0,2 ppm, prácticamente ningún ensamble. La estadística es el 58 % de la aritmética.

**Ejercicio 11.5** ★★☆. ¿Qué desviación $\sigma$ necesita la llenadora, centrada en 500, para tener $C_p=4/3$? ¿Cuántas botellas por millón salen fuera? ¿Y qué desviación necesita si en cambio se queda en 501 y se exige $C_{pk}=4/3$?

**Pista.** $C_{pk}=(505-501)/(3\sigma)$.

**Solución.** Centrada: $\sigma=10/(6\cdot4/3)=1{,}25$, y la fracción fuera es $2\Phi(-4)=63{,}3$ ppm. Con la media en 501, $C_{pk}=4/(3\sigma)=4/3$ da $\sigma=1{,}0$: hace falta reducir la dispersión de 1,5 a 1,0, en lugar de a 1,25. Descentrar 1 ml cuesta 0,25 ml de dispersión.

**Ejercicio 11.6** ★★☆. Calcula el $C_{pm}$ de la llenadora con media 501 y $\sigma=1{,}5$ para el objetivo 500, y el de una llenadora centrada con $\sigma=1{,}8$. ¿Cuál es «mejor» según $C_{pk}$ y cuál según $C_{pm}$?

**Pista.** $C_{pm}=\dfrac{10}{6\sqrt{\sigma^2+(\mu-T)^2}}$ y $C_{pk}=\dfrac{d-|\mu-m|}{3\sigma}$.

**Solución.** Descentrada: $C_{pm}=10/(6\sqrt{2{,}25+1})=0{,}9245$ y $C_{pk}=0{,}889$. Centrada con $\sigma=1{,}8$: $C_{pm}=C_{pk}=10/(6\cdot1{,}8)=0{,}926$. Según $C_{pk}$ la segunda es mejor (0,926 contra 0,889); según $C_{pm}$ quedan casi empatadas (0,926 contra 0,925). Ninguno de los dos índices ordena los procesos igual que el otro: $C_{pm}$ penaliza más el descentrado respecto del objetivo.

**Ejercicio 11.7** ★★★. Demuestra que la varianza de la diferencia $G=T-C$ de dos piezas con desviaciones $\sigma$ iguales y correlación $\rho$ es $2\sigma^2(1-\rho)$ y que la de la suma es $2\sigma^2(1+\rho)$. Con $\sigma=0{,}0333$ y $\rho=0{,}5$, calcula las dos desviaciones y la tolerancia estadística de la diferencia ($\pm3\sigma_G$). ¿Qué pasa con $\rho=1$?

**Pista.** $\operatorname{Var}(aX+bY)=a^2\sigma_X^2+b^2\sigma_Y^2+2ab\operatorname{Cov}(X,Y)$, con $\operatorname{Cov}=\rho\sigma_X\sigma_Y$.

**Solución.** Con $a=1$, $b=-1$: $\operatorname{Var}(T-C)=\sigma^2+\sigma^2-2\rho\sigma^2=2\sigma^2(1-\rho)$; con $b=+1$, $2\sigma^2(1+\rho)$. Con $\sigma=0{,}0333$ y $\rho=0{,}5$: la diferencia tiene $\sigma_G=\sigma=0{,}0333$ (tolerancia $\pm0{,}100$) y la suma $\sqrt3\sigma=0{,}0577$ ($\pm0{,}173$). Con $\rho=1$ las dos piezas varían a la vez: la diferencia es constante ($\sigma_G=0$, la tolerancia desaparece) y la suma tiene $2\sigma=0{,}0667$ ($\pm0{,}20$, igual que el peor caso). Piezas fabricadas en la misma máquina y del mismo lote se parecen entre sí y su diferencia varía menos.

**Ejercicio 11.8** ★★★. Demuestra que si la pérdida es $L(x)=k(x-T)^2$, la pérdida esperada de un proceso con media $\mu$ y varianza $\sigma^2$ es $k\big(\sigma^2+(\mu-T)^2\big)$ y relaciónala con $C_{pm}$. Si $k=40$ pesos por $\text{ml}^2$ y la llenadora actual produce 500 000 botellas al mes, ¿cuánto vale la pérdida mensual con media 501 y $\sigma=1{,}5$, y cuánto si se centra?

**Pista.** $E[(X-T)^2]=\operatorname{Var}(X)+(E(X)-T)^2$.

**Solución.** Sumar y restar $\mu$: $E[(X-T)^2]=E[(X-\mu)^2]+2(\mu-T)E(X-\mu)+(\mu-T)^2=\sigma^2+(\mu-T)^2$. El denominador de $C_{pm}$ es $6\sqrt{\sigma^2+(\mu-T)^2}=6\sqrt{E[(X-T)^2]}$: $C_{pm}$ es inversamente proporcional a la raíz de la pérdida esperada, y por eso la pérdida de Taguchi y $C_{pm}$ ordenan los procesos igual. Con media 501, la pérdida por botella es $40\cdot3{,}25=130$ pesos y la mensual $65\times10^6$; centrada, $40\cdot2{,}25=90$ pesos y $45\times10^6$: centrar ahorra el 31 %. (Los números de pérdida son ilustrativos: depende de un $k$ inventado.)

## Con la IA

### Prompt para la IA: Revisa mi análisis de capacidad

```
Te voy a pasar los datos de una línea de producción, la tolerancia y el cálculo de Cp y Cpk que hice. Revisa, en orden: si primero comprobé que el proceso está estable (con un gráfico de control) antes de calcular la capacidad, si la desviación que usé es la de dentro de los subgrupos o la de todos los datos, si supuse normalidad sin mirarla, si descentrar o dispersar es lo que más me cuesta y si calculé un intervalo de confianza del índice. Dime qué conclusión no puedo sostener con mis datos.
```

## La idea clave

Un proceso nunca repite un valor, y lo que se pregunta es de qué tipo es su variación: las causas comunes son del sistema y solo se reducen cambiándolo; las asignables tienen origen y se eliminan buscándolo. Cuando el proceso es estable y normal, $C_p=(\mathrm{LSE}-\mathrm{LIE})/6\sigma$ compara el ancho de la tolerancia con la dispersión y $C_{pk}=C_p(1-k)$ también la centra, y la fracción fuera queda entre $\Phi(-3C_{pk})$ y $2\Phi(-3C_{pk})$. Las desviaciones de piezas independientes no se suman, se suman las varianzas, y por eso la tolerancia estadística de un ensamble crece como $\sqrt n$ y no como $n$. La calidad de conformidad se mide con estos índices; la mayor parte de lo que cuesta la calidad está en las fallas, y reducirla es cuestión de prevención. **La variación no se elimina: se separa la común, que es del sistema, de la asignable, que tiene una causa que se puede quitar.**

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre una causa común y una asignable, y quién actúa sobre cada una?**
  Respuesta: La común es pequeña, constante y del sistema, y solo la reduce quien puede cambiar el sistema (la gerencia); la asignable es grande, intermitente y con origen identificable, y la busca y elimina quien está cerca del proceso.
- **¿Por qué descentrar no cambia $C_p$ y sí $C_{pk}$?**
  Respuesta: Porque $C_p$ solo compara el ancho de la tolerancia con $6\sigma$ y no contiene la media, mientras que $C_{pk}$ mide la distancia de la media al límite más cercano.
- **¿Cuántas botellas por millón salen fuera con $C_{pk}=1$ y el proceso centrado?**
  Respuesta: 2 700, que es $2\Phi(-3)$.
- **¿Por qué la tolerancia estadística de una suma es menor que la aritmética?**
  Respuesta: Porque las varianzas se suman, no las desviaciones, y es muy improbable que todas las piezas salgan en su extremo y del lado peor a la vez; exige piezas independientes y casi centradas.
- **¿En qué se diferencia la calidad de diseño de la de conformidad?**
  Respuesta: La de diseño es el nivel que se decidió ofrecer, o si la especificación recoge lo que necesita el cliente; la de conformidad es qué tanto del producto cumple esa especificación.
- **¿Por qué un gasto bajo en prevención sale caro?**
  Respuesta: Porque la fracción defectuosa y las fallas externas (las más costosas) siguen altas: en el modelo de la embotelladora, con el gasto de hoy el 97 % del costo son fallas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre $C_p$, $C_{pk}$ y los índices de desempeño $P_p$ y $P_{pk}$ que usa la industria automotriz, y qué desviación estándar usa cada uno?
   Pista: busca «Cpk vs Ppk short-term long-term sigma».
2. ¿Cómo se calculan los índices de capacidad cuando los datos no son normales (por ejemplo, de un proceso asimétrico)?
   Pista: busca «non-normal process capability percentile method Clements».
3. ¿Qué es el diagrama de Pareto de costos de calidad y qué porcentaje de las ventas suelen representar los costos de no calidad en la industria?
   Pista: busca «cost of poor quality percent of sales Juran».
4. ¿Qué proponía Deming en sus 14 puntos sobre la inspección masiva y la prevención?
   Pista: busca «Deming 14 points cease dependence on mass inspection».

## Para saber más

### Para saber más

- [Process capability index](https://en.wikipedia.org/wiki/Process_capability_index) · definiciones de C_p, C_{pk}, C_{pm} y sus límites, en inglés
- [Statistical process control](https://en.wikipedia.org/wiki/Statistical_process_control) · el método completo y su historia, en inglés
- [Cost of poor quality](https://en.wikipedia.org/wiki/Cost_of_poor_quality) · la clasificación de costos de calidad, en inglés
- [Tolerance analysis](https://en.wikipedia.org/wiki/Tolerance_analysis) · peor caso y método estadístico, en inglés
- [Six Sigma](https://en.wikipedia.org/wiki/Six_Sigma) · el origen de los 3,4 ppm y la metodología, en inglés
- [Walter A. Shewhart](https://en.wikipedia.org/wiki/Walter_A._Shewhart) · el origen de las causas comunes y asignables, en inglés
- [qcc: a quick tour](https://cran.r-project.org/web/packages/qcc/vignettes/qcc_a_quick_tour.html) · el paquete de R de la práctica, con ejemplos, en inglés
