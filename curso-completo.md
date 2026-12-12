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
- Costos de calidad: de producción, de evaluación y de fallas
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
- Sistemas de tablas: ABC-STD-414 (hoy ISO 3951)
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
