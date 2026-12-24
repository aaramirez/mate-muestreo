# Muestreo y control de calidad

> Cómo se elige una muestra de una población finita y cómo se vigila un proceso: muestreo aleatorio simple, estratificado, sistemático, por conglomerados, en etapas y doble, estimadores de razón y regresión, marcos imperfectos, respuesta aleatorizada, captura-recaptura, gráficos de control y planes de muestreo de aceptación.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-muestreo/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Las bases del muestreo

La población finita, el azar que pone el estadístico y los diseños que usan información de toda la población.

### 01. Elementos de muestreo

Población, marco, diseño muestral y error de muestreo: el vocabulario y el enfoque basado en el diseño.

- Población y muestra: ventajas y desventajas de muestrear frente a censar
- Tipos y clases de muestreo: probabilístico y no probabilístico
- Marcos muestrales: problemas y soluciones
- Etapas de una investigación por muestreo
- El azar está en la selección, no en la población: el enfoque basado en el diseño
- Probabilidades de inclusión y el estimador de Horvitz-Thompson
- Estimadores y el error de muestreo

**Laboratorios**

- El mapa de la ciudad: elige tú cien hogares «representativos» y compara su ingreso medio con el de cien hogares sorteados, muestra tras muestra
- Mueve las probabilidades de inclusión de cada hogar y mira cómo Horvitz-Thompson sigue siendo insesgado
- Horvitz-Thompson paso a paso: en una población de seis hogares, enumera todas las muestras posibles con su probabilidad y su estimación, y comprueba que el promedio ponderado es el total
- Diseño contra población: fija la ciudad y repite el sorteo, luego fija el sorteo y cambia la ciudad, y mira cuál de las dos variaciones es el error de muestreo

**Prácticas**

- Construye en Python una población finita de 10 000 hogares, enumera por simulación muchas muestras y calcula el estimador de Horvitz-Thompson con probabilidades desiguales. Qué observar: que el promedio de las estimaciones coincide con el total real

**La idea clave:** En el muestreo de poblaciones finitas el azar lo pone quien elige la muestra, y por eso se puede medir el error.

### 02. Muestreo aleatorio simple

Todas las muestras de tamaño n igual de probables: estimadores de total, media y proporción, su varianza y el tamaño de muestra.

- Definición y selección en la práctica
- Parámetros a investigar: total, promedio y proporción
- Estimadores puntuales y su varianza sin reemplazo, demostrada
- El factor de corrección por población finita
- Intervalos de confianza y precisión de los estimadores
- Cálculo del tamaño de muestra
- Subpoblaciones: estimar dentro de un grupo que no se conoce de antemano

**Laboratorios**

- Mueve n desde 1 hasta N y mira cómo la varianza del promedio cae hasta cero con el factor de corrección
- La calculadora del tamaño de muestra: mueve el margen de error, la confianza y la proporción esperada
- Con reemplazo o sin él: saca muestras de una población de 20 hogares y mira lado a lado la distribución del promedio en los dos casos
- Olvidar el factor de corrección: con N = 200, mueve n y mira cuándo el intervalo sin corrección se vuelve demasiado ancho y su cobertura pasa del 99 %
- Subpoblaciones: estima el ingreso de los hogares con internet sin saber cuántos hay y mira cómo el tamaño aleatorio del grupo agranda la varianza

**Prácticas**

- Con el paquete `survey` de R, declara un diseño aleatorio simple con `svydesign(fpc = ...)` y estima la media y la proporción con `svymean`. Qué observar: que los errores estándar coinciden con las fórmulas del capítulo y bajan al declarar la población finita

**La idea clave:** Sin reemplazo, la varianza se multiplica por 1 − n/N: muestrear casi toda la población casi no deja error.

### 03. Muestreo estratificado y técnicas de estratificación

Dividir la población en grupos homogéneos y muestrear dentro de cada uno, y cómo trazar los estratos.

- Descripción y parámetros a investigar
- Estimadores y su varianza
- Asignación proporcional, de Neyman y óptima con costos, demostrada con Cauchy-Schwarz
- Cálculo del tamaño de muestra
- Cuándo estratificar no ayuda
- Técnicas de estratificación: la regla de la raíz acumulada de Dalenius-Hodges
- Posestratificación

**Laboratorios**

- Divide la ciudad en estratos arrastrando fronteras y mira cómo cambia la varianza del ingreso medio
- Proporcional contra Neyman: mueve la variabilidad de cada estrato y mira cuántos hogares asigna cada regla
- Asignación óptima con costos: mueve el costo por entrevista en cada estrato y mira cómo se reparte la muestra según N_h S_h / √c_h
- Dalenius-Hodges paso a paso: acumula la raíz de las frecuencias del ingreso y mira dónde caen los cortes de los estratos
- Cuándo estratificar no ayuda: haz que todos los estratos tengan la misma media y mira la varianza igualarse a la del aleatorio simple

**Prácticas**

- Con `sampling::strata` en R o con `pandas.groupby().sample` en Python, saca muestras estratificadas con asignación proporcional y de Neyman y compara su varianza por simulación. Qué observar: que Neyman gana cuando las desviaciones de los estratos son muy distintas

**La idea clave:** Estratificar quita del error la variación entre estratos: cuanto más homogéneo cada estrato, más precisión.

### 04. Estimadores indirectos: razón y regresión

Usar una variable auxiliar conocida para toda la población, como el número de personas por hogar, para estimar mejor.

- Estimadores directos e indirectos
- El estimador de razón en el muestreo aleatorio simple: sesgo y varianza aproximada
- Cuándo la razón le gana a la media simple
- El estimador de regresión lineal en el muestreo aleatorio simple
- Razón y regresión en el muestreo estratificado: separados y combinados
- Ventajas y desventajas de cada estimador indirecto

**Laboratorios**

- Mueve la correlación entre gasto e ingreso y mira cuándo el estimador de razón supera a la media simple
- Separado contra combinado: cambia el tamaño de muestra por estrato y mira cuál acumula más sesgo
- Razón contra regresión: aleja del origen la recta de gasto contra ingreso y mira cuál de los dos estimadores sigue siendo bueno
- El sesgo de la razón: simula con semilla fija muestras pequeñas y mira cómo el sesgo del estimador de razón baja como 1/n mientras el error estándar baja como 1/√n

**Prácticas**

- Simula en NumPy una población con una variable auxiliar conocida y compara media simple, razón y regresión en 5 000 muestras. Qué observar: el pequeño sesgo de la razón y cuánto baja su error cuadrático medio cuando la correlación es alta

**La idea clave:** Si se conoce una variable auxiliar en toda la población, se corrige la estimación por lo que la muestra se desvió en ella.

## Parte 2 · Muestrear por grupos

Diseños que eligen unidades en bloque o en etapas porque es más barato, y lo que eso cuesta en precisión.

### 05. Muestreo sistemático

Un arranque al azar y luego uno de cada k: simple de aplicar y peligroso ante la periodicidad.

- Descripción y selección
- Total, promedio y proporción: estimadores puntuales y por intervalos
- La varianza como la de un muestreo de una sola muestra de conglomerados
- Poblaciones ordenadas, al azar y periódicas
- Maneras de estimar la varianza y cuándo usar cada una
- Tamaño de muestra y subpoblaciones

**Laboratorios**

- Una calle con casas de esquina cada diez: elige k y mira cómo el muestreo sistemático acierta o se equivoca por la periodicidad
- Ordena el marco por ingreso y mira cómo el sistemático se vuelve un estratificado implícito
- Todas las muestras sistemáticas: con N = 60 y k = 6, mira las seis muestras posibles, sus promedios y por qué la varianza es la de elegir un solo conglomerado
- Tres maneras de estimar la varianza (la del aleatorio simple, la de diferencias sucesivas y la de muestras replicadas) comparadas en poblaciones ordenada, al azar y periódica

**Prácticas**

- Simula en Python una población con tendencia y otra periódica, y compara la varianza real del sistemático con la del aleatorio simple. Qué observar: que gana con tendencia y pierde mucho cuando k coincide con el período

**La idea clave:** El muestreo sistemático es tan bueno como el orden del marco: con tendencia gana, con periodicidad pierde.

### 06. Muestreo por conglomerados monoetápico

Elegir manzanas enteras en lugar de hogares sueltos: más barato y menos preciso.

- Descripción: cuándo el marco es de grupos y no de personas
- Conglomerados de igual tamaño: estimadores de total, promedio y proporción y su precisión
- La correlación intraclase y el efecto de diseño
- Conglomerados de tamaños diferentes: estimadores insesgados y de razón
- Selección con probabilidad proporcional al tamaño
- Cálculo del tamaño de muestra

**Laboratorios**

- Mueve la correlación intraclase de las manzanas y mira cómo crece el efecto de diseño frente a un aleatorio simple del mismo tamaño
- Manzanas de tamaños muy distintos: compara la selección con probabilidad igual y proporcional al tamaño
- Manzanas de tamaños muy distintos: mueve la variabilidad de los tamaños y mira cuál tiene menor varianza, el estimador insesgado o el de razón
- La calculadora del número de manzanas: mueve el margen, la correlación intraclase y el tamaño de manzana y mira la cuenta paso a paso con el efecto de diseño

**Prácticas**

- Declara en `survey` un diseño por conglomerados con `svydesign(ids = ~manzana)` y pide `deff = TRUE` en `svymean`. Qué observar: que el efecto de diseño es casi 1 + (m − 1)ρ

**La idea clave:** Los conglomerados ahorran costos pero cuestan precisión en la medida en que sus miembros se parecen entre sí.

### 07. Submuestreo en dos y más etapas

Elegir manzanas y, dentro de cada una, algunos hogares: la varianza tiene una parte por etapa.

- Descripción: comparación con el monoetápico
- Unidades primarias de igual tamaño: estimadores y su varianza en dos componentes
- Unidades de tamaños diferentes: estimadores insesgados, de razón y con probabilidad proporcional al tamaño
- Muestras autoponderadas
- Asignación óptima entre etapas con una función de costo
- Ventajas y desventajas de una, dos o tres etapas

**Laboratorios**

- Reparte un presupuesto fijo entre manzanas y hogares por manzana y mira dónde está la varianza mínima
- La varianza en dos pisos: mira cuánto aporta cada etapa al cambiar la correlación intraclase
- Una muestra autoponderada: elige manzanas con probabilidad proporcional al tamaño y un número fijo de hogares por manzana, y mira que todos los hogares terminan con el mismo peso
- Una, dos o tres etapas sobre el mismo mapa: sortea con cada diseño y mira lado a lado el costo de recorrido y la varianza

**Prácticas**

- Con `sampling::mstage` en R, saca una muestra bietápica y estima el total con `survey`. Qué observar: que el error estándar depende casi solo de la variación entre unidades primarias

**La idea clave:** En un diseño en etapas, la varianza se descompone por etapa y la primera suele dominar.

### 08. Muestreo doble

Una muestra grande y barata para medir la variable auxiliar y otra pequeña y cara para medir la de interés.

- Descripción: cuando no se dispone de información previa
- Muestreo doble para estratificar
- Muestreo doble para estimadores de razón y de regresión
- Total, promedio y proporción: estimadores puntuales y por intervalos
- Tamaño de las dos fases con costos
- Subpoblaciones

**Laboratorios**

- Reparte el presupuesto entre la primera y la segunda fase y mira la varianza del estimador de razón
- Mueve el costo relativo de las dos mediciones y mira cuándo el muestreo doble deja de convenir
- Muestreo doble para estratificar: clasifica los hogares por tipo de vivienda en la primera fase y mira, paso a paso, cómo esa clasificación estratifica la segunda
- Con el mismo costo: simula con semilla fija y compara la varianza del estimador de regresión en muestreo doble con la de un aleatorio simple

**Prácticas**

- Simula en NumPy un muestreo doble para regresión y compáralo con un aleatorio simple del mismo costo total. Qué observar: que gana solo si la correlación es alta y la medición auxiliar es mucho más barata

**La idea clave:** Si medir la variable auxiliar es barato, conviene medirla en muchos y la cara en pocos.

## Parte 3 · Cuando la realidad complica

Marcos que fallan, preguntas que la gente no quiere contestar, poblaciones que no se pueden listar y errores que no vienen del azar.

### 09. Marcos imperfectos y errores ajenos al muestreo

Cobertura, duplicados, no respuesta y medición: errores que no bajan con más muestra.

- Problemas del marco: falta de cobertura, duplicados, unidades ajenas y agrupamientos
- Estimación con marcos imperfectos y con marcos múltiples
- La no respuesta: total y parcial
- Ajustes por no respuesta: reponderar e imputar
- Errores de medición y del entrevistador
- El error total: sesgo más varianza

**Laboratorios**

- La no respuesta selectiva: haz que los hogares de mayor ingreso respondan menos y mira cómo el sesgo no baja al aumentar n
- Un marco con 10 % de viviendas nuevas faltantes: mira el sesgo del ingreso medio y cómo lo corrige un marco adicional
- Imputar el ingreso: elige imputación por la media, por clases o por un donante y mira cómo cambian la media, la varianza y el histograma del ingreso
- El efecto del entrevistador: mueve su sesgo y el número de entrevistas por entrevistador y mira cómo crece la varianza del promedio

**Prácticas**

- Con `survey::calibrate` o `postStratify`, reajusta los pesos de una muestra con no respuesta a totales conocidos por barrio. Qué observar: cuánto se reduce el sesgo y cuánto crece la varianza

**La idea clave:** El error ajeno al muestreo no baja con el tamaño de la muestra: se previene en el diseño o se corrige con un modelo.

### 10. Métodos de respuesta aleatorizada y de captura, marca y recaptura

Preguntar lo comprometedor sin saber quién responde qué, y contar una población que no se puede listar.

- Preguntas sensibles y el sesgo de respuesta
- El modelo de Warner: el azar protege al entrevistado
- El modelo de pregunta no relacionada y el costo en varianza
- Poblaciones móviles o escondidas
- Captura, marca y recaptura: el estimador de Lincoln-Petersen
- La corrección de Chapman y su varianza
- Supuestos y cuándo fallan

**Laboratorios**

- Responde tú con una moneda: mueve la probabilidad de la pregunta directa y mira la varianza del estimador de la proporción sensible
- Un lago con peces: marca, suelta y recaptura, y mira cómo se distribuye el estimador de Lincoln-Petersen y el de Chapman
- Warner contra la pregunta no relacionada: con la misma protección para el entrevistado, compara lado a lado la varianza de los dos modelos
- Rompe un supuesto de la recaptura: haz que los peces marcados sean más fáciles de pescar y mira el sesgo de Lincoln-Petersen

**Prácticas**

- Simula en Python el modelo de Warner con p de 0,6 a 0,9 y compara la varianza simulada con la fórmula. Qué observar: que la varianza explota cuando p se acerca a 0,5

**La idea clave:** Agregar azar a propósito protege la privacidad y se paga con varianza, que se puede calcular.

## Parte 4 · Control estadístico de calidad

Vigilar un proceso con muestras pequeñas y decidir sobre lotes con planes de aceptación.

### 11. Calidad, variación y costos de calidad

Por qué ninguna botella sale igual, qué es calidad y cuánto cuesta no tenerla.

- Orden y desarrollo: intercambiabilidad, diseño, normas y tolerancias
- La variación en un proceso: causas comunes y causas asignables
- Tolerancia estadística y capacidad del proceso: Cp y Cpk
- Calidad de diseño y calidad de producto
- Costos de calidad: de prevención, de evaluación y de fallas
- El control estadístico de calidad: objeto, instrumentos y secuencia

**Laboratorios**

- La llenadora: mueve la media y la desviación del llenado frente a los límites de 500 ± 5 ml y mira la fracción fuera de tolerancia y el Cpk
- Reparte un presupuesto entre prevención, evaluación y fallas y mira el costo total de la calidad
- Causas comunes o asignables: el laboratorio genera la producción de una semana; predice qué tramos tienen una causa asignable y compruébalo
- Tolerancias que se suman: ensambla botella y tapa con su propia variación y mira la tolerancia estadística del conjunto frente a la suma aritmética de las tolerancias

**Prácticas**

- Con `qcc::process.capability` en R o con NumPy y SciPy, calcula Cp y Cpk de una muestra simulada de llenados. Qué observar: que Cp no cambia al descentrar el proceso y Cpk sí

**La idea clave:** La variación no se elimina: se separa la común, que es del sistema, de la asignable, que tiene una causa que se puede quitar.

### 12. Teoría del gráfico de control

Muestras pequeñas a intervalos regulares para saber si el proceso sigue bajo control estadístico.

- La idea de Shewhart: un contraste de hipótesis repetido en el tiempo
- Determinación de los límites de control: tres sigmas
- Gráficos para la centralización y para la dispersión: X̄ y R, X̄ y S
- Gráficos por atributos: p, np, c y u
- Fase I y fase II: fijar los límites y vigilar
- Longitud media de corrida y reglas de sensibilización
- CUSUM y EWMA para cambios pequeños

**Laboratorios**

- La línea de llenado en vivo: introduce un desajuste de la máquina y mira cuántas muestras tarda el gráfico X̄ en avisar
- Mueve el ancho de los límites y mira la longitud media de corrida con el proceso en control y fuera de control
- Shewhart, CUSUM y EWMA lado a lado: introduce un corrimiento de media sigma y mira cuál avisa primero
- Fase I paso a paso: con 25 muestras iniciales que incluyen dos fuera de control, quítalas, recalcula los límites y mira cómo cambian
- El gráfico p con tamaño de muestra variable: mira cómo los límites se ensanchan y se angostan muestra a muestra

**Prácticas**

- Con `qcc` en R, arma gráficos X̄-R y EWMA sobre una serie simulada con un corrimiento de media de 0,5σ a mitad del período. Qué observar: que EWMA lo detecta mucho antes que el X̄ de Shewhart

**La idea clave:** Un gráfico de control es una prueba de hipótesis que se repite: los límites fijan la tasa de falsas alarmas.

### 13. Muestreo de aceptación por atributos

Decidir si se acepta un lote de tapas contando las defectuosas de una muestra, con planes simples, dobles y secuenciales.

- Ventajas, desventajas y campos de aplicación; el problema de los litigios
- La curva característica de operación: riesgo del productor y del consumidor
- Plan simple: procedimiento general, NCA y calidad límite
- Plan doble y plan múltiple
- El plan secuencial: la prueba de razón de probabilidades de Wald
- Sistemas de tablas: Dodge-Romig y la norma ABC-STD-105 (hoy ISO 2859)
- Inspección rectificadora: calidad media de salida y su límite

**Laboratorios**

- Mueve n y el número de aceptación c y mira cómo cambia la curva característica y los dos riesgos
- El plan secuencial en vivo: inspecciona tapas una a una y mira cuándo cruza la frontera de aceptar o rechazar
- Inspección rectificadora: mueve la fracción defectuosa del proveedor y mira la curva de calidad media de salida y su máximo
- Plan doble contra simple con la misma curva característica: mira el número medio de tapas inspeccionadas por cada uno según la calidad del lote

**Prácticas**

- Con `AcceptanceSampling` en R, o con `scipy.stats.binom` y `hypergeom`, dibuja la curva característica de un plan simple y de uno doble con riesgos parecidos. Qué observar: que el doble inspecciona en promedio menos tapas

**La idea clave:** Un plan de aceptación es una prueba de hipótesis sobre el lote, y su curva característica dice cuánto protege a cada parte.

### 14. Muestreo de aceptación por variables y para producción continua

Usar la medición y no solo el sí o no, y vigilar una producción que no viene en lotes.

- Por qué medir ahorra muestra frente a contar defectuosas
- Procedimiento general con desviación conocida y desconocida
- El procedimiento de Bowker y Goode
- Sistemas de tablas: MIL-STD-414 (hoy ANSI/ASQ Z1.9 e ISO 3951)
- Producción continua: la dificultad de formar lotes
- Planes de muestreo continuo de Dodge (CSP-1) para inspección por atributos

**Laboratorios**

- Atributos contra variables: con la misma protección, mira cuántas botellas pide cada plan
- El plan CSP-1: mueve la frecuencia de inspección y el número de unidades sin defecto y mira la calidad media de salida
- Desviación conocida o desconocida: con la misma protección, compara cuántas botellas pide cada procedimiento
- Cuando la normalidad falla: dale colas pesadas al volumen de llenado y mira cómo el plan por variables estima mal la fracción fuera de tolerancia

**Prácticas**

- Simula en Python un plan por variables con k fijo sobre lotes normales y compara su curva característica con la de un plan por atributos de igual n. Qué observar: que la de variables es más empinada si la normalidad se cumple, y se equivoca si no

**La idea clave:** Medir en lugar de contar da más información por unidad, a cambio de suponer la forma de la distribución.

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

---

# Muestreo estratificado y técnicas de estratificación

*Con 400 hogares sorteados al azar entre los 9 838 de Valle Claro, el ingreso medio se estima con un error estándar (*standard error*, la desviación típica de la estimación) de 44,17 pesos. Con los mismos 400 hogares, pero repartidos de antemano entre los cuatro barrios en proporción a su tamaño, el error baja a 39,71; si además se mandan más entrevistas a los barrios más variables, a 38,38. Y si los estratos se trazan con el propio ingreso, con la regla de Dalenius y Hodges, el error cae a 13,60: la muestra sigue siendo de 400 hogares y el cuestionario no cambió. Este capítulo demuestra por qué dividir la población en grupos homogéneos quita del error la variación entre grupos, cómo se reparte la muestra entre ellos (proporcional, de Neyman y óptima con costos, esta última con Cauchy-Schwarz), cuándo estratificar no sirve de nada y cómo se trazan los estratos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html) toda muestra de $n$ hogares era igual de probable, y eso tiene un defecto que se nota en cuanto la ciudad no es homogénea: por mala suerte, la muestra puede traer demasiados hogares del Sur y muy pocos de La Loma, y el ingreso medio saldrá bajo. El remedio es dejar de sortear a ciegas. Si el registro del censo ya dice el barrio de cada hogar, se puede fijar de antemano cuántos hogares se entrevistan en cada barrio y dejar que el azar elija solo **quiénes**. De la variación del ingreso, la parte que separa unos barrios de otros desaparece del error, porque la muestra la reproduce por construcción. Del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html) se usa el vocabulario de diseño y del [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html), el muestreo aleatorio simple (MAS, *simple random sampling*) dentro de cada grupo con su varianza y su tamaño de muestra.

**Observación 3.1** (La encuesta de Valle Claro). La oficina de estadística de Valle Claro, una ciudad ficticia, mide el ingreso mensual, el gasto y el acceso a internet de los hogares. El marco es el registro de hogares del último censo, que da para los $N=9\,838$ hogares su barrio, su manzana y el número de personas. Hay cuatro barrios, con estos tamaños y estas medias de ingreso (en pesos): La Loma 1 487 hogares (media 2 142,89), Norte 2 867 (1 508,75), Centro 1 543 (1 891,80) y Sur 3 941 (1 082,24). Los barrios son los **estratos** de este capítulo. Todo es ficticio, como se dijo en el cap. 1; las cifras salen de la misma población que usan los laboratorios.

*Diagrama: **Los cuatro barrios como estratos.** El mapa de 20 columnas por 10 filas de manzanas de Valle Claro, con los barrios como franjas verticales (La Loma, columnas 0 a 2; Norte, 3 a 8; Centro, 9 a 11; Sur, 12 a 19), y la tabla de cada estrato con su número de hogares $N_h$, su ingreso medio y su desviación $S_h$ (de 572,59 en el Sur a 1 122,59 en La Loma).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-1))

## Descripción y parámetros a investigar

> **Imagínalo así.** Para saber qué piensa un colegio con tres grados, no se sortean estudiantes de todo el colegio y se espera que salgan de los tres: se sortean veinte de cada grado. Cada grado queda representado por construcción, y lo que el azar decide es quién, dentro del grado.

Se parte la población $U$ en $L$ subpoblaciones que no se solapan y cubren todo, los **estratos** (*strata*), $U_1,\dots,U_L$ con $N_1+\dots+N_L=N$. Se conocen los $N_h$ y se sabe a qué estrato pertenece cada hogar **antes** de muestrear: eso es lo que distingue un estrato de un grupo que solo se descubre al entrevistar (las subpoblaciones del [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html)). Dentro de cada estrato se saca una muestra aleatoria simple independiente de $n_h$ unidades, con $n=n_1+\dots+n_L$. Esto es el **muestreo estratificado** (*stratified sampling*). Se usa esta notación:

- $W_h=N_h/N$, el peso del estrato; $f_h=n_h/N_h$, su fracción de muestreo (*sampling fraction*, la parte del estrato que entra a la muestra).
- $\bar Y_h$ y $S_h^2=\frac1{N_h-1}\sum_{i\in U_h}(y_i-\bar Y_h)^2$, la media y la varianza del estrato; $\bar y_h$ y $s_h^2$ en la muestra.
- $c_h$, el costo de entrevistar un hogar del estrato $h$.

Los parámetros son los de siempre. El total es $Y=\sum_hN_h\bar Y_h$, la media es $\bar Y=\sum_hW_h\bar Y_h$ y la proporción es $P=\sum_hW_hP_h$: cada uno es una combinación de los parámetros de los estratos con los pesos conocidos $W_h$. Eso sugiere el estimador: estimar cada estrato y volver a combinar.

*Diagrama: **El muestreo estratificado en cinco pasos.** Del marco con el barrio de cada hogar se pasa a los estratos, a una regla que fija cuántos hogares van a cada uno, a un sorteo aleatorio simple dentro de cada estrato y a la media ponderada. A la derecha, el ejemplo con $n=400$ y asignación proporcional: 60, 117, 63 y 160 hogares, con las medias de cada barrio y la suma $\sum W_h\bar Y_h=1\,493{,}8$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-2))

## Estimadores y su varianza

> **Imagínalo así.** Cuatro cocineros preparan, cada uno, una olla de sopa para su mesa. Para saber la salinidad media de las cuatro mesas juntas se prueba una cucharada de cada olla y se promedia **con el número de comensales como peso**, no al tope: la olla de la mesa de cuarenta pesa diez veces más que la de la mesa de cuatro.

Con las muestras de cada estrato, el estimador de la media es el promedio de las medias de los estratos, ponderado por $W_h$:

$$
\bar y_{st}=\sum_{h=1}^LW_h\,\bar y_h,\qquad \hat Y_{st}=N\bar y_{st}=\sum_{h=1}^LN_h\bar y_h .\tag{3.1}
$$

Hay que distinguirlo de la media de toda la muestra, $\bar y=\frac1n\sum_hn_h\bar y_h$, que pesa cada estrato por $n_h/n$ y no por $W_h$: las dos coinciden cuando la asignación es proporcional ($n_h/n=W_h$) y solo entonces.

**Teorema 3.2** (el estimador estratificado y su varianza). El estimador $\bar y_{st}$ de [(3.1)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-est) es insesgado para $\bar Y$, y su varianza es

$$
\operatorname{Var}(\bar y_{st})=\sum_{h=1}^LW_h^2\,\frac{(1-f_h)\,S_h^2}{n_h}=\sum_{h=1}^L W_h^2\frac{S_h^2}{n_h}-\frac1N\sum_{h=1}^LW_hS_h^2 .\tag{3.2}
$$

Un estimador insesgado de ella se obtiene cambiando cada $S_h^2$ por $s_h^2$, si todos los $n_h\ge2$.

**Demostración · [Teorema 3.2](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#mue03-var-est).** Dentro del estrato $h$ la muestra es aleatoria simple de tamaño $n_h$, así que por el [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html) $E(\bar y_h)=\bar Y_h$ y $\operatorname{Var}(\bar y_h)=(1-f_h)S_h^2/n_h$, y $s_h^2$ es insesgado para $S_h^2$. Por linealidad, $E(\bar y_{st})=\sum_hW_h\bar Y_h=\bar Y$. Los sorteos de estratos distintos son independientes, y la varianza de una suma de variables independientes es la suma de las varianzas: $\operatorname{Var}(\bar y_{st})=\sum_hW_h^2\operatorname{Var}(\bar y_h)$, que es el primer miembro de [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var). Para la segunda igualdad, $W_h^2(1-f_h)S_h^2/n_h=W_h^2S_h^2/n_h-W_h^2S_h^2/N_h$ y $W_h^2/N_h=W_h/N$. La insesgadez del estimador de varianza viene de $E(s_h^2)=S_h^2$. $\blacksquare$

∎

Para el total, $\operatorname{Var}(\hat Y_{st})=N^2\operatorname{Var}(\bar y_{st})$; para una proporción, $\hat P_{st}=\sum_hW_hp_h$ con $S_h^2=\frac{N_h}{N_h-1}P_h(1-P_h)$. El intervalo de confianza se arma como en el [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html), $\bar y_{st}\pm z\sqrt{\widehat{\operatorname{Var}}}$, con la normal si hay muchos hogares por estrato y una $t$ con los grados de libertad de Satterthwaite si no (el tema está en [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/06-intervalos-de-confianza.html)).

**Con Valle Claro.** Con $n=400$ hogares y asignación proporcional ($n_h=60{,}5;\ 116{,}6;\ 62{,}7;\ 160{,}2$), [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) da una varianza de $1\,576{,}7$ y un error estándar de **39,71** pesos para el ingreso medio, contra **44,17** del aleatorio simple del mismo tamaño: un efecto de diseño (*design effect*, deff: la varianza del diseño entre la del aleatorio simple) de $0{,}808$, o sea que la estratificación equivale a haber entrevistado $400/0{,}808\approx495$ hogares al azar. La proporción de hogares con internet casi no se beneficia: el error estándar pasa de $0{,}0241$ a $0{,}0239$. Los barrios separan el ingreso, pero casi no el acceso a internet: qué variable se estima decide cuánto ayudan los mismos estratos.

> **Laboratorio interactivo: Divide la ciudad en estratos arrastrando fronteras y mira cómo cambia la varianza del ingreso medio**
>
> El mapa de Valle Claro con sus 9 838 hogares se parte en franjas verticales de columnas de manzanas. Arrastras las fronteras (o tocas el mapa, o usas el deslizador de $K$) y, con el mismo $n$, se sortean 2 000 muestras aleatorias simples y 2 000 estratificadas con tu partición. La lectura da el error estándar exacto de [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var), el observado en las 2 000 muestras y la referencia de los cuatro barrios. ¿Se puede ganarle a los barrios con cuatro franjas? ¿Cuánto mejora pasar de uno a dos estratos (con $K=1$ queda el aleatorio simple de la lectura), y de cuatro a seis?
>
> Arrastra los triángulos de arriba (o toca el mapa) para mover las fronteras: los estratos son franjas de columnas de manzanas. Cada vez se sortean 2 000 muestras de cada diseño con el mismo n. Con «Sortear una muestra» se marcan en el mapa los hogares de una muestra estratificada y se compara su estimación con la media verdadera.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-lab-1

*Diagrama: **Cuánto ganan más estratos.** El error estándar del ingreso medio ($n=400$, Neyman) con las mejores fronteras posibles de $K$ franjas de columnas: 44,17; 39,79; 38,90; 38,38 (los barrios); 38,33 y 38,27. El primer corte, que separa el Sur, quita casi todo; los siguientes ganan cada vez menos.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-3))

## Asignación proporcional, de Neyman y óptima con costos, demostrada con Cauchy-Schwarz

> **Imagínalo así.** Con un presupuesto fijo para repartir entre las pruebas de calidad de cuatro fábricas, no se prueba lo mismo en todas. Se prueba más donde la fábrica produce más, más donde sus piezas varían más y menos donde cada prueba es muy cara. Cada una de esas razones es una regla de reparto.

La varianza [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) depende de cómo se reparte $n$ entre los estratos. Tres reglas:

- **Proporcional** (*proportional allocation*): $n_h=nW_h$. Cada estrato recibe muestra en proporción a su tamaño y la muestra reproduce la composición de la población. Es autoponderada: todo hogar tiene la misma probabilidad de inclusión $n/N$, y $\bar y_{st}=\bar y$.
- **De Neyman** (*Neyman allocation*, u óptima): $n_h\propto N_hS_h$. Más hogares donde el estrato es grande y donde varía más.
- **Óptima con costos**: $n_h\propto N_hS_h/\sqrt{c_h}$. Menos hogares donde cada entrevista es cara.

La proporcional es la que se usa sin saber nada de las $S_h$. Las otras dos piden conocer o estimar las $S_h$ (de una encuesta anterior, de un piloto o de un registro administrativo) y las $c_h$. Con la proporcional, [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) queda $\operatorname{Var}_{prop}=\frac{1-f}{n}\sum_hW_hS_h^2$, porque $f_h=f$ en todos los estratos.

La asignación óptima se demuestra con una desigualdad que ya apareció en [Simulación](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html): Cauchy-Schwarz $\big(\sum a_hb_h\big)^2\le\big(\sum a_h^2\big)\big(\sum b_h^2\big)$, con igualdad si y solo si los dos vectores son proporcionales. Se minimiza la varianza con un costo lineal $C=c_0+\sum_hc_hn_h$ fijo; con $c_h=1$ y $c_0=0$ es el caso de $n$ fijo, y con $c_h$ distintos, el de un presupuesto.

**Teorema 3.3** (asignación óptima con costo lineal y de Neyman). Entre todas las asignaciones reales $n_h>0$ con costo $\sum_hc_hn_h=C'$ fijo (con $C'=C-c_0$), la varianza [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) se minimiza con

$$
n_h=C'\,\frac{N_hS_h/\sqrt{c_h}}{\sum_kN_kS_k\sqrt{c_k}},\qquad\text{y vale}\qquad \operatorname{Var}_{\min}=\frac{\big(\sum_hW_hS_h\sqrt{c_h}\big)^2}{C'}-\frac1N\sum_hW_hS_h^2 .\tag{3.3}
$$

Con $c_h=1$ para todo $h$ (el costo es $n$) queda la **asignación de Neyman**, $n_h=n\,N_hS_h/\sum_kN_kS_k$, con $\operatorname{Var}_{Ney}=\dfrac{(\sum_hW_hS_h)^2}{n}-\dfrac1N\sum_hW_hS_h^2$.

**Demostración · [Teorema 3.3](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#mue03-neyman).** El segundo sumando de [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var), $\frac1N\sum_hW_hS_h^2$, no depende de las $n_h$; hay que minimizar $V_0=\sum_hW_h^2S_h^2/n_h$ con $\sum_hc_hn_h=C'$. Con los vectores $a_h=W_hS_h/\sqrt{n_h}$ y $b_h=\sqrt{c_hn_h}$, Cauchy-Schwarz da

$$
\Big(\sum_hW_hS_h\sqrt{c_h}\Big)^2=\Big(\sum_ha_hb_h\Big)^2\le\Big(\sum_h\frac{W_h^2S_h^2}{n_h}\Big)\Big(\sum_hc_hn_h\Big)=V_0\,C' .
$$

Entonces $V_0\ge(\sum_hW_hS_h\sqrt{c_h})^2/C'$ para **toda** asignación con ese costo, y la igualdad ocurre si y solo si $a$ y $b$ son proporcionales: $W_hS_h/\sqrt{n_h}=\kappa\sqrt{c_hn_h}$, es decir $n_h=W_hS_h/(\kappa\sqrt{c_h})$. La constante $\kappa$ sale de la restricción: $\sum c_hn_h=\kappa^{-1}\sum W_hS_h\sqrt{c_h}=C'$, y sustituyendo queda [(3.3)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-opt). Con $c_h=1$ y $C'=n$ se obtiene el caso de Neyman. $\blacksquare$

∎

La demostración trata a las $n_h$ como reales; en la práctica se redondean, y si una $n_h$ resulta mayor que $N_h$ se censa ese estrato y se reparte el resto entre los demás. El mínimo es plano: equivocarse unos hogares en el reparto cuesta poco (se ve en el laboratorio y en la figura).

*Diagrama: **Tres repartos de los 400 hogares.** Proporcional: 60,5; 116,6; 62,7 y 160,2, con error estándar 39,71. De Neyman: 86,5; 118,2; 78,4 y 116,9, con 38,38, porque La Loma es el barrio más variable ($S=1\,122{,}59$) y el Sur el menos ($S=572{,}59$). Óptima con costos de 16, 9, 9 y 4 pesos por entrevista: 59,4; 108,2; 71,8 y 160,6, con 39,65 y un costo de 3 213.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-4))

*Diagrama: **El reparto óptimo es el fondo de una curva plana.** Con solo La Loma y el Sur: a la izquierda, con 100 hogares en total, la varianza según cuántos van a La Loma (la proporcional manda 27,4 y Neyman 42,5, en el mínimo); a la derecha, con un presupuesto fijo de 1 000 pesos y costos de 16 y 4, el mínimo está en 37,3 hogares de La Loma y Neyman, que ignora los costos, queda a 1,12 veces de la varianza mínima.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-6))

**Con Valle Claro.** Con los cuatro barrios y $n=400$, la proporcional da error estándar $39{,}71$ y Neyman $38{,}38$, un efecto de diseño de $0{,}808$ y $0{,}755$ frente al aleatorio simple. Con costos por entrevista de $16$, $9$, $9$ y $4$ pesos (La Loma es el barrio caro de llegar, el Sur el barato), la asignación óptima de [(3.3)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-opt) con $n=400$ reparte $59{,}4;\ 108{,}2;\ 71{,}8$ y $160{,}6$ hogares, con error estándar $39{,}65$ y un costo de $3\,213$ pesos. Con ese **mismo** dinero, la proporcional entrevista a 399 hogares y da $39{,}77$, y la de Neyman, que ignora los costos, entrevista a solo 355 y da $40{,}85$: peor que la proporcional.

> **Laboratorio interactivo: Proporcional contra Neyman: mueve la variabilidad de cada estrato y mira cuántos hogares asigna cada regla**
>
> El laboratorio estira o encoge, dentro de cada barrio, la dispersión del ingreso (sin tocar la media del barrio), con lo que mueves cada $S_h$. Muestra, en barras, cuántos hogares asigna la proporcional y cuántos Neyman, los dos errores estándar exactos de [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) y los histogramas de 1 000 muestras de cada regla con la media verdadera marcada. ¿Qué pasa cuando las cuatro desviaciones son iguales? ¿Cuánto gana Neyman cuando La Loma es tres veces más variable?
>
> El multiplicador estira o encoge, dentro de cada barrio, la distancia de cada hogar a la media de su barrio: la media del barrio no cambia y su desviación S_h queda multiplicada. La proporcional reparte según N_h; la de Neyman, según N_hS_h. Abajo, 1 000 muestras de cada regla sobre la población así modificada.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-lab-2

> **Laboratorio interactivo: Asignación óptima con costos: mueve el costo por entrevista en cada estrato y mira cómo se reparte la muestra según $N_hS_h/\sqrt{c_h}$**
>
> Con un presupuesto $C$ fijo, las tres reglas entrevistan a tantos hogares como el dinero alcance con su reparto. Mueves el costo de cada barrio y el presupuesto, y ves las barras de $n_h$ de cada regla, los errores estándar exactos y las participaciones $N_hS_h/\sqrt{c_h}$ de [(3.3)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-opt). ¿Cuánto debe costar la entrevista en La Loma para que la óptima le asigne menos hogares que la proporcional? ¿Con qué costos iguales coincide con Neyman?
>
> Las tres reglas gastan exactamente el presupuesto C: cada una entrevista tantos hogares como el dinero alcance con su reparto. La óptima pone n_h proporcional a N_hS_h/√c_h: más hogares donde el barrio es grande y variable, menos donde la entrevista es cara.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-lab-3

## Cálculo del tamaño de muestra

> **Imagínalo así.** Para pagar un presupuesto de entrevistas hay que saber cuántas entrevistas se necesitan para una precisión dada. En el aleatorio simple hacía falta una sola desviación; aquí hay una por estrato, y la cuenta usa el promedio ponderado de todas.

Se quiere que el margen de error del intervalo del $95\,\%$ no pase de $e$, es decir $\operatorname{Var}(\bar y_{st})\le V=(e/z)^2$. Si la muestra se reparte con proporciones fijas $n_h=na_h$ ($a_h\ge0$, $\sum a_h=1$), [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) es $\frac1n\sum_hW_h^2S_h^2/a_h-\frac1N\sum_hW_hS_h^2$, y despejando $n$:

$$
n=\frac{\sum_hW_h^2S_h^2/a_h}{V+\frac1N\sum_hW_hS_h^2},\qquad
n_{prop}=\frac{\sum_hW_hS_h^2}{V+\frac1N\sum_hW_hS_h^2},\qquad
n_{Ney}=\frac{\big(\sum_hW_hS_h\big)^2}{V+\frac1N\sum_hW_hS_h^2}.\tag{3.4}
$$

La segunda sale con $a_h=W_h$ y la tercera con $a_h=W_hS_h/\sum_kW_kS_k$.

**Con Valle Claro.** Para un margen de $e=50$ pesos en el ingreso medio al $95\,\%$: el aleatorio simple pide $n_0=1\,250{,}3$ y, con la corrección por población finita, **1 110** hogares; la estratificación por barrio con asignación proporcional pide $916{,}1$ y se redondea a **917**; con la de Neyman, $858{,}5$, es decir **859**. Con la misma precisión, estratificar ahorra unas 190 entrevistas, y la asignación de Neyman, otras 58. Como las $S_h$ no se conocen, se toman de una encuesta anterior y el tamaño se revisa al ver las primeras.

## Cuándo estratificar no ayuda

> **Imagínalo así.** Separar las naranjas en cajas por el color del camión que las trajo no dice nada sobre su dulzura: las cajas salen igual de variadas por dentro que el montón entero. Los grupos solo ayudan si los miembros de un grupo se parecen entre sí más que a los de otros.

Hay que decir con precisión cuánto gana la proporcional. El resultado de fondo es una descomposición de la varianza en lo de **dentro** y lo **entre** estratos.

**Proposición 3.4** (la proporcional contra el aleatorio simple). Con $n_h=nW_h$ ($f_h=f$ en todos los estratos),

$$
\operatorname{Var}_{MAS}-\operatorname{Var}_{prop}=\frac{1-f}{n}\cdot\frac1{N-1}\Big[N\sum_hW_h(\bar Y_h-\bar Y)^2-\sum_h(1-W_h)S_h^2\Big].\tag{3.5}
$$

Es decir, la estratificación proporcional quita del aleatorio simple la variación **entre** las medias de los estratos, y solo puede perder por un término de orden $1/N$ que desaparece cuando no hay diferencia entre medias.

**Demostración · [Proposición 3.4](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#mue03-prop-simple).** Por la proporcional, $\operatorname{Var}_{prop}=\frac{1-f}n\sum_hW_hS_h^2$ y $\operatorname{Var}_{MAS}=\frac{1-f}nS^2$, así que la diferencia es $\frac{1-f}n\big(S^2-\sum_hW_hS_h^2\big)$. Falta calcular $S^2-\sum W_hS_h^2$. La suma de cuadrados total se parte, por la identidad de la suma de cuadrados dentro y entre grupos ($y_i-\bar Y=(y_i-\bar Y_h)+(\bar Y_h-\bar Y)$ y el término cruzado suma cero dentro de cada estrato), en

$$
(N-1)S^2=\sum_h(N_h-1)S_h^2+\sum_hN_h(\bar Y_h-\bar Y)^2 .
$$

Como $\sum_h(N_h-1)S_h^2=N\sum_hW_hS_h^2-\sum_hS_h^2$ y $N_h=NW_h$, resulta

$$
(N-1)\Big(S^2-\sum_hW_hS_h^2\Big)=\sum_hW_hS_h^2-\sum_hS_h^2+N\sum_hW_h(\bar Y_h-\bar Y)^2,
$$

y como $\sum_hW_hS_h^2-\sum_hS_h^2=-\sum_h(1-W_h)S_h^2$, se obtiene [(3.5)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-dif). $\blacksquare$

∎

El corchete tiene un término positivo que crece con $N$, $N\sum W_h(\bar Y_h-\bar Y)^2$, y otro que no depende de $N$ y es chico. Con Valle Claro, el primero vale $N\cdot156\,444=1{,}539\times10^9$ y el segundo, $2{,}5\times10^6$: seiscientas veces menos. Con los pesos $W_h$, la varianza por hogar se parte en $657\,424$ pesos² de dentro de los barrios y $156\,444$ entre sus medias, que suman $813\,869$ (los sumandos están redondeados); la $S^2$ exacta, con $N-1$, es $813\,628$, y los $241$ de diferencia son justo el término de orden $1/N$ de [(3.5)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-dif). La estratificación proporcional quita la parte de entre.

Y hay tres casos en que no ayuda, con el mismo origen:

1. **Los estratos no separan el valor que se mide.** Si las medias $\bar Y_h$ son todas iguales, el corchete de [(3.5)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-dif) es negativo: $\operatorname{Var}_{prop}\ge\operatorname{Var}_{MAS}$, por un término de orden $1/N$ (el ejercicio 5 lo demuestra). En la ciudad, estratificar por el número de hogar módulo 4 (el resto de dividirlo entre 4) da un efecto de diseño de $1{,}0002$. La proporción con internet, estratificada por barrio, baja el error de $0{,}0241$ a $0{,}0239$ solamente.
2. **Los estratos son demasiados para la muestra.** Con cada estrato hace falta $n_h\ge2$ para estimar $S_h^2$, y los estratos con $n_h$ pequeño dan estimadores de varianza inestables. Los rendimientos decrecen deprisa, como muestra la figura de $K$ estratos.
3. **Las $S_h$ de la asignación están mal.** Una asignación de Neyman con desviaciones equivocadas puede ser peor que la proporcional; por eso la proporcional es el valor por omisión.

*Diagrama: **La varianza por hogar, partida en lo de dentro y lo de entre.** A la izquierda, el aleatorio simple paga toda la varianza ($813\,869$ con los pesos $W_h$; la $S^2$ con $N-1$ vale $813\,628$, 241 menos, de orden $1/N$) y la estratificación proporcional solo la de dentro ($657\,424$); la parte entre estratos ($156\,444$) es lo que se quita. A la derecha, los tres errores estándar del ingreso medio con $n=400$: $44{,}17$, $39{,}71$ y $38{,}38$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-5))

*Diagrama: **El efecto de diseño según cuánto se separan las medias.** La razón $\operatorname{Var}_{prop}/\operatorname{Var}_{MAS}$ del ingreso en Valle Claro cuando la separación de las medias de los barrios se multiplica por un factor: con 0 (todas las medias iguales) vale $1{,}0004$, apenas más de 1; con 1 (la ciudad real) vale $0{,}808$; con 1,5, baja a $0{,}65$. Aparte, estratificar al azar da $1{,}0002$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-9))

> **Laboratorio interactivo: Cuándo estratificar no ayuda: haz que todos los estratos tengan la misma media y mira la varianza igualarse a la del aleatorio simple**
>
> El laboratorio resta a cada hogar lo que su barrio se aparta de la media de la ciudad, en la proporción que elijas: con 1 son los barrios reales, con 0 todos tienen la misma media y con 1,5 se separan más. También puedes estratificar por el número de hogar módulo 4 (el resto de dividirlo entre 4), que es al azar. Dibuja la varianza por hogar partida en «dentro» y «entre», el efecto de diseño exacto y los histogramas de 2 000 muestras de cada diseño. ¿Con qué separación ya no se distinguen los dos histogramas?
>
> Con «separación» = 1 los barrios tienen sus medias reales; con 0 todos tienen la misma media (se resta a cada hogar lo que su barrio se aparta de la media de la ciudad, sin tocar la variación de dentro). La estratificación proporcional solo quita la parte «entre»: si no hay, queda igual al aleatorio simple.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-lab-5

## Técnicas de estratificación: la regla de la raíz acumulada de Dalenius-Hodges

> **Imagínalo así.** Para repartir una carretera en cuatro tramos de inspección equivalentes no se corta en cuatro partes de igual longitud: se corta donde cada tramo tenga la misma «cantidad de trabajo», y los tramos con muchos cruces y desvíos se acortan. La regla de Dalenius y Hodges hace eso con el eje de la variable.

Si el valor que se mide se conoce, aunque sea aproximado, para todo el marco (el ingreso de un registro anterior, las ventas de un año atrás, el tamaño de la empresa), se pueden trazar los estratos con esa **variable de estratificación** $x$ y no con una división administrativa. El problema es dónde cortar. La **regla de Dalenius y Hodges** (*cumulative square-root-of-frequency rule*, de 1959) da una respuesta práctica en cuatro pasos:

1. Se agrupa $x$ en clases de igual ancho y se cuenta la frecuencia $\varphi_j$ de cada clase $j$.
2. Se toma $\sqrt{\varphi_j}$ en cada una.
3. Se acumulan, $\sum_{k\le j}\sqrt{\varphi_k}$.
4. Se corta el total acumulado en $L$ partes iguales y se bajan los cortes a la variable.

*Diagrama: **Los cuatro pasos de Dalenius-Hodges.** Del histograma de frecuencias (muy alto a la izquierda) a la raíz de cada barra (más plano), a la suma acumulada y a su corte en $L$ partes iguales, cuyos cortes se bajan al eje del ingreso: 1 100, 1 800 y 2 900 pesos para $L=4$ con clases de 100 pesos.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-7))

Hay un argumento de por qué la raíz: es una aproximación válida con estratos estrechos, que no se demuestra aquí con todo rigor.

**Proposición 3.5** (la raíz de la densidad (heurística de estratos estrechos)). Sea $x$ con densidad $g$ en $[a,b]$. Si se usan muchos estratos y cada uno es tan estrecho que la densidad es casi constante en él, la suma $\sum_hW_hS_h$ de la asignación de Neyman se minimiza cuando los cortes dejan **la misma cantidad** $\int\sqrt{g(x)}\,dx$ en cada estrato, y entonces

$$
\operatorname{Var}_{Ney}(\bar y_{st})\approx\frac1{12\,n\,L^2}\Big(\int_a^b\sqrt{g(x)}\,dx\Big)^4 ,
$$

si la variable de interés es $x$ misma y se ignora la corrección por población finita.

**Demostración · [Proposición 3.5](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#mue03-dh).** Sea $w(x)$ el ancho local del estrato en $x$. Dentro de un estrato estrecho, $x$ es casi uniforme, así que $S_h\approx w_h/\sqrt{12}$ y el peso es $W_h\approx g_hw_h$ (con $g_h$ la densidad allí), de modo que $W_hS_h\approx g_hw_h^2/\sqrt{12}$. El número de estratos por unidad de $x$ es $1/w(x)$, así que la suma sobre estratos es la integral

$$
\sum_hW_hS_h\approx\frac1{\sqrt{12}}\int g(x)\,w(x)\,dx,\qquad\text{con la restricción}\qquad\int\frac{dx}{w(x)}=L .
$$

Se minimiza con un multiplicador de Lagrange (*Lagrange multiplier*, un número auxiliar $\lambda$ que mete la restricción en lo que se minimiza): el lagrangiano es $g\,w+\lambda/w$ y su derivada respecto de $w$, $g-\lambda/w^2$, se anula si $g=\lambda/w^2$, es decir $w(x)=\sqrt{\lambda/g(x)}\propto1/\sqrt{g(x)}$. Eso dice que la densidad de cortes, $1/w$, es proporcional a $\sqrt g$: cada estrato contiene el mismo $\int\sqrt g\,dx=\frac1L\int_a^b\sqrt g$. Al sustituir, $\int g\,w\,dx=\sqrt\lambda\int\sqrt g\,dx$ y, de la restricción, $\int dx/w=\int\sqrt{g/\lambda}\,dx=L$, o sea $\sqrt\lambda=\int\sqrt g/L$; luego $\sum_hW_hS_h\approx\frac1{\sqrt{12}\,L}\big(\int\sqrt g\big)^2$, y $\operatorname{Var}_{Ney}\approx(\sum W_hS_h)^2/n$ da la fórmula. $\blacksquare$

∎

Dos consecuencias prácticas. La regla trabaja con las frecuencias de clases, no con la densidad, y por eso no hace falta ajustar ninguna distribución: basta el histograma. Y la varianza baja como $1/L^2$ (el error estándar, como $1/L$) mientras los estratos sigan siendo estrechos; después se llega a un piso, que es la parte que ninguna variable auxiliar explica.

**Con Valle Claro.** Si se supone que el ingreso de cada hogar está en un registro anterior, la regla con clases de 100 pesos (102 clases hasta 10 190) y $L=4$ da los cortes **1 100, 1 800 y 2 900** pesos y estratos de 3 830, 3 305, 2 016 y 687 hogares, con desviaciones de 204, 200, 298 y **1 054**: el último estrato, el de la cola, agrupa a pocos hogares con una dispersión enorme. Con $n=400$ y asignación de Neyman, los hogares se reparten $113;\ 95;\ 87;\ 105$, y el error estándar del ingreso medio es **13,60**, contra $38{,}38$ de los barrios y $44{,}17$ del aleatorio simple. Con $L=3$ el error es $17{,}74$; con $L=5$, $11{,}04$: baja casi como $1/L$. Es una ventaja de laboratorio, porque supone conocer el ingreso de todos; con una variable parecida la ganancia es menor, pero sigue siendo grande: el gasto del hogar, estratificado por el número de personas (1, 2 a 3, 4 a 5 y 6 o más), baja de un error estándar de $27{,}88$ en el aleatorio simple a $15{,}36$ con Neyman.

*Diagrama: **Dalenius-Hodges sobre el ingreso de Valle Claro.** Arriba, el histograma del ingreso (clases de 100 pesos) coloreado por estrato, con los cortes en 1 100, 1 800 y 2 900. Abajo, la suma acumulada de las raíces de las frecuencias (total $625{,}4$) partida en cuatro tramos de $156{,}4$. A la derecha, la tabla de estratos y los errores estándar: $44{,}17$ (simple), $38{,}38$ (barrios con Neyman), $17{,}34$ y $13{,}60$ (Dalenius-Hodges con proporcional y con Neyman).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-8))

> **Laboratorio interactivo: Dalenius-Hodges paso a paso: acumula la raíz de las frecuencias del ingreso y mira dónde caen los cortes de los estratos**
>
> El laboratorio recorre los cuatro pasos de la regla con el ingreso (o el gasto): primero las frecuencias por clase, después su raíz, la suma acumulada y los cortes. Cambias el ancho de la clase y el número de estratos $L$. Al final da, para cada estrato, $N_h$, $S_h$ y los hogares de cada asignación, el error estándar exacto frente a los barrios y el observado en 2 000 muestras. ¿Cambian mucho los cortes si el ancho de clase pasa de 100 a 300 pesos? ¿Qué le pasa al último estrato?
>
> La regla de Dalenius y Hodges: (1) cuenta cuántos hogares caen en cada clase; (2) toma la raíz cuadrada de cada frecuencia; (3) acumúlalas; (4) corta el eje acumulado en L partes iguales y baja los cortes a la variable. Al final se compara la precisión con los barrios, con 2 000 muestras estratificadas con asignación de Neyman.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-lab-4

## Posestratificación

> **Imagínalo así.** Se pregunta a la salida de una estación de metro, sin saber a quién se verá, y se descubre al terminar que hubo muchos más jóvenes de lo que la ciudad tiene. No se puede repetir la encuesta, pero se sabe cuántos jóvenes hay en la ciudad: se vuelve a pesar a cada grupo por su peso verdadero. Eso es posestratificar.

A veces los estratos se conocen en la población (el censo dice cuántos hogares hay en cada barrio) pero **no se conocen para cada unidad del marco** antes de sortear, y el diseño fue un aleatorio simple. Después de la entrevista se ve a qué barrio pertenece cada hogar de la muestra. La **posestratificación** (*poststratification*) forma los estratos con la muestra y reajusta con los pesos conocidos:

$$
\bar y_{post}=\sum_{h=1}^LW_h\,\bar y_h ,\tag{3.6}
$$

con $\bar y_h$ el promedio de los $n_h$ hogares de la muestra que resultaron del estrato $h$ y $W_h=N_h/N$ el peso verdadero. Tiene la misma forma que [(3.1)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-est), pero ahora los $n_h$ son **aleatorios**.

**Proposición 3.6** (la varianza de la posestratificación). Si todos los $n_h\ge1$, $\bar y_{post}$ es condicionalmente insesgado dado el vector $(n_1,\dots,n_L)$, con varianza condicional $\sum_hW_h^2(1-n_h/N_h)S_h^2/n_h$. Sin condicionar, para $n$ grande,

$$
\operatorname{Var}(\bar y_{post})\approx\frac{1-f}{n}\sum_hW_hS_h^2+\frac1{n^2}\sum_h(1-W_h)S_h^2 ,\tag{3.7}
$$

es decir, la de la estratificación proporcional más un término de orden $1/n^2$ que es el precio de no haber fijado los $n_h$.

La idea de la demostración. Dado el vector de tamaños, la muestra de cada estrato es aleatoria simple de tamaño $n_h$ (por simetría, los hogares que cayeron ahí son una muestra al azar del estrato), y vale [Teorema 3.2](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#mue03-var-est) con esos $n_h$. Falta promediar sobre los $n_h$ aleatorios, que se reparten como una binomial (hipergeométrica) de media $nW_h$ y varianza aproximada $nW_h(1-W_h)$. Con el método delta (*delta method*, aproximar una función de una variable aleatoria por su recta tangente en la media), $E(1/n_h)\approx\frac1{nW_h}+\frac{1-W_h}{n^2W_h^2}$, y al sustituir en la varianza condicional el primer sumando da la proporcional y el segundo, el término de $1/n^2$. Los detalles (hay que cuidar el evento $n_h=0$) están en los libros de la lista final.

**Con Valle Claro.** Una muestra aleatoria simple de 400 hogares con la semilla 2026 trajo 57, 120, 73 y 150 hogares de los cuatro barrios, cuando lo esperado era $60{,}5;\ 116{,}6;\ 62{,}7$ y $160{,}2$: tiene menos hogares del Sur y de La Loma que su peso, y su ingreso medio, $1\,466{,}0$, queda bajo; además, las medias de los barrios en la muestra salieron bajas (2 015,8 en La Loma contra 2 142,89 verdadera). Al reponderar con los $W_h$ conocidos, el estimador de [(3.6)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-post) da $1\,450{,}2$: en esta muestra la posestratificación no acierta (la verdad es $1\,493{,}82$) pero una muestra no prueba un método. En promedio sí gana: por [(3.7)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-varpost) el error estándar es $39{,}91$, casi el $39{,}71$ de la proporcional con $n_h$ fijos, contra $44{,}17$ del simple. La práctica del capítulo lo mide.

*Diagrama: **La posestratificación.** De la muestra simple de 400 hogares se cuentan los que salieron de cada barrio y se reponderan con el peso conocido $W_h$: el estimador es $\sum W_h\bar y_h$. A la derecha, los números de la muestra de semilla 2026 y la fórmula de la varianza aproximada, con su término extra.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#03-diagrama-10))

La posestratificación es la puerta de entrada a la **calibración** (*raking*): cuando hay varias variables conocidas (barrio, edad, sexo) y no se puede cruzar todas, se ajustan los pesos para reproducir cada marginal. Se trata en el [cap. 9](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html), junto con la no respuesta.

### Práctica (en la terminal): Con `pandas.groupby().sample`, saca muestras estratificadas de Valle Claro con asignación proporcional y de Neyman, por barrio y con los estratos de Dalenius-Hodges, y compara el error estándar con la fórmula

Vas a sacar 2 000 muestras de 400 hogares con cada diseño y comparar la desviación de las estimaciones con el error estándar exacto de [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var). Trabaja en la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html), con el entorno activado (allí están `poblacion.py` y el entorno con NumPy, pandas y Matplotlib):

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. Guarda este programa como `estratificado.py` en la carpeta.

```
"""Muestreo estratificado en Valle Claro: asignación proporcional y de Neyman, por barrio y por estratos de Dalenius-Hodges.
Uso: python estratificado.py   (en la carpeta muestreo, con el entorno activado; escribe estratificado.png)"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from poblacion import ciudad

df = pd.DataFrame(ciudad())
N = len(df)
n = 400
media_verdadera = df["ingreso"].mean()
rng = np.random.default_rng(2026)
print(f"N = {N}, ingreso medio verdadero = {media_verdadera:.2f}")

def repartir(pesos, n):
    """Reparte n hogares en proporción a los pesos y redondea sin perder ni sobrar ninguno."""
    x = n * np.asarray(pesos, float) / np.sum(pesos)
    nh = np.floor(x).astype(int)
    nh[np.argsort(x - nh)[::-1][: n - nh.sum()]] += 1
    return nh

def tabla(estrato):
    g = df.groupby(estrato)["ingreso"]
    return pd.DataFrame({"N_h": g.size(), "media": g.mean(), "S_h": g.std(ddof=1)})

def ee_exacto(t, nh):
    """Error estándar exacto del estimador estratificado de la media, con n_h elegidos por MAS en cada estrato."""
    v = ((t["N_h"] ** 2 * t["S_h"] ** 2 / nh) * (1 - nh / t["N_h"])).sum() / N**2
    return np.sqrt(v)

def estima(grupos, t, nh, rng):
    """Una muestra estratificada: n_h hogares al azar de cada estrato y la media ponderada por W_h = N_h / N."""
    total = 0.0
    for k, g in enumerate(grupos):
        total += t["N_h"].iloc[k] / N * g["ingreso"].sample(n=int(nh[k]), random_state=rng).mean()
    return total

def simula(estrato, regla, repeticiones=2000):
    t = tabla(estrato)
    nh = repartir(t["N_h"] if regla == "proporcional" else t["N_h"] * t["S_h"], n)
    grupos = [g for _, g in df.groupby(estrato)]
    est = np.array([estima(grupos, t, nh, rng) for _ in range(repeticiones)])
    return nh, est, ee_exacto(t, nh)

# 1. Aleatorio simple, para comparar
mas = np.array([df["ingreso"].sample(n=n, random_state=rng).mean() for _ in range(2000)])
ee_mas = np.sqrt((1 - n / N) * df["ingreso"].var(ddof=1) / n)
print(f"\naleatorio simple      exacto {ee_mas:7.2f}   observado {mas.std(ddof=1):7.2f}   promedio {mas.mean():8.2f}")

# 2. Por barrio, proporcional y de Neyman
print("\nestratos = barrio")
print(tabla("barrio").round(2))
resultados = {"simple": mas}
for regla in ("proporcional", "neyman"):
    nh, est, ee = simula("barrio", regla)
    resultados["barrio, " + regla] = est
    print(f"{regla:<13} n_h = {nh}   exacto {ee:7.2f}   observado {est.std(ddof=1):7.2f}   promedio {est.mean():8.2f}")

# 3. Estratos de Dalenius-Hodges sobre el ingreso: clases de 100 pesos, raíz de las frecuencias, acumulada cortada en L partes iguales
L = 4
bordes = np.arange(0, df["ingreso"].max() + 100, 100)
frecuencias, _ = np.histogram(df["ingreso"], bins=bordes)
acumulada = np.cumsum(np.sqrt(frecuencias))
cortes = [bordes[np.searchsorted(acumulada, acumulada[-1] * k / L) + 1] for k in range(1, L)]
print(f"\nDalenius-Hodges con {len(frecuencias)} clases de 100 pesos y L = {L}: cortes en {[int(c) for c in cortes]}")
df["dh"] = np.searchsorted(cortes, df["ingreso"], side="right")
print(tabla("dh").round(2))
for regla in ("proporcional", "neyman"):
    nh, est, ee = simula("dh", regla)
    resultados["Dalenius-Hodges, " + regla] = est
    print(f"{regla:<13} n_h = {nh}   exacto {ee:7.2f}   observado {est.std(ddof=1):7.2f}   promedio {est.mean():8.2f}")

# 4. Posestratificación: muestras simples de 400 hogares, reponderadas por barrio con los N_h conocidos
W = df.groupby("barrio").size() / N
post = []
for _ in range(2000):
    m = df.sample(n=n, random_state=rng)
    post.append((W * m.groupby("barrio")["ingreso"].mean()).sum())
post = np.array(post)
tb = tabla("barrio")
aprox = np.sqrt((1 - n / N) / n * (W * tb["S_h"] ** 2).sum() + ((1 - W) * tb["S_h"] ** 2).sum() / n**2)
print(f"\nposestratificado      aproximado {aprox:7.2f}   observado {post.std(ddof=1):7.2f}   promedio {post.mean():8.2f}")
resultados["posestratificado"] = post

# 5. Figura
fig, ejes = plt.subplots(1, 2, figsize=(11, 4), sharey=True)
for ax, claves in zip(ejes, (["simple", "barrio, proporcional", "barrio, neyman"], ["simple", "Dalenius-Hodges, proporcional", "Dalenius-Hodges, neyman"])):
    for c in claves:
        ax.hist(resultados[c], bins=np.linspace(1250, 1750, 80), alpha=0.55, label=c)
    ax.axvline(media_verdadera, color="k", ls="--", lw=1)
    ax.set_xlabel("ingreso medio estimado")
    ax.legend(fontsize=8)
plt.tight_layout()
plt.savefig("estratificado.png", dpi=120)
plt.show()
```

2. Ejecútalo (tarda unos 25 segundos):

```
python estratificado.py
```

**Qué observar:** que las desviaciones observadas de las 2 000 muestras se acercan al error estándar exacto, y que el promedio de las estimaciones queda en $1\,494$, casi la media verdadera ($1\,493{,}82$): ningún diseño tiene sesgo. El aleatorio simple da $43{,}83$ contra $44{,}17$ exacto. Por barrio, la proporcional da $39{,}04$ (exacto $39{,}72$) y Neyman $39{,}71$ (exacto $38{,}38$): con 2 000 muestras la desviación observada tiene un error relativo de $1/\sqrt{2\cdot1\,999}\approx1{,}6\,\%$, y por eso la ventaja de Neyman por barrio ($3{,}4\,\%$) queda dentro del ruido y hasta puede salir al revés; hay que subir las repeticiones para verla. Con los estratos de Dalenius-Hodges no hay duda: $17{,}19$ con la proporcional y $13{,}56$ con Neyman (exactos $17{,}33$ y $13{,}60$), contra $\approx39$ de los barrios. La posestratificación da $40{,}75$ observado contra $39{,}91$ aproximado (también dentro del ruido) y un promedio de $1\,492{,}95$. Si `plt.show()` no abre ventana, mira `estratificado.png`.

> **En la práctica.** **Dónde vive la estratificación.** Casi toda encuesta oficial de hogares estratifica: por región y por zona urbana o rural en las encuestas de hogares de los institutos de estadística, por tamaño de empresa y sector en las encuestas económicas (con Neyman, porque unas pocas empresas grandes concentran casi todo el valor), y por departamento en las encuestas de salud. Las encuestas de las Demographic and Health Surveys y la Current Population Survey de Estados Unidos son ejemplos públicos de diseños estratificados en varias etapas. La auditoría por muestreo estratifica las facturas por monto, para revisar a todas las grandes y solo una parte de las pequeñas. En los paquetes, el diseño estratificado se declara con `strata =` en `survey::svydesign` de R y se sortea con `sampling::strata`; en Python, `pandas.DataFrame.groupby().sample` hace el sorteo por estrato y el paquete `samplics` calcula las estimaciones.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Una población de $N=1\,000$ hogares tiene dos estratos, $N_1=600$ y $N_2=400$. De una muestra estratificada salieron $n_1=30$ hogares con $\bar y_1=50$ y $s_1^2=100$, y $n_2=20$ con $\bar y_2=80$ y $s_2^2=225$. Calcula $\bar y_{st}$ y su error estándar estimado. ¿Es proporcional la asignación?

**Pista.** Usa $W_h=N_h/N$, $f_h=n_h/N_h$ y [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) con $s_h^2$ en lugar de $S_h^2$.

**Solución.** $W=(0{,}6;\ 0{,}4)$, $\bar y_{st}=0{,}6\cdot50+0{,}4\cdot80=62$. Las fracciones son $f_1=f_2=0{,}05$ (la asignación **es** proporcional: $30/600=20/400$). La varianza estimada es $0{,}36\cdot0{,}95\cdot100/30+0{,}16\cdot0{,}95\cdot225/20=1{,}14+1{,}71=2{,}85$, y el error estándar, $1{,}69$.

**Ejercicio 3.2** ★☆☆. Reparte $n=400$ hogares entre los barrios de Valle Claro con asignación proporcional ($N_h=1\,487;\ 2\,867;\ 1\,543;\ 3\,941$). ¿Cuántos hogares quedan en cada barrio al redondear y cómo se corrige para que sumen 400?

**Pista.** $n_h=400N_h/9\,838$. Redondea al entero más cercano y, si la suma no es 400, ajusta el barrio con la mayor parte decimal pendiente (método del mayor resto).

**Solución.** Exactos: $60{,}46;\ 116{,}57;\ 62{,}74;\ 160{,}24$. Al redondear: $60;\ 117;\ 63;\ 160$, que suman 400. (Los enteros por abajo, $60;\ 116;\ 62;\ 160$, suman 398, y los dos hogares que faltan van a los barrios con mayor parte decimal: Norte y Centro.)

**Ejercicio 3.3** ★★☆. Demuestra que con la asignación de Neyman la varianza [(3.2)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-var) es $\dfrac{(\sum_hW_hS_h)^2}n-\dfrac1N\sum_hW_hS_h^2$. Compruébalo con Valle Claro, donde $\sum_hW_hS_h=784{,}89$ y $\sum_hW_hS_h^2=657\,424$: ¿cuánto da el error estándar con $n=400$?

**Pista.** Con $n_h=nW_hS_h/\sum_kW_kS_k$, calcula $W_h^2S_h^2/n_h$ y suma.

**Solución.** $\dfrac{W_h^2S_h^2}{n_h}=\dfrac{W_hS_h\sum_kW_kS_k}{n}$, y sumando sobre $h$ queda $(\sum_kW_kS_k)^2/n$; al restar $\frac1N\sum W_hS_h^2$ se obtiene la fórmula. Con la ciudad: $\sum W_hS_h=784{,}89$, su cuadrado es $616\,057$ y entre $400$, $1\,540{,}1$; $\frac1N\sum W_hS_h^2=\frac{657\,424}{9\,838}=66{,}83$. La varianza es $1\,540{,}1-66{,}8=1\,473{,}3$ y el error estándar, $38{,}38$.

**Ejercicio 3.4** ★★☆. Dos estratos con $N_1=N_2=1\,000$, $S_1=10$, $S_2=20$, $c_1=1$ y $c_2=4$ por entrevista y un presupuesto de $C'=1\,000$. Halla $n_1$ y $n_2$ de la asignación óptima y el error estándar de la media estratificada.

**Pista.** $n_h\propto N_hS_h/\sqrt{c_h}$; usa la restricción $n_1+4n_2=1\,000$.

**Solución.** $N_1S_1/\sqrt{c_1}=10\,000$ y $N_2S_2/\sqrt{c_2}=10\,000$: iguales, así que $n_1=n_2$ y $n_1+4n_1=1\,000$ da $n_1=n_2=200$. Con $f_1=f_2=0{,}2$: $\operatorname{Var}=\frac14(0{,}8)\frac{100}{200}+\frac14(0{,}8)\frac{400}{200}=0{,}1+0{,}4=0{,}5$, y el error estándar es $0{,}71$.

**Ejercicio 3.5** ★★☆. Demuestra que si todas las medias de los estratos son iguales, $\bar Y_h=\bar Y$, entonces $\operatorname{Var}_{prop}\ge\operatorname{Var}_{MAS}$, y que la diferencia relativa es de orden $1/N$.

**Pista.** Usa [(3.5)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-dif) con la suma entre estratos igual a cero.

**Solución.** Con $\bar Y_h=\bar Y$, $\operatorname{Var}_{MAS}-\operatorname{Var}_{prop}=-\frac{1-f}{n(N-1)}\sum_h(1-W_h)S_h^2\le0$ porque $W_h<1$: la proporcional es **peor**, pero la diferencia es $\frac{1-f}{n(N-1)}\sum_h(1-W_h)S_h^2$, que es $O(1/N)$ frente a $\operatorname{Var}_{MAS}=\frac{1-f}nS^2$ (su razón es $\sum(1-W_h)S_h^2/((N-1)S^2)\approx(L-1)/N$ si los $S_h$ son parecidos). Con cuatro estratos y $N=9\,838$ el aumento sería del orden de $(L-1)/N$, unos $0{,}03$ a $0{,}04\,\%$, y en la ciudad con estratos al azar se midió $1{,}0002$.

**Ejercicio 3.6** ★★☆. Aplica la regla de Dalenius-Hodges a una variable con seis clases de frecuencias $400;\ 100;\ 36;\ 16;\ 4;\ 4$. Halla dónde cortar con $L=2$ y con $L=3$.

**Pista.** Calcula $\sqrt{\varphi_j}$ y la suma acumulada; el corte $k$ está en la primera clase donde la acumulada llega a $k/L$ del total.

**Solución.** Las raíces son $20;\ 10;\ 6;\ 4;\ 2;\ 2$ y las acumuladas, $20;\ 30;\ 36;\ 40;\ 42;\ 44$. Con $L=2$ el objetivo es $22$: lo alcanza la clase 2 (acumulada $30$), así que se corta **después de la clase 2**. Con $L=3$ los objetivos son $14{,}67$ y $29{,}33$: los alcanzan las clases 1 ($20$) y 2 ($30$): los cortes quedan después de la clase 1 y después de la 2, y el último estrato junta las clases 3 a 6. Observa que la clase 1, con 400 unidades, queda sola.

**Ejercicio 3.7** ★★★. Demuestra que, condicionando en los tamaños $(n_1,\dots,n_L)$ (todos $\ge1$), el estimador posestratificado $\bar y_{post}$ de [(3.6)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-post) es insesgado para $\bar Y$ y tiene varianza $\sum_hW_h^2(1-n_h/N_h)S_h^2/n_h$. ¿Por qué eso implica que el estimador es insesgado sin condicionar?

**Pista.** Dado el vector de tamaños, la muestra de cada estrato es una muestra aleatoria simple de tamaño $n_h$ del estrato; usa [Teorema 3.2](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#mue03-var-est).

**Solución.** Un aleatorio simple de $n$ hogares, visto estrato por estrato, es una muestra de $n_h$ hogares de cada estrato; condicionando en los $n_h$, el conjunto de hogares que cayeron en $U_h$ es equiprobable entre las $\binom{N_h}{n_h}$ muestras posibles, o sea aleatorio simple, y los estratos son independientes entre sí. Por eso valen las partes del teorema [Teorema 3.2](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#mue03-var-est): $E(\bar y_{post}\mid n_1,\dots,n_L)=\bar Y$ y la varianza condicional es la dicha. Como la esperanza condicional es constante igual a $\bar Y$, la ley de la esperanza total da $E(\bar y_{post})=\bar Y$ (en el evento de probabilidad casi uno en que ningún $n_h$ es cero).

**Ejercicio 3.8** ★★★. Con Valle Claro, usa [(3.3)](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html#eq:mue03-opt) con $n$ fijo y costos iguales para calcular cuántos hogares más hay que entrevistar con asignación proporcional que con la de Neyman para tener el mismo error estándar que Neyman con $n=400$. (Pista numérica: $\sum W_hS_h^2/N$ vale $66{,}83$.)

**Pista.** Iguala $\frac1n\sum W_hS_h^2-\frac1N\sum W_hS_h^2$ con la varianza de Neyman, $1\,473{,}3$, y despeja $n$.

**Solución.** La proporcional tiene varianza $\frac{657\,424}{n}-66{,}83$. Igualada a $1\,473{,}3$: $\frac{657\,424}{n}=1\,540{,}1$, de donde $n=426{,}8$: unos $27$ hogares más (el $6{,}7\,\%$) para igualar a Neyman. La ganancia de Neyman por barrio es moderada porque las desviaciones de los barrios ($573$ a $1\,123$) no difieren tanto como las de los estratos de Dalenius-Hodges ($200$ a $1\,054$).

## Con la IA

### Prompt para la IA: Revisa mi diseño estratificado

```
Te paso el marco con las variables que conozco de cada unidad, la variable principal que voy a estimar, el tamaño de muestra y el presupuesto. Propón una estratificación y comprueba, en este orden: si los estratos separan la variable principal (si las medias de los estratos son distintas y las desviaciones de dentro son menores que la total), qué asignación conviene (proporcional si no conozco las desviaciones, Neyman o con costos si las conozco), si algún estrato queda con $n_h<2$ y qué pasa con el estimador de varianza, y cuánto cambia el efecto de diseño frente a un aleatorio simple del mismo tamaño. Si te falta la desviación de algún estrato, dime de dónde puedo sacarla.
```

## La idea clave

Estratificar es sortear por separado dentro de grupos conocidos de antemano: el estimador es $\bar y_{st}=\sum W_h\bar y_h$, insesgado, con varianza $\sum W_h^2(1-f_h)S_h^2/n_h$. Cómo se reparte $n$ decide la precisión: la proporcional ($n_h\propto N_h$) nunca es peor que el aleatorio simple salvo por un término de orden $1/N$ y quita la variación **entre** estratos; la de Neyman ($n_h\propto N_hS_h$) y la óptima con costos ($n_h\propto N_hS_h/\sqrt{c_h}$) son el mínimo, por Cauchy-Schwarz. En Valle Claro, con $n=400$, el error estándar del ingreso baja de $44{,}17$ a $39{,}71$ (proporcional) y $38{,}38$ (Neyman), y a $13{,}60$ con estratos de Dalenius-Hodges trazados con el propio ingreso. Si las medias de los estratos no se separan, no hay nada que quitar. Cuando los estratos solo se conocen después de sortear, la posestratificación recupera casi todo.

*Estratificar quita del error la variación entre estratos: cuanto más homogéneo cada estrato, más precisión.*

## Pruébate

### Pruébate

- **¿En qué se distingue un estrato de una subpoblación del cap. 2?**
  Respuesta: El estrato se conoce **antes** de muestrear (viene en el marco) y se fija $n_h$; una subpoblación solo se descubre al entrevistar y su tamaño en la muestra es aleatorio.
- **¿Cuándo coinciden $\bar y_{st}$ y la media de toda la muestra?**
  Respuesta: Con asignación proporcional, porque entonces $n_h/n=W_h$.
- **¿Qué parte de la varianza quita la estratificación proporcional?**
  Respuesta: La variación **entre** las medias de los estratos; la de dentro se queda.
- **¿Por qué Neyman puede perder frente a la proporcional?**
  Respuesta: Si los costos difieren mucho o si las $S_h$ con que se asigna están mal, manda hogares adonde no conviene.
- **¿Qué dice Cauchy-Schwarz sobre la asignación óptima?**
  Respuesta: Que la varianza mínima con costo fijo se alcanza cuando $W_hS_h/\sqrt{n_h}$ es proporcional a $\sqrt{c_hn_h}$, es decir $n_h\propto N_hS_h/\sqrt{c_h}$.
- **¿Qué hace la regla de Dalenius-Hodges?**
  Respuesta: Corta el eje de la variable donde la suma acumulada de $\sqrt{\varphi}$ llega a $1/L$, $2/L$, … del total.
- **¿En qué se diferencia posestratificar de estratificar?**
  Respuesta: Los $n_h$ son aleatorios (no se fijaron), y por eso se paga un término extra de orden $1/n^2$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se reparte la muestra cuando hay varias variables de interés a la vez y la asignación óptima de cada una es distinta?
   Pista: busca «multivariate optimal allocation stratified sampling Bethel».
2. ¿Cómo se trazan los estratos cuando hay varias variables auxiliares?
   Pista: busca «optimal stratification multivariate SamplingStrata Kozak».
3. ¿Qué es la asignación de potencia (*power allocation*) y por qué se usa cuando también se quieren estimaciones por región?
   Pista: busca «power allocation Bankier small area estimation».
4. ¿Qué se hace cuando un estrato queda con una sola unidad y no se puede estimar su varianza?
   Pista: busca «collapsed strata variance estimation».
5. ¿Qué es el muestreo estratificado con asignación mínima por dominios y qué cuesta en varianza?
   Pista: busca «design effect unequal weighting Kish».

## Para saber más

### Para saber más

- [Stratified sampling](https://en.wikipedia.org/wiki/Stratified_sampling) · definición, asignaciones y ejemplos, en inglés
- [Cauchy–Schwarz inequality](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Schwarz_inequality) · la desigualdad de la demostración de la asignación óptima, en inglés
- [Neyman allocation](https://en.wikipedia.org/wiki/Neyman_allocation) · la asignación óptima de este capítulo, en inglés
- [Iterative proportional fitting](https://en.wikipedia.org/wiki/Iterative_proportional_fitting) · el raking, que generaliza la posestratificación a varios totales conocidos, en inglés
- [sampling: Survey Sampling](https://cran.r-project.org/package=sampling) · el paquete de R con strata y la selección de muestras
- [survey: Analysis of Complex Survey Samples](https://cran.r-project.org/package=survey) · el paquete de R de Lumley para estimar con diseños estratificados
- [pandas: groupby](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html) · la agrupación de la práctica, de la que sale .sample por estrato

---

# Estimadores indirectos: razón y regresión

*Con 400 hogares sorteados al azar entre los 9 838 de Valle Claro, el gasto medio se estima con un error estándar (*standard error*, la desviación típica de la estimación) de 27,88 pesos. Si además se sabe cuántas personas hay en cada hogar (el censo lo dice), y se usa esa información para corregir la estimación, el error baja a 19,54 con el estimador de razón (*ratio estimator*, corrige con el cociente entre el gasto y las personas) y a 14,72 con el de regresión (*regression estimator*, corrige con una recta ajustada): los mismos 400 hogares, la misma encuesta, casi la mitad de varianza. Pero la misma idea aplicada al ingreso, con las personas como dato de apoyo, empeora la estimación de la razón. Este capítulo demuestra por qué, con una linealización (*linearization*, reemplazar una fórmula por su recta tangente) de primer orden, cuánto sesgo (*bias*, el error medio que no se compensa al promediar) tiene la razón, en qué condición le gana a la media simple, qué hace la regresión y qué pasa cuando se combinan con los estratos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta aquí la media del gasto se estimó con lo que dijo la muestra y nada más: el promedio de los $n$ hogares sorteados. Pero el marco de Valle Claro sabe más que eso. El censo anotó el número de personas de **cada uno** de los $9\,838$ hogares, así que el total de personas, $X=20\,893$, no es una estimación: es un dato. Si la muestra trae más personas de las que le tocaban, es muy probable que también haya traído más gasto, y una buena estimación debería restar esa parte. Este capítulo convierte la intuición en dos estimadores, el de **razón** y el de **regresión**, demuestra cuánto valen y cuándo conviene usarlos. Del [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html) se usa la varianza de la media y el estimador del total; del [cap. 3](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html), los estratos y la asignación proporcional.

**Observación 4.1** (La encuesta de Valle Claro). Como en el [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html), la oficina de estadística de Valle Claro, una ciudad ficticia, mide el ingreso, el gasto y el acceso a internet de los $N=9\,838$ hogares de su marco. Para este capítulo importan dos variables: el **gasto mensual** del hogar $y$, que se mide en la encuesta (media $\bar Y=1\,049{,}30$ pesos, desviación $S_y=569{,}29$), y el **número de personas** $x$, que ya está en el registro del censo (total $X=20\,893$ personas, media $\bar X=2{,}124$, desviación $S_x=1{,}509$). El ingreso es la tercera variable: se mide en la encuesta, y cuando haga de auxiliar se supone conocido para todo el marco por un registro (una declaración de impuestos anterior, por ejemplo), como se hizo en el [cap. 3](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html) con Dalenius y Hodges. Todo es ficticio, y las cifras salen de la misma población que usan los laboratorios.

*Diagrama: **Directo e indirecto.** A la izquierda, el estimador directo (*direct estimator*, solo usa lo medido en la muestra) del total del gasto: una muestra de 400 hogares y $\hat Y=N\bar y$ ($9\,985\,570$ con la muestra de semilla 2026). A la derecha, el indirecto (*indirect estimator*, usa además un dato conocido de toda la población): se mide también el número de personas, se calcula la razón gasto por persona de la muestra y se multiplica por el total conocido $X$ ($10\,331\,983$); el verdadero es $10\,323\,050$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-1))

## Estimadores directos e indirectos

> **Imagínalo así.** Un panadero quiere saber cuántos panes vendió en total la cadena en el mes, y solo tiene los registros de $30$ de las $300$ tiendas. Lo directo es promediar las $30$ y multiplicar por $300$. Pero él sabe, de la nómina, cuántos empleados trabajan en cada tienda, y también el total de empleados de toda la cadena. Si las $30$ tiendas del registro tenían muchos más empleados que el promedio, es probable que vendieran de más, y conviene **corregir hacia abajo**. Lo que corrige es ese dato de apoyo: algo que se conoce de toda la cadena y que se parece a lo que se quiere medir.

Un estimador es **directo** si solo usa la variable de interés medida en la muestra, como $\bar y$ o $N\bar y$. Es **indirecto** si además usa una **variable auxiliar** (*auxiliary variable*) $x$ de la que se conoce el total $X$ (o la media $\bar X=X/N$) en toda la población. Hay que distinguir la variable auxiliar de la variable de interés: la primera se mide en cada unidad de la muestra, **y también** se conoce en toda la población por otra fuente (el censo, un registro administrativo, una encuesta anterior); la segunda es lo que se quiere estimar. Los parámetros son los de siempre, la media $\bar Y$ y el total $Y$, y la información extra los hace más precisos. Los dos estimadores de este capítulo comparten la idea de la figura: se parte de la media de la muestra $\bar y$ y se **corrige por lo que $\bar x$ se desvió de $\bar X$**. Cuánto se corrige es lo que los distingue.

Se usa la notación de siempre, con las medias, las varianzas y la covarianza de la población: $\bar Y$ y $\bar X$; $S_y^2$ y $S_x^2$; $S_{xy}=\frac1{N-1}\sum_{i=1}^N(x_i-\bar X)(y_i-\bar Y)$; la correlación $\rho=S_{xy}/(S_xS_y)$ y los coeficientes de variación (*coefficient of variation*, la desviación entre la media) $C_y=S_y/\bar Y$ y $C_x=S_x/\bar X$. En la muestra, $\bar y$, $\bar x$, $s_y^2$, $s_x^2$, $s_{xy}$. Todo estimador de este capítulo se evalúa bajo muestreo aleatorio simple, salvo en la última sección.

## El estimador de razón en el muestreo aleatorio simple: sesgo y varianza aproximada

La razón de la población es $R=Y/X=\bar Y/\bar X$: en Valle Claro, $R=1\,049{,}30/2{,}124=494{,}09$ pesos por persona. Se estima con la razón de la muestra, $\hat R=\bar y/\bar x$, y se aprovecha que $X$ se conoce:

$$
\hat Y_R=\hat R\,X=\frac{\bar y}{\bar x}\,X,\qquad \bar y_R=\hat R\,\bar X=\bar y\,\frac{\bar X}{\bar x}.\tag{4.1}
$$

La segunda forma es la que enseña la corrección: la media de la muestra se multiplica por $\bar X/\bar x$, que es menor que $1$ si la muestra trajo más personas de las que le correspondían.

*Diagrama: **El estimador de razón, paso a paso.** Se sortean $n$ hogares, se mide el gasto $y_i$ y las personas $x_i$ de cada uno, se promedian ambos, se calcula la razón $\hat R=\bar y/\bar x$ y se multiplica por el total conocido $X$. A la derecha, la muestra de 400 hogares de semilla 2026 y el error estándar de los tres estimadores con muestras de ese tamaño.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-2))

El estimador de razón supone una proporcionalidad: que el gasto $y$ es, grosso modo, $R\,x$, una recta **por el origen**. Mientras esa suposición valga, el estimador es mejor que la media simple. Dos preguntas se contestan con una demostración: ¿cuánto sesgo tiene?, ¿cuánta varianza?

*Diagrama: **Gasto contra personas.** Una muestra de 300 hogares de Valle Claro. La nube sube con las personas ($\rho=0{,}8493$). La recta de la razón pasa por el origen con pendiente $R=494{,}09$; la de regresión tiene pendiente $B=320{,}3$ y ordenada $369$. Las dos pasan por el punto de las medias $(\bar X,\bar Y)=(2{,}12;\ 1\,049)$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-3))

La razón $\hat R$ es un cociente de dos variables aleatorias, así que no es lineal en la muestra y su esperanza **no** es $R$. Para estudiarla se **linealiza**: se escribe como una suma de una parte lineal y un resto de orden menor. Se define el residuo de cada hogar respecto a la recta por el origen, $d_i=y_i-Rx_i$. En toda la población $\sum_{i=1}^Nd_i=Y-RX=0$, y la media de los $d$ en la muestra es $\bar d=\bar y-R\bar x$. Entonces

$$
\hat R-R=\frac{\bar y-R\bar x}{\bar x}=\frac{\bar d}{\bar x}.\tag{4.2}
$$

**Teorema 4.2** (sesgo y varianza aproximada de la razón). Con muestreo aleatorio simple de tamaño $n$, la linealización de primer orden $\hat R-R\approx\bar d/\bar X$ da

$$
\operatorname{Var}(\hat R)\approx\frac{1-f}{n\,\bar X^2}\,S_d^2,\qquad S_d^2=\frac1{N-1}\sum_{i=1}^N(y_i-Rx_i)^2=S_y^2+R^2S_x^2-2R\,S_{xy}.\tag{4.3}
$$

La varianza del estimador de la media $\bar y_R=\hat R\bar X$ es $(1-f)S_d^2/n$, y la del total, $N^2(1-f)S_d^2/n$. El sesgo es de orden $1/n$:

$$
E(\hat R)-R\approx\frac{1-f}{n\,\bar X^2}\bigl(R\,S_x^2-S_{xy}\bigr).\tag{4.4}
$$

Un estimador de la varianza cambia $S_d^2$ por $s_d^2=\frac1{n-1}\sum_i(y_i-\hat Rx_i-\bar d)^2=s_y^2+\hat R^2s_x^2-2\hat Rs_{xy}$.

**Demostración · [Teorema 4.2](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#mue04-razon-aprox).** Se escribe $\bar x=\bar X(1+\delta)$ con $\delta=(\bar x-\bar X)/\bar X$, que es pequeño cuando $n$ es grande: $E(\delta)=0$ y $\operatorname{Var}(\delta)=(1-f)C_x^2/n$. Por [(4.2)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-lineal), $\hat R-R=\bar d\,(1-\delta+\delta^2-\cdots)/\bar X$. Como $\bar d$ y $\delta$ son ambos de orden $1/\sqrt n$, el primer término $\bar d/\bar X$ es de orden $1/\sqrt n$ y el resto, de orden $1/n$ o menos. **Varianza.** Al quedarse con el primer término, $\operatorname{Var}(\hat R)\approx\operatorname{Var}(\bar d)/\bar X^2$. Los $d_i$ son una variable más de la población, con media cero, así que $\bar d$ es la media de una muestra aleatoria simple de $d_i$ y, por el [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html), $\operatorname{Var}(\bar d)=(1-f)S_d^2/n$. Al desarrollar el cuadrado, $S_d^2=S_y^2+R^2S_x^2-2RS_{xy}$, que da [(4.3)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-var). **Sesgo.** Se toma esperanza: $E(\bar d)=0$, y el siguiente término es $-E(\bar d\,\delta)/\bar X=-\operatorname{Cov}(\bar d,\bar x)/\bar X^2$, con $E(\delta^2\bar d)$ de orden $n^{-3/2}$ y despreciable. La covarianza de dos medias muestrales es $\operatorname{Cov}(\bar d,\bar x)=(1-f)S_{dx}/n$ con $S_{dx}=S_{xy}-RS_x^2$. Al juntar, $E(\hat R-R)\approx-(1-f)(S_{xy}-RS_x^2)/(n\bar X^2)$, que es [(4.4)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-sesgo). Para la media $\bar y_R=\hat R\bar X$ basta multiplicar por $\bar X$, y para el total por $X$. $\blacksquare$

∎

Hay una forma exacta de ver cuánto pesa el sesgo. Como $\hat R\,\bar x=\bar y$, tomando esperanza, $E(\hat R\bar x)=\bar Y=R\bar X$, y por la definición de covarianza $\operatorname{Cov}(\hat R,\bar x)=R\bar X-E(\hat R)\bar X$. De ahí:

$$
E(\hat R)-R=-\frac{\operatorname{Cov}(\hat R,\bar x)}{\bar X},\qquad \frac{|E(\hat R)-R|}{\sqrt{\operatorname{Var}(\hat R)}}\le\frac{\sqrt{\operatorname{Var}(\bar x)}}{\bar X}=C_x\sqrt{\frac{1-f}{n}},\tag{4.5}
$$

donde la desigualdad es la de Cauchy-Schwarz para la covarianza. **El cociente entre el sesgo y el error estándar de la razón no pasa de $C_x\sqrt{(1-f)/n}$**, una cantidad que baja como $1/\sqrt n$. En Valle Claro, con $C_x=0{,}7107$ y $n=400$, la cota es $0{,}035$: el sesgo es a lo sumo $3{,}5\,\%$ del error estándar. Una regla práctica: si $C_x\sqrt{(1-f)/n}$ es menor que $0{,}1$ (aquí, con $n$ mayor que $50$), el sesgo no cuenta frente al error.

*Diagrama: **La linealización.** A la izquierda, 30 hogares con la recta $y=Rx$: los segmentos verticales son los residuos $d_i=y_i-Rx_i$. A la derecha, de dónde sale $S_d^2=159\,141$: $S_y^2=324\,088$ más $R^2S_x^2=556\,163$ menos $2RS_{xy}=721\,110$. La varianza de la razón es $0{,}491$ veces la de la media simple, porque los residuos varían menos que el gasto.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-4))

**Con Valle Claro.** Con $n=400$ hogares, [(4.3)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-var) da un error estándar de **19,54** pesos para el gasto medio con la razón ($192\,201$ para el total), contra **27,88** ($274\,280$) del aleatorio simple: $S_d^2=159\,141$ contra $S_y^2=324\,088$, o sea una varianza de $0{,}491$ veces la de la media simple. El sesgo de [(4.4)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-sesgo) vale $0{,}45$ pesos en la media ($4\,399$ en el total), el $2{,}3\,\%$ del error estándar: nada. Con muestras pequeñas el sesgo sí se nota. Con $n=10$ el sesgo de $\hat R$ es de $8{,}77$ pesos por persona, el $15\,\%$ de su error estándar ($59{,}37$); a $n=320$ baja a $0{,}27$, el $2{,}6\,\%$. Se ve en el laboratorio.

## Cuándo la razón le gana a la media simple

La razón no siempre gana. Compara [(4.3)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-var) con la varianza de la media simple, $(1-f)S_y^2/n$: la diferencia es el término $R^2S_x^2-2RS_{xy}$. Cuándo es negativo es una condición sobre la correlación.

**Teorema 4.3** (cuándo la razón le gana a la media simple). En muestreo aleatorio simple, la varianza aproximada de [(4.3)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-var) es menor que la de la media simple $(1-f)S_y^2/n$ si y solo si

$$
\rho>\frac{C_x}{2\,C_y}.\tag{4.6}
$$

La varianza relativa de la razón respecto a la de la media simple es $1+k^2-2k\rho$, con $k=C_x/C_y$.

**Demostración · [Teorema 4.3](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#mue04-umbral).** Dividiendo $S_d^2=S_y^2+R^2S_x^2-2RS_{xy}$ por $S_y^2$ y usando $S_{xy}=\rho S_xS_y$: $S_d^2/S_y^2=1+R^2S_x^2/S_y^2-2R\rho S_x/S_y$. Como $R=\bar Y/\bar X$, $RS_x/S_y=(\bar YS_x)/(\bar XS_y)=C_x/C_y=k$, así que $S_d^2/S_y^2=1+k^2-2k\rho$. Es menor que $1$ si y solo si $k^2<2k\rho$, es decir $\rho>k/2=C_x/(2C_y)$ (con $k>0$). $\blacksquare$

∎

Dos consecuencias. **La correlación tiene que ser positiva y no tan pequeña**: no basta que $x$ y $y$ se parezcan un poco. Y el umbral $C_x/(2C_y)$ es chico cuando $x$ varía menos que $y$ en términos relativos ($C_x<C_y$), y puede pasar de $1$ si $x$ varía mucho más que $y$, caso en que la razón nunca gana. Se dice a veces que la razón gana cuando $\rho>1/2$, y eso es verdad solo si $C_x=C_y$.

*Diagrama: **El umbral.** La varianza relativa de la razón, $1+k^2-2k\rho$, contra $\rho$ en tres casos de Valle Claro, con la de la regresión, $1-\rho^2$, en punteado. La razón cruza la línea del $1$ en $\rho=C_x/(2C_y)$: gasto con personas ($\rho=0{,}849$, umbral $0{,}655$, gana); gasto con ingreso ($0{,}643$ contra $0{,}557$, gana poco); ingreso con personas ($0{,}223$ contra $0{,}589$, pierde).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-5))

> **Laboratorio interactivo: Mueve la correlación entre gasto e ingreso (o personas) y mira cuándo el estimador de razón supera a la media simple**
>
> El gasto sintético de este laboratorio tiene la media y la desviación del gasto real de Valle Claro y la correlación que elijas con la variable auxiliar. Arriba se dibujan las varianzas relativas de la razón y de la regresión contra $\rho$, con el umbral $C_x/(2C_y)$ marcado; en el medio, una muestra con las dos rectas; abajo, 2 000 estimaciones de cada estimador. El botón «correlación real» pone el valor de Valle Claro. ¿A partir de qué $\rho$ la razón le gana a la media simple si la auxiliar es el ingreso? ¿Y si es el número de personas? ¿Qué pasa con la regresión cuando $\rho$ es pequeña?
>
> El gasto sintético de este laboratorio conserva la media y la desviación del gasto real de Valle Claro y toma la correlación que elijas con la variable auxiliar (se mezcla la parte del gasto que explica la variable con el resto). Arriba, las varianzas exactas relativas a la de la media simple: la razón gana mientras su curva esté bajo 1, es decir, para ρ mayor que C_x/(2C_y). En el medio, una muestra. Abajo, 2 000 muestras de cada estimador.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-lab-1

**Con Valle Claro.** El gasto con el número de personas tiene $\rho=0{,}8493$ y umbral $0{,}6550$: la razón gana, con $0{,}491$ de varianza. El gasto con el **ingreso** tiene $\rho=0{,}6431$ y umbral $0{,}5565$: gana, pero poco ($0{,}807$; error estándar del total $246\,410$ contra $274\,280$). Y el **ingreso con las personas**, que correlacionan poco ($\rho=0{,}2225$) y tienen umbral $0{,}5885$, **pierde**: la razón tiene $1{,}862$ veces la varianza de la media simple (error estándar del total $592\,964$ contra $434\,587$). Que dos variables se muevan juntas no basta: hace falta pasar el umbral. La regresión, que se ve en la figura siguiente, no tiene ese problema.

## El estimador de regresión lineal en el muestreo aleatorio simple

La razón fuerza a la recta a pasar por el origen y a tener pendiente $R=\bar y/\bar x$ **de la muestra**. Pero hay poblaciones donde la relación es lineal sin pasar por el origen (en Valle Claro, la recta del gasto contra personas corta el eje en $369$ pesos). El estimador de **regresión** deja que la pendiente sea otra: se corrige $\bar y$ por lo que $\bar x$ se desvió de $\bar X$, con un coeficiente $b$:

$$
\bar y_{lr}=\bar y+b\,(\bar X-\bar x).\tag{4.7}
$$

Con $b$ fijado de antemano, $\bar y_{lr}$ es insesgado para $\bar Y$: $E(\bar y_{lr})=\bar Y+b(\bar X-\bar X)=\bar Y$. La pregunta es qué $b$ da la menor varianza.

**Teorema 4.4** (el estimador de regresión y su varianza). Con $b=b_0$ fijo, $\operatorname{Var}(\bar y_{lr})=\frac{1-f}n\bigl(S_y^2+b_0^2S_x^2-2b_0S_{xy}\bigr)$, que es mínima en el **coeficiente de regresión de la población** $B=S_{xy}/S_x^2$, y vale entonces

$$
\operatorname{Var}(\bar y_{lr})=\frac{1-f}{n}\,S_y^2\,(1-\rho^2).\tag{4.8}
$$

Si $b$ se estima con la muestra, $\hat b=s_{xy}/s_x^2$ (el de mínimos cuadrados), el estimador $\bar y_{lr}=\bar y+\hat b(\bar X-\bar x)$ tiene, para $n$ grande, la misma varianza aproximada [(4.8)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-varreg) y un sesgo de orden $1/n$. Un estimador de ella es $\frac{1-f}{n(n-2)}\sum_i\bigl(y_i-\bar y-\hat b(x_i-\bar x)\bigr)^2$.

**Demostración · [Teorema 4.4](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#mue04-reg).** Con $b_0$ fijo, $\bar y-b_0\bar x$ es la media de la variable $y_i-b_0x_i$, así que $\operatorname{Var}(\bar y-b_0\bar x)=\frac{1-f}nS_{y-b_0x}^2=\frac{1-f}n(S_y^2+b_0^2S_x^2-2b_0S_{xy})$, y $\bar y_{lr}=(\bar y-b_0\bar x)+b_0\bar X$ difiere de eso en una constante. El factor entre paréntesis es un polinomio de segundo grado en $b_0$, con mínimo donde la derivada $2b_0S_x^2-2S_{xy}$ se anula: $b_0=S_{xy}/S_x^2=B$; en el mínimo vale $S_y^2-S_{xy}^2/S_x^2=S_y^2(1-\rho^2)$. Para $\hat b$ aleatoria, $\bar y+\hat b(\bar X-\bar x)-[\bar y+B(\bar X-\bar x)]=(\hat b-B)(\bar X-\bar x)$, el producto de dos cantidades de orden $1/\sqrt n$, es decir de orden $1/n$: es despreciable frente al término de orden $1/\sqrt n$, y por eso la varianza aproximada es la misma. Su esperanza no es cero (por eso el sesgo, de orden $1/n$), pero no crece con el error estándar. $\blacksquare$

∎

Esta fórmula resume el capítulo. La **razón** es la regresión con $b_0=R$, o sea una recta por el origen; como $B$ minimiza la varianza, **la regresión nunca es peor que la razón ni que la media simple** (que es la regresión con $b_0=0$). Y la ganancia es de tamaño $\rho^2$: con $\rho=0{,}85$, la varianza baja a $1-\rho^2=0{,}28$ de la de la media simple, sin condición de umbral. La razón solo iguala a la regresión cuando la recta de la población pasa por el origen (si $y_i=Rx_i$, la varianza de ambas es cero).

> **Laboratorio interactivo: Razón contra regresión: aleja la recta del origen y mira cuál estimador sigue siendo bueno**
>
> La población es sintética: el gasto es $a+bx$ más un ruido con desviación 250, con la $x$ verdadera de cada hogar de Valle Claro, que eliges: el número de personas ($b=320$ pesos por persona) o el ingreso ($b=0{,}40$ pesos de gasto por peso de ingreso). El control «ordenada $a$» sube o baja la recta sin cambiar su pendiente. Al lado se dibuja la nube de 300 hogares con la recta de la razón (por el origen) y la de regresión (con ordenada), y los histogramas de 2 000 estimaciones de la media con los tres estimadores. ¿Qué pasa con $a=0$? ¿Y con $a=1\,500$? ¿Cuál estimador se arruina y cuál no?
>
> La población es sintética: y = a + b · x + ruido (desviación 250), con la x real de Valle Claro: las personas del hogar (b = 320 pesos por persona) o su ingreso (b = 0,40 pesos de gasto por peso de ingreso). La razón supone que la recta pasa por el origen (y ∝ x); la regresión estima su propia ordenada. Al alejar la recta del origen, la razón se vuelve peor que la media simple mientras la regresión sigue estimando la recta verdadera.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-lab-3

*Diagrama: **El estimador de regresión.** Se ajusta con la muestra la pendiente $\hat b=s_{xy}/s_x^2$ y se corrige la media $\bar y$ por lo que $\bar x$ se desvió de $\bar X$. A la derecha, la corrección de la muestra de semilla 2026: $(\bar x,\bar y)=(2{,}05;\ 1\,015)$, con $\bar X=2{,}124$ conocido, da $\bar y_{lr}=1\,036{,}5$ contra $1\,049{,}3$ verdadero (el aleatorio simple daba $1\,015{,}0$).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-6))

**Con Valle Claro.** Con $n=400$, el error estándar de la regresión para el gasto medio es **14,72** pesos ($144\,815$ el del total), contra $19{,}54$ de la razón y $27{,}88$ del aleatorio simple: $0{,}279$ de la varianza, que es $1-\rho^2$ con $\rho=0{,}8493$. Con el ingreso como auxiliar, la regresión da $210\,029$ (contra $246\,410$ de la razón), y con las personas como auxiliar del ingreso, **$423\,695$**, un poco mejor que el $434\,587$ del simple, cuando la razón empeoraba a $592\,964$: la regresión usa la información auxiliar solo si sirve, y si no sirve, $\hat b$ se acerca a $0$ y se parece a la media simple. En la muestra de semilla 2026, $\hat b=301{,}5$, $\bar x=2{,}05$ (menos que $\bar X=2{,}124$) y la media corregida sube de $1\,015{,}0$ a $1\,036{,}5$, más cerca del valor verdadero $1\,049{,}3$.

*Diagrama: **Tres variables auxiliares, tres estimadores.** Error estándar del total con $n=400$ y muestreo aleatorio simple: gasto con personas ($274\,280$; $192\,201$; $144\,815$), gasto con ingreso ($274\,280$; $246\,410$; $210\,029$) e ingreso con personas ($434\,587$; $592\,964$; $423\,695$). La razón es peor que la media simple en el último caso; la regresión nunca lo es.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-7))

Entonces, ¿para qué usar la razón? Porque necesita menos: no estima ninguna pendiente, es un número con un significado inmediato (pesos por persona, rendimiento por hectárea) y funciona bien en muestras pequeñas con una relación casi proporcional, que es lo habitual cuando $x$ y $y$ miden «tamaño». Y es un caso particular de una idea más general, la de las **variables de control** (*control variates*) de las simulaciones: restar a una estimación una cantidad cuya esperanza se conoce (aquí, $b(\bar x-\bar X)$), con el coeficiente que minimiza la varianza (véase [Reducción de varianza](https://aaramirez.github.io/mate-simulacion/09-reduccion-de-varianza.html) en el curso de simulación).

## Razón y regresión en el muestreo estratificado: separados y combinados

Con el diseño estratificado del [cap. 3](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html), hay dos maneras de aplicar la razón. En la **separada** (*separate ratio estimator*, RS) se estima una razón en cada estrato, $\hat R_h=\bar y_h/\bar x_h$, y se combinan los resultados con las medias conocidas de cada estrato; en la **combinada** (*combined ratio estimator*, RC) se estima una sola razón con las medias estratificadas:

$$
\bar y_{RS}=\sum_{h=1}^LW_h\,\frac{\bar y_h}{\bar x_h}\,\bar X_h,\qquad
\bar y_{RC}=\frac{\bar y_{st}}{\bar x_{st}}\,\bar X,\quad \bar y_{st}=\sum_hW_h\bar y_h,\ \ \bar x_{st}=\sum_hW_h\bar x_h .\tag{4.9}
$$

(Son estimadores de la media; los del total son $N\bar y_{RS}$ y $N\bar y_{RC}$.) Con la separada hace falta conocer $\bar X_h$ en cada estrato; con la combinada solo hace falta $\bar X$ de toda la población. Las varianzas aproximadas, por la misma linealización, son

$$
\operatorname{Var}(\bar y_{RS})\approx\sum_hW_h^2\frac{1-f_h}{n_h}\,q_h(R_h),\qquad
\operatorname{Var}(\bar y_{RC})\approx\sum_hW_h^2\frac{1-f_h}{n_h}\,q_h(R),\tag{4.10}
$$

con $q_h(r)=S_{yh}^2+r^2S_{xh}^2-2rS_{xyh}$, $R_h=\bar Y_h/\bar X_h$ en cada estrato y $R=\bar Y/\bar X$ la razón de toda la población.

**Proposición 4.5** (separada contra combinada). La diferencia de las varianzas aproximadas de [(4.10)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-vsepcomb) es

$$
\operatorname{Var}(\bar y_{RC})-\operatorname{Var}(\bar y_{RS})\approx\sum_hW_h^2\frac{1-f_h}{n_h}\,S_{xh}^2\Bigl[(R-B_h)^2-(R_h-B_h)^2\Bigr],\qquad B_h=\frac{S_{xyh}}{S_{xh}^2}.\tag{4.11}
$$

Si las rectas por el origen de los estratos tienen pendientes $R_h$ muy distintas, la separada gana en varianza. Pero su sesgo es la suma de los $L$ sesgos de cada razón, de orden $\sum_hW_h/n_h$: no baja si se agregan estratos con pocos hogares cada uno, mientras que el de la combinada es de orden $1/n$.

**Demostración · [Proposición 4.5](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#mue04-sepcomb).** Cada $q_h$ es un polinomio de segundo grado en $r$ con mínimo en $B_h$ (el mismo argumento que en [Teorema 4.4](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#mue04-reg)), así que $q_h(r)=q_h(B_h)+S_{xh}^2(r-B_h)^2$. Al restar $q_h(R_h)$ de $q_h(R)$ queda $S_{xh}^2[(R-B_h)^2-(R_h-B_h)^2]$, y se suma con los pesos de [(4.10)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-vsepcomb). Para el sesgo, la razón separada es una razón dentro de cada estrato, con sesgo $\approx(1-f_h)(R_hS_{xh}^2-S_{xyh})/(n_h\bar X_h^2)$ por [Teorema 4.2](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#mue04-razon-aprox), y el estimador pondera esos sesgos con $W_h\bar X_h$; si cada estrato tiene pocos hogares, cada razón tiene un sesgo grande y los sesgos tienden a **sumarse con el mismo signo** (el de $R_hS_{xh}^2-S_{xyh}$) y no se compensan. La combinada, en cambio, es una sola razón de medias estratificadas, con sesgo del orden de la varianza de $\bar x_{st}$, que sí baja con $n$. $\blacksquare$

∎

*Diagrama: **Separada y combinada.** A la izquierda, una razón por estrato y se suman; a la derecha, una sola razón con las medias estratificadas. Abajo, Valle Claro con 20 estratos (las columnas de manzanas) y asignación proporcional: con 2 hogares por estrato la separada tiene un sesgo de $90{,}1$ pesos en el gasto medio, **mayor que su error estándar** ($70{,}1$), y la combinada, $4{,}1$. Con 20 hogares por estrato, $9{,}0$ y $0{,}3$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-8))

> **Laboratorio interactivo: Separado contra combinado: cambia el tamaño de muestra por estrato y mira cuál acumula más sesgo**
>
> Elige los estratos (las 20 columnas de manzanas o los 4 barrios), la variable auxiliar y el tamaño total $n$ (con al menos 2 hogares por estrato). El laboratorio sortea 4 000 muestras estratificadas con asignación proporcional y calcula en cada una la razón separada y la combinada del gasto medio, con histogramas, sesgo (con su error de simulación), desviación y raíz del error cuadrático medio (*mean squared error*, el sesgo al cuadrado más la varianza) de cada una. ¿Con cuántos hogares por estrato el sesgo de la separada pasa a ser más grande que su error estándar? ¿Y qué pasa con los barrios, que son pocos estratos grandes?
>
> Cada muestra reparte los n hogares en proporción al tamaño de cada estrato (al menos 2 por estrato) y estima el gasto medio con dos estimadores. El **separado** hace una razón en cada estrato, ȳ_h/x̄_h, y las combina: Σ W_h (ȳ_h/x̄_h) X̄_h. El **combinado** hace una sola razón con las medias estratificadas: (Σ W_hȳ_h)/(Σ W_hx̄_h) · X̄. Con pocos hogares por estrato, el separado acumula el sesgo de cada razón.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-lab-2

**Con Valle Claro.** Con los 4 barrios y $n=400$, las dos razones casi no se distinguen: error estándar del total $185\,473$ la separada y $182\,581$ la combinada (contra $192\,201$ de la razón sin estratos): los barrios apenas ayudan al gasto. Con 20 columnas como estratos, el número de hogares por estrato manda: con $n=400$ ($20$ por estrato) los errores estándar son $185\,013$ y $182\,285$; con $n=100$ ($5$ por estrato), $375\,861$ y $370\,320$, y con $n\approx40$ (2 por estrato) la separada tiene un sesgo de $90{,}1$ pesos contra $4{,}1$ de la combinada y una raíz del error cuadrático medio de $114{,}2$ contra $60{,}5$. Conviene la **separada** solo si cada estrato tiene muchos hogares (al menos unos $20$) y las razones $R_h$ son realmente distintas; en cualquier otro caso, la **combinada**. Con la regresión pasa lo mismo: la regresión separada ajusta una pendiente en cada estrato (y necesita muchos hogares en cada uno), la combinada ajusta una sola con los datos de todos.

## Ventajas y desventajas de cada estimador indirecto

*Diagrama: **El sesgo baja más rápido que el error.** Sesgo y error estándar de la razón estimada del gasto por persona, en porcentaje de la razón verdadera ($494{,}09$), con muestras de 5 a 320 hogares. El sesgo cae como $1/n$ (de $3{,}6\,\%$ a $0{,}05\,\%$) y el error estándar como $1/\sqrt n$ (de $19\,\%$ a $2{,}1\,\%$); el cociente sesgo sobre error baja de $0{,}21$ a $0{,}026$. Los puntos son 20 000 muestras simuladas por tamaño.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-9))

> **Laboratorio interactivo: El sesgo de la razón: simula con semilla fija muestras pequeñas y mira cómo el sesgo baja como $1/n$ y el error estándar como $1/\sqrt n$**
>
> Para cada tamaño $n=5,10,20,\dots,320$ se sortean 20 000 muestras aleatorias simples y se calcula la razón gasto por persona (o gasto por peso de ingreso). El laboratorio dibuja, en escalas logarítmicas, el sesgo de la fórmula [(4.4)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-sesgo) contra el observado, y el error estándar de [(4.3)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-var) contra la desviación observada; abajo, el cociente sesgo sobre error. ¿Qué pendiente tiene cada recta? ¿Con qué $n$ el sesgo es menos del $5\,\%$ del error estándar?
>
> Para cada n de 5 a 320 se sortean 20 000 muestras aleatorias simples de hogares y se calcula la razón R̂ = ȳ/x̄ del gasto por unidad de la variable auxiliar. Las dos gráficas están en porcentaje de la razón verdadera R: el sesgo baja como 1/n y el error estándar como 1/√n, de modo que el sesgo es cada vez menos importante frente al error.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-lab-4

**La razón.** Es sencilla, tiene un significado concreto, y con una relación casi proporcional gana a la media simple. Pero tiene un sesgo de orden $1/n$ (despreciable con $n$ grande, delicado con $n$ chico y más cuando hay estratos), exige $\rho>C_x/(2C_y)$ y supone que $y\approx Rx$: si la recta de la población no pasa cerca del origen, pierde. **La regresión.** Nunca es peor en varianza (aproximada), no exige condición, y admite varias variables auxiliares (regresión múltiple). Pero hay que estimar $\hat b$, lo que añade un sesgo de orden $1/n$, y es más delicada con muestras pequeñas (con $n=10$ puede salir $\hat b$ ajustada a un par de puntos, y si todos los hogares tienen las mismas personas, no existe). **Las dos** necesitan el total o la media de la auxiliar para toda la población, medidos sin error (un total desactualizado inyecta un sesgo que no baja con $n$), y son sensibles a unidades con valores extremos de $x$, que dominan $\bar X/\bar x$ y $\hat b$. **Ninguna** repara la no respuesta ni un marco malo (cap. 9). Y el error estándar de las fórmulas es aproximado, de primer orden: con $n$ pequeño hay que simular (como en el laboratorio) o remuestrear.

*Diagrama: **Resumen de los tres estimadores de la media.** Qué necesita cada uno, su sesgo, su varianza aproximada y cuándo conviene: la media simple no necesita nada; la razón y la regresión necesitan $\bar X$ de toda la población; la razón conviene si la relación es casi proporcional y $\rho>C_x/(2C_y)$; la regresión, siempre que haya relación lineal.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#04-diagrama-10))

Los estimadores indirectos son la herramienta central del **muestreo doble** ([cap. 8](https://aaramirez.github.io/mate-muestreo/08-muestreo-doble.html)), donde $\bar X$ no se conoce de un censo sino que se estima con una muestra grande y barata de la variable auxiliar, y de la **calibración** de pesos ([cap. 9](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html)), que generaliza la regresión a muchos totales conocidos a la vez.

### Práctica (en la terminal): Simula en NumPy gasto con personas en Valle Claro y compara media simple, razón y regresión en 5 000 muestras, con tamaños pequeños y grandes y con poblaciones sintéticas de correlación baja, media y alta

Vas a sacar 5 000 muestras con cada tamaño y comparar el sesgo y la raíz del error cuadrático medio de los tres estimadores. Trabaja en la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html), con el entorno activado (allí están `poblacion.py` y el entorno con NumPy, pandas y Matplotlib):

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. Guarda este programa como `razon_regresion.py` en la carpeta.

```
"""Estimadores de razón y de regresión en Valle Claro: sesgo, error y cuándo ganan a la media simple.
Uso: python razon_regresion.py   (en la carpeta muestreo, con el entorno activado; escribe razon_regresion.png)"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from poblacion import ciudad

df = pd.DataFrame(ciudad())
N = len(df)
rng = np.random.default_rng(2026)

def tres(y, x, idx, Xbar):
    """Media simple, razón y regresión de la media de y con la muestra idx y la media X conocida."""
    ym, xm = y[idx].mean(), x[idx].mean()
    vx = x[idx].var(ddof=1)
    b = np.cov(x[idx], y[idx])[0, 1] / vx if vx > 0 else 0.0   # si todos los hogares tienen las mismas personas no hay recta que ajustar
    return ym, ym / xm * Xbar, ym + b * (Xbar - xm)

def simula(y, x, n, repeticiones=5000):
    Xbar = x.mean()
    est = np.array([tres(y, x, rng.choice(N, n, replace=False), Xbar) for _ in range(repeticiones)])
    sesgo = est.mean(axis=0) - y.mean()
    ee = est.std(axis=0, ddof=1)
    return sesgo, ee, np.sqrt(sesgo**2 + ee**2)

def umbral(y, x):
    rho = np.corrcoef(x, y)[0, 1]
    return rho, (x.std(ddof=1) / x.mean()) / (2 * y.std(ddof=1) / y.mean())

y, x = df["gasto"].to_numpy(float), df["personas"].to_numpy(float)
rho, u = umbral(y, x)
print(f"Gasto con personas: rho = {rho:.4f}, umbral C_x/(2 C_y) = {u:.4f}, R = {y.mean() / x.mean():.2f}")

print("\nCiudad real, gasto con personas (5 000 muestras, media del gasto)")
print(f"{'n':>5} {'estimador':<14} {'sesgo':>8} {'EE':>8} {'raiz ECM':>9}")
for n in (10, 40, 400):
    s, e, r = simula(y, x, n)
    for nom, a, b, c in zip(("media simple", "razon", "regresion"), s, e, r):
        print(f"{n:>5} {nom:<14} {a:>8.2f} {b:>8.2f} {c:>9.2f}")

print("\nPoblaciones sinteticas con la misma media y desviacion del gasto, n = 100")
print(f"{'rho':>5} {'umbral':>7} {'EE media':>9} {'EE razon':>9} {'EE regr.':>9}")
zx = (x - x.mean()) / x.std(ddof=1)
ze = rng.standard_normal(N)
ze = (ze - ze.mean()) / ze.std(ddof=1)
ze -= (ze @ zx / (N - 1)) * zx            # sin correlacion con zx
ze /= ze.std(ddof=1)
res = {}
for r0 in (0.3, 0.6, 0.9):
    ys = y.mean() + y.std(ddof=1) * (r0 * zx + np.sqrt(1 - r0**2) * ze)
    s, e, _ = simula(ys, x, 100, 3000)
    res[r0] = e
    print(f"{r0:>5.1f} {umbral(ys, x)[1]:>7.3f} {e[0]:>9.2f} {e[1]:>9.2f} {e[2]:>9.2f}")

fig, ax = plt.subplots(figsize=(7, 4))
rs = list(res)
for j, (nom, c) in enumerate((("media simple", "gray"), ("razón", "tab:blue"), ("regresión", "tab:purple"))):
    ax.bar(np.arange(3) + 0.27 * (j - 1), [res[r][j] for r in rs], width=0.27, label=nom, color=c)
ax.set_xticks(range(3), [f"ρ = {r}" for r in rs])
ax.set_ylabel("error estándar de la media del gasto (n = 100)")
ax.legend()
fig.tight_layout()
fig.savefig("razon_regresion.png", dpi=130)
print("\nFigura guardada en razon_regresion.png")
```

2. Ejecútalo (tarda unos 15 segundos):

```
python razon_regresion.py
```

**Qué observar:** que con $n=400$ las desviaciones observadas, $27{,}97$; $19{,}76$ y $14{,}88$ (media simple, razón y regresión), se acercan a los errores estándar de la teoría, $27{,}88$; $19{,}54$ y $14{,}72$, y que el sesgo de la razón es pequeño ($0{,}51$ pesos, el $2{,}6\,\%$ de su error). Con $n=10$ el sesgo de la razón es de $19{,}03$ pesos, el $14\,\%$ de su error estándar de $131{,}94$, y por eso la **raíz del error cuadrático medio** ($133{,}31$) casi no se distingue de la desviación: el sesgo apenas suma al error aun siendo grande en términos relativos; la regresión queda en $104{,}58$ con un sesgo de $0{,}30$. En las poblaciones sintéticas con $n=100$, la razón pierde contra la media simple si $\rho=0{,}3$ ($79{,}07$ contra $57{,}04$) y pierde poco en $\rho=0{,}6$ ($61{,}95$ contra $56{,}06$), porque está justo bajo el umbral, $0{,}655$; con $\rho=0{,}9$ gana de lejos ($34{,}01$). La regresión nunca pierde: $54{,}91;\ 45{,}76$ y $24{,}84$. La figura de barras queda en `razon_regresion.png`.

> **En la práctica.** **Dónde se usan.** La razón es el estimador natural de los **rendimientos** (toneladas por hectárea, ventas por empleado, gasto por persona) y de las **razones de dos totales** (tasa de desempleo, precio medio): casi todas las encuestas oficiales las estiman con linealización o con réplicas, y los paquetes la traen lista: `survey::svyratio` en R, y el paquete `samplics` en Python. Las encuestas agrícolas estiman el rendimiento con el área sembrada conocida como auxiliar; las encuestas económicas, las ventas con el número de empleados del directorio; las de hogares, los totales con las proyecciones de población por edad y sexo, que son una regresión o una calibración con totales conocidos (el [cap. 9](https://aaramirez.github.io/mate-muestreo/09-marcos-imperfectos-y-errores-ajenos.html) las retoma). La auditoría estima el error total en el valor de libros con una razón sobre el valor registrado, y la regresión se usa cuando el error no es proporcional al monto.

## Ejercicios

**Ejercicio 4.1** ★☆☆. De Valle Claro ($X=20\,893$ personas, $N=9\,838$ hogares) se sortearon $5$ hogares con gastos $800;\ 1\,200;\ 600;\ 1\,500;\ 900$ y personas $2;\ 3;\ 1;\ 4;\ 2$. Calcula el estimador directo y el de razón del total del gasto. ¿Cuál es mayor y por qué?

**Pista.** $\hat R=\bar y/\bar x$ y $\hat Y_R=\hat RX$; compara $\bar x$ con $\bar X=2{,}124$.

**Solución.** $\bar y=1\,000$ y $\bar x=2{,}4$. Directo: $N\bar y=9\,838\,000$. Razón: $\hat R=1\,000/2{,}4=416{,}67$ y $\hat Y_R=416{,}67\cdot20\,893=8\,705\,417$. La razón da menos porque la muestra trajo más personas por hogar ($2{,}4$) que la ciudad ($2{,}124$): el gasto de la muestra está inflado, y la razón lo corrige.

**Ejercicio 4.2** ★☆☆. Una población tiene $C_x=0{,}5$ y $C_y=0{,}4$, con $\rho=0{,}5$. ¿Le gana la razón a la media simple? ¿Cuántas veces la varianza?

**Pista.** Compara $\rho$ con $C_x/(2C_y)$ y calcula $1+k^2-2k\rho$ con $k=C_x/C_y$.

**Solución.** El umbral es $0{,}5/(2\cdot0{,}4)=0{,}625>0{,}5$: la razón **pierde**. Con $k=1{,}25$, $1+1{,}5625-1{,}25=1{,}3125$: tiene $31\,\%$ más varianza que la media simple. La regresión, en cambio, tendría $1-\rho^2=0{,}75$.

**Ejercicio 4.3** ★☆☆. Con la muestra del ejercicio 1, el coeficiente de regresión estimado es $\hat b=300$. Calcula $\bar y_{lr}$ para el gasto medio.

**Pista.** $\bar y_{lr}=\bar y+\hat b(\bar X-\bar x)$ con $\bar X=20\,893/9\,838$.

**Solución.** $\bar y_{lr}=1\,000+300\,(2{,}1237-2{,}4)=1\,000-82{,}9=917{,}1$ pesos: la regresión también corrige hacia abajo, y con la corrección de la razón ($\hat R\bar X=884{,}9$) queda en el mismo orden.

**Ejercicio 4.4** ★★☆. Con los datos de Valle Claro ($S_y^2=324\,088$, $S_d^2=159\,141$, $\rho=0{,}8493$, $\bar y$ con $f=100/9\,838$), calcula el error estándar del gasto medio con $n=100$ para la media simple, la razón y la regresión.

**Pista.** $\operatorname{Var}=(1-f)S^2/n$ con $S^2=S_y^2,\ S_d^2,\ S_y^2(1-\rho^2)$.

**Solución.** $1-f=0{,}98983$. Media simple: $0{,}98983\cdot324\,088/100=3\,207{,}9$, error estándar $56{,}64$. Razón: $0{,}98983\cdot159\,141/100=1\,575{,}2$, error $39{,}69$. Regresión: $3\,207{,}9\cdot0{,}2788=894{,}2$, error $29{,}90$. Cada error es unas $2$ veces el de $n=400$ ($27{,}88$; $19{,}54$; $14{,}72$), como corresponde a $1/\sqrt n$ con un cuarto de la muestra.

**Ejercicio 4.5** ★★☆. ¿Qué tamaño de muestra hace falta para estimar el gasto medio de Valle Claro con un error estándar de $10$ pesos, con la media simple, con la razón y con la regresión? Usa $n=n_0/(1+n_0/N)$ con $n_0=S^2/V$.

**Pista.** $V=100$; $S^2$ vale $324\,088$, $159\,141$ y $324\,088\cdot0{,}2788$.

**Solución.** Media simple: $n_0=3\,240{,}9$ y $n=3\,240{,}9/1{,}3294=2\,438$. Razón: $n_0=1\,591{,}4$ y $n=1\,370$. Regresión: $n_0=903{,}4$ y $n=827$. Con el mismo error, la razón ahorra unas $1\,070$ entrevistas y la regresión unas $1\,610$: poner a trabajar el censo cuesta menos que salir a campo.

**Ejercicio 4.6** ★★☆. Demuestra que, para cualquier muestra, $\operatorname{Cov}(\hat R,\bar x)=\bar X\,(R-E(\hat R))$ y concluye la cota [(4.5)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-cota). Aplícala con $C_x=0{,}71$, $n=20$ y $N=9\,838$.

**Pista.** $\hat R\bar x=\bar y$ y $E(\bar y)=R\bar X$.

**Solución.** $\operatorname{Cov}(\hat R,\bar x)=E(\hat R\bar x)-E(\hat R)E(\bar x)=E(\bar y)-E(\hat R)\bar X=R\bar X-E(\hat R)\bar X$. Luego $|\text{sesgo}|=|\operatorname{Cov}(\hat R,\bar x)|/\bar X\le\sigma_{\hat R}\sigma_{\bar x}/\bar X=\sigma_{\hat R}C_x\sqrt{(1-f)/n}$ por Cauchy-Schwarz. Con $n=20$: $0{,}71\sqrt{0{,}998/20}=0{,}16$: el sesgo puede ser hasta el $16\,\%$ del error estándar. (La simulación de Valle Claro, con $n=20$, da $0{,}10$.)

**Ejercicio 4.7** ★★★. Si la población cumple exactamente $y_i=a+bx_i$ con $a\ne0$, demuestra que la varianza aproximada de la razón vale $\frac{1-f}na^2C_x^2$ y que la de la regresión es cero. ¿Para qué $a$ pierde la razón contra la media simple, si $S_y=bS_x$?

**Pista.** Con $y=a+bx$, $R=a/\bar X+b$ y $d_i=a+(b-R)x_i=-\frac{a}{\bar X}(x_i-\bar X)$.

**Solución.** $R=\bar Y/\bar X=(a+b\bar X)/\bar X$, de modo que $b-R=-a/\bar X$ y $d_i=a-(a/\bar X)x_i=-(a/\bar X)(x_i-\bar X)$. Entonces $S_d^2=a^2S_x^2/\bar X^2=a^2C_x^2$ y la varianza es $\frac{1-f}na^2C_x^2$. En la regresión, $\rho=1$ y $1-\rho^2=0$. La media simple tiene varianza $\frac{1-f}nb^2S_x^2$; la razón pierde si $a^2C_x^2>b^2S_x^2$, es decir $a^2>b^2\bar X^2$ o $|a|>b\bar X$: cuando la ordenada pesa más que la parte proporcional de la media. (Es lo que se ve en el laboratorio de la recta alejada del origen.)

**Ejercicio 4.8** ★★★. Demuestra [(4.11)](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html#eq:mue04-difsc) y usa el resultado para decidir cuándo la razón combinada gana a la separada en varianza aproximada. ¿Cómo cambia la conclusión si en todos los estratos la relación pasa por el origen ($B_h=R_h$)?

**Pista.** Completa el cuadrado en $q_h(r)$.

**Solución.** Con $q_h(r)=S_{yh}^2+r^2S_{xh}^2-2rS_{xyh}=S_{xh}^2(r-B_h)^2+S_{yh}^2(1-\rho_h^2)$ se obtiene la diferencia por estrato $S_{xh}^2[(R-B_h)^2-(R_h-B_h)^2]$, sumada con los pesos $W_h^2(1-f_h)/n_h$. La combinada gana si $|R-B_h|<|R_h-B_h|$ en los estratos que más pesan: si la razón común está más cerca de la recta del estrato que la propia razón del estrato (lo que ocurre cuando las rectas de los estratos tienen ordenada grande y las $R_h$ difieren poco entre sí). Si $B_h=R_h$ (rectas por el origen), $q_h(R_h)=q_h(B_h)$ es el mínimo, y la **separada gana siempre** en varianza, tanto más cuanto más difieran las $R_h$ entre sí; lo que cuesta es el sesgo.

## Con la IA

### Prompt para la IA: Revisa mi estimador con variable auxiliar

```
Te paso el marco con las variables que conozco de toda la población (con sus totales) y la variable que voy a medir en la muestra. Calcula para mi problema la correlación $\rho$, los coeficientes de variación $C_x$ y $C_y$ y el umbral $C_x/(2C_y)$, y dime, en este orden: si la razón le gana a la media simple, si la relación pasa cerca del origen, cuánto mejora la regresión, qué tan grande es el sesgo de la razón con mi $n$ (con la cota $C_x\sqrt{(1-f)/n}$), y si conviene el estimador separado o el combinado con mis estratos. Si algo no se puede calcular con lo que te di, dime qué dato falta y de dónde sacarlo.
```

## La idea clave

Si el total de una variable auxiliar $x$ se conoce en toda la población, la media de la muestra se corrige por lo que $\bar x$ se desvió de $\bar X$. La **razón** lo hace con $\hat R=\bar y/\bar x$ y tiene varianza aproximada $(1-f)S_d^2/n$, con $S_d^2=S_y^2+R^2S_x^2-2RS_{xy}$, y un sesgo de orden $1/n$ que no pasa de $C_x\sqrt{(1-f)/n}$ veces su error estándar; le gana a la media simple si y solo si $\rho>C_x/(2C_y)$. La **regresión** corrige con $\hat b$ y tiene varianza aproximada $(1-f)S_y^2(1-\rho^2)/n$: nunca es peor que la razón ni que la media simple. Con estratos, la razón separada tiene un sesgo que no baja con $n$ si los estratos son muchos y pequeños; la combinada, uno de orden $1/n$. En Valle Claro, con $n=400$, el error estándar del gasto medio baja de $27{,}88$ a $19{,}54$ (razón) y $14{,}72$ (regresión), con las personas como auxiliar; con las personas como auxiliar del ingreso, la razón empeora.

*Si se conoce una variable auxiliar en toda la población, se corrige la estimación por lo que la muestra se desvió en ella.*

## Pruébate

### Pruébate

- **¿Qué distingue una variable auxiliar de la variable de interés?**
  Respuesta: La auxiliar se mide en la muestra **y** se conoce su total en toda la población por otra fuente; la de interés solo se conoce en la muestra.
- **¿Por qué el estimador de razón tiene sesgo y el de la media simple no?**
  Respuesta: Porque $\hat R=\bar y/\bar x$ es un cociente de variables aleatorias y $E(\bar y/\bar x)\ne E(\bar y)/E(\bar x)$; el sesgo es de orden $1/n$.
- **¿Cuándo la razón le gana a la media simple?**
  Respuesta: Si y solo si $\rho>C_x/(2C_y)$.
- **¿Qué recta usa la razón y cuál la regresión?**
  Respuesta: La razón, una recta por el origen con pendiente $\bar y/\bar x$; la regresión, una recta con ordenada propia y pendiente $\hat b=s_{xy}/s_x^2$.
- **¿Por qué la regresión nunca es peor que la razón?**
  Respuesta: Porque la razón es la regresión con el coeficiente fijado en $R$, y el coeficiente $B$ de la regresión es el que minimiza la varianza.
- **¿Cuándo es preferible la razón combinada a la separada?**
  Respuesta: Cuando hay muchos estratos con pocos hogares (el sesgo de la separada se suma) o las razones de los estratos son parecidas.
- **¿Qué pasa con el sesgo y con el error estándar de la razón cuando $n$ se multiplica por $64$?**
  Respuesta: El sesgo baja unas $64$ veces y el error estándar, $8$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el estimador de razón de Hartley-Ross y cuándo es exactamente insesgado?
   Pista: busca «Hartley Ross unbiased ratio estimator».
2. ¿Cómo se corrige el sesgo de la razón con jackknife o con el estimador de Quenouille?
   Pista: busca «jackknife ratio estimator bias Quenouille».
3. ¿Cómo se estima una razón dentro de un grupo (la de los hogares de La Loma, por ejemplo) cuando el tamaño del grupo en la muestra es aleatorio?
   Pista: busca «ratio estimation domain subpopulation survey».
4. ¿Qué es el estimador asistido por un modelo (*model-assisted*) y qué pasa con la insesgadez si el modelo está mal?
   Pista: busca «model-assisted survey estimation».
5. ¿Cómo se estima la varianza de la razón con réplicas en lugar de la fórmula de linealización?
   Pista: busca «balanced repeated replication ratio estimator variance».

## Para saber más

### Para saber más

- [Ratio estimator](https://en.wikipedia.org/wiki/Ratio_estimator) · definición, sesgo y varianza aproximada, en inglés
- [Taylor expansions for the moments of functions of random variables](https://en.wikipedia.org/wiki/Taylor_expansions_for_the_moments_of_functions_of_random_variables) · el desarrollo de primer y segundo orden de la linealización, en inglés
- [Delta method](https://en.wikipedia.org/wiki/Delta_method) · la técnica general detrás de la varianza aproximada de la razón, en inglés
- [Control variates](https://en.wikipedia.org/wiki/Control_variates) · la misma idea en simulación, en inglés
- [survey: Analysis of Complex Survey Samples](https://cran.r-project.org/package=survey) · el paquete de R de Lumley con svyratio y la regresión con diseños complejos
- [samplics](https://samplics-org.github.io/samplics/) · el paquete de Python con estimadores de razón y de regresión para muestras complejas

---

# Muestreo sistemático

*Un sistemático de 410 hogares de Valle Claro, uno de cada 24 en el orden del registro, tiene un error estándar de $31{,}68$ pesos para el ingreso medio. Un aleatorio simple del mismo tamaño tiene $43{,}61$. Si el marco se ordena de menor a mayor ingreso, el sistemático baja a $6{,}67$: casi no se equivoca. En una calle de 240 casas con una esquina comercial cada diez, en cambio, el paso $k=10$ da un error de $461$ pesos contra $95$ del aleatorio simple, y el paso $k=7$ da $38$. Es el mismo procedimiento (un arranque al azar y luego uno de cada $k$) con resultados opuestos, y todo depende de cómo está ordenado el marco. Este capítulo muestra por qué: el sistemático es una muestra de un solo conglomerado (*cluster*), su varianza es la de elegir uno entre $k$ conjuntos posibles, y se calcula con la correlación entre las unidades de una misma muestra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html) exige una lista numerada y un generador de números aleatorios; el [cap. 3](https://aaramirez.github.io/mate-muestreo/03-muestreo-estratificado.html) exige además armar los estratos. A veces nada de eso está a mano: el marco es un archivero, una fila de personas, la cinta de una línea de producción. Para esos casos hay un procedimiento más sencillo que cualquier sorteo: elegir un **arranque** al azar y, desde ahí, tomar una unidad de cada $k$. Es el **muestreo sistemático** (*systematic sampling*), y es probablemente el diseño más usado fuera de los libros, porque se puede hacer con una regla y la mano. Este capítulo muestra lo que se gana y lo que se arriesga, con las dos cosas demostradas.

**Observación 5.1** (La encuesta de Valle Claro). Seguimos con la encuesta de hogares de Valle Claro, una ciudad **ficticia** (como se dijo en el [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html)): $N=9\,838$ hogares en 200 manzanas y 4 barrios, ingreso medio $\bar Y=1\,493{,}82$ pesos y $S=902{,}01$. El marco es el registro de hogares del último censo, que viene **en su orden de captura**: primero los barrios (La Loma, Norte, Centro y Sur), dentro de cada uno las manzanas y dentro de cada manzana los hogares. Ese orden, que nadie diseñó para el muestreo, es el que el sistemático va a aprovechar. Para ver un caso extremo se usa también una calle de juguete de 240 casas, que se construye aparte y no es la ciudad.

*Diagrama: **Seleccionar un sistemático.** Cuatro pasos: tener el marco en un orden fijo, calcular el paso $k=\lfloor N/n\rfloor$ a partir del tamaño deseado, sortear el arranque $r$ entre 1 y $k$ y recorrer $r, r+k, r+2k,\dots$. Si $N$ no es múltiplo de $k$, el tamaño de la muestra es $\lfloor N/k\rfloor$ o ese número más uno, según el arranque. Abajo, Valle Claro: $k=24$, $r=21$ (semilla 2026) y 410 hogares.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-1))

## Descripción y selección

> **Imagínalo así.** Una inspectora revisa los reportes que llegan al buzón de una oficina. En lugar de sacar papeles al azar, cuenta hasta cinco y revisa uno, y sigue contando. Lo único que dejó al azar fue **con cuál empezó a contar**, y eso decide todo lo demás.

Sea un marco con $N$ unidades numeradas $1,\dots,N$ en un orden fijo. El **paso** (*sampling interval*) es un entero $k$, y el **arranque** (*random start*) $r$ se sortea con la misma probabilidad entre $1,\dots,k$. La muestra es

$$
s_r=\{r,\ r+k,\ r+2k,\ \dots\}\cap\{1,\dots,N\}.\tag{5.1}
$$

Para un tamaño deseado $n$ se toma $k=\lfloor N/n\rfloor$. En Valle Claro, con $n\approx400$, $k=\lfloor 9\,838/400\rfloor=24$, y con el arranque $r=21$ que sale de `default_rng(2026)` la muestra es la de los hogares 21, 45, 69, … hasta el 9 837.

Los $k$ arranques posibles definen $k$ muestras disjuntas que juntas cubren el marco: la clase de residuo $r$ módulo $k$. Esto es todo el diseño. Hay solo $k$ muestras posibles (24 en Valle Claro, contra los $\binom{9838}{410}$ del MAS, *simple random sampling*, o muestreo aleatorio simple), y la figura siguiente las muestra para un marco de juguete.

*Diagrama: **Las $k$ muestras posibles.** Un marco de 40 unidades con $k=5$: cada arranque $r=1,\dots,5$ da una muestra de 8 unidades repartidas por todo el marco, y las cinco muestras son disjuntas y cubren las 40 unidades. Elegir el arranque al azar es sortear una de esas cinco con probabilidad $1/5$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-2))

**Proposición 5.2** (probabilidades de inclusión del sistemático). Si $N=nk$, toda muestra tiene exactamente $n$ unidades, $\pi_i=1/k$ para todo $i$, y $\pi_{ij}=1/k$ si $i\equiv j \pmod k$ y $\pi_{ij}=0$ en otro caso.

**Demostración · [Proposición 5.2](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-inclusion).** La unidad $i$ está en la muestra si y solo si $r\equiv i\pmod k$, que ocurre con probabilidad $1/k$. Dos unidades están en la misma muestra si y solo si tienen el mismo residuo módulo $k$, y entonces están juntas con probabilidad $1/k$ (la de su arranque común); si tienen residuos distintos no pueden estar juntas jamás. Cada clase tiene $N/k=n$ unidades. $\blacksquare$

∎

El segundo resultado es el que más importa del capítulo: **$\pi_{ij}=0$ para casi todas las parejas**. El estimador de varianza de Horvitz-Thompson del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html) necesita $\pi_{ij}>0$ para todo par que pueda aparecer, y aquí no lo cumple: dos unidades de arranques distintos no pueden estar juntas. Esa es la raíz de que no se pueda estimar la varianza sin sesgo con una sola muestra, como se demuestra más abajo.

**Cuando $N$ no es múltiplo de $k$.** En Valle Claro, $9\,838=24\cdot409+22$: 22 arranques dan 410 hogares y 2 dan 409, así que el tamaño no es fijo. No es grave, pero cambia el estimador del total (se ve en la sección siguiente). Dos remedios clásicos: tomar un $k$ que divida a $N$, o el **sistemático circular** (*circular systematic sampling*), que sortea el arranque entre $1,\dots,N$ y da la vuelta al final del marco, lo que fija el tamaño en $n$.

**Dónde sirve.** Se aplica sin lista numerada completa (una fila, un archivero, un flujo de piezas) y con un solo número aleatorio. Reparte la muestra sobre todo el marco, de modo que si el orden tiene que ver con lo que se mide, funciona como un estratificado sin armar estratos:

*Diagrama: **Tres diseños sobre el mismo mapa.** Con unos 100 hogares: el aleatorio simple deja manzanas sin ningún hogar y zonas apretadas, el estratificado por barrio fija cuántos hogares hay en cada barrio, y el sistemático de paso 96 en el orden del registro recorre todo el mapa de forma pareja, porque el registro va barrio por barrio y manzana por manzana.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-3))

Las desventajas son dos. La primera es la **periodicidad**: si el marco tiene un ciclo cuyo período coincide con el paso, la muestra ve siempre la misma fase del ciclo (sección 4). La segunda es la **varianza**: como $\pi_{ij}=0$ para casi todos los pares, no hay un estimador insesgado de su varianza con una sola muestra (sección 3), y hay que aproximarla (sección 5).

> **Laboratorio interactivo: Todas las muestras sistemáticas: con N = 60 y k = 6, mira las seis muestras posibles, sus promedios y por qué la varianza es la de elegir un solo conglomerado**
>
> En una población de juguete de 60 unidades (no es la ciudad) muestras una a una las muestras sistemáticas posibles. Primero predices qué población (con tendencia, al azar o periódica) hará más variables los seis promedios y luego lo compruebas. Cuando están las $k$ muestras a la vista, la lectura da la varianza exacta, la del aleatorio simple y la comprobación con la fórmula de $\rho_w$ de [(5.5)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-varrho). ¿Con qué paso, entre los divisores de 60, el sistemático de la población con tendencia es mejor, y con cuál el de la periódica es peor?
>
> Una población de juguete de N = 60 unidades (no es Valle Claro), con k = 6: seis muestras posibles de n = 10, una por arranque. Muestra una por una y mira dónde caen sus promedios: elegir el arranque al azar es sortear **una** de esas seis muestras, como se sortea un conglomerado. La varianza del estimador es la de esos seis promedios alrededor de la media verdadera. Al terminar se ve que coincide con la fórmula con la correlación intramuestral ρ_w.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-lab-3

## Total, promedio y proporción: estimadores puntuales y por intervalos

Para un total $Y$, un promedio $\bar Y$ y una proporción $P$, los estimadores del sistemático son los de siempre con la información de la muestra $s_r$:

$$
\hat Y=k\sum_{i\in s_r}y_i,\qquad \hat{\bar Y}=\bar y=\frac1n\sum_{i\in s_r}y_i,\qquad \hat P=p=\frac1n\sum_{i\in s_r}y_i\ \ (y_i\in\{0,1\}).\tag{5.2}
$$

El primero es el de Horvitz-Thompson con $\pi_i=1/k$: pesa cada hogar por $k$, y por eso vale para cualquier $N$.

**Proposición 5.3** (insesgadez del sistemático). $\hat Y=k\sum_{s_r}y_i$ es insesgado para $Y$, aunque $N$ no sea múltiplo de $k$. Si $N=nk$, $\bar y$ es insesgado para $\bar Y$ y $p$ para $P$.

**Demostración · [Proposición 5.3](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-insesgado).** Las $k$ muestras son una partición del marco con $Y=\sum_{r=1}^k Y_r$, donde $Y_r=\sum_{i\in s_r}y_i$, y cada una sale con probabilidad $1/k$. Entonces $E(\hat Y)=\sum_r\frac1k\,kY_r=\sum_rY_r=Y$. Si $N=nk$ todas las muestras tienen $n$ unidades y $E(\bar y)=\sum_r\frac1k\frac{Y_r}{n}=\frac{Y}{nk}=\bar Y$. La proporción es el caso $y_i\in\{0,1\}$. $\blacksquare$

∎

Si $N$ no es múltiplo de $k$ el promedio muestral $\bar y=\hat Y/n_r$ tiene un sesgo de orden $1/N$ (es una razón con denominador aleatorio) y suele preferirse $\hat Y/N$ para la media; la diferencia es mínima con $n$ grande.

**Los intervalos.** El intervalo de confianza usual es $\bar y\pm z_{1-\alpha/2}\sqrt{\hat v}$, con $\hat v$ una estimación de la varianza. Dos precauciones. La primera: el error estándar hay que **estimarlo** (sección 5), y con una sola muestra cualquier estimador lo hace con sesgo. La segunda: $\bar y$ no tiene una distribución continua, sino que toma exactamente $k$ valores posibles, cada uno con probabilidad $1/k$; con $k=24$ la aproximación normal es una convención, no un teorema. Para verlo, los 24 promedios de Valle Claro:

*Diagrama: **Los 24 promedios posibles.** El ingreso medio de las 24 muestras sistemáticas de Valle Claro con $k=24$ en el orden del registro, junto a la media verdadera $1\,493{,}82$ y las bandas de $\pm1{,}96$ errores estándar: $62{,}1$ pesos para el sistemático (exacto) y $85{,}5$ para un aleatorio simple del mismo tamaño. El arranque sorteado, $r=21$, dio $1\,470{,}37$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-4))

**Ejemplo 5.4** (la muestra de 410 hogares). Con $r=21$: $n=410$, $\bar y=1\,470{,}37$ pesos, $s=917{,}07$, total estimado $k\sum y=14\,468\,400$ (el verdadero es $14\,696\,200$) y proporción con internet $p=0{,}5854$ (la verdadera es $0{,}5828$). Con la fórmula del aleatorio simple, el error estándar estimado es $44{,}34$ y el intervalo del 95 % es $[1\,383{,}5;\,1\,557{,}3]$. Con las diferencias sucesivas (*successive differences*, sección 5) es $38{,}32$ y el intervalo $[1\,395{,}3;\,1\,545{,}5]$. Los dos contienen a $1\,493{,}82$. El error estándar **exacto** del diseño, que solo se conoce porque la ciudad es conocida, es $31{,}68$: los dos estimadores lo sobrestiman, como se verá.

## La varianza como la de un muestreo de una sola muestra de conglomerados

Como el sistemático es **un** conglomerado elegido entre $k$, su varianza es la de un muestreo de una sola unidad primaria. En el [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html) se estudia el muestreo por conglomerados con más de una unidad; aquí se necesita solo el caso de uno. Con $N=nk$:

**Teorema 5.5** (varianza del sistemático). Sean $\bar y_r$ el promedio de la muestra con arranque $r$ y $\bar Y$ la media de la población. Entonces

$$
\operatorname{Var}(\bar y)=\frac1k\sum_{r=1}^k(\bar y_r-\bar Y)^2 .\tag{5.3}
$$

**Demostración · [Teorema 5.5](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-varianza).** $\bar y$ toma el valor $\bar y_r$ con probabilidad $1/k$ y su esperanza es $\bar Y$ (proposición [Proposición 5.3](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-insesgado)); la varianza de una variable discreta es el promedio de los desvíos al cuadrado respecto de su esperanza. $\blacksquare$

∎

Esa fórmula es exacta y sin aproximación, pero exige conocer las $k$ muestras: sirve para la ciudad de los laboratorios y no en la práctica. La forma útil la da la correlación dentro de la muestra.

Se define la **correlación intramuestral** (*intra-sample correlation*, o intraclase) como la correlación de los desvíos de dos unidades distintas de una misma muestra, promediada sobre las muestras y sobre los pares:

$$
\rho_w=\frac{\displaystyle\sum_{r=1}^k\ \sum_{i\ne j\in s_r}(y_i-\bar Y)(y_j-\bar Y)}{k\,n(n-1)\,\sigma^2},\qquad \sigma^2=\frac{N-1}{N}S^2 .\tag{5.4}
$$

Es un número entre $-1/(n-1)$ y 1. Es positivo si las unidades de una muestra tienden a parecerse (todas altas o todas bajas respecto de la media) y negativo si se compensan.

**Teorema 5.6** (la varianza con la correlación intramuestral). Si $N=nk$,

$$
\operatorname{Var}(\bar y)=\frac{S^2}{n}\,\frac{N-1}{N}\,\bigl[1+(n-1)\rho_w\bigr].\tag{5.5}
$$

**Demostración · [Teorema 5.6](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-varrho).** Escribe $d_i=y_i-\bar Y$. El desvío del promedio de la muestra $r$ es $\bar y_r-\bar Y=\frac1n\sum_{i\in s_r}d_i$, así que

$$
(\bar y_r-\bar Y)^2=\frac1{n^2}\Bigl[\sum_{i\in s_r}d_i^2+\sum_{i\ne j\in s_r}d_id_j\Bigr].
$$

Se promedia sobre los $k$ arranques. Como las $k$ muestras particionan el marco, $\sum_r\sum_{i\in s_r}d_i^2=\sum_{i=1}^Nd_i^2=N\sigma^2$. Y por la definición [(5.4)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-rho), $\sum_r\sum_{i\ne j}d_id_j=k\,n(n-1)\rho_w\sigma^2$. Entonces

$$
\operatorname{Var}(\bar y)=\frac1{kn^2}\bigl[N\sigma^2+kn(n-1)\rho_w\sigma^2\bigr]=\frac{\sigma^2}{n}\bigl[1+(n-1)\rho_w\bigr],
$$

porque $N=nk$. Al sustituir $\sigma^2=\frac{N-1}{N}S^2$ sale la fórmula. $\blacksquare$

∎

La estructura de la fórmula es la del muestreo por conglomerados: la varianza que tendría con unidades independientes, $\sigma^2/n$, multiplicada por un factor que crece con el parecido entre las unidades de la misma muestra. Con una diferencia: aquí el parecido que **ayuda** es el negativo. De la fórmula sale un criterio exacto para compararlo con el aleatorio simple:

**Corolario 5.7** (cuándo gana el sistemático). Con $N=nk$, la varianza del sistemático es menor que la del aleatorio simple del mismo tamaño si y solo si $\rho_w<-\dfrac1{N-1}$.

**Demostración · [Corolario 5.7](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-criterio).** La del aleatorio simple del mismo tamaño es $(1-\frac1k)\frac{S^2}{n}=\frac{k-1}{k}\frac{S^2}n$. Por [(5.5)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-varrho) la desigualdad es $\frac{nk-1}{nk}[1+(n-1)\rho_w]<\frac{k-1}{k}$, o sea $1+(n-1)\rho_w<\frac{n(k-1)}{nk-1}$. Restando 1, $(n-1)\rho_w<\frac{nk-n-nk+1}{nk-1}=-\frac{n-1}{nk-1}$, y al dividir entre $n-1>0$ sale $\rho_w<-\frac1{nk-1}=-\frac1{N-1}$. $\blacksquare$

∎

El umbral $-1/(N-1)$ es diminuto (en Valle Claro, $-0{,}0001$), pero la fórmula multiplica a $\rho_w$ por $n-1=409$: un par de milésimas en $\rho_w$ cambian la varianza a la mitad o al doble (una milésima la deja en $0{,}59$ o $1{,}41$ veces).

*Diagrama: **El factor $1+(n-1)\rho_w$.** Con $n=N/k=409{,}9$ (se redondea a 410), el factor sobre $\sigma^2/n$ es una recta de $\rho_w$. En Valle Claro con $k=24$: en el orden del registro $\rho_w=-0{,}0012$ y el factor es $0{,}51$; ordenado por ingreso, $\rho_w=-0{,}0024$, casi el mínimo posible ($-1/(n-1)$), y el factor es $0{,}02$; con un orden al azar, $\rho_w\approx0$ y el factor es $1{,}02$. (Los efectos de diseño, $0{,}53$ y $1{,}06$, difieren un poco porque $N/k=409{,}9$ no es entero.)* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-5))

**Por qué no hay estimador insesgado de la varianza.** El resultado negativo que anunciamos:

**Proposición 5.8** (no existe un estimador insesgado de la varianza). Si $N=nk$ y $k\ge2$, no existe una función $v(s_r)$ de la muestra observada que sea insesgada para $\operatorname{Var}(\bar y)$ en **todas** las poblaciones $(y_1,\dots,y_N)$.

**Demostración · [Proposición 5.8](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-sinestimador).** Si $v_r$ depende solo de los valores de la clase $r$, la insesgadez exige, para todo $y\in\mathbb R^N$, que $\frac1k\sum_rv_r(y_{(r)})=\operatorname{Var}(\bar y)=\frac1k\sum_r\bar y_r^2-\bar Y^2$ (se desarrolla el cuadrado en [(5.3)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-var)), con $y_{(r)}$ los valores de la clase $r$ y $\bar Y=\frac1k\sum_r\bar y_r$. El lado izquierdo es una suma de funciones de bloques disjuntos de variables, así que su segunda diferencia cruzada (la derivada cruzada, si las $v_r$ son derivables) respecto de una variable $y_a$ de la clase $r$ y una $y_b$ de otra clase $t\ne r$ vale cero. En el derecho, $\frac1k\sum_r\bar y_r^2$ tampoco depende de pares de clases distintas, pero $\bar Y^2=\frac1{k^2}\bigl(\sum_r\bar y_r\bigr)^2$ sí, con $\dfrac{\partial^2\bar Y^2}{\partial y_a\,\partial y_b}=\dfrac2{k^2n^2}\neq0$. Las dos no coinciden, y la igualdad no puede valer para todas las poblaciones. $\blacksquare$

∎

Con una sola muestra se ve una sola clase, y la varianza compara las clases entre sí. Las salidas son dos: **suponer algo del orden** del marco (un modelo de la población, que fundamenta a los estimadores de la sección 5) o **cambiar el diseño** para tener réplicas.

## Poblaciones ordenadas, al azar y periódicas

El valor de $\rho_w$ lo decide el orden del marco. Tres casos de referencia.

**Marco al azar.** Si el orden del marco es una permutación al azar de la población, el sistemático equivale a un aleatorio simple, y su varianza **esperada** sobre el orden es la del aleatorio simple.

**Proposición 5.9** (el orden al azar convierte al sistemático en aleatorio simple). Si el marco se ordena con una permutación uniforme y luego se toma un sistemático con $N=nk$, la muestra resultante es un aleatorio simple de tamaño $n$, y por tanto $E\bigl[\operatorname{Var}(\bar y)\bigr]=\bigl(1-\frac nN\bigr)\frac{S^2}n$, con la esperanza tomada sobre las permutaciones.

**Demostración · [Proposición 5.9](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-azar).** Fijado el arranque $r$, las posiciones $r,r+k,\dots$ son $n$ posiciones fijas, y bajo una permutación uniforme el conjunto de unidades que las ocupa es un subconjunto de tamaño $n$ elegido con la misma probabilidad entre todos. Eso no depende de $r$, así que la muestra es un aleatorio simple y $\bar y$ tiene su varianza, que es la varianza total (sobre arranque y permutación). Esa varianza total es $E_\pi[\operatorname{Var}_r(\bar y\mid\pi)]+\operatorname{Var}_\pi\bigl(E_r(\bar y\mid\pi)\bigr)$, y el segundo término es cero porque $E_r(\bar y\mid\pi)=\bar Y$ para toda permutación $\pi$. Queda $E_\pi[\operatorname{Var}_r(\bar y\mid\pi)]$, la varianza del aleatorio simple. $\blacksquare$

∎

Lo que se ve en un marco concreto es una realización de ese orden al azar, que puede salir mejor o peor que el promedio. Con un orden al azar de Valle Claro la varianza fue $1{,}065$ veces la del aleatorio simple, con $\rho_w\approx0$.

**Marco con tendencia.** Si el valor crece o decrece a lo largo del marco, las unidades de una muestra están repartidas por toda la tendencia y sus desvíos se compensan: $\rho_w<0$. El caso límite se resuelve a mano.

**Proposición 5.10** (tendencia lineal). Si $y_i=i$ para $i=1,\dots,N$ con $N=nk$, entonces $\operatorname{Var}(\bar y)=\dfrac{k^2-1}{12}$, la del aleatorio simple es $\dfrac{(k-1)(N+1)}{12}$, y el cociente es $\dfrac{k+1}{N+1}\approx\dfrac1n$.

**Demostración · [Proposición 5.10](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-tendencia).** La muestra $r$ tiene unidades $r+jk$, $j=0,\dots,n-1$, con promedio $\bar y_r=r+k\frac{n-1}2$. La media de la población es $\frac{N+1}2=\frac{nk+1}2$, y $\bar y_r-\bar Y=r-\frac{k+1}2$. Entonces $\operatorname{Var}=\frac1k\sum_{r=1}^k\bigl(r-\frac{k+1}2\bigr)^2=\frac{k^2-1}{12}$, la varianza de la uniforme discreta en $\{1,\dots,k\}$. El aleatorio simple tiene $S^2=\frac{N(N+1)}{12}$ y $(1-\frac nN)\frac{S^2}n=\frac{k-1}k\cdot\frac{N(N+1)}{12}\cdot\frac kN=\frac{(k-1)(N+1)}{12}$. El cociente es $\frac{k^2-1}{(k-1)(N+1)}=\frac{k+1}{N+1}$. $\blacksquare$

∎

Es el comportamiento de un estratificado con un solo elemento por estrato: la tendencia queda **repartida** en la muestra y casi no entra en la varianza. Con $N=12$, $k=4$ y $y_i=2i+1$ se ve en cuatro cuentas (ejercicio 2).

**Marco periódico.** Si el valor tiene un ciclo de período $p$ (los días de la semana, el turno, el molde de una máquina, la casa de esquina de cada cuadra), un paso múltiplo de $p$ hace que **todas las unidades de una muestra estén en la misma fase del ciclo**. Entonces $\rho_w$ es grande y positivo, los $k$ promedios son los valores de las fases, y la varianza no depende de $n$. En la calle de 240 casas con una esquina cada diez, el error estándar es $37{,}55$ con $k=7$, $155{,}36$ con $k=8$ y $461{,}01$ con $k=10$ (el aleatorio simple tiene entre $77$ y $95$). El paso 7 es primo con el período y mezcla las fases; el 8 comparte un factor 2 con él, y las muestras de arranque par ven el doble de esquinas de las que les tocarían y las de arranque impar ninguna; el 10 hace que una muestra vea las 24 esquinas y las otras nueve ninguna.

*Diagrama: **La calle periódica.** Las primeras 60 de 240 casas con una esquina comercial cada diez. Con $k=10$ la muestra de arranque 10 recoge todas las esquinas y la de arranque 3 no recoge ninguna. Con $k=7$ cada muestra ve la proporción justa. Abajo, el error estándar exacto de la media: $37{,}6$ ($k=7$), $77{,}3$ (aleatorio simple), $155{,}4$ ($k=8$) y $461{,}0$ ($k=10$).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-7))

No todo divisor del período perjudica. Con una señal de período 12, un paso 6 ve en cada muestra dos fases opuestas que se cancelan, y la varianza es muy pequeña; **múltiplos** del período (12 y 24) son los que dan el desastre. La regla práctica: evitar pasos que coincidan con un ciclo conocido (7 con datos diarios, 24 con horas, el número de cavidades de un molde) y, si el ciclo no se conoce, usar el diseño con réplicas de la sección 5. El mismo fenómeno, en señales, se llama **aliasing** (solapamiento): muestrear una señal a intervalos regulares la confunde con otra de menor frecuencia.

> **Laboratorio interactivo: Una calle con casas de esquina cada diez: elige k y mira cómo el muestreo sistemático acierta o se equivoca por la periodicidad**
>
> En una calle de juguete de 240 casas, con una esquina comercial cada diez que gasta 1 500 pesos más, primero predices qué pasa con $k=10$ y luego eliges $k$ y el arranque. Arriba se ven las casas de la calle y las de tu muestra; abajo, los promedios de las $k$ muestras posibles contra la media verdadera. La lectura da el error estándar exacto, el del aleatorio simple y el efecto de diseño (*design effect*: el cociente entre las dos varianzas). ¿Con qué pasos el sistemático es peor, y por qué los que comparten un factor con 10 también son malos?
>
> Una calle ficticia de Valle Claro, de juguete (no es la ciudad de los demás laboratorios): 240 casas en fila, con un gasto mensual de unos 900 pesos, salvo cada décima casa, que es una esquina con un local y gasta 1 500 pesos más. Con paso k hay k muestras posibles, una por arranque; arriba se ven las casas de la que elegiste y abajo el promedio de las k muestras. Mueve k: cuando k es múltiplo de 10, cada muestra ve todas las esquinas o ninguna.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-lab-1

**Marco ordenado por una variable relacionada.** El caso más provechoso. Si el marco se ordena por una variable auxiliar conocida que se parece a la de interés (el ingreso del censo anterior, el consumo del año pasado, el tamaño de la finca), cada bloque de $k$ unidades consecutivas aporta exactamente una unidad a la muestra, y eso es un **estratificado implícito** (*implicit stratification*) con $n$ estratos de tamaño $k$ y una unidad por estrato. Se gana el efecto del estratificado sin definir estratos. En Valle Claro, con el ingreso mismo como orden (que en la práctica no se conoce, pero muestra el límite), el error estándar baja de $43{,}61$ (aleatorio simple) a $6{,}67$ con $k=24$ y de $90{,}49$ a $19{,}29$ con $k=100$. Y el orden del registro, sin tocar nada, ya da $31{,}68$ porque el ingreso se parece dentro de los barrios y de las manzanas.

*Diagrama: **Tres órdenes del mismo marco.** Poblaciones de juguete de 60 unidades con $k=6$, con las seis muestras en colores y sus promedios marcados a la derecha. Con tendencia, los seis promedios casi coinciden y la varianza es $0{,}21$ veces la del aleatorio simple. Al azar, $0{,}78$ veces. Periódica con período 6, cada muestra ve una sola fase y la varianza es $10{,}5$ veces la del aleatorio simple.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-6))

*Diagrama: **El error estándar contra el paso.** Valle Claro: error estándar exacto de la media del ingreso contra $k$ (el tamaño es $N/k$), en escala logarítmica, con el orden del registro, el orden por ingreso, un orden al azar y el aleatorio simple. Ordenar por una variable relacionada es lo que más rinde, y la ganancia del registro no es uniforme: el efecto de diseño pasa de $0{,}35$ con $k=8$ a $0{,}73$ con $k=16$ y a $0{,}53$ con $k=24$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-9))

> **Laboratorio interactivo: Ordena el marco por ingreso y mira cómo el sistemático se vuelve un estratificado implícito**
>
> Con los 9 838 hogares de Valle Claro eliges el orden del marco (el del registro, por ingreso o al azar) y el paso $k$, y se sortea el arranque. El mapa muestra dónde caen los hogares de la muestra, la segunda gráfica el marco en su orden y la tercera el error estándar exacto contra $k$ para los tres órdenes. La lectura compara el sistemático con el aleatorio simple y con el estratificado de bloques de $k$ unidades. ¿Cuánto vale el error estándar con orden por ingreso y $k=24$, y cuánto el de un estratificado con un hogar por bloque?
>
> Valle Claro (9 838 hogares) con el sistemático de paso k sobre el orden elegido. Arriba, el mapa: en el orden del registro las muestras quedan repartidas por todas las manzanas y los cuatro barrios; en el orden por ingreso, cada bloque de k hogares seguidos aporta exactamente un hogar, como un estratificado con n estratos. En el medio, el marco en su orden. Abajo, el error estándar exacto (se promedian los k arranques posibles) contra k en escala logarítmica.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-lab-2

### Práctica (en la terminal): Simula en Python una población con tendencia y otra periódica, y compara la varianza real del sistemático con la del aleatorio simple

Vas a construir tres marcos de 1 200 unidades (con tendencia, al azar y periódico de período 12), calcular **exactamente** la varianza del sistemático para varios pasos (la de los $k$ promedios posibles) y compararla con la del aleatorio simple, y repetir con Valle Claro. Trabaja en la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html), con el entorno activado:

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. Guarda este programa como `sistematico.py` en la carpeta (usa `poblacion.py`, que ya está ahí).

```
"""Muestreo sistemático: tendencia, azar y periodicidad (cap. 5 de Muestreo y control de calidad).
Uso: python sistematico.py   (en la carpeta muestreo, con el entorno activado; escribe sistematico.png)"""
import matplotlib.pyplot as plt
import numpy as np

from poblacion import ciudad

rng = np.random.default_rng(2026)
N = 1200
i = np.arange(1, N + 1)
poblaciones = {
    "tendencia": 50 + 0.1 * i + 10 * rng.standard_normal(N),
    "azar": 100 + 25 * rng.standard_normal(N),
    "periódica (12)": 100 + 30 * np.sin(2 * np.pi * i / 12) + 10 * rng.standard_normal(N),
}

def var_sistematico(y, k):
    """Varianza exacta de la media: la de los k promedios posibles alrededor de la media verdadera."""
    medias = np.array([y[r::k].mean() for r in range(k)])
    return np.mean((medias - y.mean()) ** 2)

def var_mas(y, n):
    """Varianza del promedio de un aleatorio simple de n unidades."""
    return (1 - n / len(y)) * y.var(ddof=1) / n

pasos = [6, 8, 10, 12, 15, 20, 24, 30]
print("cociente Var(sistemático) / Var(aleatorio simple), con n = N / k")
print(f"{'k':>4} {'n':>5} " + " ".join(f"{nombre:>16}" for nombre in poblaciones))
cocientes = {nombre: [] for nombre in poblaciones}
for k in pasos:
    n = N // k
    fila = []
    for nombre, y in poblaciones.items():
        c = var_sistematico(y, k) / var_mas(y, n)
        cocientes[nombre].append(c)
        fila.append(f"{c:16.3f}")
    print(f"{k:>4} {n:>5} " + " ".join(fila))

# Valle Claro en el orden del registro, ordenada por ingreso y al azar
ingreso = np.array([h["ingreso"] for h in ciudad()], dtype=float)
ordenes = {"registro": ingreso, "por ingreso": np.sort(ingreso), "al azar": ingreso[rng.permutation(len(ingreso))]}
print("\nValle Claro (N = 9 838): error estándar de la media del ingreso")
print(f"{'k':>4} {'n':>7} {'MAS':>8} " + " ".join(f"{nombre:>12}" for nombre in ordenes))
for k in (8, 16, 24, 50):
    n = len(ingreso) / k
    print(f"{k:>4} {n:7.1f} {var_mas(ingreso, n) ** 0.5:8.2f} " + " ".join(f"{var_sistematico(y, k) ** 0.5:12.2f}" for y in ordenes.values()))

fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
ejes[0].plot(i[:120], poblaciones["periódica (12)"][:120], ".-", lw=0.8)
ejes[0].set_xlabel("posición en el marco (primeras 120)")
ejes[0].set_title("población periódica (período 12)")
for nombre, c in cocientes.items():
    ejes[1].semilogy(pasos, c, "o-", label=nombre)
ejes[1].axhline(1, color="k", ls="--", lw=1)
ejes[1].set_xlabel("paso k")
ejes[1].set_ylabel("Var sistemático / Var aleatorio simple")
ejes[1].legend()
plt.tight_layout()
plt.savefig("sistematico.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python sistematico.py
```

**Qué observar:** con tendencia el cociente es siempre pequeño (entre $0{,}06$ y $0{,}15$): el sistemático gana por un factor de 7 a 15. En la población periódica el paso 12 da un cociente de $89{,}2$ y el 24 de $42{,}7$ (los pasos que son múltiplos del período), mientras que el 6 da $0{,}043$ y los demás $0{,}11$ a $0{,}30$: coincidir con el período es el desastre, y un paso que lo parte en fases opuestas es una ganancia enorme. Al azar el cociente oscila entre $0{,}5$ y $1{,}6$ sin patrón: es una sola realización de un orden sin estructura. En Valle Claro con $k=24$ el error estándar es $31{,}68$ en el orden del registro, $6{,}67$ ordenado por ingreso y $36{,}86$ con un orden al azar (esta permutación), contra $43{,}61$ del aleatorio simple.

## Maneras de estimar la varianza y cuándo usar cada una

Como con una muestra no hay estimador insesgado, se usan estimadores que acotan el problema con un supuesto sobre el marco o con otro diseño.

**1. La fórmula del aleatorio simple.** $\hat v_1=(1-f)\,s^2/n$. Es insesgada si el marco está en orden al azar (proposición [Proposición 5.9](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-azar)). Si hay tendencia u orden útil, **sobrestima**, porque ignora la ganancia del orden: en Valle Claro, con el registro, promedia $1\,904$ contra una varianza verdadera de $1\,004$ (1,90 veces). Si hay periodicidad con paso coincidente, **subestima** enormemente. Es el más prudente cuando el marco es de orden desconocido y se espera que sea irrelevante.

**2. Diferencias sucesivas.** Se compara cada unidad con la anterior de la misma muestra:

$$
\hat v_2=\frac{1-f}{n}\cdot\frac1{2(n-1)}\sum_{j=2}^n(y_{(j)}-y_{(j-1)})^2 ,\tag{5.6}
$$

con $y_{(1)},\dots,y_{(n)}$ las unidades de la muestra en su orden del marco. La idea: $\frac12(y_{(j)}-y_{(j-1)})^2$ estima la variabilidad **local**; si el marco es al azar, $E\,\tfrac12(y_i-y_j)^2=\sigma^2$ y $\hat v_2$ es casi $\hat v_1$; si hay una tendencia suave o un orden útil, las diferencias entre vecinos **no incluyen la tendencia** y $\hat v_2$ es menor que $\hat v_1$, más cercana a la verdadera. Con orden por ingreso baja a $11{,}4$ (la verdadera es $44{,}4$): subestima, porque $\hat v_2$ trata las unidades como independientes y el orden deja casi sin variación entre muestras. Con el registro promedia $1\,465$ (1,46 veces la verdadera). Es una buena opción cuando el marco está **ordenado** y no hay ciclos.

**3. Muestras replicadas** (*replicated* o *interpenetrating* sampling). Se toman $m\ge2$ submuestras sistemáticas, cada una con paso $mk$ y **arranque independiente**, y se juntan: la muestra tiene el mismo tamaño que un sistemático de paso $k$. Si $\bar y_1,\dots,\bar y_m$ son los promedios de cada submuestra, el estimador es

$$
\bar y=\frac1m\sum_{j=1}^m\bar y_j,\qquad \hat v_3=\frac1{m(m-1)}\sum_{j=1}^m(\bar y_j-\bar y)^2 .\tag{5.7}
$$

Es **insesgado** para $\operatorname{Var}(\bar y)$: las $m$ submuestras son independientes e idénticamente distribuidas (arranques independientes con reemplazo), así que $\bar y_1,\dots,\bar y_m$ son una muestra aleatoria simple de su ley, con varianza $V_1$; entonces $\operatorname{Var}(\bar y)=V_1/m$ y la varianza muestral de los $\bar y_j$ dividida entre $m$ es insesgada para eso. Es el único de los tres que no depende del orden del marco ni de modelos. El precio: el diseño replicado **no** es el sistemático de paso $k$ y suele tener más varianza. En Valle Claro con $k=24$, $m=4$ (paso 96): $39{,}59$ de error estándar contra $31{,}68$ (la varianza sube 1,56 veces); con $m=2$ (paso 48), $37{,}01$; con $m=8$, $36{,}46$.

La tabla resume el comportamiento sobre los 24 arranques posibles de $k=24$ (varianzas, no errores estándar):

| marco | verdadera | aleatorio simple (promedio) | diferencias sucesivas (promedio) |
|---|---|---|---|
| orden del registro | 1 003,9 | 1 904,3 (1,90×) | 1 464,7 (1,46×) |
| ordenado por ingreso | 44,4 | 1 906,5 (42,9×) | 11,4 (0,26×) |
| orden al azar | 2 025,1 | 1 901,7 (0,94×) | 1 933,8 (0,95×) |

*Diagrama: **Qué estimador de la varianza.** Si el orden del marco no tiene que ver con $y$, la fórmula del aleatorio simple. Si lo tiene y basta una estimación prudente, las diferencias sucesivas. Si hace falta un estimador insesgado o el orden es dudoso, réplicas con arranques independientes. A la derecha, para Valle Claro con $k=24$: varianza verdadera $1\,004$, el aleatorio simple da en promedio $1\,904$, las diferencias sucesivas $1\,465$ y las replicadas con $m=4$ tienen varianza propia $1\,567$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-8))

La **regla práctica** es: marco sin orden → aleatorio simple; marco ordenado sin ciclos → diferencias sucesivas (o el truco de pares de unidades vecinas como estratos colapsados); duda, ciclos o necesidad de insesgadez → réplicas, con $m$ de 4 a 10. Con pocas réplicas el estimador es insesgado pero ruidoso: con $m=2$ tiene un solo grado de libertad.

> **Laboratorio interactivo: Tres maneras de estimar la varianza (la del aleatorio simple, la de diferencias sucesivas y la de muestras replicadas) comparadas en poblaciones ordenada, al azar y periódica**
>
> En una población de juguete de 1 200 unidades eliges el orden (con tendencia, al azar o periódico de período 12) y el paso $k$. Para cada uno de los $k$ arranques posibles se calculan los dos primeros estimadores, y para el replicado se simulan 4 000 muestras. La gráfica pone cada estimación dividida entre la varianza verdadera en escala logarítmica, con la marca del promedio: un estimador sin sesgo promedia 1. ¿Cuál se acerca más a 1 con tendencia, cuál con ciclo y qué le cuesta al replicado?
>
> Se compara, sobre las k muestras posibles del sistemático, el estimador del aleatorio simple, el de diferencias sucesivas y el de muestras replicadas (cuatro submuestras de paso 4k con arranques independientes, 4 000 repeticiones). Cada punto es una muestra posible: si el estimador no tuviera sesgo, el promedio de sus cocientes caería en 1. Los dos primeros se comparan con la varianza del sistemático de paso k; el replicado, con la de su propio diseño.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-lab-4

## Tamaño de muestra y subpoblaciones

**El tamaño.** Para un margen $e$ se parte del $n$ del aleatorio simple del [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html), $n_0=z^2S^2/e^2$ y $n=n_0/(1+n_0/N)$, y se ajusta por el efecto de diseño del sistemático:

$$
n_{sis}=\operatorname{deff}\times n_{MAS},\qquad \operatorname{deff}=\frac{\operatorname{Var}(\bar y_{sis})}{\operatorname{Var}(\bar y_{MAS})}=\frac{(N-1)\,[1+(n-1)\rho_w]}{N-n},\tag{5.8}
$$

que es el cociente de [(5.5)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-varrho) con la varianza del aleatorio simple; como $\rho_w$ no se conoce antes de muestrear, el $\operatorname{deff}$ se toma de una encuesta anterior o se usa **1**. El 1 es lo prudente por una razón de fondo: el $\operatorname{deff}$ del sistemático **no es una propiedad del marco, sino del par marco-paso**. En Valle Claro, con el registro, vale $0{,}35$ con $k=8$, $0{,}73$ con $k=16$, $0{,}36$ con $k=20$, $0{,}53$ con $k=24$, $0{,}26$ con $k=30$ y $0{,}78$ con $k=50$ (el paso 50 casi coincide con el tamaño de una manzana, 49,2 en promedio, y pierde el reparto interno): cambia de forma errática con $k$.

**Ejemplo 5.11** (el ingreso medio con margen de 50 pesos). Con $e=50$, $S=902{,}01$ y 95 %: $n_0=1\,250{,}3$ y $n=1\,110$. El paso es $k=\lfloor 9\,838/1\,110\rfloor=8$ y la muestra tiene unos 1 230 hogares, con error estándar exacto $14{,}27$ y margen $28{,}0$: sobra, porque el $\operatorname{deff}$ de ese paso es $0{,}35$. Quien hubiera usado el $\operatorname{deff}=0{,}53$ del paso 24 para reducir el tamaño a $n\approx586$ habría tomado $k=16$ ($n\approx615$) y el margen real habría sido $58{,}9$, no $50$: el $\operatorname{deff}$ de un paso no vale para otro. Para una proporción con $P=0{,}5$ y $e=0{,}03$, $n=963$ y $k=10$, con $n=983$ o $984$.

*Diagrama: **El tamaño y las subpoblaciones.** A la izquierda, el cálculo: $n_0=z^2S^2/e^2=1\,250$ para $e=50$, la corrección por población finita ($1\,110$), el efecto de diseño ($1$ si no se conoce) y el paso $k=\lfloor N/n\rfloor=8$. A la derecha, una subpoblación, los hogares del barrio Centro: caen $64$ de los $410$ de la muestra, y se estima con una razón.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#05-diagrama-10))

**Subpoblaciones.** Un dominio como «los hogares del barrio Centro» ($N_3=1\,543$) no es un conjunto de unidades que el diseño sortee aparte: la muestra cae en él en una cantidad que depende del arranque, $n_3$. El estimador de la media del dominio es la razón

$$
\bar y_3=\frac{\sum_{i\in s\cap D}y_i}{n_3},\tag{5.9}
$$

y su error estándar sale de la fórmula de la razón del [cap. 4](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html) con $n_3$ como denominador, **no** de $n$. Con el orden al azar $n_3$ varía como en el aleatorio simple. Con el orden del registro, que agrupa por barrio, el sistemático es un estratificado implícito por barrio y $n_3$ es casi fijo: 64 o 65 hogares en los 24 arranques. En la muestra de $r=21$, $\bar y_3=1\,805{,}3$ con 64 hogares (la media del Centro es $1\,891{,}8$); los 24 arranques dan entre $1\,677$ y $2\,102$, con desviación $103$. Con pocos casos en el dominio el estimador es ruidoso: si el dominio es pequeño o se necesita precisión por dominio, hay que estratificar por él (cap. 3).

> **En la práctica.** **Dónde vive el sistemático.** En la inspección de una línea de producción, la pieza cada $k$-ésima (cuidando que $k$ no coincida con las cavidades de un molde). En las encuestas de salida de votación (*exit polls*), el votante cada $k$-ésimo. En la auditoría, el **muestreo por unidad monetaria** (*monetary unit sampling*) es un sistemático sobre los valores acumulados de las cuentas, con probabilidad proporcional al valor ([cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html)). En las encuestas de hogares, un registro ordenado por región y estrato da el estratificado implícito de este capítulo, y los paquetes `survey` (R) y `samplics` (Python) lo tratan como pares de unidades primarias vecinas. En una base de datos, `df.iloc[r::k]` es un sistemático (peligroso si la tabla trae un ciclo semanal). Y en series de tiempo, submuestrear cada $k$-ésimo dato es lo mismo: el *aliasing* es la periodicidad de este capítulo.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Valle Claro tiene $N=9\,838$ hogares y se quiere $n\approx400$. Calcula el paso $k$ y, con arranque $r=17$, cuántos hogares tiene la muestra y cuáles son los tres primeros.

**Pista.** $k=\lfloor N/n\rfloor$ y la cantidad de unidades es el número de términos de $17+24j\le9\,838$.

**Solución.** $k=\lfloor 9\,838/400\rfloor=24$. Los primeros tres hogares son el 17, el 41 y el 65. El mayor $j$ con $17+24j\le9\,838$ es $j=409$ (porque $24\cdot409=9\,816$ y $9\,833\le9\,838$), así que hay $410$ hogares.

**Ejercicio 5.2** ★★☆. Con $N=12$, $k=4$ y $y_i=2i+1$ ($i=1,\dots,12$), escribe los cuatro promedios de las muestras posibles, calcula $\operatorname{Var}(\bar y)$ de [(5.3)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-var) y la del aleatorio simple de $n=3$, y comprueba el cociente $(k+1)/(N+1)$ de [Proposición 5.10](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-tendencia).

**Pista.** La media de la población es 14 y $S^2=4\cdot13=52$ (la de $2i+1$ es 4 veces la de $i$, que vale $\frac{N(N+1)}{12}=13$).

**Solución.** Los promedios son $11,13,15,17$; con $\bar Y=14$ los desvíos son $-3,-1,1,3$ y $\operatorname{Var}=\frac{9+1+1+9}4=5$. El aleatorio simple tiene $(1-\frac3{12})\frac{52}3=13$. El cociente es $5/13=(k+1)/(N+1)$.

**Ejercicio 5.3** ★★☆. Demuestra que $\hat Y=k\sum_{s_r}y_i$ es insesgado para $Y$ **aunque $N$ no sea múltiplo de $k$**, y calcula su varianza en función de los totales $Y_r$ de las clases.

**Pista.** Es la proposición [Proposición 5.3](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-insesgado); para la varianza, $\hat Y$ vale $kY_r$ con probabilidad $1/k$ y $E\hat Y=Y$.

**Solución.** $E\hat Y=\sum_r\frac1k\,kY_r=\sum_rY_r=Y$. La varianza es $\frac1k\sum_r(kY_r-Y)^2=k\sum_r(Y_r-Y/k)^2$, que es $k^2$ veces la varianza de los totales $Y_r$ alrededor de su promedio.

**Ejercicio 5.4** ★☆☆. La muestra sistemática de 410 hogares de Valle Claro tiene $\bar y=1\,470{,}37$ y $s=917{,}07$. Calcula con la fórmula del aleatorio simple el error estándar y el intervalo del 95 % para el ingreso medio, y di si contiene a $1\,493{,}82$. ¿Y para el total estimado?

**Pista.** $\widehat{EE}=\sqrt{(1-n/N)\,s^2/n}$. El total es $N\bar y$ (o $k\sum y$).

**Solución.** $\widehat{EE}=\sqrt{(1-410/9838)\,917{,}07^2/410}=44{,}34$; el margen es $1{,}96\cdot44{,}34=86{,}9$ y el intervalo $[1\,383{,}5;\,1\,557{,}3]$, que contiene a $1\,493{,}82$. El total estimado $k\sum y=14\,468\,400$ tiene error estándar $N\cdot44{,}34\approx436\,200$ y margen $\approx855\,000$; contiene al verdadero $14\,696\,200$.

**Ejercicio 5.5** ★★★. Demuestra que si el marco se ordena con una permutación uniforme la varianza esperada del sistemático es la del aleatorio simple (proposición [Proposición 5.9](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-azar)) y deduce el valor esperado de $\rho_w$ en términos de $N$ para $N=nk$.

**Pista.** Iguala $E_\pi[\operatorname{Var}]$ con [(5.5)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-varrho) y despeja $E_\pi\rho_w$ (la fórmula es lineal en $\rho_w$).

**Solución.** Por [(5.5)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-varrho), $E_\pi\operatorname{Var}=\frac{N-1}N\frac{S^2}n[1+(n-1)E_\pi\rho_w]=\frac{k-1}k\frac{S^2}n$. Despejando, $1+(n-1)E\rho_w=\frac{(k-1)N}{k(N-1)}=\frac{n(k-1)}{nk-1}$ y $E_\pi\rho_w=-\frac1{N-1}$: justo el umbral del corolario [Corolario 5.7](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#mue05-criterio). Un marco al azar empata en promedio con el aleatorio simple.

**Ejercicio 5.6** ★★☆. Una población tiene $y_i=0$ si $i$ es impar y $y_i=10$ si $i$ es par, $N=2n$ con $n$ grande. Calcula la varianza del sistemático con $k=2$ y con $k=3$ (en este caso suponiendo $N$ múltiplo de 6), y compáralas con la del aleatorio simple.

**Pista.** Con $k=2$ hay dos promedios, $0$ y $10$. Con $k=3$ cada clase mezcla pares e impares.

**Solución.** Con $k=2$, $\bar Y=5$, los promedios son $0$ y $10$ y $\operatorname{Var}=25$, mientras que el aleatorio simple de $n=N/2$ tiene $\frac12\cdot\frac{25N}{(N-1)}\cdot\frac2N\approx\frac{25}{N}$: el sistemático es unas $N$ veces peor. Con $k=3$, cada clase tiene $n/2$ pares y $n/2$ impares (la clase $r$ contiene alternadamente los dos tipos), todos los promedios valen $5$ y la varianza es **cero**: el paso que no coincide con el ciclo lo cancela.

**Ejercicio 5.7** ★★☆. Se toman $m=2$ submuestras replicadas de un sistemático, con promedios $\bar y_1=1\,480$ y $\bar y_2=1\,520$. Calcula $\bar y$, $\hat v_3$ de [(5.7)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-repl) y el error estándar estimado. ¿Cuántos grados de libertad tiene?

**Pista.** $\hat v_3=\frac1{m(m-1)}\sum(\bar y_j-\bar y)^2$.

**Solución.** $\bar y=1\,500$, $\hat v_3=\frac12\bigl(20^2+20^2\bigr)=400$ y el error estándar estimado es $20$. Tiene $m-1=1$ grado de libertad, así que el intervalo del 95 % usa $t_{0{,}975,1}=12{,}7$, no $1{,}96$: $\pm254$.

**Ejercicio 5.8** ★☆☆. De una muestra sistemática salieron, en orden, los ingresos $10,12,11,15,14$ (cientos de pesos) con $f\approx0$. Calcula $\hat v_1$ y $\hat v_2$ de [(5.6)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-difs) y explica por qué difieren.

**Pista.** $s^2$ con $n-1=4$ y $\sum(y_{(j)}-y_{(j-1)})^2$ con las cuatro diferencias.

**Solución.** $\bar y=12{,}4$ y $s^2=\frac{5{,}76+0{,}16+1{,}96+6{,}76+2{,}56}{4}=4{,}3$, así que $\hat v_1=4{,}3/5=0{,}86$. Las diferencias son $2,-1,4,-1$, con $\sum d^2=22$ y $\hat v_2=\frac{22}{5\cdot2\cdot4}=0{,}55$. $\hat v_2$ es menor porque los datos crecen: la diferencia entre vecinos no incluye la tendencia y $s^2$ sí.

**Ejercicio 5.9** ★★★. Con $\rho_w$ definida en [(5.4)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-rho), demuestra que $\rho_w\ge-\frac1{n-1}$ y que el valor mínimo se alcanza solo si todos los promedios $\bar y_r$ son iguales a $\bar Y$. Aplícalo para decir cuánto vale $\operatorname{Var}(\bar y)$ si $\rho_w=-\frac1{n-1}$.

**Pista.** Usa [(5.5)](https://aaramirez.github.io/mate-muestreo/05-muestreo-sistematico.html#eq:mue05-varrho) y que una varianza no es negativa.

**Solución.** La varianza $\frac{\sigma^2}n[1+(n-1)\rho_w]\ge0$ obliga a $\rho_w\ge-\frac1{n-1}$. Si vale exactamente $-\frac1{n-1}$ el factor es $0$ y la varianza es cero, es decir $\frac1k\sum_r(\bar y_r-\bar Y)^2=0$: todos los promedios coinciden con $\bar Y$ y el sistemático acierta siempre. Es el caso, aproximado, de un marco ordenado por la propia variable (ordenado por ingreso en Valle Claro, $\rho_w=-0{,}0024$ frente al mínimo $-0{,}00244$).

## Con la IA

### Prompt para la IA: Revisa mi muestra sistemática de un archivo

```
Te paso cómo estoy sacando una muestra cada $k$ registros de un archivo (cómo está ordenado, cuántos registros hay, cómo calculo $k$ y el arranque, de dónde sale el semillero del azar). Revisa, en orden: si $N$ es múltiplo de $k$ y, si no, si estimo el total con $k\sum y$; si el orden del archivo trae un ciclo (días, turnos, lotes, cavidades) que pueda coincidir con $k$; si el archivo está ordenado por algo relacionado con lo que mido; cómo estimo el error estándar y si lo sobrestima o subestima por el orden; y si puedo tomar réplicas con arranques independientes para tener un estimador insesgado. Señala el riesgo mayor y propón el cambio más barato.
```

## La idea clave

El muestreo sistemático es tan bueno como el orden del marco: con tendencia gana, con periodicidad pierde. Es una muestra de un solo conglomerado entre $k$, con varianza $\frac{S^2}{n}\frac{N-1}{N}[1+(n-1)\rho_w]$, que gana al aleatorio simple si y solo si $\rho_w<-1/(N-1)$; con orden al azar empata, con orden relacionado con la variable es un estratificado implícito y con un ciclo cuyo período divide al paso es un desastre. No hay estimador insesgado de su varianza con una sola muestra: se aproxima con la fórmula del aleatorio simple (si el orden es irrelevante), con diferencias sucesivas (si hay orden) o se cambia a réplicas.

## Pruébate

### Pruébate

- **¿Cuántas muestras posibles tiene un sistemático de paso $k$?**
  Respuesta: Exactamente $k$, una por arranque, disjuntas y cubriendo el marco.
- **¿Cuánto vale $\pi_{ij}$ para dos unidades con distinto residuo módulo $k$?**
  Respuesta: Cero: nunca están juntas, y por eso Horvitz-Thompson no sirve para estimar la varianza.
- **¿Cuándo gana el sistemático al aleatorio simple?**
  Respuesta: Cuando $\rho_w<-1/(N-1)$, es decir, cuando las unidades de una muestra se compensan.
- **¿Qué pasa si $k$ es múltiplo del período de un ciclo del marco?**
  Respuesta: Cada muestra ve una sola fase: $\rho_w$ es grande y positiva y la varianza no baja con $n$.
- **¿Qué hace el orden por una variable relacionada?**
  Respuesta: Convierte al sistemático en un estratificado implícito, con un elemento por estrato de tamaño $k$.
- **¿Por qué el estimador de réplicas es insesgado y los otros no?**
  Respuesta: Porque sus $m$ promedios son independientes e idénticamente distribuidos, y su varianza muestral estima la de la ley común.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué se hace en un sistemático con probabilidad proporcional al tamaño cuando una unidad es mayor que el paso?
   Pista: busca «certainty stratum monetary unit sampling».
2. ¿Qué es el sistemático «serpenteante» o de doble sentido y cuándo ayuda frente a una tendencia?
   Pista: busca «balanced systematic sampling» o «end corrections Yates».
3. ¿Cómo se estima la varianza del sistemático con un modelo de superpoblación, por ejemplo uno autorregresivo?
   Pista: busca «Cochran systematic sampling variance model autocorrelation».
4. ¿Cómo se detecta un ciclo desconocido en un marco antes de fijar el paso?
   Pista: busca «periodogram detect periodicity».
5. ¿Cómo declaran las encuestas oficiales de hogares un sistemático dentro de un diseño complejo para calcular errores estándar?
   Pista: busca «survey package systematic sampling paired primary sampling units».

## Para saber más

### Para saber más

- [Systematic sampling](https://en.wikipedia.org/wiki/Systematic_sampling) · definición, ventajas y el riesgo de la periodicidad, en inglés
- [Probability-proportional-to-size sampling](https://en.wikipedia.org/wiki/Probability-proportional-to-size_sampling) · el sistemático con probabilidades proporcionales, en inglés
- [Aliasing](https://en.wikipedia.org/wiki/Aliasing) · el efecto de muestrear una señal a un paso regular, en inglés
- [survey (R)](https://cran.r-project.org/package=survey) · diseños complejos y errores estándar, de Thomas Lumley
- [samplics](https://samplics-org.github.io/samplics/) · muestreo y estimación de encuestas en Python, en inglés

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

---

# Submuestreo en dos y más etapas

*Con 3 600 pesos para entrevistar a los hogares de Valle Claro, un entrevistador que visita 54 hogares sorteados en toda la ciudad (cada uno en una manzana distinta, con su viaje) estima el ingreso medio con un error estándar de 122,4 pesos. Si en cambio visita 10 manzanas enteras, el error sube a 148,3, porque los vecinos se parecen. Y si sortea 40 manzanas y entrevista a solo 5 hogares en cada una, el error baja a 89,3: la misma plata, casi la mitad de varianza. Este capítulo explica por qué la varianza de un diseño en etapas se parte en una pieza por etapa, cómo se reparte un presupuesto entre ellas, qué estimador usar cuando las manzanas tienen tamaños distintos y cuándo una muestra sale autoponderada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-muestreo/07-submuestreo.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html) mostró el trato de los conglomerados: visitar manzanas enteras es barato y poco preciso, porque los hogares de una manzana se parecen y el último hogar de la manzana casi no agrega información. Medir las manzanas enteras es el diseño **monoetápico** (*single-stage*). Este capítulo propone la salida natural: **no medir toda la manzana**. Se sortean manzanas y, dentro de cada una, solo algunos hogares. Se llama **submuestreo** (*subsampling*) o muestreo **en etapas** (*multistage sampling*), y es el diseño de casi todas las encuestas de hogares del mundo.

**Observación 7.1** (La encuesta de Valle Claro). Todo es ficticio, como se dijo en el [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html). La oficina de estadística de Valle Claro quiere el ingreso medio mensual de sus $9\,838$ hogares en pesos ($\bar Y=1\,493{,}82$, que la oficina no conoce). El marco es el registro de hogares del último censo, que lista las **200 manzanas** y cuántos hogares tiene cada una (de 20 a 80, media $49{,}19$). Aquí se agrega un presupuesto: llegar a una manzana (el traslado, los permisos, buscar la dirección) cuesta $c_1=60$ pesos, y cada entrevista dentro de ella, $c_2=6$. El presupuesto del capítulo es $C=3\,600$ pesos.

*Diagrama: **Valle Claro en dos etapas.** A la izquierda, el mapa de 20 por 10 manzanas con sus cuatro barrios como franjas; las 40 manzanas sorteadas (primera etapa) están rellenas. A la derecha, tres de ellas ampliadas con todos sus hogares como puntos: en cada una se sortearon 5 (segunda etapa, puntos grandes) y los demás no se visitan.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-1))

## Descripción: comparación con el monoetápico

> **Imagínalo así.** Para saber a qué sabe una olla de sopa no hay que tomársela: se revuelve y se prueba una cucharada. Una encuesta por conglomerados es tomarse la olla del vecino entera, y una de dos etapas, probar unas cucharadas de varias ollas.

La población se organiza en niveles. Las **unidades primarias de muestreo** (UPM, *primary sampling units*) son los grupos que el marco lista, aquí las manzanas; las **unidades secundarias** (USM, *secondary sampling units*) son lo que hay dentro, aquí los hogares. En un diseño **bietápico** (*two-stage*) hay $K=200$ manzanas, la primera etapa elige $n$ de ellas, la manzana $i$ tiene $M_i$ hogares y la segunda etapa elige $m_i$ de esos hogares; $f_1=n/K$ y $f_{2}=m_i/M_i$ son las fracciones de muestreo de cada etapa, y $N=\sum_iM_i=9\,838$ es el total de hogares (la notación del [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html)). En cada etapa puede usarse un diseño distinto; aquí, salvo que se diga otra cosa, es un aleatorio simple sin reemplazo.

Frente al monoetápico, que mide los $M_i$ hogares de cada manzana elegida, el bietápico saca de la primera etapa la **dispersión geográfica** (se llega a pocas manzanas) y de la segunda **evita medir de más** donde los hogares se parecen. Comparar diseños pide poner el mismo costo. Con los 3 600 pesos de Valle Claro, y suponiendo que el aleatorio simple visita cada hogar por separado (cada uno cuesta $c_1+c_2=66$):

| Diseño | Hogares | Estimador | Error estándar del ingreso medio |
|---|---|---|---|
| Aleatorio simple | 54 | media simple | 122,4 |
| Monoetápico: 10 manzanas enteras | 492 | razón | 148,3 |
| Bietápico: 40 manzanas, 5 hogares en cada una | 200 | proporcional al tamaño, con reemplazo | 89,3 |

El monoetápico usa el **estimador de razón** (*ratio estimator*) del [cap. 4](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html) y el bietápico, el sorteo con probabilidad proporcional al tamaño (*probability proportional to size*, PPS) y reemplazo; ambos se explican en la sección 3 y bastan aquí como etiquetas.

El monoetápico mide 492 hogares y el bietápico 200, pero el bietápico gana: reparte la plata entre más manzanas, y eso baja la parte de la varianza que viene de que las manzanas son distintas entre sí. La correlación intraclase (*intraclass correlation*) del ingreso en las manzanas ($\rho=0{,}2418$, [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html)) es la razón: con $\bar m$ hogares por manzana, el efecto de diseño (*design effect*) $1+(\bar m-1)\rho$ crece con $\bar m$, y submuestrear mantiene $m$ chico. Con 40 manzanas y 5 hogares el efecto de diseño frente a un aleatorio simple de 200 hogares es $2{,}00$, casi $1+(5-1)\cdot0{,}24=1{,}96$.

*Diagrama: **El algoritmo del bietápico.** Del marco de manzanas se sortean $n$; para cada una se abre su lista de hogares y se sortean $m$; se mide; con cada manzana se arma su media $\bar y_i$ y de las medias de manzana sale la estimación y su varianza. El costo es $c_1n+c_2nm$: la primera etapa paga por manzana, la segunda por entrevista.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-2))

*Diagrama: **Tres maneras de gastar 3 600 pesos.** Sobre el mismo mapa, una muestra de cada diseño: 54 hogares sueltos (aleatorio simple), 10 manzanas enteras (monoetápico) y 40 manzanas con 5 hogares cada una (bietápico). Debajo de cada mapa, el error estándar del ingreso medio: 122,4; 148,3 y 89,3.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-3))

> **Laboratorio interactivo: Reparte un presupuesto fijo entre manzanas y hogares por manzana y mira dónde está la varianza mínima**
>
> Con el presupuesto $C$ y los costos $c_1$ y $c_2$ que elijas, cada $m$ (hogares por manzana) fija cuántas manzanas se pueden visitar: $n=\lfloor C/(c_1+c_2m)\rfloor$ (parte entera). La primera gráfica es el error estándar exacto del ingreso medio de Valle Claro contra $m$, con el mínimo marcado; mueves $m$ con el deslizador o con un clic en la curva. La segunda es el histograma de 300 estimaciones con semilla del diseño que escogiste, con el verdadero $1\,493{,}82$ en línea discontinua. ¿Qué pasa con el mínimo cuando el viaje a la manzana se vuelve más caro? (Cómo cambia con la correlación intraclase se ve en el laboratorio 07-2.)
>
> Diseño: n manzanas con probabilidad proporcional al número de hogares y m hogares sorteados en cada una, con n = ⌊C / (c₁ + c₂ m)⌋ (parte entera: el presupuesto no se pasa). La curva es la fórmula exacta de la varianza; las 300 muestras la comprueban. Haz clic en la curva para elegir m.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-lab-1

## Unidades primarias de igual tamaño: estimadores y su varianza en dos componentes

Para ver la estructura sin el estorbo de los tamaños distintos, supón que todas las manzanas tienen $M$ hogares y que en cada manzana elegida se sortean $m$ (el mismo para todas).

**Observación 7.2** (Manzanas de 20 hogares). Valle Claro no tiene manzanas iguales, así que para esta sección se recorta: de cada una de las 200 manzanas se toman los 20 primeros hogares del registro, lo que da un marco de $200\times20=4\,000$ hogares con $M=20$ (se dice «la ciudad recortada»). Su ingreso medio es $1\,503{,}36$. Las cifras de esta sección, las del párrafo «Ciudad recortada» de la asignación óptima y las de los ejercicios 1, 2 y 7 son de la recortada; todo lo demás, de la completa.

Sea $\bar Y_i$ la media de la manzana $i$, $\bar Y=\frac1K\sum\bar Y_i$ la media general, y $\bar y_i$ la media de los $m$ hogares sorteados en la manzana $i$. El estimador de la media es el promedio de las medias de las manzanas elegidas, y el del total lo multiplica por $K\cdot M$ (que es $N$, el total de hogares):

$$
\hat{\bar Y}=\bar y=\frac1n\sum_{i\in s_1}\bar y_i,\qquad \hat Y=K\,M\,\bar y .\tag{7.1}
$$

Dos dispersiones gobiernan su varianza: la de las medias de las manzanas entre sí, $S_1^2$, y la de los hogares dentro de una manzana, promediada sobre las manzanas, $S_2^2$:

$$
S_1^2=\frac1{K-1}\sum_{i=1}^K(\bar Y_i-\bar Y)^2,\qquad
S_2^2=\frac1K\sum_{i=1}^KS_{2i}^2,\qquad S_{2i}^2=\frac1{M-1}\sum_{j=1}^{M}(y_{ij}-\bar Y_i)^2 .\tag{7.2}
$$

**Teorema 7.3** (varianza del bietápico de igual tamaño). Con manzanas de $M$ hogares, un aleatorio simple de $n$ manzanas y un aleatorio simple de $m$ hogares en cada una, $\bar y$ es insesgado para $\bar Y$ y

$$
\operatorname{Var}(\bar y)=\frac{1-f_1}{n}\,S_1^2+\frac{1-f_2}{nm}\,S_2^2,\qquad f_1=\frac nK,\ f_2=\frac mM .\tag{7.3}
$$

**Demostración · [Teorema 7.3](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#mue07-var-dos-etapas).** Se condiciona en la muestra $s_1$ de manzanas. Dado $s_1$, la segunda etapa es un aleatorio simple independiente en cada manzana elegida, así que $E(\bar y_i\mid s_1)=\bar Y_i$ y $\operatorname{Var}(\bar y_i\mid s_1)=(1-f_2)S_{2i}^2/m$, con las $\bar y_i$ independientes entre manzanas. Entonces $E(\bar y\mid s_1)=\frac1n\sum_{i\in s_1}\bar Y_i$ y $\operatorname{Var}(\bar y\mid s_1)=\frac1{n^2}\sum_{i\in s_1}(1-f_2)S_{2i}^2/m$.

Se usa la ley de la varianza total, $\operatorname{Var}(\bar y)=\operatorname{Var}\big(E(\bar y\mid s_1)\big)+E\big(\operatorname{Var}(\bar y\mid s_1)\big)$. El primer término es la varianza de la media de un aleatorio simple de $n$ de los $K$ números $\bar Y_i$, que por el [cap. 2](https://aaramirez.github.io/mate-muestreo/02-muestreo-aleatorio-simple.html) vale $(1-f_1)S_1^2/n$, y de paso $E(\bar y)=E\big(E(\bar y\mid s_1)\big)=\bar Y$. Para el segundo, cada manzana está en $s_1$ con probabilidad $n/K$, de modo que $E\big(\sum_{i\in s_1}S_{2i}^2\big)=\frac nK\sum_iS_{2i}^2=nS_2^2$ y $E\big(\operatorname{Var}(\bar y\mid s_1)\big)=\frac{1}{n^2}\cdot\frac{(1-f_2)\,nS_2^2}{m}$. Sumando los dos términos sale [(7.3)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var). $\blacksquare$

∎

La fórmula tiene **dos componentes**, uno por etapa, y dice cosas útiles. Si $m=M$ (se miden todos los hogares) el segundo término desaparece y queda la varianza del monoetápico; si $n=K$ (se visitan todas las manzanas) el primero desaparece y queda un estratificado donde cada manzana es un estrato. El segundo término baja con $nm$, el total de hogares medidos, pero el primero solo baja con $n$: **medir más hogares dentro de las mismas manzanas no compra precisión en la primera etapa**.

La varianza se estima con la muestra. Sean $s_b^2$ la varianza entre las $n$ medias $\bar y_i$ y $s_w^2$ el promedio de las varianzas muestrales de los $m$ hogares dentro de cada manzana.

**Proposición 7.4** (un estimador insesgado de la varianza). El estimador $v(\bar y)=\dfrac{1-f_1}{n}\,s_b^2+\dfrac{f_1(1-f_2)}{nm}\,s_w^2$ es insesgado para [(7.3)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var).

**Demostración · [Proposición 7.4](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#mue07-var-est).** Dado $s_1$, $s_i^2$ es insesgada para $S_{2i}^2$ (aleatorio simple dentro de la manzana), así que $E(s_w^2)=S_2^2$. Para $s_b^2$ se escribe $\bar y_i=\bar Y_i+e_i$ con $E(e_i\mid s_1)=0$, $\operatorname{Var}(e_i\mid s_1)=(1-f_2)S_{2i}^2/m$ e independientes. La varianza muestral de los $\bar Y_i$ elegidos tiene esperanza $S_1^2$ (cap. 2), y la de los errores aporta, en promedio, $(1-f_2)S_2^2/m$; los productos cruzados tienen esperanza cero. Luego $E(s_b^2)=S_1^2+(1-f_2)S_2^2/m$. Entonces $E\,v=\frac{1-f_1}nS_1^2+\frac{(1-f_1)(1-f_2)}{nm}S_2^2+\frac{f_1(1-f_2)}{nm}S_2^2=\frac{1-f_1}nS_1^2+\frac{1-f_2}{nm}S_2^2$. $\blacksquare$

∎

Cuando $f_1$ es chico (una fracción pequeña de las manzanas) el segundo sumando de $v$ casi no pesa, y basta $s_b^2/n$: la varianza entre las medias de manzana ya contiene, escondido, el error de la segunda etapa. Esa es la **aproximación del conglomerado último** (*ultimate cluster*) que usan los paquetes de encuestas, y la práctica de este capítulo la mira.

**Con la ciudad recortada**, $S_1^2=245\,963$, $S_2^2=636\,345$, y [(7.3)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var) da, con el presupuesto $C=3\,600$: con $n=20$ manzanas y $m=20$ (todos los hogares, monoetápico) $\operatorname{EE}=105{,}2$; con $n=40$ y $m=5$ (mismo costo, 200 hogares) $\operatorname{EE}=85{,}5$. En el segundo, el $67{,}3\,\%$ de la varianza viene de la primera etapa.

*Diagrama: **Las dos partes de la varianza.** Ciudad recortada con $n=40$ manzanas: para $m=1$, 2, 5, 10 y 20 hogares por manzana, la barra suma el término de la primera etapa (que no depende de $m$) y el de la segunda (que se encoge hasta cero con $m=M=20$). Con $m=5$ la segunda etapa aporta el 33 % y con $m=20$ nada; por eso agregar hogares a las mismas manzanas tiene rendimientos decrecientes.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-4))

*Diagrama: **La demostración de un vistazo.** Se condiciona en la muestra de manzanas $s_1$. Cada rama aporta un término: la variación de $E(\bar y\mid s_1)$, que depende de cómo salen las manzanas (primer piso), y el promedio de $\operatorname{Var}(\bar y\mid s_1)$, que depende de cómo salen los hogares dentro de ellas (segundo piso).* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-5))

> **Laboratorio interactivo: La varianza en dos pisos: mira cuánto aporta cada etapa al cambiar la correlación intraclase**
>
> Con una población de juguete (no es Valle Claro): 200 manzanas de 20 hogares, con la varianza total fija y la fracción $\rho$ de ella que viene del nivel de la manzana. El deslizador mueve $\rho$ y la barra apilada muestra, para cada $m$, cuánto de la varianza del bietápico con $n=40$ viene de cada etapa. Un botón sortea 400 muestras con semilla y compara la varianza observada con la fórmula. Con $\rho$ cerca de cero, ¿dónde conviene gastar? ¿Y con $\rho$ cerca de uno?
>
> Población de juguete (no es Valle Claro): 200 manzanas de 20 hogares, desviación total de 900 pesos y una fracción ρ de la varianza que viene del nivel de la manzana. El diseño elige n = 40 manzanas y m hogares en cada una. Las barras usan la fórmula (1 − f₁) S₁² / n y (1 − f₂) S₂² / (n m) con los valores esperados de S₁² y S₂²; el sorteo genera una población nueva y usa los suyos.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-lab-2

## Unidades de tamaños diferentes: estimadores insesgados, de razón y con probabilidad proporcional al tamaño

En la ciudad completa las manzanas tienen de 20 a 80 hogares, y el tamaño $M_i$ importa: una manzana de 80 hogares aporta cuatro veces más al total que una de 20. Sea $Y_i=M_i\bar Y_i$ el total de la manzana $i$ y $\hat Y_i=M_i\bar y_i$ su estimación con $m_i$ hogares. Hay tres caminos clásicos (la media de la población es $\bar Y=Y/N$).

**1. El estimador insesgado.** Con un aleatorio simple de $n$ manzanas, $\hat Y=\frac Kn\sum_{i\in s_1}M_i\bar y_i$ es insesgado para el total. Su varianza es

$$
\operatorname{Var}(\hat Y)=K^2\,\frac{1-f_1}{n}\,S_b^2+\frac Kn\sum_{i=1}^KM_i^2\,\frac{1-f_{2i}}{m_i}\,S_{2i}^2,\qquad S_b^2=\frac1{K-1}\sum_{i=1}^K\Big(Y_i-\frac{Y}{K}\Big)^2 ,\tag{7.4}
$$

y se demuestra con el mismo condicionamiento del teorema anterior. El problema: $S_b^2$ mide cuánto varían los totales $Y_i$, y esos totales varían sobre todo porque los $M_i$ varían, no porque el ingreso cambie. En Valle Claro, con 20 manzanas y 20 hogares en cada una, el error estándar del ingreso medio es $153{,}9$.

**2. El estimador de razón.** La media de la población es el cociente de dos totales, $\bar Y=Y/N$, y se estima con el cociente de dos estimaciones:

$$
\bar y_r=\frac{\sum_{i\in s_1}M_i\bar y_i}{\sum_{i\in s_1}M_i}.\tag{7.5}
$$

Es el [estimador de razón del cap. 4](https://aaramirez.github.io/mate-muestreo/04-estimadores-de-razon-y-regresion.html) aplicado a las manzanas, con el tamaño como variable auxiliar: sesgado (de orden $1/n$, despreciable) pero con varianza aproximada (por **linealización**, *linearization*)

$$
\operatorname{Var}(\bar y_r)\approx\frac{1-f_1}{n\bar M^2}\,S_d^2+\frac1{nK\bar M^2}\sum_{i=1}^KM_i^2\,\frac{1-f_{2i}}{m_i}\,S_{2i}^2,\qquad d_i=M_i(\bar Y_i-\bar Y),\tag{7.6}
$$

donde $S_d^2$ es la varianza de los $d_i$ (los $d_i$ suman cero) y $\bar M=N/K$. Los $d_i$ solo ven cuánto se aleja cada manzana de la media, ponderada por su tamaño: el tamaño ya no mete ruido. Con 20 manzanas y 20 hogares, el error estándar es $107{,}3$, y con 4 000 muestras simuladas con semilla 2026 sale $107{,}32$, con un sesgo de $1$ peso sobre $1\,493{,}82$, menor que el ruido de la simulación.

**3. Probabilidad proporcional al tamaño.** Se sortean las manzanas con probabilidad $p_i=M_i/N$ en cada sorteo (con reemplazo, como el estimador de Hansen-Hurwitz del [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html)), y en cada manzana sorteada se miden $m_i$ hogares. En el sorteo $k$ sale la manzana $i_k$ y $T_k=\hat Y_{i_k}/p_{i_k}$ es una estimación del total; el estimador es $\hat Y_{pps}=\frac1n\sum_{k=1}^nT_k$.

**Teorema 7.5** (el bietápico con probabilidad proporcional al tamaño). $\hat Y_{pps}$ es insesgado para $Y$ y

$$
\operatorname{Var}(\hat Y_{pps})=\frac1n\left[\sum_{i=1}^Kp_i\Big(\frac{Y_i}{p_i}-Y\Big)^2+\sum_{i=1}^K\frac{1}{p_i}\,M_i^2\,\frac{1-f_{2i}}{m_i}\,S_{2i}^2\right].\tag{7.7}
$$

Además $\widehat{\operatorname{Var}}=\dfrac1{n(n-1)}\sum_k(T_k-\bar T)^2$ es insesgado para ella y no necesita ninguna varianza de segunda etapa.

**Demostración · [Teorema 7.5](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#mue07-pps).** Los $T_k$ son independientes e idénticamente distribuidos, porque cada sorteo es independiente. Condicionando en la manzana $i$ de un sorteo, $E(T\mid i)=Y_i/p_i$ y $\operatorname{Var}(T\mid i)=\operatorname{Var}(\hat Y_i)/p_i^2$ con $\operatorname{Var}(\hat Y_i)=M_i^2(1-f_{2i})S_{2i}^2/m_i$. Entonces $E(T)=\sum_ip_iY_i/p_i=Y$, y por la ley de la varianza total $\operatorname{Var}(T)=\sum_ip_i\operatorname{Var}(\hat Y_i)/p_i^2+\sum_ip_i(Y_i/p_i-Y)^2$, que es $n$ veces [(7.7)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var-pps). La media de $n$ copias independientes tiene varianza $\operatorname{Var}(T)/n$. La varianza muestral de variables independientes e idénticas es insesgada para su varianza (cap. 2), y de ahí el estimador final. $\blacksquare$

∎

Ese último renglón es la explicación del conglomerado último: con probabilidades proporcionales y reemplazo, **la varianza se estima solo con los totales estimados de cada manzana**, y todo el error de la segunda etapa queda dentro. Con 20 manzanas y 20 hogares, el error estándar de la media es $106{,}4$ (simulado: $107{,}14$); con 40 y 5, $89{,}3$.

| Estimador de la media | $n=20,\ m=20$ | $n=40,\ m=5$ |
|---|---|---|
| Insesgado, aleatorio simple de manzanas | 153,9 | 114,7 |
| Razón | 107,3 | 88,1 |
| Probabilidad proporcional al tamaño | 106,4 | 89,3 |

La razón y el PPS neutralizan los tamaños de la misma manera, y por eso valen casi lo mismo. Por la misma razón que ganan, el total de una manzana es casi proporcional a su tamaño ($Y_i\approx\bar YM_i$): la figura lo muestra con las 200 manzanas.

*Diagrama: **Por qué la razón y el PPS ganan.** Cada punto es una manzana de Valle Claro: su número de hogares $M_i$ en el eje horizontal y su ingreso total $Y_i$ en el vertical. Los puntos siguen casi la recta por el origen $Y=\bar YM$; el estimador insesgado mide las distancias al promedio horizontal (grandes, porque los tamaños varían) y la razón mide las distancias a la recta (pequeñas). Los segmentos marcan unas cuantas.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-6))

> **Laboratorio interactivo: Una muestra autoponderada: elige manzanas con probabilidad proporcional al tamaño y un número fijo de hogares por manzana, y mira que todos los hogares terminan con el mismo peso**
>
> Elige el diseño (aleatorio simple de manzanas con $m$ fijo, probabilidad proporcional con $m$ fijo, o aleatorio simple con la misma fracción $f_2$ en cada manzana), apuesta primero cuántos pesos distintos habrá y revela. El mapa muestra las manzanas y los hogares sorteados; el histograma, los pesos $1/\pi$ de la muestra; la lectura da el peso mínimo, el máximo y el número de hogares en la muestra.
>
> Todos los diseños sortean 40 de las 200 manzanas. El peso de un hogar es 1/π, el inverso de su probabilidad de quedar en la muestra: en A, π = (40/200)(5/Mᵢ) = 1/Mᵢ; en B (sistemático con totales acumulados), π = 40 Mᵢ/9 838 · 5/Mᵢ; en C se toman round(Mᵢ/10) hogares, así que π es casi constante pero no exactamente.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-lab-3

## Muestras autoponderadas

Con $\pi_{ij}$ la probabilidad de que el hogar $j$ de la manzana $i$ quede en la muestra, el **peso** (*weight*) de ese hogar es $w_{ij}=1/\pi_{ij}$ y el estimador del total es $\sum w_{ij}y_{ij}$. Una muestra es **autoponderada** (*self-weighting*) si todos los pesos son iguales. Entonces el total es el peso por la suma, y la media es el promedio simple de la muestra, sin ponderar. Se programa con una línea, las tabulaciones son rápidas y no hace falta guardar el peso.

**Proposición 7.6** (PPS y $m$ fijo dan una muestra autoponderada). Si las $n$ manzanas se eligen con probabilidad de inclusión $\pi_i=nM_i/N$ y dentro de cada una se sortean $m\le\min_iM_i$ hogares por un aleatorio simple, la probabilidad de inclusión de cada hogar es $\pi_{ij}=nm/N$ y su peso, $N/(nm)$, es el mismo para todos. Lo mismo ocurre si se eligen $n$ manzanas por aleatorio simple y en cada una se sortea la fracción $f_2=\text{constante}$ de sus hogares (con $\pi_{ij}=f_1f_2$), a costa de que el tamaño de la muestra deje de ser fijo.

**Demostración · [Proposición 7.6](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#mue07-autoponderada).** Un hogar está en la muestra cuando se elige su manzana y, dentro de ella, él. Por probabilidad condicional, $\pi_{ij}=\pi_i\cdot P(j\mid i)=\dfrac{nM_i}{N}\cdot\dfrac m{M_i}=\dfrac{nm}{N}$, porque el $M_i$ se cancela. En el segundo diseño $\pi_{ij}=\dfrac nK\cdot f_2$. $\blacksquare$

∎

En Valle Claro con $n=40$ y $m=5$ cada hogar entrevistado pesa $9\,838/200=49{,}19$: representa a otros $48{,}19$ hogares sin entrevistar. Tres observaciones prácticas:

- El **peso** cae en los hogares y la **carga de trabajo** es igual en cada manzana: cada entrevistador hace cinco entrevistas por manzana. Con $f_2$ fija, una manzana de 80 hogares exige 4 veces más entrevistas que una de 20, y el tamaño total de la muestra varía de una muestra a otra.
- Pide conocer los $M_i$ **del marco**. Si el censo es viejo y la manzana hoy tiene más hogares, la muestra deja de ser autoponderada; entonces se calcula $w=1/\pi$ con las probabilidades verdaderas (se cuenta de nuevo la manzana al llegar) o se ajusta.
- Con el PPS **sin reemplazo** ($\pi_i=nM_i/N$, por el sistemático con totales acumulados del [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html)) hace falta que $nM_i\le N$ para toda manzana, es decir $n\le122$ aquí, porque la manzana más grande tiene 80 hogares.

*Diagrama: **La muestra autoponderada, sorteada.** Un ejemplo chico con las primeras 8 manzanas del registro y $n=3$. Las manzanas se ponen en fila, cada una con un largo proporcional a su número de hogares; un arranque aleatorio y saltos iguales de $N/n$ sobre esa regla eligen las manzanas (una manzana grande se elige con más facilidad); en cada elegida se sortean $m$ hogares. Cada hogar queda con el mismo peso $N/(nm)$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-7))

## Asignación óptima entre etapas con una función de costo

Si el presupuesto es $C$, el costo lineal más simple es

$$
C=c_1\,n+c_2\,n\,m ,\tag{7.8}
$$

y la pregunta es cuántos hogares $m$ por manzana minimizan la varianza. Con $m$ fijo, $n=C/(c_1+c_2m)$. Conviene escribir [(7.3)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var) con una combinación que aísle a $m$. Como $(1-f_1)S_1^2/n=S_1^2/n-S_1^2/K$ y $(1-f_2)S_2^2/(nm)=S_2^2/(nm)-S_2^2/(nM)$,

$$
\operatorname{Var}(\bar y)=\frac1n\Big(S_u^2+\frac{S_2^2}{m}\Big)-\frac{S_1^2}K,\qquad S_u^2=S_1^2-\frac{S_2^2}M .\tag{7.9}
$$

**Teorema 7.7** (el número óptimo de hogares por manzana). Con costo [(7.8)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-costo) y $C$ fijo, la varianza [(7.9)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var-u) es mínima cuando

$$
m_{\text{opt}}=\sqrt{\frac{c_1}{c_2}\cdot\frac{S_2^2}{S_u^2}},\tag{7.10}
$$

siempre que $S_u^2>0$ y que $1\le m_{\text{opt}}\le M$; si $m_{\text{opt}}>M$ se toma $m=M$ (el monoetápico) y si $m_{\text{opt}}<1$ se toma $m=1$.

**Demostración · [Teorema 7.7](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#mue07-m-optimo).** Con $n=C/(c_1+c_2m)$, [(7.9)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var-u) queda $\operatorname{Var}=\dfrac1C\Big(S_u^2+\dfrac{S_2^2}m\Big)(c_1+c_2m)-\dfrac{S_1^2}K=\dfrac1C\Big(c_1S_u^2+c_2S_2^2+c_2S_u^2\,m+\dfrac{c_1S_2^2}{m}\Big)-\dfrac{S_1^2}K$. El último término no depende de $m$. La función $g(m)=c_2S_u^2\,m+c_1S_2^2/m$ es convexa para $m>0$, y su derivada $c_2S_u^2-c_1S_2^2/m^2$ se anula en $m^2=c_1S_2^2/(c_2S_u^2)$, que es [(7.10)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-mopt). $\blacksquare$

∎

El óptimo tiene sentido: sube con el cociente de costos $c_1/c_2$ (si llegar cuesta mucho, conviene aprovechar cada visita) y con la variación dentro $S_2^2$ (hay más que aprender en cada manzana), y baja cuando las manzanas se diferencian entre sí. Con la correlación intraclase $\rho=S_u^2/(S_u^2+S_2^2)$ (la definición del [cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html) con $M$ hogares) se escribe

$$
m_{\text{opt}}=\sqrt{\frac{c_1}{c_2}\cdot\frac{1-\rho}{\rho}} .\tag{7.11}
$$

Con $c_1/c_2=10$: $\rho=0{,}05$ pide $13{,}8$ hogares por manzana; $0{,}24$, $5{,}6$; $0{,}5$, $3{,}2$; $0{,}8$, $1{,}6$. Cuanto más se parecen los vecinos, menos hogares hay que entrevistar en cada manzana.

**Ciudad recortada.** $m_{\text{opt}}=\sqrt{10\cdot636\,345/214\,146}=5{,}45$, con $n=38{,}8$ manzanas; redondeando, $n=40$ y $m=5$ gastan los 3 600 pesos y dan $\operatorname{EE}=85{,}5$ contra $105{,}2$ del monoetápico.

**Ciudad completa.** Con probabilidad proporcional al tamaño y reemplazo, la varianza de la media, [(7.7)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var-pps) dividida entre $N^2$, se reduce a $(S_u^2+S_{2p}^2/m)/n$, con

$$
S_u^2=\sum_{i=1}^Kp_i(\bar Y_i-\bar Y)^2-\sum_{i=1}^Kp_i\frac{S_{2i}^2}{M_i}=195\,585,\qquad S_{2p}^2=\sum_{i=1}^Kp_iS_{2i}^2=617\,960 ,\tag{7.12}
$$

los análogos de $S_u^2$ y $S_2^2$ con cada manzana pesada por su tamaño $p_i$. El óptimo es el mismo, $m_{\text{opt}}=\sqrt{(c_1/c_2)\,S_{2p}^2/S_u^2}=5{,}62$. El error estándar de la media con $C=3\,600$ y $n=\lfloor3\,600/(60+6m)\rfloor$ es:

| $m$ | 1 | 2 | 4 | 5 | 6 | 8 | 10 | 20 |
|---|---|---|---|---|---|---|---|---|
| $n$ | 54 | 50 | 42 | 40 | 37 | 33 | 30 | 20 |
| EE | 122,7 | 100,5 | 91,3 | **89,3** | 89,8 | 90,9 | 92,6 | 106,4 |

La curva es **plana cerca del mínimo**: entre $m=4$ y $m=8$ se pierde menos del $2{,}5\,\%$ del óptimo. Eso es una buena noticia, porque $S_2^2$ y $S_u^2$ se conocen mal antes de la encuesta (se toman de una encuesta anterior o de un estudio piloto), y errar el óptimo por un factor 2 apenas se nota. Con $m=1$ el bietápico se vuelve casi un aleatorio simple de 54 hogares (EE 122,7 contra 122,4). Con el mismo presupuesto, el diseño óptimo divide por $1{,}88$ la varianza del aleatorio simple.

*Diagrama: **El error estándar contra $m$ con el presupuesto fijo.** Ciudad completa con probabilidad proporcional al tamaño y $C=3\,600$: la curva baja de 122,7 con $m=1$ hasta un mínimo de 89,3 en $m=5$ y sube hasta 106,4 con $m=20$. La línea horizontal es el aleatorio simple de 54 hogares (122,4) y la vertical marca $m_{\text{opt}}=5{,}62$.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-8))

*Diagrama: **El óptimo contra la correlación intraclase.** Tres curvas de $m_{\text{opt}}=\sqrt{(c_1/c_2)(1-\rho)/\rho}$ para $c_1/c_2=5$, 10 y 20, con el punto de Valle Claro ($\rho=0{,}24$, $c_1/c_2=10$: $m_{\text{opt}}=5{,}6$). Si los vecinos se parecen poco ($\rho$ chico) conviene medir muchos por manzana; si se parecen mucho, pocos.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-9))

### Práctica (en la terminal): Saca una muestra bietápica de Valle Claro con sampling::mstage en R, estima el total con survey y separa la varianza por etapa

Vas a sortear 20 manzanas y 20 hogares en cada una (400 hogares), estimar el ingreso total con su error estándar, mirar de dónde viene la varianza y compararlo con la fórmula del capítulo. El guion principal es de R; abajo hay el mismo ejercicio en Python, con 2 000 repeticiones. Trabaja en la carpeta `muestreo` del [cap. 1](https://aaramirez.github.io/mate-muestreo/01-elementos-de-muestreo.html) (el archivo `valle_claro.csv` y `poblacion.py` están ahí); la parte de Python pide además el entorno activado:

```
# Windows
cd $HOME\muestreo
.venv\Scripts\activate

# macOS y Linux
cd ~/muestreo
source .venv/bin/activate
```

1. Guarda este guion como `bietapico.R` en la carpeta.

```
# Muestra bietápica de Valle Claro: 20 manzanas y 20 hogares en cada una.
# Uso: Rscript bietapico.R   (R instalado; la primera vez, install.packages(c("sampling", "survey")))
# o pegado en webR (https://webr.r-wasm.org/latest/), con valle_claro.csv subido a la carpeta de trabajo.
library(sampling)
library(survey)

valle <- read.csv("valle_claro.csv")
valle <- valle[order(valle$manzana, valle$id), ]   # mstage pide los hogares ordenados por manzana
K <- length(unique(valle$manzana))                 # K = 200 unidades primarias (manzanas); N = 9 838 hogares
cat("población: ", nrow(valle), "hogares;  total de ingreso", sum(valle$ingreso), "\n")

set.seed(2026)
m <- mstage(valle, stage = list("cluster", ""), varnames = list("manzana", "id"),
            size = list(20, rep(20, 20)), method = list("srswor", "srswor"))
muestra <- getdata(valle, m)[[2]]                  # 400 hogares con su probabilidad de inclusión (Prob)

# Las fracciones de cada etapa, para declarar el diseño
tam <- table(valle$manzana)
muestra$f1 <- 20 / K
muestra$f2 <- 20 / as.numeric(tam[as.character(muestra$manzana)])
cat("¿Prob = f1 * f2?", isTRUE(all.equal(muestra$Prob, muestra$f1 * muestra$f2)), "\n")

# Diseño en dos etapas, y el mismo con solo la primera etapa (el conglomerado último)
dos  <- svydesign(ids = ~manzana + id, fpc = ~f1 + f2, data = muestra)
ult  <- svydesign(ids = ~manzana, fpc = ~f1, weights = ~I(1 / Prob), data = muestra)
print(svytotal(~ingreso, dos))
print(svytotal(~ingreso, ult))
print(svymean(~ingreso, dos, deff = TRUE))
cat("verdadero: total", sum(valle$ingreso), " media", mean(valle$ingreso), "\n")

# La varianza de la media, calculada a mano con la fórmula del capítulo: ratio de los totales de manzana
Mi <- as.numeric(tam[as.character(unique(muestra$manzana))])
ybi <- tapply(muestra$ingreso, muestra$manzana, mean)
Ysi <- Mi * ybi                                    # total estimado de cada manzana
n <- 20
sb2 <- var(Ysi)
t1 <- K^2 * (1 - n / K) * sb2 / n                  # primera etapa
s2i <- tapply(muestra$ingreso, muestra$manzana, var)
t2 <- (K / n) * sum(Mi^2 * (1 - 20 / Mi) * s2i / 20)  # segunda etapa
cat(sprintf("EE del total: primera etapa %.0f, segunda etapa %.0f, juntas %.0f\n", sqrt(t1), sqrt(t2), sqrt(t1 + t2)))
cat(sprintf("parte de la varianza que viene de la primera etapa: %.1f %%\n", 100 * t1 / (t1 + t2)))
```

2. Ejecútalo con R instalado (la primera vez, `install.packages(c("sampling", "survey"))`):

```
Rscript bietapico.R
```

Sin instalar nada, abre [webR](https://webr.r-wasm.org/latest/) (R en el navegador), sube `valle_claro.csv` al panel de archivos, instala los dos paquetes con `install.packages` y pega el guion.

**Qué observar:** en R, con `set.seed(2026)` el guion da una muestra con total estimado $15\,132\,970$ y error estándar $1\,525\,997$ declarando las dos etapas, **idéntico** a la fórmula del capítulo; declarando solo la primera, $1\,522\,303$, el término de la primera etapa. La primera etapa pone el $99{,}5\,\%$ de la varianza y el efecto de diseño de la media es $5{,}02$. Corrió en webR con `survey` y `sampling`. (R y NumPy no comparten generador: la muestra de Python, abajo, es otra, y sus cifras no tienen por qué coincidir.)

**La alternativa en Python.** Guarda este programa como `bietapico.py` en la misma carpeta, con el entorno activado y ejecútalo con `python bietapico.py`. Estima la media con la razón, separa la varianza por etapa, hace 2 000 repeticiones y escribe `bietapico.png`:

```
"""Muestra bietápica de Valle Claro: 20 manzanas por muestreo aleatorio simple y 20 hogares en cada una.
Uso: python bietapico.py   (en la carpeta muestreo, con el entorno activado; escribe bietapico.png)
Estima el ingreso medio con la razón, separa la varianza en sus dos etapas y compara con 2 000 repeticiones."""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

valle = pd.read_csv("valle_claro.csv")
K = valle["manzana"].nunique()                     # K = 200 unidades primarias (manzanas); N = 9 838 hogares
M = valle.groupby("manzana").size()                # hogares de cada manzana
filas = {k: g.index.to_numpy() for k, g in valle.groupby("manzana")}
y = valle["ingreso"].to_numpy(float)
media_verdadera = y.mean()
rng = np.random.default_rng(2026)

def bietapica(n, m, rng):
    """Devuelve, por manzana sorteada: su tamaño, la media muestral y la varianza muestral de sus m hogares."""
    mz = rng.choice(K, n, replace=False)
    ybar, s2 = [], []
    for k in mz:
        h = y[rng.choice(filas[k], m, replace=False)]
        ybar.append(h.mean())
        s2.append(h.var(ddof=1) if m > 1 else 0.0)
    return M.loc[mz].to_numpy(float), np.array(ybar), np.array(s2)

def estimar(n, m, Mi, ybar, s2):
    razon = np.sum(Mi * ybar) / np.sum(Mi)              # media: razón de totales de manzana
    total = K / n * np.sum(Mi * ybar)                   # total insesgado
    sb2 = np.var(Mi * ybar, ddof=1)
    t1 = K**2 * (1 - n / K) * sb2 / n                   # primera etapa
    t2 = K / n * np.sum(Mi**2 * (1 - m / Mi) * s2 / m)  # segunda etapa
    return razon, total, t1, t2

# 1. Una muestra: 20 manzanas y 20 hogares en cada una (400 hogares)
n, m = 20, 20
Mi, ybar, s2 = bietapica(n, m, rng)
razon, total, t1, t2 = estimar(n, m, Mi, ybar, s2)
print(f"ingreso medio verdadero {media_verdadera:.2f}; total verdadero {y.sum():.0f}")
print(f"muestra de {n} manzanas x {m} hogares: media (razón) {razon:.2f}, total {total:,.0f}")
print(f"EE del total: primera etapa {np.sqrt(t1):,.0f}, segunda etapa {np.sqrt(t2):,.0f}, juntas {np.sqrt(t1 + t2):,.0f}")
print(f"parte de la varianza que viene de la primera etapa: {100 * t1 / (t1 + t2):.1f} %")

# 2. Dos mil muestras: ¿el error estándar de la fórmula coincide con el real?
est, ee = [], []
for _ in range(2000):
    Mi, ybar, s2 = bietapica(n, m, rng)
    r, tot, a, b = estimar(n, m, Mi, ybar, s2)
    est.append(tot)
    ee.append(np.sqrt(a + b))
est = np.array(est)
print(f"2 000 muestras: media de los totales {est.mean():,.0f} (verdadero {y.sum():,.0f}); "
      f"desviación real {est.std(ddof=1):,.0f}; EE estimado medio {np.mean(ee):,.0f}")

# 3. El mismo presupuesto (c1 = 60 por manzana, c2 = 6 por entrevista, C = 3 600) repartido de otras maneras
print("   m    n   costo   EE de la media (razón, 600 muestras)")
res = []
for m in (1, 2, 5, 10, 20):
    n = int(3600 // (60 + 6 * m))
    r = [estimar(n, m, *bietapica(n, m, rng))[0] for _ in range(600)]
    res.append((m, np.std(r, ddof=1)))
    print(f"{m:4d} {n:4d} {60 * n + 6 * n * m:7d}   {np.std(r, ddof=1):8.1f}")

fig, ax = plt.subplots(1, 2, figsize=(11, 4))
ax[0].hist(est / K / M.mean(), bins=40, color="#4c78a8")
ax[0].axvline(media_verdadera, color="k", ls="--", label="verdadero")
ax[0].set_xlabel("ingreso medio estimado (total / 9 838)")
ax[0].legend()
ax[1].plot(*zip(*res), "o-")
ax[1].set_xlabel("hogares por manzana m (con el presupuesto fijo)")
ax[1].set_ylabel("error estándar de la media")
plt.tight_layout()
plt.savefig("bietapico.png", dpi=120)
plt.show()
```

```
python bietapico.py
```

**Qué observar en Python:** el total estimado de la primera muestra es $12\,133\,645$ contra $14\,696\,200$ (una muestra de mala suerte: $-2{,}3$ errores estándar). De su error estándar del total, $1\,108\,748$, la primera etapa pone $1\,106\,266$ y la segunda solo $74\,142$: el $99{,}6\,\%$ de la varianza viene de la variación entre manzanas. Con 2 000 muestras la desviación real del total es $1\,515\,857$ y el error estándar estimado medio, $1\,497\,251$, y el promedio de los totales, $14\,734\,847$: el estimador es insesgado y la fórmula acierta. Con el presupuesto fijo el error estándar de la media (con el estimador de razón, simulado) es $124{,}0$ con $m=1$, $99{,}9$ con 2, **$91{,}0$ con 5**, $96{,}0$ con 10 y $111{,}6$ con 20: el mínimo cerca de $m_{\text{opt}}$. La teoría de la razón da $125{,}0$; $100{,}5$; $88{,}1$; $91{,}8$ y $107{,}3$ (no son los del PPS de la tabla de la sección 3).

## Ventajas y desventajas de una, dos o tres etapas

Se puede seguir: agrupar las manzanas en **sectores** y sortear primero sectores, luego manzanas dentro de ellos y por último hogares. Un diseño de tres etapas es **trietápico** (*three-stage*): con igual tamaño y sorteos aleatorios simples, la varianza tiene **una pieza por etapa**.

**Proposición 7.8** (tres etapas). Con $n$ unidades primarias de $L$ secundarias cada una, $m$ secundarias elegidas por primaria, y en cada una $k$ de sus $T$ unidades terciarias,

$$
\operatorname{Var}(\bar y)=\frac{1-f_1}{n}S_1^2+\frac{1-f_2}{nm}S_2^2+\frac{1-f_3}{nmk}S_3^2,\tag{7.13}
$$

con $f_1=n/K$, $f_2=m/L$, $f_3=k/T$, $S_1^2$ la varianza entre medias de primarias, $S_2^2$ la de las medias de secundarias dentro de una primaria (promediada) y $S_3^2$ la de las terciarias dentro de una secundaria (promediada).

**Demostración · [Proposición 7.8](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#mue07-tres-etapas).** Se aplica el teorema [Teorema 7.3](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#mue07-var-dos-etapas) dos veces. Visto desde la primera etapa, cada primaria sorteada entrega la media de sus $m$ secundarias, $\bar y_i$, que es ella misma una estimación de la media verdadera $\bar Y_i$ con varianza condicional, por el teorema aplicado dentro de la primaria, $(1-f_2)S_{2i}^2/m+(1-f_3)S_{3i}^2/(mk)$. Entonces la ley de la varianza total en la primera etapa da $\operatorname{Var}(\bar y)=(1-f_1)S_1^2/n$ más el promedio de esas varianzas condicionales divididas entre $n$, que son los otros dos términos. $\blacksquare$

∎

El costo es $c_0n+c_1nm+c_2nmk$ (llegar a la primaria, a la secundaria, a la terciaria), y se optimiza igual: cada etapa de más agrega un término que se reparte con una raíz de cociente de costos. Para elegir cuántas etapas, esto resume lo que se gana y lo que se paga:

|  | Una etapa (conglomerados) | Dos etapas | Tres o más etapas |
|---|---|---|---|
| Marco que necesita | lista de manzanas y de hogares de cada una | lista de manzanas y, de las elegidas, de sus hogares | solo la lista de sectores y, de los elegidos, la de manzanas, y así |
| Recorrido medio (laboratorio 07-4) | el más corto: 36,2 lados de manzana | el más largo: 58,5 | intermedio: 49,0 |
| Precisión con unos 400 hogares | la peor: error estándar 167,0 | la mejor: 107,2 | intermedia: 138,7 |
| Fórmulas | simples | dos términos | un término por etapa |
| Uso típico | edificios, aulas | encuestas de ciudad | encuestas nacionales |

Las cifras son las del laboratorio 07-4 (8 manzanas enteras; 20 manzanas y 20 hogares; 4 sectores, 5 manzanas por sector y 20 hogares). Las tres etapas recorren menos que las dos porque los sectores concentran las visitas, pero pagan en precisión: con solo 4 sectores, la varianza entre sectores pesa. El monoetápico recorre menos que ambos porque visita pocas manzanas, a costa de medirlas enteras.

La regla es que **una etapa más se justifica cuando el marco de la etapa de abajo no existe o es muy caro**: una encuesta nacional no tiene el listado de todas las viviendas del país, pero sí el de municipios; se sortean municipios, luego áreas dentro de los elegidos, y recién ahí se hace el listado de viviendas, solo en las áreas elegidas. Las etapas de más también tienen su costo en varianza, y una primera etapa con pocas unidades primarias es el riesgo: con 4 sectores, la varianza entre sectores pesa y no tiene grados de libertad para estimarse.

*Diagrama: **Una, dos o tres etapas en la misma ciudad.** El árbol de cada diseño: monoetápico (8 manzanas enteras), bietápico (20 manzanas y 20 hogares) y trietápico (4 sectores, 5 manzanas por sector y 20 hogares por manzana). Los tres miden unos 400 hogares; cambia cuántos lugares hay que visitar y cuántas listas hay que armar.* ([ver el diagrama](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-diagrama-10))

> **Laboratorio interactivo: Una, dos o tres etapas sobre el mismo mapa: sortea con cada diseño y mira lado a lado el costo de recorrido y la varianza**
>
> Tres mapas de Valle Claro, uno por diseño, con unos 400 hogares cada uno: 8 manzanas enteras; 20 manzanas y 20 hogares; 4 sectores, 5 manzanas por sector y 20 hogares. Un botón sortea los tres y dibuja el recorrido (el más cercano primero, desde el centro del mapa); el deslizador fija el costo por unidad de distancia. Con 300 sorteos con semilla se compara la desviación observada del ingreso medio con la de referencia y se promedia el costo. ¿Qué diseño es más barato de recorrer y cuál sale con menos varianza?
>
> Los mapas se dividen en 8 sectores de 25 manzanas (líneas discontinuas del tercero). El recorrido sale del centro y va siempre a la manzana más cercana; el costo es k por lado de manzana recorrido más 6 por entrevista. El estimador es el mismo en los tres: Σ Mᵢ ȳᵢ / Σ Mᵢ.
>
> Se usa en la página: https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#07-lab-4

> **En la práctica.** **Dónde viven las etapas.** Casi toda encuesta oficial de hogares tiene primera etapa de áreas geográficas, con probabilidad proporcional al tamaño sacada del censo, y segunda de viviendas (a veces una tercera, de personas dentro del hogar): las encuestas de los institutos de estadística, la *Current Population Survey* de EE. UU. y las *Demographic and Health Surveys* se describen así. Los marcos de áreas se arman hoy con sistemas de información geográfica (*geographic information systems*) y teselas (*tiles*) de imágenes. En el software, el paquete `survey` de R declara las etapas con `svydesign(ids = ~psu + hogar, fpc = ...)` y el de `sampling` las sortea con `mstage`; en Python, `samplics` las trae también. La mayoría de los paquetes calcula la varianza con el conglomerado último, que solo mira la primera etapa, justo por lo que demuestra el teorema de PPS.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Con la ciudad recortada ($K=200$, $M=20$, $S_1^2=245\,963$, $S_2^2=636\,345$) calcula el error estándar del ingreso medio con $n=40$ manzanas y $m=10$ hogares por manzana, y con $n=20$, $m=10$. ¿Cuál cuesta más con $c_1=60$ y $c_2=6$?

**Pista.** Usa [(7.3)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var): $(1-n/K)S_1^2/n+(1-m/M)S_2^2/(nm)$. El costo es $c_1n+c_2nm$.

**Solución.** Con $n=40$ y $m=10$: $0{,}8\cdot245\,963/40+0{,}5\cdot636\,345/400=4\,919+795=5\,714$, $\operatorname{EE}=75{,}6$ y costo $2\,400+2\,400=4\,800$. Con $n=20$ y $m=10$: $0{,}9\cdot245\,963/20+0{,}5\cdot636\,345/200=11\,068+1\,591=12\,659$, $\operatorname{EE}=112{,}5$ y costo $2\,400$. El primero cuesta el doble y su varianza es menos de la mitad.

**Ejercicio 7.2** ★☆☆. Si $c_1=90$ y $c_2=3$ con los mismos $S_2^2$ y $S_u^2$ de la ciudad recortada, calcula $m_{\text{opt}}$ y el número de manzanas con $C=3\,600$.

**Pista.** $m_{\text{opt}}=\sqrt{(c_1/c_2)\,S_2^2/S_u^2}$ con $S_u^2=214\,146$.

**Solución.** $m_{\text{opt}}=\sqrt{30\cdot636\,345/214\,146}=9{,}44$ (un viaje caro pide medir más por manzana) y $n=3\,600/(90+3\cdot9{,}44)=30{,}4$ manzanas.

**Ejercicio 7.3** ★★☆. Demuestra que, en [(7.3)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var), si $m=M$ la varianza coincide con la del monoetápico por conglomerados de igual tamaño, y que si $n=K$ coincide con la de un estratificado proporcional con $K$ estratos de $M$ hogares.

**Pista.** En el primer caso $f_2=1$; en el segundo $f_1=1$ y la suma de varianzas de $K$ estratos independientes.

**Solución.** Con $m=M$, $f_2=1$ y queda $(1-f_1)S_1^2/n$, la varianza de la media de $n$ conglomerados elegidos por un aleatorio simple ([cap. 6](https://aaramirez.github.io/mate-muestreo/06-conglomerados.html)). Con $n=K$, $f_1=1$ y queda $(1-f_2)S_2^2/(Km)$; un estratificado proporcional con $K$ estratos iguales tiene varianza $\sum_h W_h^2(1-f)S_h^2/n_h=\frac1{K^2}\sum_h(1-f_2)S_{2h}^2/m=(1-f_2)S_2^2/(Km)$.

**Ejercicio 7.4** ★★☆. Con probabilidad proporcional al tamaño y $m\le\min M_i$ hogares por manzana, demuestra que el estimador $\hat N=\sum w_{ij}$ de los hogares de la ciudad es exactamente $N$ en toda muestra. ¿Sigue valiendo si el número $m_i$ de hogares varía de una manzana a otra?

**Pista.** La suma corre sobre los $nm$ hogares de la muestra, todos con peso $N/(nm)$.

**Solución.** $\sum w_{ij}=nm\cdot N/(nm)=N$, sin varianza: la muestra autoponderada reproduce el tamaño de la población, y por eso el estimador del total y el de la media (el total entre $N$) tienen el mismo error relativo. Con $m_i$ variable, $\pi_{ij}=\frac{nM_i}{N}\cdot\frac{m_i}{M_i}=\frac{nm_i}{N}$ y $w_{ij}=N/(nm_i)$: cada manzana aporta $m_i\cdot N/(nm_i)=N/n$ y la suma sobre las $n$ manzanas sigue siendo $N$. Lo que se pierde es la igualdad de los pesos: la muestra ya no es autoponderada y la media pide ponderar.

**Ejercicio 7.5** ★★☆. Deduce, con el teorema de PPS, la varianza de la media autoponderada $\bar y=\frac1{nm}\sum y_{ij}$ cuando las manzanas se sortean con reemplazo y proporcionalmente al tamaño, y comprueba con los números de la ciudad completa que para $n=40$, $m=5$ da $\operatorname{EE}=89{,}3$.

**Pista.** $\bar y=\hat Y_{pps}/N$. Divide [(7.7)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var-pps) entre $N^2$ y usa $Y_i/p_i=N\bar Y_i$.

**Solución.** $\operatorname{Var}(\bar y)=\frac1n\big[\sum_ip_i(\bar Y_i-\bar Y)^2+\sum_ip_i(1-m/M_i)S_{2i}^2/m\big]$. Con los datos de Valle Claro la primera suma vale $\sum p_i(\bar Y_i-\bar Y)^2=208\,380$ y la segunda, con $m=5$, $\sum p_i(1-m/M_i)S_{2i}^2/m=110\,796$: la suma dividida entre 40 da $7\,979$ y su raíz, $89{,}3$.

**Ejercicio 7.6** ★★★. Demuestra que el término $-S_1^2/K$ de [(7.9)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var-u) no cambia el $m$ óptimo, y que si $S_u^2\le0$ la varianza con $C$ fijo es decreciente en $m$. ¿Qué diseño recomienda eso?

**Pista.** Una constante no cambia el minimizador. Si $S_u^2\le0$, la derivada $c_2S_u^2-c_1S_2^2/m^2$ es negativa para todo $m$.

**Solución.** La varianza con $C$ fijo es $g(m)/C-S_1^2/K$ más constantes, y sumar una constante no mueve el mínimo. Si $S_u^2\le0$ (las medias de las manzanas varían menos de lo que varían por azar de muestreo, es decir $\rho\le0$) $g'(m)<0$ siempre, y la varianza baja con $m$ hasta $m=M$: se recomienda el monoetápico, medir toda la manzana.

**Ejercicio 7.7** ★★★. Demuestra con Cauchy-Schwarz que el valor mínimo de [(7.9)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-var-u) bajo [(7.8)](https://aaramirez.github.io/mate-muestreo/07-submuestreo.html#eq:mue07-costo) es $V_{\min}=\dfrac{(\sqrt{c_1S_u^2}+\sqrt{c_2S_2^2})^2}{C}-\dfrac{S_1^2}K$, y evalúalo en la ciudad recortada.

**Pista.** $(S_u^2+S_2^2/m)(c_1+c_2m)\ge(\sqrt{c_1S_u^2}+\sqrt{c_2S_2^2})^2$ por Cauchy-Schwarz con los vectores $(\sqrt{S_u^2},\sqrt{S_2^2/m})$ y $(\sqrt{c_1},\sqrt{c_2m})$.

**Solución.** Cauchy-Schwarz da $(a_1b_1+a_2b_2)^2\le(a_1^2+a_2^2)(b_1^2+b_2^2)$, con $a=(\sqrt{S_u^2},\sqrt{S_2^2/m})$ y $b=(\sqrt{c_1},\sqrt{c_2m})$: el producto interno es $\sqrt{c_1S_u^2}+\sqrt{c_2S_2^2}$, y la igualdad vale cuando los vectores son proporcionales, $m^2=c_1S_2^2/(c_2S_u^2)$. En la ciudad recortada: $(\sqrt{60\cdot214\,146}+\sqrt{6\cdot636\,345})^2/3\,600-245\,963/200=7\,291$ y $\operatorname{EE}=85{,}4$, ligeramente mejor que los $85{,}5$ del diseño entero $n=40$, $m=5$.

**Ejercicio 7.8** ★★★. Con la ciudad completa y la función `bietapica` del script de Python de la práctica como punto de partida (cámbiale el sorteo de manzanas por uno con probabilidad proporcional y reemplazo), simula 2 000 muestras con $n=37$, $m=6$ y semilla 2026 y compara la desviación observada con el $89{,}8$ de la fórmula. ¿Cuál es el costo del diseño?

**Pista.** Sortea manzanas con `rng.choice(K, n, replace=True, p=M/M.sum())` y 6 hogares sin reemplazo en cada una; promedia todos los ingresos (la muestra es autoponderada).

**Solución.** Con 2 000 muestras de semilla 2026 la desviación observada es $89{,}9$ (y la media de las estimaciones, $1\,495{,}2$): acierta la fórmula. El costo es $60\cdot37+6\cdot37\cdot6=3\,552$ pesos.

## Con la IA

### Prompt para la IA: Revisa el diseño bietápico de mi encuesta

```
Te paso mi plan de muestreo: el marco (qué son las unidades primarias y secundarias y de dónde salen sus tamaños), cuántas unidades elijo en cada etapa y con qué probabilidades, los costos de llegar a una unidad primaria y de medir una secundaria, y una estimación de la correlación intraclase. Revisa, en orden: si el diseño es autoponderado y, si no, cómo se calcularían los pesos; qué $m$ óptimo da la fórmula con mis costos y mi $\rho$, y qué tanto pierdo si uso el $m$ que ya planeé; qué parte de la varianza espero de la primera etapa; y si con tantas unidades primarias el conglomerado último sirve para estimar el error estándar.
```

## La idea clave

En un diseño en etapas la varianza se descompone por etapa, y **la primera suele dominar**: con un aleatorio simple en cada etapa y manzanas de igual tamaño, $\operatorname{Var}(\bar y)=\frac{1-f_1}nS_1^2+\frac{1-f_2}{nm}S_2^2$; con manzanas de tamaños distintos conviene la razón o la probabilidad proporcional al tamaño, que neutralizan los $M_i$ (con PPS y $m$ fijo, además, la muestra sale autoponderada). Con costo $c_1n+c_2nm$ el número óptimo de hogares por manzana es $m_{\text{opt}}=\sqrt{(c_1/c_2)(1-\rho)/\rho}$, con una curva plana cerca del mínimo. En Valle Claro, con 3 600 pesos, 40 manzanas y 5 hogares dan un error estándar de 89,3 contra 122,4 del aleatorio simple y 148,3 de las manzanas enteras.

## Pruébate

### Pruébate

- **¿De qué dos piezas se compone la varianza de un bietápico de igual tamaño?**
  Respuesta: De la variación entre las medias de manzana, $(1-f_1)S_1^2/n$, y de la variación dentro de las manzanas, $(1-f_2)S_2^2/(nm)$.
- **¿Por qué medir más hogares en las mismas manzanas tiene rendimientos decrecientes?**
  Respuesta: Porque solo baja el segundo término; el primero depende de $n$, el número de manzanas.
- **¿Qué hace de un estimador el mejor cuando las manzanas son de tamaños distintos?**
  Respuesta: Neutralizar el tamaño: la razón $\sum M_i\bar y_i/\sum M_i$ o el PPS, en vez del estimador insesgado con aleatorio simple.
- **¿Cuándo es autoponderada una muestra bietápica?**
  Respuesta: Cuando las manzanas se eligen con probabilidad proporcional a su tamaño y en cada una se sortea el mismo número $m$ de hogares: todos pesan $N/(nm)$.
- **¿Qué pasa con el $m$ óptimo si llegar a la manzana cuesta más?**
  Respuesta: Sube: $m_{\text{opt}}$ crece con la raíz de $c_1/c_2$.
- **¿Cuándo conviene una etapa más?**
  Respuesta: Cuando el marco de la etapa de abajo no existe o es muy caro de armar para toda la población.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se sortea con probabilidad proporcional al tamaño **sin** reemplazo cuando $n$ es chico y qué hacen los métodos de Brewer, Sampford y Rao-Hartley-Cochran?
   Pista: busca «unequal probability sampling without replacement Brewer Sampford».
2. ¿Por qué el conglomerado último sobrestima un poco la varianza cuando la fracción de la primera etapa no es chica?
   Pista: busca «ultimate cluster variance estimator finite population correction».
3. ¿Qué son los pesos de réplica (*jackknife* y *bootstrap* de Rao-Wu) y por qué las encuestas oficiales los publican?
   Pista: busca «replicate weights Rao Wu bootstrap survey».
4. ¿Qué es el error de medida del tamaño (*measure of size*) y cómo se corrige con pesos posteriores?
   Pista: busca «measure of size error PPS weights subsampling segments».
5. ¿Cómo se mide la precisión de un marco de áreas?
   Pista: busca «area frame sampling accuracy coverage error household survey».

## Para saber más

### Para saber más

- [Multistage sampling](https://en.wikipedia.org/wiki/Multistage_sampling) · definición y ejemplos de muestreo en varias etapas, en inglés
- [Cluster sampling](https://en.wikipedia.org/wiki/Cluster_sampling) · conglomerados de una y de dos etapas, en inglés
- [Probability-proportional-to-size sampling](https://en.wikipedia.org/wiki/Probability-proportional-to-size_sampling) · el PPS, sus variantes y el estimador de Hansen-Hurwitz, en inglés
- [Design effect](https://en.wikipedia.org/wiki/Design_effect) · el efecto de diseño y la fórmula con la correlación intraclase, en inglés
- [Paquete survey de R](https://r-survey.r-forge.r-project.org/survey/) · la página de Thomas Lumley con la documentación y los diseños complejos, en inglés
- [Paquete sampling de R](https://cran.r-project.org/package=sampling) · mstage y los demás selectores en el repositorio oficial de paquetes de R, en inglés
- [samplics](https://samplics-org.github.io/samplics/) · muestreo y estimación de encuestas complejas en Python, en inglés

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
